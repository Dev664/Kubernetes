# Amazon EKS Lab — Create a Cluster from an EC2 Client VM

**Audience:** DevOps beginners / intermediate engineers  
**AWS Region:** `us-east-1` (N. Virginia)  
**Cluster:** `demo-eks-cluster`  
**Client:** Existing Amazon Linux 2023 EC2 instance  
**Worker:** One EKS managed node (`t3.small` in this example)  
**Application:** NGINX with two replicas, exposed through a ClusterIP Service

---

## 1. Lab objectives

In this lab, you will:

1. Prepare an EC2 instance to administer AWS and EKS.
2. Configure secure AWS authentication.
3. Install AWS CLI, `kubectl`, and `eksctl`.
4. Inspect the Default VPC and choose subnets in two Availability Zones.
5. Create an EKS cluster and managed node group.
6. Configure `kubectl` and verify the worker node.
7. Deploy NGINX and access it without creating an AWS Load Balancer.
8. Delete the lab resources to avoid ongoing charges.

## 2. Architecture

```text
Laptop / workstation
       |
       | SSH
       v
EC2 Client VM (Amazon Linux 2023)
  AWS CLI | eksctl | kubectl
       |
       | AWS API / EKS kubeconfig
       v
AWS account — us-east-1
  Default VPC
    Public subnet — AZ 1
    Public subnet — AZ 2
    Internet Gateway
       |
       +-- EKS control plane (AWS managed)
       |
       +-- Managed node group
             +-- EC2 worker node
                   +-- NGINX Pod 1
                   +-- NGINX Pod 2

Access: laptop browser -> SSH tunnel -> EC2 port 8080
        -> kubectl port-forward -> ClusterIP Service -> NGINX Pods
```

The EC2 Client VM is an administration host; it is **not** the EKS worker node.

## 3. Create an IAM user and configure AWS credentials

For this training lab, create a dedicated IAM user named `terraform-user` (or another generic lab username).

1. Sign in to the AWS Management Console.
2. Open **IAM → Users → Create user**.
3. Enter the username: `terraform-user`.
4. For a disposable training account, attach `AdministratorAccess` if required by the exercise. In a production environment, use a least-privilege IAM policy.
5. Open the user and go to **Security credentials → Access keys → Create access key**.
6. Select the use case appropriate for your lab and create the access key.
7. Copy the generated values into your local credential manager.

Use generic placeholders in notes and examples; never put real credential values in a shared README.

Example values (illustrative only):

```text
AWS Access Key ID:     YOUR_AWS_ACCESS_KEY_ID
AWS Secret Access Key: YOUR_AWS_SECRET_ACCESS_KEY
Default region:        us-east-1
Default output format: json
```

Configure the AWS CLI interactively on the EC2 Client VM:

```bash
aws configure
```

Enter the credentials when prompted. Then verify the identity and configuration:

```bash
aws sts get-caller-identity
aws configure list
aws configure get region
```

On Linux, AWS CLI configuration is normally stored in:

```text
~/.aws/credentials
~/.aws/config
```

For an EC2-hosted lab, an attached IAM instance role can also be used instead of an IAM user's long-lived access keys. The remaining commands work with either authentication method, provided the active identity has the required AWS permissions.

## 4. Cost and prerequisites

You need:
- An AWS account with permission to create EKS, EC2, IAM and CloudFormation resources.
- An Amazon Linux 2023 EC2 Client VM in `us-east-1`.
- SSH access to that instance.
- A suitable VPC with subnets in at least two Availability Zones.
- Enough EC2 vCPU quota and instance capacity for the selected worker.

**Cost warning:** EKS control-plane time is billable while the cluster exists. Worker EC2, EBS, public IPv4, data transfer, NAT Gateway and Load Balancer resources can add charges. This lab does not create a NAT Gateway or Load Balancer, but the EKS cluster and worker are still billable. Check current AWS pricing and quotas before creation, and delete the cluster after the lab.

`t3.small` has limited memory and may be constrained by Kubernetes system components. A `t3.medium` is more comfortable if quota and budget permit. This README retains `t3.small` to match the original exercise.

## 5. Set and verify the region

