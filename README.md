<p align="center">
  <img src="images/banner.png" alt="Marwan Hassan Abdo — Cloud & DevOps Engineer" width="100%">
</p>

<p align="center">
  Cairo, Egypt · <a href="https://www.linkedin.com/in/marwannhassan">LinkedIn</a> · <a href="mailto:marwanhassanabdo22@gmail.com">Email</a> · <a href="https://github.com/Marwan226">GitHub</a>
</p>

---

## About Me

I'm a Computer Science graduate focused on **Cloud Engineering, Multi-Cloud Infrastructure, and DevOps**. I build practical cloud environments and automation workflows with an emphasis on security, networking, scalability, reliability, and repeatable deployments.

I'm currently a **Multi-Cloud Engineer Trainee at GBG**, working with practical market scenarios across **AWS and Microsoft Azure**. Alongside this role, I have completed and worked through a broad set of AWS training assignments and hands-on labs covering identity and access management, compute, networking, storage, migration, backup, disaster recovery, and application delivery.

- ☁️ AWS cloud architecture, infrastructure, security, and operations.
- 🌐 Multi-cloud learning across AWS and Microsoft Azure.
- 🔐 IAM, network security, secure connectivity, and traffic inspection.
- ⚙️ Linux, Docker, Kubernetes, Jenkins, Terraform, and Ansible.
- 📍 Cairo, Egypt.

## Current Role

**Multi-Cloud Engineer Trainee — GBG**
*October 2026 – Present*

Working on practical market scenarios that simulate production environments across AWS and Azure.

Selected scenarios from this GBG training experience:

1. **Secure & Scalable AWS Environments** — Enforcing MFA, implementing tag-based access control, and enabling secure EC2-to-S3 access through IAM roles instead of hardcoded credentials.
2. **Application Deployment with Elastic Beanstalk** — Deploying a Flask web application while exploring managed infrastructure, load balancing, and Auto Scaling.
3. **Secure EC2 Management with Systems Manager** — Using Session Manager and Run Command to manage instances and configure Apache without opening SSH port 22.
4. **Automated Hosting with AWS Amplify** — Connecting a GitHub repository to Amplify for automated deployments triggered by repository changes.

These four scenarios describe the work highlighted in my GBG announcement. They are **not** the complete list of my AWS projects and labs.

## Featured AWS Projects

Each of these repositories includes an architecture diagram, step-by-step implementation, security notes, and validation evidence.

<table>
  <tr>
    <td width="50%">
      <a href="https://github.com/Marwan226/Hub-And-Spoke">
        <img src="https://raw.githubusercontent.com/Marwan226/Hub-And-Spoke/main/images/banner.png" alt="Hub and Spoke with AWS Network Firewall" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/Hub-And-Spoke">Hub-and-Spoke with Centralized Network Firewall</a></b><br>
      Transit Gateway hub-and-spoke with centralized ingress, egress and inter-VPC traffic inspection through AWS Network Firewall.
    </td>
    <td width="50%">
      <a href="https://github.com/Marwan226/AWS-Client-VPN">
        <img src="https://raw.githubusercontent.com/Marwan226/AWS-Client-VPN/main/images/banner.png" alt="AWS Client VPN" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/AWS-Client-VPN">AWS Client VPN with Mutual TLS</a></b><br>
      Certificate-based Client VPN endpoint: easy-rsa PKI, ACM certificates, authorization rules and private VPC access for a Windows client.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Marwan226/AWS-Backup-Restore">
        <img src="https://raw.githubusercontent.com/Marwan226/AWS-Backup-Restore/main/images/banner.png" alt="AWS Backup and Restore" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/AWS-Backup-Restore">AWS Backup & Restore</a></b><br>
      Backup vaults and plans for EC2, EBS, EFS and S3, with restore validation into new resources and real screenshots.
    </td>
    <td width="50%">
      <a href="https://github.com/Marwan226/AWS-DataSync">
        <img src="https://raw.githubusercontent.com/Marwan226/AWS-DataSync/main/images/banner.png" alt="AWS DataSync EFS to S3" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/AWS-DataSync">AWS DataSync: Amazon EFS to Amazon S3</a></b><br>
      A shared EFS file system copied into S3 with AWS DataSync over NFS, with verification and incremental transfer runs.
    </td>
  </tr>
  <tr>
    <td width="50%">
      <a href="https://github.com/Marwan226/AWS-DMS-Cross-Region-Migration">
        <img src="https://raw.githubusercontent.com/Marwan226/AWS-DMS-Cross-Region-Migration/main/images/banner.png" alt="AWS DMS Cross-Region Migration" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/AWS-DMS-Cross-Region-Migration">Cross-Region MySQL Migration with AWS DMS</a></b><br>
      Full Load + CDC replication between EC2-hosted MySQL servers in two Regions, with VPC peering, data validation and a rehearsed cutover.
    </td>
    <td width="50%">
      <a href="https://github.com/Marwan226/AWS-Elastic-Disaster-Recovery">
        <img src="https://raw.githubusercontent.com/Marwan226/AWS-Elastic-Disaster-Recovery/main/images/banner.png" alt="AWS Elastic Disaster Recovery" width="100%">
      </a>
      <b><a href="https://github.com/Marwan226/AWS-Elastic-Disaster-Recovery">AWS Elastic Disaster Recovery</a></b><br>
      Cross-region DR for an EC2-hosted app: continuous replication, failover, reverse replication and failback.
    </td>
  </tr>
</table>

> **Validation note:** the Hub-and-Spoke project remains under validation — I do not consider it complete until every required ingress, egress, and inter-VPC route is verified to traverse the Network Firewall.

## Additional AWS Projects & Labs

