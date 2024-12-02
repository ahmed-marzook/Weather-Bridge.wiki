# AWS Infrastructure & Architecture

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