The original notes mixed Frankfurt (`eu-central-1`) and N. Virginia (`us-east-1`). This lab standardizes all cluster and VPC operations on **`us-east-1`**. Subnet IDs are region-specific; never use subnet IDs from another region.

On the EC2 Client VM:

```bash
export AWS_REGION=us-east-1
aws configure get region
aws sts get-caller-identity
```

If using an EC2 instance role, attach it through **EC2 → Instances → select instance → Actions → Security → Modify IAM role**. Then verify the identity with `aws sts get-caller-identity`.

If using short-lived IAM user credentials instead:

```bash
aws configure
```

Enter credentials interactively and set the default region to `us-east-1` and output format to `json`.

Linux AWS CLI files are normally:

```text
~/.aws/credentials
~/.aws/config
```

Protect them:

```bash
chmod 700 ~/.aws
chmod 600 ~/.aws/credentials ~/.aws/config
```

Do not share these files.

## 6. Install tools on Amazon Linux 2023

Confirm architecture:

```bash
cat /etc/os-release
uname -m
```

The commands below assume x86_64 (`amd64`).

Install utilities:

```bash
sudo dnf update -y
sudo dnf install -y unzip wget curl tar gzip
```

### 6.1 AWS CLI v2

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip awscliv2.zip
sudo ./aws/install
aws --version
```

### 6.2 kubectl

```bash
KUBECTL_VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)

curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"

sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl

kubectl version --client
```

For production, select a kubectl version supported by the EKS Kubernetes version you plan to use. Check the EKS version lifecycle and compatibility before deployment.

### 6.3 eksctl

```bash
ARCH=amd64
PLATFORM="$(uname -s)_${ARCH}"

curl -sL "https://github.com/eksctl-io/eksctl/releases/latest/download/eksctl_${PLATFORM}.tar.gz" \
  -o /tmp/eksctl.tar.gz

tar -xzf /tmp/eksctl.tar.gz -C /tmp
sudo install -o root -g root -m 0755 /tmp/eksctl /usr/local/bin/eksctl