In addition to the featured repositories above, I have worked on **15+ AWS hands-on scenarios and architecture tasks** through my cloud training and practical lab work. The projects below are the ones not covered by the featured repositories, grouped by area.

### Identity, Access Management & Secure Application Infrastructure

- **IAM MFA Enforcement** — Creating IAM controls that require MFA and restrict access until MFA is configured.
- **Tag-Based Access Control** — Applying permission boundaries through resource tags and conditions, including environment-based access such as `Env=Dev`.
- **Secure EC2-to-S3 Access** — Using an EC2 instance profile and IAM role to access S3 with least privilege, without storing long-term AWS access keys on the instance.
- **Secure & Scalable Web Application** — Building an EC2-based web application environment with an Application Load Balancer, target groups, health checks, launch templates, and an Auto Scaling Group across multiple Availability Zones.

### AWS Storage

- **Amazon EFS Regional File System** — Creating an encrypted Regional EFS file system, configuring mount targets across Availability Zones, and securing NFS access with security groups.
- **Amazon S3 File Gateway** — Configuring an AWS Storage Gateway file share backed by S3 and accessing the file share from an EC2 Linux instance.

### Linux Disaster Recovery Design

- **Linux Disaster Recovery with Nginx** — Designing a Linux-only DR environment with Nginx, using AWS-hosted primary and recovery environments in separate Regions, and planning Route 53 failover/failback for application continuity. The design also considers the application backend and private connectivity requirements.

### Application & Operations Labs

- **AWS Elastic Beanstalk** — Deploying a Flask application in a managed web environment and exploring load balancing and scaling.
- **AWS Systems Manager** — Managing Linux EC2 instances with Session Manager and Run Command without relying on SSH access.
- **AWS Amplify** — Connecting a GitHub repository to a static website deployment and validating automatic redeployment after source changes.

> **Project documentation note:** The featured repositories above carry full documentation: architecture diagrams, implementation steps, security notes, validation evidence, and cleanup instructions. The labs in this section are being prepared as dedicated repositories on the same standard. Any architecture still being tested is identified as in progress rather than marked complete.

## DevOps & Application Projects

- **[DEPI DevOps Project](https://github.com/Marwan226/DEPI-Project)** — E-commerce application project with DevOps work covering Docker, Kubernetes, Ansible, Terraform, Jenkins CI/CD, and Prometheus/Grafana planning and implementation artifacts.
- **[Java CI/CD with Jenkins, Docker & Kubernetes](https://github.com/Marwan226/simple-java-app-dolfined)** — Maven-based Java application with Docker image building, Jenkins pipeline stages, Docker Hub publishing, and Kubernetes deployment manifests for Amazon EKS.
- **[SpareCar Application](https://github.com/Marwan226/Spare-car)** — Full-stack spare-parts e-commerce application with a React/TypeScript frontend and Node.js/Express backend using MongoDB/Mongoose. The repository also contains infrastructure work folders for Ansible, Kubernetes, and Terraform.

## Automation Project

- **[UiPath RPA Travel Automation](https://github.com/Marwan226/uipath_rpa)** — Travel invoice processing automation using Dispatcher and Performer workflows, REFramework, UiPath Queues, and validation rules.

## Technical Skills

| Category | Technologies & Skills |
|---|---|
| Cloud Platforms | Amazon Web Services (AWS), Microsoft Azure |
| AWS Services | EC2, S3, IAM, VPC, EBS, EFS, ALB, Auto Scaling, Elastic Beanstalk, Systems Manager, Amplify, AWS Backup, Client VPN, DMS, DataSync, Elastic Disaster Recovery, Transit Gateway, Network Firewall, Route 53 |
| DevOps & CI/CD | Docker, Kubernetes, Jenkins, CI/CD Pipelines |
| Infrastructure as Code | Terraform, Ansible |
| Operating Systems | Linux, Red Hat Enterprise Linux 10, Bash, LVM |
| Monitoring | Prometheus, Grafana, Alertmanager |
| Networking & Security | TCP/IP, Routing, VPC Networking, Security Groups, Juniper, FortiGate, IAM, Firewall Technologies |
| Automation | UiPath, REFramework, Queues |
| Version Control | Git, GitHub |

## Certifications

- **AWS Certified Solutions Architect – Associate (SAA-C03)**
- **AWS Certified Cloud Practitioner**
- AWS Academy Cloud Architecting
- AWS Academy Cloud Foundations
- Red Hat System Administration I (RH124) — Red Hat Academy
- Red Hat System Administration II (RH134) — Red Hat Academy

## Training & Professional Development

- **Multi-Cloud Engineer Trainee — GBG** | October 2026 – Present
- **Cloud Training — National Telecommunications Institute (NTI)** | January 2026 – April 2026
 120 training hours, 25+ AWS Academy modules, and 20+ hands-on labs.
- **Linux Administration Training — National Telecommunications Institute (NTI)** | June 2026 – August 2026
 Red Hat System Administration I and II based on RHEL 10.
- **DevOps Training — Digital Egypt Pioneers Initiative (DEPI)** | June 2025 – December 2025

## Previous Experience

- **RPA Automation Intern — BARQ Systems** | July 2026 – September 2026
 Developed UiPath workflows for travel invoice processing using Dispatcher/Performer patterns, REFramework, queues, and validation rules.
- **Network Security Intern — BARQ Systems** | May 2026 – June 2026
 Gained practical exposure to Juniper devices, FortiGate firewalls, networking fundamentals, and enterprise network security.

## Current Focus

- Advanced AWS networking and centralized traffic inspection.
- Multi-cloud architecture across AWS and Azure.
- Infrastructure as Code and configuration automation.
- Kubernetes, containerized workloads, and CI/CD.
- Cloud security, monitoring, migration, and disaster recovery.

---

<p align="center"><b>Build. Automate. Secure. Learn continuously.</b></p>
