# Swimlane DevOps Practical

This repository is my submission for the Swimlane DevOps practical assignment. The goal was to take an existing Node.js + MongoDB application and build a production-grade deployment pipeline around it — from containerization all the way through to a running EKS cluster on AWS.

I tried to keep things as close to real-world practices as possible: no community Terraform modules (first-party AWS resources only), multi-AZ setup for resilience, non-root Docker containers, and Kustomize overlays to manage the difference between local and production configs cleanly.

---

## What's in This Repo

| Directory / File | What it does |
|---|---|
| `Dockerfile` | Two-stage build — installs deps in one layer, runs the app as a non-root user in the final image |
| `docker-compose.yml` | Local development stack — app + MongoDB with a health check so the app waits for Mongo to be ready |
| `terraform/eks/` | Provisions the entire AWS side: VPC across 3 AZs, EKS cluster, managed node group, ECR repo, IRSA, EBS CSI |
| `k8s/base/` | Core Kubernetes manifests — Deployment, StatefulSet (MongoDB), Services, HPA, PDBs, NetworkPolicies |
| `k8s/overlays/local/` | Kustomize overlay for local KinD testing |
| `k8s/overlays/production/` | Kustomize overlay for EKS — sets `NODE_ENV=production`, pins the ECR image |
| `ansible/worker-node.yml` | Ansible playbook that prepares a worker node: installs chrony (NTP), curl, iptables, socat, conntrack |
| `packer/eks-worker.pkr.hcl` | Packer template that bakes a custom EKS worker AMI using the Ansible playbook above |
| `scripts/` | Helper scripts for building and pushing the Docker image, deploying to EKS, and smoke testing |
| `docs/` | Architecture notes and scope decisions (Helm vs Kustomize rationale lives here) |

---

## Running Locally with Docker Compose

This is the fastest way to verify the app works before touching any cloud infrastructure.

```sh
docker compose up --build
```