rm -f /tmp/eksctl /tmp/eksctl.tar.gz
```

Verify:

```bash
aws --version
kubectl version --client
eksctl version
```

## 7. Check existing EKS clusters

```bash
aws eks list-clusters --region "$AWS_REGION"
```

If `demo-eks-cluster` already exists, inspect it before attempting to create another cluster with that name.

## 8. Inspect the Default VPC

These commands are read-only.

Find the Default VPC:

```bash
VPC_ID=$(aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' \
  --output text)

echo "Default VPC: $VPC_ID"
```

If the output is `None`, there is no Default VPC in this region. Stop and select or create a suitable VPC.

Show VPC details:

```bash
aws ec2 describe-vpcs \
  --region "$AWS_REGION" \
  --vpc-ids "$VPC_ID" \
  --query 'Vpcs[].{VpcId:VpcId,CIDR:CidrBlock,Default:IsDefault}' \
  --output table
```

List subnets and their Availability Zones:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --filters Name=vpc-id,Values="$VPC_ID" \
  --query 'Subnets[].{SubnetId:SubnetId,AZ:AvailabilityZone,CIDR:CidrBlock,AvailableIPs:AvailableIpAddressCount,MapPublicIP:MapPublicIpOnLaunch}' \
  --output table
```

Check the Internet Gateway:

```bash
aws ec2 describe-internet-gateways \
  --region "$AWS_REGION" \
  --filters Name=attachment.vpc-id,Values="$VPC_ID" \
  --query 'InternetGateways[].InternetGatewayId' \
  --output table
```

Inspect route tables:

```bash
aws ec2 describe-route-tables \
  --region "$AWS_REGION" \
  --filters Name=vpc-id,Values="$VPC_ID" \
  --query 'RouteTables[].{RouteTable:RouteTableId,Routes:Routes[].{Destination:DestinationCidrBlock,Gateway:GatewayId}}' \
  --output json
```

For a public subnet, check that its associated route table has `0.0.0.0/0` routed through an Internet Gateway (`igw-...`). Do not assume all Default VPC subnets are public. Confirm subnet associations and available IP addresses.

Check instance specifications:

```bash
aws ec2 describe-instance-types \
  --region "$AWS_REGION" \
  --instance-types t3.small t3.medium \
  --query 'InstanceTypes[].{Type:InstanceType,vCPUs:VCpuInfo.DefaultVCpus,MemoryMiB:MemoryInfo.SizeInMiB}' \
  --output table
```

Check the account's EC2 vCPU quota in **Service Quotas → Amazon EC2** before creating the node group.

## 9. Select two subnets

Choose two suitable public subnet IDs from the previous output, in **different Availability Zones**. Replace the placeholders with IDs from your own account:

```bash
export SUBNET_A=subnet-REPLACE_WITH_FIRST_SUBNET_ID
export SUBNET_B=subnet-REPLACE_WITH_SECOND_SUBNET_ID

echo "$SUBNET_A"
echo "$SUBNET_B"
```

Validate them:

```bash
aws ec2 describe-subnets \
  --region "$AWS_REGION" \
  --subnet-ids "$SUBNET_A" "$SUBNET_B" \
  --query 'Subnets[].{SubnetId:SubnetId,VpcId:VpcId,AZ:AvailabilityZone,CIDR:CidrBlock,AvailableIPs:AvailableIpAddressCount}' \
  --output table
```

Confirm both belong to `$VPC_ID`, are in different AZs, and have enough free IP addresses. Confirm the intended public routing. **Stop if any check fails.**

## 10. Create the EKS cluster

> **Billable action:** This command creates an EKS control plane and managed node group. Confirm IAM permissions, subnet IDs, quotas, region and cost before running it.

```bash
eksctl create cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION" \
  --vpc-public-subnets="$SUBNET_A","$SUBNET_B" \
  --nodegroup-name demo-workers \
  --node-type t3.small \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 1 \
  --managed
```

This creates:
- An AWS-managed EKS control plane.
- A managed node group called `demo-workers`.
- One EC2 worker node of type `t3.small`.
- Supporting IAM roles, security groups and CloudFormation resources managed by eksctl.

Wait for the command to complete successfully. Cluster creation can take several minutes.

### Command explanation

| Option | Meaning |
|---|---|
| `--name` | EKS cluster name |
| `--region` | AWS region |
| `--vpc-public-subnets` | Selected subnets for the cluster |
| `--nodegroup-name` | Managed node group name |
| `--node-type` | Worker EC2 instance type |
| `--nodes` | Desired worker count |
| `--nodes-min` | Minimum worker count |
| `--nodes-max` | Maximum worker count |
| `--managed` | Use an EKS managed node group |

## 11. Verify the cluster and configure kubectl

List clusters:

```bash
aws eks list-clusters --region "$AWS_REGION"
```

Check cluster status:

```bash
aws eks describe-cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION" \
  --query 'cluster.{Name:name,Status:status,Version:version,Endpoint:endpoint}' \
  --output table
```

Update kubeconfig for the current Linux user:

```bash
aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name demo-eks-cluster
```

Verify:

```bash
kubectl config current-context
kubectl cluster-info
kubectl get nodes -o wide
kubectl get pods -A
```

Wait for the worker node:

```bash
kubectl wait --for=condition=Ready nodes --all --timeout=10m
```

If the node does not become Ready:

```bash
eksctl get nodegroup --cluster demo-eks-cluster --region "$AWS_REGION"
kubectl describe nodes
kubectl get pods -A
kubectl get events -A --sort-by=.lastTimestamp
```

## 12. Deploy NGINX without a Load Balancer

We will create a Deployment with two replicas and a ClusterIP Service. ClusterIP is internal to the cluster; it does not create an AWS Load Balancer.

Create the manifest:

```bash
cat > nginx-app.yaml <<'EOF'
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
      protocol: TCP
EOF
```

Apply and verify:

```bash
kubectl apply -f nginx-app.yaml
kubectl rollout status deployment/nginx --timeout=5m
kubectl get deployment
kubectl get pods -o wide
kubectl get service
kubectl get endpoints nginx-service
```

Expected high-level result:
- Deployment has two desired replicas.
- Two NGINX Pods reach `Running`.
- Service type is `ClusterIP`, port `80`.
- The Service endpoints list the ready NGINX Pod IPs.

## 13. Access NGINX using port-forward

On the EC2 Client VM:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Keep this process running.

### Test from the EC2 Client VM

Open another SSH session to the EC2 Client VM:

```bash
curl http://127.0.0.1:8080
```

You should receive the NGINX welcome HTML.

### Open from your laptop browser using an SSH tunnel

On your laptop/workstation, open another terminal:

```bash
ssh -i /path/to/your-key.pem \
  -L 8080:127.0.0.1:8080 \
  ec2-user@EC2_PUBLIC_IP
```

Replace the key path and EC2 public IP with your own values. Keep this SSH session open, then visit:

```text
http://localhost:8080
```

Traffic path:

```text
Laptop browser :8080
      |
      | SSH tunnel
      v
EC2 Client VM :8080
      |
      | kubectl port-forward
      v
Kubernetes Service :80
      |
      v
NGINX Pod :80
```

Do not open TCP port 8080 to the internet in the EC2 security group. The SSH tunnel carries the traffic over the SSH connection.

## 14. Troubleshooting

### AWS CLI cannot find credentials

```bash
aws sts get-caller-identity
aws configure list
```

Check the EC2 instance role or the intended AWS profile.

### eksctl reports an IAM permission error

The EC2 identity may lack permissions to create EKS, EC2, IAM or CloudFormation resources. Review the exact error and role permissions. Avoid solving this by permanently granting broad administrator access in production.

### Cluster creation fails due to capacity or vCPU quota

Check Service Quotas and EC2 capacity in `us-east-1`. Consider another suitable instance type or AZ after checking quota and subnet availability.

### Worker node does not join

```bash
eksctl get nodegroup --cluster demo-eks-cluster --region "$AWS_REGION"
kubectl get nodes
kubectl get pods -A
```

Review subnet routing, security groups, node IAM permissions, and access to the EKS endpoint and required AWS services.

### NGINX Pod is Pending

```bash
kubectl describe pods
kubectl describe nodes
kubectl get events -A --sort-by=.lastTimestamp
```

A small worker may not have enough allocatable CPU or memory.

### NGINX reports ImagePullBackOff

```bash
kubectl describe pod <pod-name>
```

Inspect the Events section for image tag, registry connectivity, or image-pull errors.

### Port-forward works on EC2 but not on laptop

Confirm that:
1. `kubectl port-forward` is still running on the EC2 Client VM.
2. The SSH tunnel is running on your laptop.
3. The browser opens `http://localhost:8080`.
4. The SSH key, `ec2-user`, and EC2 public IP are correct.

## 15. Cleanup — avoid ongoing charges

Deleting the NGINX Deployment does **not** delete the EKS control plane or worker node.

Delete the Kubernetes application:

```bash
kubectl delete -f nginx-app.yaml
```

Delete the EKS cluster and managed node group:

```bash
eksctl delete cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION"
```

Wait for deletion to finish. Then verify:

```bash
aws eks list-clusters --region "$AWS_REGION"
```

Review remaining EC2 instances:

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].{Id:InstanceId,Type:InstanceType,State:State.Name}' \
  --output table
