# AWS She Builds Mentorship – Cloud & DevOps Projects

A collection of AWS cloud engineering projects, architecture designs, Infrastructure as Code (IaC), and technical documentation developed during the **AWS She Builds Mentorship Program (2026)**.

This repository documents my learning journey through four progressive project assignments, covering AWS networking, application containerisation, cloud migration, and application modernisation.

## About the Mentorship Journey

Through the AWS She Builds Mentorship Program, I worked on practical cloud engineering scenarios under the guidance of my mentor.

Each assignment built on the previous one, moving from designing AWS infrastructure to exploring application containerisation, migration strategies, and cloud modernisation.

The focus was on understanding architectural decisions, working with AWS services, developing Infrastructure as Code, and communicating technical solutions through architecture diagrams and technical documentation.

## Projects

### 01. Multi-Tier VPC Architecture with High Availability

**Focus:** AWS Networking | Infrastructure as Code | High Availability

Designed a multi-tier AWS network architecture for an application hosted on Amazon EC2, with a focus on high availability across multiple Availability Zones.

**Key areas covered:**
- Designed a VPC with public and private network tiers.
- Planned application and database subnets across multiple Availability Zones.
- Worked with route tables, Internet Gateway, NAT Gateways and security groups.
- Incorporated an Application Load Balancer into the architecture.
- Defined AWS networking infrastructure using AWS CloudFormation.
- Created the architecture diagram using draw.io.

**Technologies:** Amazon VPC, EC2, Application Load Balancer, Internet Gateway, NAT Gateway, Security Groups, AWS CloudFormation, draw.io.

**Project files:**
- [File](cloudformation-Multi-Tier-VPC)
- [cloudformation-template](cloudformation-Multi-Tier-VPC/devops-network-cfn.yaml)
- [Technical Documentation](cloudformation-Multi-Tier-VPC/technical-documentation.-multi-tier-VPC.md)


---

### 02. Application Containerisation Using Docker and Amazon ECS

**Focus:** Containerisation | Container Deployment | AWS Infrastructure

Extended the application scenario from the first project by exploring how to containerise the application using Docker and deploy it through Amazon ECS.

**Key areas covered:**
- Containerised the application using Docker.
- Worked with Amazon ECR to store container images.
- Explored application deployment using Amazon ECS.
- Worked with AWS infrastructure definitions using CloudFormation.
- Prepared technical documentation explaining the containerisation approach.
- Created an ECS architecture diagram using draw.io.

**Technologies:** Docker, Amazon ECS, Amazon ECR, Amazon EC2, AWS CloudFormation, draw.io.

**Project files:**
- [Folder](Containerise-Docker)
- [cloudformation-template](Containerise-ECS/devops-network-cfncontainer.yaml)
- [technicaldoc](Containerise-Docker/TechnicaldoconcontainerisationDocker.md)
- [technicaldoc](Containerise-ECS/technicaldoconECSContainerisation.md)

---

### 03. On-Premises to AWS Migration – Lift and Shift Strategy

**Focus:** Cloud Migration | Migration Planning | Amazon EC2

Explored a scenario involving an existing on-premises application and prepared a proposed lift-and-shift migration strategy to AWS, with Amazon EC2 as the target environment.

**Key areas covered:**
- Analysed the on-premises application migration scenario.
- Explored the AWS migration strategy using the 6 Rs framework.
- Focused on the Rehost (Lift and Shift) migration approach.
- Proposed migrating the application to Amazon EC2.
- Prepared technical documentation outlining the migration approach and considerations.

**Technologies and concepts:** AWS, Amazon EC2, Cloud Migration, 6 Rs of Migration, Rehost (Lift and Shift).

**Project files:**
- [Migration Strategy Document](migrationOnprem-to-EC2/migrationstrategydoconpremis.md)

---

### 04. On-Premises Application Modernisation Using Amazon ECS and AWS Transform

**Focus:** Application Modernisation | Containerisation | Cloud Architecture

Developed a proposed technical blueprint for modernising an on-premises application, exploring a target architecture based on Amazon ECS with AWS Transform.

This assignment focused on architectural design, technical documentation, and understanding the considerations involved in moving from an on-premises application towards a modern AWS architecture.

**Key areas covered:**
- Reviewed the existing on-premises application scenario.
- Explored application modernisation using AWS Transform.
- Proposed a modernised target architecture using Amazon ECS on AWS Fargate.
- Considered the application containerisation and deployment approach.
- Developed an architecture diagram using draw.io.
- Prepared a technical modernisation blueprint.
- Incorporated mentor feedback and architectural suggestions into the diagram.

**Technologies and concepts:** Amazon ECS, AWS Fargate, Amazon ECR, AWS Transform, AWS Cloud Architecture, draw.io.

**Project files:**
- [Modernisation architecture diagram](migrationblueprint-Onprem-to-ECS/Architecture-Diagram.drawio.png)
- [Technical modernisation blueprint](<migrationblueprint-Onprem-to-ECS/Technical document-modernization-project.pdf>)
---

## Technical Skills and Tools

| Category | Technologies and Concepts |
|---|---|
| AWS Networking | Amazon VPC, Subnets, Route Tables, Internet Gateway, NAT Gateway, Security Groups |
| Compute | Amazon EC2 |
| Load Balancing | Application Load Balancer |
| Containers | Docker, Amazon ECS, AWS Fargate |
| Container Registry | Amazon ECR |
| Infrastructure as Code | AWS CloudFormation |
| Cloud Migration | 6 Rs Framework, Rehost (Lift and Shift) |
| Modernisation | AWS Transform, Application Modernisation |
| Architecture & Documentation | draw.io, Technical Documentation |

## Key Learning Outcomes

Through these assignments, I developed a better understanding of:

- Designing multi-tier AWS network architectures with high availability considerations.
- Defining cloud infrastructure using AWS CloudFormation.
- Understanding Docker-based containerisation and the role of Amazon ECS and ECR.
- Evaluating cloud migration strategies for on-premises applications.
- Designing proposed modernisation architectures using AWS managed container services.
- Translating technical requirements into architecture diagrams and structured technical documentation.
- Incorporating technical feedback to improve architecture designs.

## Acknowledgement

I am grateful to my mentor and the **AWS She Builds Mentorship Program** for the guidance, project assignments, architectural discussions, and feedback throughout this learning journey.

These projects have helped me strengthen my understanding of AWS cloud infrastructure and develop a more structured approach to cloud and DevOps engineering.

---

**My focus:** Continuously building practical AWS Cloud and DevOps skills through projects, technical documentation, and hands-on learning.