Once both containers are healthy, open [http://localhost:3000](http://localhost:3000), register an account, and create an article. That confirms the app and database are talking to each other correctly.

To tear it down and remove the MongoDB volume:

```sh
docker compose down -v
```

---

## Local Kubernetes with KinD

If you want to test the Kubernetes manifests without AWS, you can use KinD (Kubernetes in Docker).

Create the cluster:

```sh
kind create cluster --config kind/swimlane-cluster.yaml
```

Build the image locally and deploy:

```sh
docker build -t swimlane-devops-practical:local .
kubectl apply -k k8s/overlays/local
kubectl -n swimlane rollout status statefulset/mongodb --timeout=180s
kubectl -n swimlane rollout status deployment/swimlane-app --timeout=180s
```

Port-forward and open the app:

```sh
kubectl -n swimlane port-forward service/swimlane-app 3000:80
```

Then visit [http://localhost:3000](http://localhost:3000).

> **Note on HPA:** The HorizontalPodAutoscaler requires the Kubernetes metrics API. KinD and Docker Desktop don't install metrics-server by default, so `kubectl get hpa` will show `<unknown>` until you install it separately. This is expected behaviour, not a bug.

Clean up:

```sh
kubectl delete -k k8s/overlays/local
kind delete cluster --name swimlane
```

---

## Production Deployment on AWS EKS

### Step 1 — Provision the infrastructure with Terraform

```sh
cd terraform/eks
terraform init
terraform plan -var-file=prod.tfvars
terraform apply -var-file=prod.tfvars
```

This creates:
- A VPC spanning 3 availability zones with private worker subnets and one NAT gateway per AZ
- An EKS cluster with control-plane logging enabled
- A three-node managed node group
- IRSA (IAM Roles for Service Accounts) and EBS CSI permissions
- An ECR repository for the Docker image

Update your local kubeconfig after the cluster is ready:

```sh
aws eks update-kubeconfig --region us-east-1 --name swimlane-practical-prod
```

If you need additional IAM users or roles to access the cluster via the console or `kubectl`, pass them in at apply time:

```sh
terraform apply \
  -var-file=prod.tfvars \
  -var='cluster_admin_principal_arns=["arn:aws:iam::<account-id>:role/<your-role>"]'
```

### Step 2 — Build and push the Docker image to ECR

```sh
export ECR_REPOSITORY_URL="$(terraform -chdir=terraform/eks output -raw ecr_repository_url)"
export IMAGE_TAG="$(git rev-parse --short HEAD)"
export IMAGE="${ECR_REPOSITORY_URL}:${IMAGE_TAG}"

aws ecr get-login-password --region us-east-1 \
  | docker login --username AWS --password-stdin "${ECR_REPOSITORY_URL%/*}"

docker buildx build --platform linux/amd64 -t "${IMAGE}" --push .
```

### Step 3 — Deploy the application with Kustomize

```sh
cd k8s/overlays/production
kustomize edit set image swimlane-devops-practical="${IMAGE}"
cd ../../..

kubectl apply -k k8s/overlays/production
```

> **Note on MongoDB secrets:** The base `kustomization.yaml` uses literal secret values for demo purposes. Before using this in a real environment, replace those with references to your secret manager (AWS Secrets Manager + External Secrets Operator is the recommended path).

---

## Packer — Building a Custom EKS Worker AMI

The `packer/` directory contains a template that bakes a custom AMI for EKS worker nodes. It starts from the latest Ubuntu 22.04 ARM64 AMI and uses Ansible to pre-install everything a Kubernetes node needs (NTP via chrony, iptables, socat, conntrack).

### Prerequisites

```sh
brew install hashicorp/tap/packer ansible
```

### Initialize and validate

```sh
cd packer
packer init .
packer validate .
```

### Build the AMI

You must run this from inside the `packer/` directory because the Ansible playbook path is relative:

```sh
packer build .
```

By default this uses a `t4g.small` instance (ARM64, 2 vCPU / 2 GB RAM). You can override the instance size at runtime:

```sh
packer build -var 'instance_type=t4g.medium' .
```

Packer will launch a temporary EC2 instance, SSH into it, run the Ansible playbook, create the AMI, and terminate the instance. The whole process takes around 5–8 minutes. The resulting AMI will appear in your EC2 console under AMIs in `us-east-1`.

### How the Ansible provisioner works

Packer does not install Ansible on the EC2 instance. Instead it runs `ansible-playbook` locally on your machine and targets the temporary EC2 instance over SSH. The playbook installs and enables `chrony` (the NTP daemon), which is required on EKS worker nodes to keep clock skew within the bounds that Kubernetes and AWS API request signing require.

---

## Operational Checks

Quick commands to verify the deployment is healthy after applying:

```sh
# Check all pods are Running
kubectl -n swimlane get pods -o wide

# Check HPA targets and PDB status
kubectl -n swimlane get hpa,pdb,svc

# Review network policies
kubectl -n swimlane describe networkpolicy

# Tail app logs
kubectl -n swimlane logs deploy/swimlane-app --follow
```

---

## Helm vs Kustomize

This repo uses Kustomize because the manifests are small, explicit, and easy to review as-is. The `docs/helm-scope.md` file documents exactly what would go into a Helm chart if the project needed to support repeated installs across many environments with varying values — the Kubernetes app layer would move to Helm while Terraform continues to own all AWS infrastructure.

---

## Troubleshooting

Real issues that came up during deployment and how they were resolved.

---

### App page doesn't load at `http://localhost:3000` after port-forwarding

**Symptom:** Running `kubectl -n swimlane port-forward service/swimlane-app 3000:80` succeeds, but opening the browser shows a connection error or an SSL error on `https://localhost:3000`.

**Root cause:** The production Kustomize overlay sets `NODE_ENV=production` via the ConfigMap patch at `k8s/overlays/production/patch-app-production.yaml`. The app has an HTTPS redirect middleware (`config/middlewares/require-https.js`) that only skips the redirect when `NODE_ENV` is `development` or `test`. In production mode it issues a `302 → https://localhost:3000/`, but the port-forward has no TLS listener, so the browser hits a dead end.

You can confirm this is the issue:
```sh
curl -sv http://localhost:3000/ 2>&1 | grep "Location"
# Location: https://localhost:3000/
```

**Fix:** Temporarily patch the ConfigMap to use `development` for local access and restart the pods:

```sh
kubectl patch configmap swimlane-app-config -n swimlane \
  --type merge -p '{"data":{"NODE_ENV":"development"}}'

kubectl rollout restart deployment/swimlane-app -n swimlane
```

Wait about 30 seconds for the pods to cycle, then `http://localhost:3000` will load correctly.

> In a real production setup this wouldn't be an issue because traffic would come through the Ingress (which handles TLS termination) rather than a direct port-forward.

---

### HPA shows `<unknown>` for CPU and memory targets

**Symptom:** `kubectl -n swimlane get hpa` shows `cpu: <unknown>/70%` and `memory: <unknown>/80%`.

**Root cause:** The HorizontalPodAutoscaler depends on the Kubernetes metrics API, which requires `metrics-server` to be installed in the cluster. EKS does not install it by default.

**Fix:** Install metrics-server:

```sh
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

Wait a minute for it to start collecting data, then `kubectl get hpa -n swimlane` will show real values.

---

### Packer build fails — `packer: command not found` or `ansible-playbook: command not found`

**Symptom:** Running `packer build .` errors immediately because Packer or Ansible is not installed.

**Fix:** Install both with Homebrew (you need to trust the HashiCorp tap first):

```sh
brew trust hashicorp/tap
brew install hashicorp/tap/packer ansible
```

Then initialize the Packer plugins before building:

```sh
cd packer
packer init .
packer build .
```

---

### Packer build fails — playbook file not found

**Symptom:** Packer errors with something like `ansible-playbook: ../ansible/worker-node.yml: No such file or directory`.

**Root cause:** The `playbook_file` path in `packer/eks-worker.pkr.hcl` is relative (`../ansible/worker-node.yml`). If you run `packer build` from the repo root instead of the `packer/` directory, the path doesn't resolve.

**Fix:** Always run Packer from inside the `packer/` directory:

```sh
cd packer
packer build .
```

---

### `docker buildx build` fails on Apple Silicon when targeting `linux/amd64`

**Symptom:** The ECR push step fails or the image runs with errors on EKS because the local build produced an ARM64 image instead of `amd64`.

**Root cause:** On Apple Silicon Macs, `docker build` defaults to `linux/arm64`. EKS managed node groups running `x86_64` instances need `linux/amd64` images.

**Fix:** Always use `--platform linux/amd64` when building for ECR:

```sh
docker buildx build --platform linux/amd64 -t "${IMAGE}" --push .
```

If your node group uses ARM64/Graviton instances (`t4g.*`), use `--platform linux/arm64` instead.