```

Review CloudFormation stacks:

```bash
aws cloudformation list-stacks \
  --region "$AWS_REGION" \
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE ROLLBACK_COMPLETE \
  --query 'StackSummaries[].StackName' \
  --output table
```

Inspect the results carefully. Do not delete unrelated resources or your separate EC2 Client VM unless you intend to terminate it.

Optional: remove the lab kubeconfig context only after checking its exact name and confirming you do not need it:

```bash
kubectl config get-contexts
```

## 16. Lab completion checklist

- [ ] AWS identity verified with `aws sts get-caller-identity`
- [ ] Exposed credentials deactivated and replaced, if applicable
- [ ] Region consistently set to `us-east-1`
- [ ] AWS CLI installed and verified
- [ ] kubectl installed and verified
- [ ] eksctl installed and verified
- [ ] Default VPC inspected
- [ ] Two suitable subnets in different AZs verified
- [ ] EC2 quota and cost checked
- [ ] EKS cluster created successfully
- [ ] Managed worker node reached Ready
- [ ] NGINX Deployment created with two replicas
- [ ] ClusterIP Service created
- [ ] NGINX accessed using port-forward
- [ ] EKS cluster and lab resources deleted

## 17. Quick command reference

```bash
# AWS identity and region
aws sts get-caller-identity
aws configure list
aws eks list-clusters --region us-east-1

