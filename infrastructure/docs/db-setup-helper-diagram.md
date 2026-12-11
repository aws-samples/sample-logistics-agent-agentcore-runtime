# DB Setup Helper Diagram

This diagram shows the temporary EC2 helper stack used to initialize the RDS PostgreSQL database through AWS Systems Manager Session Manager.

```mermaid
flowchart LR
    ADMIN["Administrator"]

    subgraph RDS_STACK["Imported RDS/VPC Stack"]
        VPC["VPC"]
        SUBNET["Private Subnet 1"]
        RDSSG["RDS Security Group<br/>PostgreSQL TCP 5432"]
        RDS["RDS PostgreSQL<br/>company_logistics_db"]
        RDSSECRET["Secrets Manager<br/>agentcore-rds-credentials"]
    end

    subgraph HELPER_STACK["DB Setup Helper Stack"]
        BUCKET["S3 Bucket<br/>db-setup-sql-files-{AccountId}<br/>AES256, versioned, 7-day lifecycle"]
        ROLE["IAM Role<br/>DBSetupHelperRole"]
        PROFILE["Instance Profile<br/>DBSetupHelperProfile"]
        HELPERSG["Helper Security Group<br/>No inbound rules"]
        INSTANCE["EC2 Helper Instance<br/>Amazon Linux 2023<br/>t3.micro"]
        ING["Security Group Ingress<br/>5432 from Helper SG"]
    end

    SSM["AWS Systems Manager<br/>Session Manager"]

    ADMIN -->|Upload schema.sql and seed_data.sql| BUCKET
    ADMIN -->|aws ssm start-session| SSM
    SSM -->|Outbound SSM channel| INSTANCE

    INSTANCE --- PROFILE
    PROFILE --- ROLE
    ROLE -->|GetSecretValue| RDSSECRET
    ROLE -->|Read SQL objects| BUCKET
    ROLE -->|Describe RDS stack| RDS_STACK

    VPC --- SUBNET
    SUBNET --- INSTANCE
    HELPERSG --- INSTANCE
    INSTANCE -->|PostgreSQL 5432| ING
    ING --> RDSSG
    RDSSG --> RDS

    classDef admin fill:#f3f4f6,stroke:#374151,color:#111827;
    classDef compute fill:#dcfce7,stroke:#15803d,color:#111827;
    classDef storage fill:#dbeafe,stroke:#1d4ed8,color:#111827;
    classDef database fill:#ede9fe,stroke:#6d28d9,color:#111827;
    classDef security fill:#fef3c7,stroke:#b45309,color:#111827;

    class ADMIN,SSM admin;
    class INSTANCE,PROFILE,HELPERSG security;
    class BUCKET,ROLE storage;
    class VPC,SUBNET,ING compute;
    class RDSSG,RDS,RDSSECRET database;
```
