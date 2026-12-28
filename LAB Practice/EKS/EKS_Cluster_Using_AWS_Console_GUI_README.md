# Amazon EKS Lab — Create a Cluster Using the AWS Management Console (GUI)

**Level:** Beginner / Intermediate  
**AWS Region:** `us-east-1` (N. Virginia)  
**Client VM:** Existing Amazon Linux 2023 EC2 instance  
**EKS cluster:** `demo-eks-cluster`  
**Managed node group:** `demo-workers`  
**Worker example:** One `t3.medium` node (check quota, availability and cost)  
**Application:** NGINX with two replicas and a ClusterIP Service

---

## Lab objective

Create the EKS cluster and managed node group through the **AWS Management Console**, connect to the cluster from the EC2 Client VM, deploy NGINX, test the application, and clean up the resources.

> In this version, EKS infrastructure is created through the AWS Console. The AWS CLI and `kubectl` are used only from the Client VM to verify and operate the cluster and deploy the sample application.

## Architecture

```text
Laptop --SSH--> EC2 Client VM (Amazon Linux 2023)
                 AWS CLI | kubectl
                          |
                          | Kubernetes API
                          v
                 Amazon EKS control plane
                          |
                    Managed node group
                          |
                    EC2 worker node
                          |
                    NGINX Pods (2)
```

The EC2 Client VM is an administration host. It is not an EKS worker node.

---

## Step 1: Prepare the EC2 Client VM

1. Open **EC2 → Instances** in the AWS Console.
2. Select your existing Amazon Linux 2023 Client VM.
3. Confirm that the instance is running and note its instance ID and name.
4. Connect to it using SSH.

On the Client VM, verify the operating system and architecture:

```bash
cat /etc/os-release
uname -m
```

The installation commands in this lab assume `x86_64`.

## Step 2: Create an IAM role for the Client VM and attach it

The Client VM needs permission to call AWS APIs. Use an EC2 IAM role rather than storing long-lived access keys on the instance.

### 2.1 Create the role

1. In the AWS Console, open **IAM → Roles → Create role**.
2. For **Trusted entity type**, select **AWS service**.
3. For **Service or use case**, select **EC2**.
4. Select the EC2 use case and choose **Next**.
5. On the permissions page, select `AdministratorAccess` only for a temporary, isolated training account if you need the simplest lab setup.
   - This policy is broad and is not suitable for production.
   - For a shared or production account, use an approved least-privilege policy for EKS, EC2, CloudFormation, IAM role passing and related operations.
6. Choose **Next**.
7. Set the role name to `EKS-ClientVM-Role`.
8. Review and choose **Create role**.

The role's trusted entity must be the EC2 service (`ec2.amazonaws.com`).

### 2.2 Attach the role to the Client VM

1. Open **EC2 → Instances**.
2. Select the existing Amazon Linux 2023 Client VM.
3. Choose **Actions → Security → Modify IAM role**.
4. Select `EKS-ClientVM-Role` from the IAM role list.
5. Choose **Update IAM role**.
6. Wait briefly for the instance role credentials to become available.

If the role is not listed, confirm that it trusts the EC2 service and refresh the page.

### 2.3 Verify the role

After installing AWS CLI in Step 3, run:

```bash
aws sts get-caller-identity
```

The ARN should contain `assumed-role/EKS-ClientVM-Role/`. If it shows an IAM user instead, check whether environment variables or an AWS CLI profile are overriding the instance role.

> **Role distinction:** `EKS-ClientVM-Role` is for the administration VM. The EKS control plane and worker nodes use separate IAM roles, created in the next steps.

## Step 3: Install AWS CLI and kubectl on the Client VM

Install the required utilities:

```bash
sudo dnf install -y curl unzip
```

### 3.1 Install AWS CLI v2

```bash
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o awscliv2.zip
unzip -q awscliv2.zip
sudo ./aws/install
aws --version
```

If the installer reports that AWS CLI is already installed, update it with:

```bash
sudo ./aws/install --update
```

Optional cleanup of installer files:

```bash
rm -rf aws awscliv2.zip
```

### 3.2 Install kubectl

```bash
KUBECTL_VERSION=$(curl -L -s https://dl.k8s.io/release/stable.txt)
curl -LO "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"
sudo install -m 0755 kubectl /usr/local/bin/kubectl
rm -f kubectl
kubectl version --client
```

Verify AWS access:

```bash
aws sts get-caller-identity
```

## Step 4: Set the AWS Region

In the AWS Console, use the Region selector at the top-right and select **US East (N. Virginia) `us-east-1`**.

On the Client VM, set the same region:

```bash
export AWS_REGION=us-east-1
aws configure get region
aws sts get-caller-identity
```

The Console and Client VM must use the same region. Subnet IDs are region-specific.

---

## Step 5: Create the EKS cluster using the AWS Console

### 5.1 Open the EKS create-cluster page

1. In the AWS Console, search for **Elastic Kubernetes Service**.
2. Open **Amazon EKS**.
3. Confirm the region is **US East (N. Virginia) `us-east-1`**.
4. From the EKS navigation pane, choose **Clusters**.
5. Choose **Add cluster → Create** (the exact button wording may vary slightly with console updates).

