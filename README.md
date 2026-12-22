<div align="center">

# DevOps & Cloud Engineer

**AWS · Kubernetes · Infrastructure as Code · CI/CD**

Building cloud infrastructure, automating application delivery and exploring practical approaches to security and observability.

<p align="center">
  <a href="https://www.credly.com/badges/0fcafc20-d2f2-4227-87a3-3f99d74691b2/public_url">
    <img src="https://images.credly.com/size/340x340/images/0e284c3f-5164-4b21-8660-0d84737941bc/image.png" width="120" alt="AWS Certified Solutions Architect – Associate">
  </a>
</p>

**[AWS Certified Solutions Architect – Associate](https://www.credly.com/badges/0fcafc20-d2f2-4227-87a3-3f99d74691b2/public_url)**

[Featured projects](#featured-projects) · [Technical stack](#technical-stack) · [All repositories](https://github.com/bmajczak?tab=repositories)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-333333?style=flat-square&logo=ansible&logoColor=white)

</div>

## Featured projects

### [AWS DevSecOps Platform](https://github.com/bmajczak/aws-devsecops-platform)

Cloud-native infrastructure and a CI/CD workflow for a .NET 8 application on Amazon EKS Auto Mode.

- AWS infrastructure provisioned with Terraform; Jenkins AMI built using Packer.
- Automated builds, tests, image publishing to ECR and Helm-based deployments.
- Integrated Gitleaks, Semgrep and Trivy for report-only security scanning.
- Secrets management with AWS Secrets Manager, External Secrets Operator and EKS Pod Identity.

**Stack:** AWS EKS · ECR · RDS · Terraform · Packer · Jenkins · Helm

[Infrastructure & architecture](https://github.com/bmajczak/aws-devsecops-platform) · [Application pipeline](https://github.com/bmajczak/WebApp/blob/eks/Jenkinsfile)

### [AWS Highly Available Web Application](https://github.com/bmajczak/aws-highly-available-webapp)

Infrastructure as Code for a containerized web application on AWS, with a focus on network isolation and scalable compute.

- VPC with public and private subnets, Application Load Balancer and EC2 Auto Scaling.
- Amazon RDS PostgreSQL with private Route 53 DNS.
- Ansible configuration over AWS Systems Manager without inbound SSH access.

**Stack:** AWS · Terraform · Ansible · Docker · EC2 · RDS · ALB

### [Kubernetes CI/CD & Observability Stack](https://github.com/bmajczak/k8s-ci-cd-observability-stack)

A local multi-node Kubernetes lab demonstrating application delivery and monitoring from source code to running workloads.

- Kubernetes cluster provisioned using Vagrant and kubeadm, with Calico networking.
- Jenkins pipeline for container image builds and Kubernetes deployments.
- Metrics and centralized logging with Prometheus, Grafana, Loki and Alloy.

**Stack:** Kubernetes · Jenkins · Docker · Vagrant · Prometheus · Grafana · Loki

## Technical stack

| Area | Technologies used in projects |
| :--- | :--- |
| Cloud & networking | AWS, EKS, EC2, ECR, RDS, VPC, IAM, ALB, Route 53, SSM |
| Infrastructure & automation | Terraform, Ansible, Packer, Vagrant |
| Containers & delivery | Docker, Kubernetes, Helm, Jenkins, Git |
| Security | Gitleaks, Semgrep, Trivy, AWS Secrets Manager, External Secrets Operator |
| Observability | Prometheus, Grafana, Loki, Alloy |
| Systems & applications | Linux, Bash, .NET 8, PostgreSQL |

---

**Portfolio focus:** reproducible infrastructure, automated delivery, documented architecture and transparent trade-offs.

<!-- Optional: add your verified LinkedIn URL and professional contact details here. -->
