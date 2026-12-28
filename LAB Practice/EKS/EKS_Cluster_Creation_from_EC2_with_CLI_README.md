# Amazon EKS Lab: EKS cluster 

**Level:** Beginner / Intermediate  
**Region:** `us-east-1` (N. Virginia)  
**Client VM:** Existing Amazon Linux 2023 EC2 instance  
**EKS cluster:** `demo-eks-cluster`  
**Node group:** `demo-workers`  
**Worker:** One `t3.medium` managed node (check your quota and budget first)  
**Application:** NGINX, two replicas, ClusterIP Service

## Lab objective

Create an Amazon EKS cluster from an existing EC2 administration VM, connect using `kubectl`, deploy a sample NGINX application, test it, and delete the lab resources.

## Architecture

```text
Laptop --SSH--> EC2 Client VM (Amazon Linux 2023)
                 AWS CLI | eksctl | kubectl
                          | AWS APIs
                          v
                 Amazon EKS control plane
                          |
                    Managed node group
                          |
                    EC2 worker node
                          |
                    NGINX Pods (2)
```

> The Client VM is only used to administer the cluster. EKS creates a separate EC2 worker node.

## Step 1: Check the EC2 Client VM

SSH into your existing Amazon Linux 2023 instance.

```bash
cat /etc/os-release
uname -m
```

The commands below assume an `x86_64` instance.

## Step 2: Create an IAM role and attach it to the EC2 Client VM

The EC2 Client VM needs an IAM role so that AWS CLI and `eksctl` can call AWS APIs without storing access keys on the instance. An EC2 role is delivered to the instance through an **instance profile**; the console creates or associates this automatically when you attach the role.

### 2.1 Create the IAM role

1. Sign in to the AWS Management Console and open **IAM → Roles → Create role**.
2. Under **Trusted entity type**, select **AWS service**.
3. Under **Use case**, select **EC2**, then choose **Next**. This allows EC2 instances to assume the role.
4. On **Add permissions**, select `AdministratorAccess` only for this isolated, temporary training account if you need the simplest lab setup. This is broad access and is **not suitable for production**. In a real environment, use an approved least-privilege policy covering the resources and `iam:PassRole` actions required by your EKS provisioning workflow.
5. Choose **Next**.
6. Set the role name to `EKS-ClientVM-Role` and create the role.

The role trust relationship should allow the EC2 service (`ec2.amazonaws.com`) to assume the role. Do not choose an EKS cluster or EKS node role as the Client VM role.

### 2.2 Attach the role to the existing EC2 Client VM

1. Open **EC2 → Instances**.
2. Select the existing Amazon Linux 2023 **Client VM** (not an EKS worker node).
3. Choose **Actions → Security → Modify IAM role**.
4. From the **IAM role** list, select `EKS-ClientVM-Role`.
5. Choose **Update IAM role**.
6. Wait briefly for the instance profile credentials to become available.

If the role is not listed, confirm it was created with **EC2** as its trusted service and refresh the EC2 page.

### 2.3 Verify the role from the EC2 Client VM

Install AWS CLI in Step 3 if it is not already installed, then run:

```bash
aws sts get-caller-identity
```

The returned ARN should contain `assumed-role/EKS-ClientVM-Role/` (the session suffix can vary). This confirms that the CLI is using the EC2 role. You can also check the active credential source with:

```bash
aws configure list
```

Do not run `aws configure` with IAM user access keys on this instance when using the role. Remove or unset any environment variables or profiles that override the instance role if the identity output shows a different user.

> **Important distinction:** `EKS-ClientVM-Role` is only for the administration VM. During cluster creation, `eksctl` also creates or uses separate IAM roles for the EKS control plane and managed worker nodes. Do not attach the Client VM role to the worker nodes.

If you run the lab from a computer outside EC2 instead, use an appropriate AWS sign-in method or named CLI profile. Never paste real credentials into this README or share them.

## Step 3: Install AWS CLI, kubectl and eksctl

Install utilities:

```bash
sudo dnf install -y curl unzip tar gzip
```

### 3.1 AWS CLI v2

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
aws --version
```

### 3.2 kubectl

```bash
KUBECTL_VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl
kubectl version --client
```

### 3.3 eksctl

```bash
curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_Linux_amd64.tar.gz" -o /tmp/eksctl.tar.gz
tar -xzf /tmp/eksctl.tar.gz -C /tmp
sudo install -m 0755 /tmp/eksctl /usr/local/bin/eksctl
rm -f /tmp/eksctl /tmp/eksctl.tar.gz
eksctl version
```

Verify the tools:

```bash
aws --version
kubectl version --client
eksctl version
```

## Step 4: Set the region and verify AWS access

```bash
export AWS_REGION=us-east-1
aws sts get-caller-identity
aws configure list
```

Fix any authentication or permission error before continuing.

## Step 5: Select two subnets

EKS needs cluster subnets in at least two Availability Zones. This lab uses the Default VPC if it exists and has suitable subnets.

```bash
VPC_ID=$(aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text)
echo "Default VPC: $VPC_ID"
```

If the result is `None`, stop and select or create a suitable VPC.

List the VPC subnets:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --filters Name=vpc-id,Values="$VPC_ID" \
  --query 'Subnets[].{Subnet:SubnetId,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount,PublicIP:MapPublicIpOnLaunch}' \
  --output table
```

Choose two suitable subnets in different Availability Zones with enough free IP addresses. Confirm their route tables provide the connectivity required by your node and endpoint configuration. Do not assume every Default VPC subnet is suitable.

