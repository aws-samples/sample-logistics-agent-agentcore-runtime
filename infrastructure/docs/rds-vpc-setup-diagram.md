# RDS VPC Setup Diagram

```mermaid
flowchart TB
    INTERNET((Internet))

    subgraph VPC["VPC 10.0.0.0/16<br/>AgentCore-RDS-VPC"]
        IGW["Internet Gateway<br/>AgentCore-IGW"]

        subgraph PUBLIC["Public Subnet 10.0.100.0/24"]
            NAT["NAT Gateway<br/>AgentCore-NAT-Gateway"]
            EIP["Elastic IP<br/>AgentCore-NAT-EIP"]
            PRT["Public Route Table<br/>0.0.0.0/0 to IGW"]
        end

        subgraph PRIVATE["Private Subnets"]
            subgraph AZ1["Private Subnet 1<br/>10.0.1.0/24"]
                EPS1["Interface VPC Endpoints"]
                RUNTIME1["AgentCore Runtime<br/>Runtime Security Group"]
            end

            subgraph AZ2["Private Subnet 2<br/>10.0.2.0/24"]
                EPS2["Interface VPC Endpoints"]
                RDS["RDS PostgreSQL 15.20<br/>company_logistics_db<br/>Port 5432, gp3, encrypted"]
            end

            RT["Private Route Table<br/>0.0.0.0/0 to NAT"]
            DBSGRP["DB Subnet Group<br/>agentcore-db-subnet-group"]
        end

        EPSG["VPC Endpoint Security Group<br/>HTTPS TCP 443"]
        RDSSG["RDS Security Group<br/>PostgreSQL TCP 5432<br/>from Runtime SG only"]

        SECRETS["Secrets Manager<br/>agentcore-rds-credentials"]
        SSM["SSM Parameters<br/>/agentcore/rds/*"]

        SERVICES["AWS Service Endpoints<br/>Secrets Manager, Bedrock Runtime<br/>Bedrock Agent Runtime, CloudWatch Logs<br/>SSM, SSM Messages, EC2 Messages"]
    end

    INTERNET <-->|IPv4| IGW
    IGW --- PRT
    PRT --- NAT
    EIP -. allocated to .- NAT

    NAT --- RT
    RT --- AZ1
    RT --- AZ2

    RUNTIME1 -->|PostgreSQL 5432| RDSSG
    RDSSG --> RDS
    EPSG -. permits HTTPS 443 .- RUNTIME1

    RUNTIME1 <-->|HTTPS 443| EPS1
    RUNTIME1 <-->|HTTPS 443| EPS2
    EPS1 --- EPSG
    EPS2 --- EPSG
    EPS1 --- SERVICES
    EPS2 --- SERVICES

    SECRETS -->|username and password<br/>dynamic references| RDS
    RDS -->|endpoint, port, database<br/>secret ARN| SSM
    DBSGRP --- AZ1
    DBSGRP --- AZ2

    classDef internet fill:#f3f4f6,stroke:#374151,color:#111827;
    classDef edge fill:#dbeafe,stroke:#1d4ed8,color:#111827;
    classDef private fill:#dcfce7,stroke:#15803d,color:#111827;
    classDef database fill:#ede9fe,stroke:#6d28d9,color:#111827;
    classDef secret fill:#fef3c7,stroke:#b45309,color:#111827;

    class INTERNET internet;
    class IGW,NAT,EIP,PRT edge;
    class RUNTIME1,EPS1,EPS2,RT private;
    class RDS,DBSGRP,RDSSG database;
    class SECRETS,SSM secret;
```