### 5.2 Configure the cluster

On the cluster configuration page, enter:

| Field | Value |
|---|---|
| Name | `demo-eks-cluster` |
| Kubernetes version | Select a currently supported version offered by the Console |
| Cluster IAM role | Select the EKS cluster role created in Step 6 |
| Cluster authentication mode | Keep the recommended/default option unless your course requires a specific mode |

Do not select the Client VM role (`EKS-ClientVM-Role`) as the cluster IAM role.

### 5.3 Configure networking

1. Select the **Default VPC** if it exists and is suitable for this lab.
2. Select at least two subnets in **different Availability Zones**.
3. Confirm the selected subnets belong to the same VPC.
4. Ensure the subnets have sufficient free IP addresses.
5. For a simple beginner lab, use the default cluster endpoint access setting unless your environment requires a restricted endpoint.
6. Review the security group selection. Do not open the Kubernetes API endpoint to `0.0.0.0/0`.

> Do not assume every Default VPC subnet is suitable. If the Default VPC is unavailable or the subnet layout is unsuitable, stop and have a suitable VPC/subnet configuration prepared before proceeding.

### 5.4 Review and create

1. Review the cluster name, Kubernetes version, IAM role and networking.
2. Choose **Create**.
3. Wait until the cluster status becomes **Active**. This can take several minutes.

At this point, the EKS control plane exists. A worker node group still needs to be created.

---

## Step 6: Create the EKS IAM roles in the Console

Create the EKS cluster role and worker-node role separately. Do not reuse the Client VM role.

### 6.1 Create the EKS cluster role

1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the trusted entity.
3. Select **EKS** as the service.
4. Choose the **EKS - Cluster** use case (wording can vary).
5. Confirm that the AWS managed policy `AmazonEKSClusterPolicy` is attached.
6. Choose **Next**.
7. Name the role `EKS-Cluster-Role`.
8. Choose **Create role**.

If the EKS cluster creation wizard was already opened before this role existed, return to the cluster wizard and refresh the role list, or create the cluster after the role is ready.

### 6.2 Create the worker-node role

1. Open **IAM → Roles → Create role**.
2. Select **AWS service** as the trusted entity.
3. Select **EC2** as the service/use case.
4. On the permissions page, attach these AWS managed policies for this training lab:
   - `AmazonEKSWorkerNodePolicy`
   - `AmazonEC2ContainerRegistryPullOnly`
   - `AmazonEKS_CNI_Policy`
5. Choose **Next**.
6. Name the role `EKS-Worker-Node-Role`.
7. Choose **Create role**.

The trust relationship must allow the EC2 service (`ec2.amazonaws.com`) to assume this role.

> For production, the VPC CNI permissions are commonly moved to a dedicated IAM role for the `aws-node` service account using EKS Pod Identity or IRSA. The policy attachment above is a simplified training setup.

---

## Step 7: Create a managed node group using the AWS Console

1. Open **Amazon EKS → Clusters → demo-eks-cluster**.
2. Open the **Compute** tab.
3. Under **Node groups**, choose **Add node group**.

### 7.1 Configure node group details

Enter:

| Field | Value |
|---|---|
| Name | `demo-workers` |
| Node IAM role | `EKS-Worker-Node-Role` |
| AMI type | Use the recommended/default EKS-optimized Amazon Linux option |
| Capacity type | On-Demand |
| Instance type | `t3.medium` |
| Desired size | `1` |
| Minimum size | `1` |
| Maximum size | `1` |

Choose **Next**.

### 7.2 Configure networking

1. Select the subnets in the VPC that are appropriate for the worker nodes.
2. For this simple lab, select the same suitable subnets used by the cluster, unless your network design specifies dedicated worker subnets.
3. Keep the default remote-access setting disabled unless you specifically need SSH access to worker nodes. You administer Kubernetes from the Client VM, so worker-node SSH is not required for this lab.
4. Choose **Next**.

### 7.3 Review and create

1. Review the node group name, IAM role, instance type, scaling values and subnets.
2. Choose **Create**.
3. Wait for the node group status to become **Active**.

The cluster should now have one managed EC2 worker node.

---

## Step 8: Connect to EKS from the Client VM

On the EC2 Client VM, run:

```bash
aws eks update-kubeconfig \
  --region "$AWS_REGION" \
  --name demo-eks-cluster
```

Verify the connection:

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods -A
```

Wait for the worker node to become Ready:

```bash
kubectl wait --for=condition=Ready nodes --all --timeout=10m
```

Expected result: one worker node with status `Ready`.

If `kubectl` reports an authorization error, check that the IAM identity used by the Client VM has access to the EKS cluster. Cluster creation permission and Kubernetes API access are separate concerns. Use the EKS access configuration to grant the intended administrator identity access; do not assume that creating the cluster automatically grants every IAM identity Kubernetes permissions.

---

## Step 9: Deploy and test NGINX

Create a Deployment and ClusterIP Service:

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
      protocol: TCP
MANIFEST
```