Set the subnet IDs from your output:

```bash
export SUBNET_A=subnet-REPLACE_WITH_FIRST_SUBNET_ID
export SUBNET_B=subnet-REPLACE_WITH_SECOND_SUBNET_ID
```

Validate the selection:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --subnet-ids "$SUBNET_A" "$SUBNET_B" \
  --query 'Subnets[].{Subnet:SubnetId,VPC:VpcId,AZ:AvailabilityZone,AvailableIPs:AvailableIpAddressCount}' \
  --output table
```

Confirm both subnets belong to the same VPC and are in different AZs. Check your EC2 vCPU quota and instance capacity in `us-east-1` before creating the worker.

## Step 6: Create the EKS cluster

> **Billable step:** This creates an EKS control plane and one managed worker node. Check your region, subnet IDs, quota, instance capacity and expected cost first.

```bash
eksctl create cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION" \
  --vpc-public-subnets="$SUBNET_A","$SUBNET_B" \
  --nodegroup-name demo-workers \
  --node-type t3.medium \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 1 \
  --managed
```

Wait for the command to complete; cluster creation takes several minutes.

This creates an AWS-managed control plane, a managed node group named `demo-workers`, one `t3.medium` EC2 worker, and supporting IAM, security-group and CloudFormation resources.

If creation fails because of vCPU quota or capacity, resolve that issue before retrying. Do not start another create operation while the previous one is still running.

## Step 7: Configure kubectl and verify the node

```bash
aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name demo-eks-cluster

kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
kubectl wait --for=condition=Ready nodes --all --timeout=10m
```

Expected result: one worker node with status `Ready`.

## Step 8: Deploy NGINX

Create a manifest containing a Deployment and a ClusterIP Service:

```bash
cat > nginx-app.yaml <<'MANIFEST'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
spec:
  replicas: 2
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
        - name: nginx
          image: nginx:stable
          ports:
            - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  type: ClusterIP
  selector:
    app: nginx
  ports:
    - port: 80
      targetPort: 80
MANIFEST
```

Apply and verify:

```bash
kubectl apply -f nginx-app.yaml
kubectl rollout status deployment/nginx --timeout=5m
kubectl get deployment,pods,svc -o wide
```

Expected: Deployment `2/2` available, two NGINX Pods Running/Ready, and `nginx-service` with type `ClusterIP` on port `80`.

## Step 9: Test NGINX

On the EC2 Client VM, run:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Keep it running. In a second SSH session to the Client VM, test:

```bash
curl http://127.0.0.1:8080
```

You should receive the NGINX welcome-page HTML.

To open it in your laptop browser, create an SSH tunnel from your laptop in another terminal:

```bash
ssh -i /path/to/key.pem -L 8080:127.0.0.1:8080 ec2-user@EC2_PUBLIC_IP
```

Keep the tunnel open and browse to `http://localhost:8080`.

> Do not expose TCP port `8080` to the internet in the EC2 security group. The SSH tunnel carries the traffic.

## Step 10: Cleanup

**Do not skip cleanup.** EKS control-plane and worker resources can continue to incur charges even when no application is running.

Delete the sample application:

```bash
kubectl delete -f nginx-app.yaml
```

Delete the EKS cluster and managed node group:

```bash
export AWS_REGION=us-east-1
```

```bash
eksctl delete cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION"
```

Wait for deletion to finish, then verify:

```bash
aws eks list-clusters --region "$AWS_REGION"
```

`demo-eks-cluster` should no longer appear. The pre-existing EC2 Client VM is separate and is not deleted by this command. Keep or terminate it based on whether you need it for other labs.

## Troubleshooting quick reference

| Problem | First checks |
|---|---|
| AWS credentials or AccessDenied | `aws sts get-caller-identity`; check Client VM role and permissions |
| Cluster creation fails | Check subnet IDs, AZs, vCPU quota, instance capacity and CloudFormation events |
| Worker node not Ready | `kubectl get nodes`; `kubectl get pods -A`; `eksctl get nodegroup --cluster demo-eks-cluster --region "$AWS_REGION"` |
| NGINX Pod Pending | `kubectl describe pod <pod-name>` and `kubectl describe node` |
| ImagePullBackOff | `kubectl describe pod <pod-name>` and inspect Events |
| Port-forward fails | Confirm port-forward is running; test `curl http://127.0.0.1:8080` on the Client VM |

## Lab completion checklist

- [ ] AWS identity verified from the Client VM.
- [ ] AWS CLI, kubectl and eksctl installed.
- [ ] Region set to `us-east-1`.
- [ ] Two suitable subnets selected in different AZs.
- [ ] EKS cluster created successfully.
- [ ] Worker node reached `Ready`.
- [ ] NGINX Deployment has two available replicas.
- [ ] NGINX tested through port-forward.
- [ ] EKS cluster deletion verified.

## Important notes

- The Client VM is the administration machine, not the EKS worker node.
- Prefer an EC2 IAM role over long-lived access keys when running AWS CLI from EC2.
- `ClusterIP` is internal to Kubernetes. Port-forward is a simple lab test, not a production ingress design.
- This lab avoids a LoadBalancer Service and NAT Gateway to keep the exercise simple. Check current AWS pricing and the Pricing Calculator before creating resources.
- Do not delete the Default VPC, subnets, Internet Gateway or route tables during cleanup; they may be shared by other resources.