# EKS
eksctl get cluster --region us-east-1
eksctl get nodegroup --cluster demo-eks-cluster --region us-east-1

# Kubernetes
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
kubectl get svc
kubectl get events -A --sort-by=.lastTimestamp

# Application
kubectl apply -f nginx-app.yaml
kubectl rollout status deployment/nginx
kubectl port-forward service/nginx-service 8080:80
kubectl delete -f nginx-app.yaml

# Cleanup
eksctl delete cluster --name demo-eks-cluster --region us-east-1
```

## 18. Senior DevOps review notes

1. The source notes mixed `eu-central-1` and `us-east-1`; this lab consistently uses `us-east-1`.
2. Prefer an EC2 instance role over static access keys.
3. Subnet IDs must come from the user's own account and selected region.
4. EKS requires suitable cluster subnets across at least two AZs; verify routing and free IP addresses rather than assuming the Default VPC is ready.
5. The Client VM runs administration tools; the managed node group supplies Kubernetes worker capacity.
6. `ClusterIP` plus port-forwarding is a simple lab access method, not a production ingress pattern.
7. `t3.small` is a minimal, memory-constrained worker. Consider `t3.medium` for a smoother lab if quota and budget allow.
8. Delete the EKS cluster after the lab; the control plane remains billable even if no application Pods are running.

**End of lab.**


---

## 20. AWS pricing estimate — `us-east-1` (N. Virginia)

**Pricing checked on 28 December 2026.** These are public On-Demand/list-price reference rates, not a quote. Actual charges depend on the Kubernetes version support tier, exact node configuration, storage, public IP allocation, data transfer, taxes, credits, and account-specific discounts. Confirm your design in the [AWS Pricing Calculator](https://calculator.aws/) before creating resources.

### 20.1 Main cost components

| Resource | Reference price | When it is charged |
|---|---:|---|
| EKS cluster control plane — standard Kubernetes version support | **$0.10 per cluster-hour** | For every hour the cluster exists |
| EKS cluster control plane — extended support | **$0.60 per cluster-hour** | If the Kubernetes version enters extended support |
| EC2 `t3.small` Linux worker in `us-east-1` | **about $0.0209 per instance-hour** | While the worker instance is running |
| Public IPv4 address | **$0.005 per address-hour** | For each chargeable public IPv4 address |
| EBS gp3 storage | **about $0.08 per GB-month** | While the provisioned volume exists |
| EC2 Client VM | Depends on its instance type | Separately, while the existing Client VM is running |

Sources: [Amazon EKS pricing](https://aws.amazon.com/eks/pricing/), [T3 instance pricing](https://aws.amazon.com/ec2/instance-types/t3/), [VPC public IPv4 pricing](https://aws.amazon.com/vpc/pricing/), [EBS pricing](https://aws.amazon.com/ebs/pricing/).

### 20.2 Approximate cost for the EKS cluster and one worker

For a simple estimate, assume:
- One EKS cluster on standard Kubernetes version support: $0.10/hour.
- One `t3.small` Linux worker: approximately $0.0209/hour.
- One chargeable public IPv4 address for the worker: $0.005/hour, if one is allocated.
- No NAT Gateway, no Load Balancer, no Fargate, and no significant data transfer.

| Runtime | EKS control plane | `t3.small` worker | One public IPv4 | Subtotal estimate |
|---|---:|---:|---:|---:|
| 1 hour | $0.10 | $0.0209 | $0.005 | **$0.1259** |
| 2 hours | $0.20 | $0.0418 | $0.010 | **$0.2518** |
| 8 hours | $0.80 | $0.1672 | $0.040 | **$1.0072** |
| 24 hours | $2.40 | $0.5016 | $0.120 | **$3.0216** |
| 30 days, 24×7 | $72.00 | $15.048 | $3.60 | **$90.648** |

These are estimates for the cluster control plane, one worker and the assumed worker public IPv4 only. They **exclude** EBS storage, the existing EC2 Client VM, its public IPv4 address, data transfer, snapshots, taxes, and any other resources. The worker public IPv4 line is conditional: verify whether the node actually receives a public IPv4 address. If it does not, remove that line from the estimate.

If the cluster Kubernetes version is on extended support, the EKS control-plane component is $0.60/hour instead of $0.10/hour. That adds $0.50 for each cluster-hour.

### 20.3 EBS storage and the existing Client VM

EBS volumes are billed while they exist, even after an EC2 instance is stopped. For a gp3 volume, use the current regional rate and the actual provisioned size. As an illustration, at $0.08/GB-month, a 20 GB gp3 volume is about $1.60 per 30-day month.

The existing EC2 Client VM is a separate resource and is **not included** in the table above. If it remains running, its instance-hours and any attached storage/public IPv4 charges continue independently of the EKS cluster. Stopping the Client VM stops its normal On-Demand compute charge, but attached EBS storage remains billable. If you no longer need a disposable Client VM, terminate it after preserving any required files and confirming it is not shared with another lab.

### 20.4 Resources deliberately not created in this lab

This lab uses a `ClusterIP` Service and `kubectl port-forward`, so it does not intentionally create:
- An Application Load Balancer or Network Load Balancer.
- A NAT Gateway.
- An EKS Fargate profile or Fargate Pods.
- An Elastic IP allocated specifically by the lab.

This keeps the demonstration simpler and avoids those additional cost categories. Do not add a NAT Gateway or Load Balancer unless the lesson requires it.

---

## 21. Full cleanup checklist — verify that no lab resources remain

**Important:** `kubectl delete -f nginx-app.yaml` removes the Kubernetes application objects only. It does not delete the EKS cluster, worker EC2 instance, EBS volumes, or the separate EC2 Client VM.

### 21.1 Delete the Kubernetes application

If the cluster is still available:

```bash
kubectl delete -f nginx-app.yaml
kubectl get all
```

If you created additional Kubernetes resources during the lab, remove those too before deleting the cluster.

### 21.2 Delete the EKS cluster and managed node group

```bash
eksctl delete cluster \
  --name demo-eks-cluster \
  --region "$AWS_REGION"