Apply and verify:

```bash
kubectl apply -f nginx-app.yaml
kubectl rollout status deployment/nginx --timeout=5m
kubectl get deployments
kubectl get pods -o wide
kubectl get services
kubectl get endpoints nginx-service
```

Expected result:
- Deployment shows two desired and available replicas.
- Two NGINX Pods reach `Running` and become Ready.
- `nginx-service` is of type `ClusterIP` on port `80`.

### Test using port-forward

On the Client VM:

```bash
kubectl port-forward service/nginx-service 8080:80
```

Keep this command running. Open another SSH session to the Client VM and run:

```bash
curl http://127.0.0.1:8080
```

You should receive the NGINX welcome HTML.

Optional: to view the page in your laptop browser, create an SSH tunnel from your laptop to the Client VM:

```bash
ssh -i /path/to/your-key.pem \
  -L 8080:127.0.0.1:8080 \
  ec2-user@EC2_PUBLIC_IP
```

Then open `http://localhost:8080` on your laptop. Do not expose TCP port `8080` to the internet in the Client VM security group.

---

## Step 10: Cleanup — avoid ongoing charges

Deleting the NGINX application does not delete the EKS cluster or worker node.

### 10.1 Delete the application

On the Client VM:

```bash
kubectl delete -f nginx-app.yaml
```

### 10.2 Delete the EKS cluster using the Console

1. Open **Amazon EKS → Clusters**.
2. Select `demo-eks-cluster`.
3. Open the **Compute** tab and delete the `demo-workers` managed node group if the Console requires it to be removed first.
4. Wait until the node group is deleted.
5. Return to **Clusters**.
6. Select `demo-eks-cluster`.
7. Choose **Delete**.
8. Enter the cluster name if prompted and confirm.
9. Wait until the cluster disappears from the cluster list.

If the Console does not allow cluster deletion while a node group remains, delete the node group first and retry.

### 10.3 Verify cleanup

From the Client VM:

```bash
aws eks list-clusters --region "$AWS_REGION"
```

Confirm `demo-eks-cluster` is no longer listed.

In the AWS Console, also review:
- **EC2 → Instances**: confirm the EKS worker instance is terminated. Keep the pre-existing Client VM if you need it for future labs.
- **EC2 → Volumes**: check for unattached lab-created EBS volumes.
- **EC2 → Load Balancers**: this lab should not create a Load Balancer.
- **VPC → NAT Gateways**: this lab should not create a NAT Gateway.

Do not delete shared VPCs, subnets, route tables or Internet Gateways. Do not delete unrelated resources.

---

## Troubleshooting

### EKS cluster role is not available in the create-cluster page
Confirm the role was created with the EKS Cluster use case and has `AmazonEKSClusterPolicy`. Refresh the Console page.

### Node group creation fails
Check that the node role trusts EC2 and has the required worker policies. Check the selected subnets, EC2 vCPU quota, instance availability and account limits.

### `kubectl` returns Unauthorized or Forbidden
The IAM identity used by the Client VM may not have an EKS access entry or Kubernetes permissions. Add the identity through the cluster's **Access** configuration with an appropriate access policy, or correct the existing access entry.

### Node does not become Ready
Check the node group status in **EKS → Clusters → demo-eks-cluster → Compute**. Review the node group's health issues, selected subnets, IAM role, security groups and available IP addresses.

### NGINX Pod is Pending or ImagePullBackOff

```bash
kubectl describe pod <pod-name>
kubectl get events --sort-by=.lastTimestamp
```

Review the Events section for scheduling, resource, image or network errors.

---

## Lab completion checklist

- [ ] Client VM is running.
- [ ] `EKS-ClientVM-Role` is created and attached to the Client VM.
- [ ] AWS CLI and kubectl are installed.
- [ ] AWS identity is verified with `aws sts get-caller-identity`.
- [ ] EKS cluster role is created.
- [ ] Worker-node role is created.
- [ ] EKS cluster `demo-eks-cluster` is Active.
- [ ] Managed node group `demo-workers` is Active.
- [ ] One worker node is Ready.
- [ ] kubectl connects successfully from the Client VM.
- [ ] NGINX Deployment has two available replicas.
- [ ] ClusterIP Service is created and NGINX responds through port-forward.
- [ ] NGINX application is deleted.
- [ ] EKS node group and cluster are deleted.
- [ ] Remaining resources and billing are reviewed.

## Important notes

1. The AWS Console creates the EKS control plane and managed node group; the Client VM is used to administer the cluster.
2. The Client VM role, EKS cluster role and worker-node role are three different roles with different trust relationships and purposes.
3. The exact labels and order of AWS Console pages can change. If a label differs, use the equivalent EKS cluster, IAM role, networking or node group setting.
4. EKS control-plane hours and worker EC2/EBS/public IPv4 resources can incur charges. Delete the cluster after the lab and review Billing and Cost Explorer after usage data updates.
5. `ClusterIP` plus port-forward is a lab access method, not a production ingress design.

**End of lab.**
