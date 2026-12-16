Deploying Microservices on Amazon EKS with Helm and Argo CD
Project Overview
This hands-on Cloud/DevOps project demonstrates an approach to deploying and managing containerized applications on Amazon Elastic Kubernetes Service (EKS) using Helm, Kubernetes, and Argo CD. It also explores Horizontal Pod Autoscaling (HPA) to adjust application replicas based on workload demand.
Project Objectives
- Provision an Amazon EKS cluster across two Availability Zones.
- Configure an EKS-managed EC2 worker node group.
- Package Kubernetes application manifests using Helm.
- Store application configuration in GitHub.
- Implement GitOps application delivery using Argo CD.
- Configure Horizontal Pod Autoscaling.
- Verify application health and clean up AWS resources.
Technologies Used
Technology	Purpose
Amazon EKS	Managed Kubernetes control plane
Amazon EC2	Worker node computing resources
AWS IAM	Authentication and authorization
eksctl	EKS cluster provisioning
AWS CLI	AWS resource management
kubectl	Kubernetes resource management
Helm	Application packaging and configuration
GitHub	Version control and GitOps source
Argo CD	GitOps continuous delivery
Metrics Server	CPU and memory metrics for HPA
Target Architecture
```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Argo CD]
    C --> D[EKS Kubernetes API]
    D --> E[Worker Node - AZ 1]
    D --> F[Worker Node - AZ 2]
    E --> G[Application Pods]
    F --> H[Application Pods]
    I[Metrics Server] --> J[HPA]
    J --> D
```
Repository Structure
.
├── my-microservice/
│   ├── charts/
│   ├── templates/
│   ├── .helmignore
│   ├── Chart.yaml
│   └── values.yaml
├── hpa.yaml
├── .gitignore
└── README.md
Prerequisites
- AWS account with appropriate permissions
- AWS CLI configured with authorized credentials
- eksctl
- kubectl
- Helm
- Git and GitHub account
Verify the tools:
aws sts get-caller-identity
eksctl version
kubectl version --client
helm version
git --version
1. Provision the EKS Cluster
eksctl create cluster \
  --name enterprise-cluster \
  --region us-east-1 \
  --nodegroup-name standard-workers \
  --node-type t3.small \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 6 \
  --managed \
  --with-oidc \
  --zones us-east-1a,us-east-1b
The minimum and maximum node counts configure the node group bounds; they do not independently enable automatic node scaling. The instance type is intended for a small learning environment and may require additional capacity.
2. Verify the Cluster
aws eks update-kubeconfig --name enterprise-cluster --region us-east-1
aws eks describe-cluster --name enterprise-cluster --region us-east-1 --query 'cluster.status'
kubectl get nodes
kubectl get pods -A
3. Validate the Helm Chart
helm lint ./my-microservice
helm template my-microservice ./my-microservice
Review the generated manifests and configure values.yaml for the intended application before deployment. Do not commit credentials or plaintext secrets.
4. Configure GitOps with Argo CD
Install Argo CD using its official installation instructions and configure an Argo CD Application with the following settings:
Setting	Value
Application name	my-microservice
Repository URL	Your GitHub repository URL
Revision	Your Git branch (for example, main)
Path	my-microservice
Destination cluster	https://kubernetes.default.svc
Destination namespace	default (or your chosen namespace)
Synchronize the application after reviewing the desired resources. Enable automated synchronization if appropriate. When Argo CD manages the chart, avoid separately installing the same application using helm install.

Official documentation: https://argo-cd.readthedocs.io/en/stable/getting_started/
5. Configure Horizontal Pod Autoscaling
HPA adjusts the number of application replicas based on configured metrics. CPU or memory utilization targets require the relevant resource requests and a working metrics API.
kubectl top nodes
kubectl top pods -A
kubectl get hpa -A
The current repository contains a standalone hpa.yaml. Review its target Deployment and namespace. To manage it through Argo CD, incorporate it into the Helm chart templates or enable the chart's existing autoscaling template, if available. Avoid creating duplicate HPAs for the same workload.

HPA scales pods, not EC2 worker nodes. Node autoscaling requires separate configuration, such as Cluster Autoscaler or Karpenter.
6. Monitor and Verify the Deployment
kubectl get deployments -A
kubectl get pods -A -o wide
kubectl get services -A
kubectl get hpa -A
kubectl get events -A --sort-by=.metadata.creationTimestamp
7. Security Considerations
- Apply least-privilege IAM and Kubernetes RBAC permissions.
- Keep AWS credentials, kubeconfig files, and application secrets out of GitHub.
- Use trusted container images and review resource requests and limits.
- Review network access and avoid exposing administrative interfaces publicly.
8. Cleanup
Remove application resources and externally provisioned load balancers or persistent storage as appropriate before deleting the cluster. Back up any data you need to retain.
eksctl delete cluster --name enterprise-cluster --region us-east-1 --wait
eksctl get cluster --region us-east-1
Check AWS for remaining load balancers, EBS volumes, NAT gateways, CloudFormation stacks, and other billable resources. EKS and its associated resources may incur charges.
Skills Demonstrated
- AWS cloud infrastructure provisioning
- Kubernetes workload orchestration
- Helm chart management
- GitOps and continuous delivery
- Application autoscaling
- Kubernetes troubleshooting
- Cloud resource cleanup and cost awareness
Project Status
Hands-on learning project. The architecture and deployment workflow describe the intended implementation; successful deployment, synchronization, and autoscaling should be verified in the live environment.