```

Wait for `eksctl` to report completion. Do not assume deletion has finished just because the command was started.

Verify that the cluster no longer appears:

```bash
aws eks list-clusters --region "$AWS_REGION"
```

Check CloudFormation stacks created for the cluster and node group:

```bash
aws cloudformation list-stacks \
  --region "$AWS_REGION" \
  --query 'StackSummaries[?contains(StackName, `demo-eks-cluster`)].{Name:StackName,Status:StackStatus}' \
  --output table
```

If a stack remains in a failed or deletion state, inspect its events and resolve the cause. Do not manually delete a stack while eksctl is still operating on it.

### 21.3 Check for remaining EC2 instances

```bash
aws ec2 describe-instances \
  --region "$AWS_REGION" \
  --filters Name=instance-state-name,Values=pending,running,stopping,stopped \
  --query 'Reservations[].Instances[].{Id:InstanceId,Name:Tags[?Key==`Name`]|[0].Value,Type:InstanceType,State:State.Name,VpcId:VpcId}' \
  --output table
```

Identify the EKS worker by its cluster/node-group tags and confirm it is terminated. **Do not terminate the separate Client VM unless you intentionally want to remove it.**

### 21.4 Check for unattached EBS volumes

```bash
aws ec2 describe-volumes \
  --region "$AWS_REGION" \
  --filters Name=status,Values=available \
  --query 'Volumes[].{VolumeId:VolumeId,SizeGiB:Size,Type:VolumeType,AZ:AvailabilityZone}' \
  --output table
```

An `available` volume is unattached and may still incur storage charges. Identify whether it belongs to this lab before deleting it. Never delete an unrelated volume.

### 21.5 Check snapshots

```bash
aws ec2 describe-snapshots \
  --region "$AWS_REGION" \
  --owner-ids self \
  --query 'Snapshots[].{SnapshotId:SnapshotId,VolumeId:VolumeId,StartTime:StartTime,Description:Description}' \
  --output table
