# AWS Infrastructure & Architecture
For this project it was my first time deploying an app to AWS from scratch and it was a good learning opportunity to do so, I could have just deployed it using AWS Amplify and AWS App runner but that would have been too easy. Here is what I came up with in the end.
## AWS Architecture

![AWS (2019) horizontal framework](https://github.com/user-attachments/assets/60490304-5390-46bb-bc72-a93f371cf6af)

### Server Security Group Diagram
```mermaid
flowchart LR
    %% External Sources
    Internet((Internet))
    VPC_CIDR([VPC CIDR])
    SSH_CIDR([SSH CIDR])

    %% Security Groups
    subgraph ALB_SG[ALB Security Group]
        direction TB
        ALB_IN[Inbound Rules]
        ALB_OUT[Outbound Rules]
    end

    subgraph EC2_SG[EC2 Security Group]
        direction TB
        EC2_IN[Inbound Rules]
        EC2_OUT[Outbound Rules]
    end

    %% Inbound Rules for ALB SG
    Internet -->|Port 80 HTTP| ALB_IN
    Internet -->|Port 443 HTTPS| ALB_IN
    
    %% Outbound Rules for ALB SG
    ALB_OUT -->|All Traffic<br/>0.0.0.0/0| Internet

    %% Inbound Rules for EC2 SG
    ALB_SG -->|App Port| EC2_IN
    SSH_CIDR -->|Port 22 SSH| EC2_IN
    VPC_CIDR -->|Port 6379-6380<br/>Redis| EC2_IN

    %% Outbound Rules for EC2 SG
    EC2_OUT -->|All Traffic<br/>0.0.0.0/0| Internet

    %% Styling
    classDef external fill:#f9f,stroke:#333,stroke-width:2px;
    classDef sgGroup fill:#ff9900,stroke:#333,stroke-width:2px;
    classDef rules fill:#fff,stroke:#333,stroke-width:1px;

    class Internet,VPC_CIDR,SSH_CIDR external;
    class ALB_SG,EC2_SG sgGroup;
    class ALB_IN,ALB_OUT,EC2_IN,EC2_OUT rules;
```
## Frontend Deployment
The frontend is served through Amazon S3 bucket storage with CloudFront acting as the content delivery network (CDN). This setup provides efficient distribution and handles domain configuration. The implementation was straightforward with no significant challenges.

## Backend Infrastructure
The backend presented some interesting technical challenges, primarily around securing communications. Since the frontend uses HTTPS, it requires secure communication with the backend to avoid mixed-content issues.
The core backend service is a containerized Spring Boot application running on an EC2 instance. While getting the basic service running was straightforward, implementing secure HTTPS communication required additional consideration.
For HTTPS implementation, I explored two main approaches:

1. Direct SSL certificate installation on the EC2 instance using Let's Encrypt
2. Application Load Balancer (ALB) with built-in SSL termination

I initially chose the ALB approach as it allowed for faster deployment and represents a production-grade solution. However, the associated costs have led me to consider alternatives for securing the EC2 instance directly.
## Domain Configuration
The domain management setup includes:
- Domain registration through GoDaddy
- DNS management transferred to AWS Route 53
- SSL certificates provided by Amazon Certificate Manager
This configuration centralizes most infrastructure management within AWS while maintaining secure connections throughout the application.