```

Delete only snapshots created for this lab and no longer required. EBS snapshots can continue to incur charges after the cluster is deleted.

### 21.6 Check Elastic IP addresses

```bash
aws ec2 describe-addresses \
  --region "$AWS_REGION" \
  --query 'Addresses[].{AllocationId:AllocationId,PublicIp:PublicIp,AssociationId:AssociationId,InstanceId:InstanceId}' \
  --output table
```

If the lab created an Elastic IP and it is no longer required, disassociate it if necessary and release it. Do not release an address used by another workload.

### 21.7 Check Load Balancers

This lab should not create a Load Balancer. Verify that none was created accidentally:

```bash
aws elbv2 describe-load-balancers \
  --region "$AWS_REGION" \
  --query 'LoadBalancers[].{Name:LoadBalancerName,Arn:LoadBalancerArn,State:State.Code,Type:Type}' \
  --output table
```

If a lab-created Load Balancer exists, identify its listeners, target groups and dependencies, then delete the lab-created resources in the correct order. Do not delete shared or unrelated Load Balancers.

### 21.8 Check NAT Gateways

This lab should not create a NAT Gateway:

```bash
aws ec2 describe-nat-gateways \
  --region "$AWS_REGION" \
  --filter Name=vpc-id,Values="$VPC_ID" \
  --query 'NatGateways[].{NatGatewayId:NatGatewayId,State:State,SubnetId:SubnetId}' \
  --output table
```

If you created a NAT Gateway separately for another exercise, delete it only after confirming it belongs to that lab. NAT Gateways incur hourly and data-processing charges while provisioned.

### 21.9 Check network interfaces

```bash
aws ec2 describe-network-interfaces \
  --region "$AWS_REGION" \
  --query 'NetworkInterfaces[].{Id:NetworkInterfaceId,Status:Status,Description:Description,RequesterManaged:RequesterManaged,SubnetId:SubnetId}' \
  --output table
```

EKS and other AWS services may create requester-managed network interfaces. They are normally removed as the owning resources are deleted. If an interface remains, inspect its description and attachment; do not force-delete requester-managed or unrelated interfaces.

### 21.10 Check the EC2 Client VM separately

The EC2 Client VM was already present before this lab. Decide whether to keep it for future labs.

- **Keep it:** It continues to incur EC2 compute charges while running, plus applicable EBS and public IPv4 charges.
- **Stop it:** Compute charges stop while it is stopped, but EBS volumes remain billable. Public IPv4 billing depends on the address type and allocation.
- **Terminate it:** Use only if it is a disposable lab instance and you have saved any required files. Review its EBS volumes and Elastic IPs afterward.

Do not terminate the Client VM automatically as part of EKS cleanup because it may be reused for other training.

### 21.11 Review billing after cleanup

Open:
- [AWS Billing and Cost Management](https://console.aws.amazon.com/billing/home)
- [Cost Explorer](https://console.aws.amazon.com/cost-management/home#/cost-explorer)
- [AWS Pricing Calculator](https://calculator.aws/)

In Cost Explorer, filter by region `us-east-1` and review usage grouped by service. Billing data can take time to appear; verify again later rather than assuming the bill updates immediately.

### 21.12 Final cleanup verification

- [ ] `demo-eks-cluster` no longer appears in `aws eks list-clusters`.
- [ ] EKS managed node group and its worker EC2 instance are deleted.
- [ ] Cluster/node-group CloudFormation stacks are deleted or their final state is understood.
- [ ] No lab-created unattached EBS volumes remain.
- [ ] No lab-created snapshots remain.
- [ ] No lab-created Elastic IP allocations remain.
- [ ] No lab-created Load Balancers or target groups remain.
- [ ] No lab-created NAT Gateways remain.
- [ ] No unexpected lab network interfaces remain.
- [ ] The separate Client VM has been deliberately kept, stopped or terminated.
- [ ] Billing and Cost Explorer have been reviewed after AWS usage data updates.

**Do not delete the Default VPC, its subnets, Internet Gateway, or route tables just to clean up this lab.** They may be shared by other resources in your account. The lab uses the Default VPC but does not own it.
