# Logistics Database Design

The PostgreSQL database uses the `logistics` schema and is organized around shipments, transport legs, containers, locations, and an append-only tracking-event stream.

```mermaid
erDiagram
    CUSTOMERS ||--o{ SHIPMENTS : places
    LOCATIONS ||--o{ SHIPMENTS : origin_destination_current
    CARRIERS ||--o{ VESSELS : operates
    CARRIERS ||--o{ CONTAINERS : owns
    CARRIERS ||--o{ SHIPMENT_LEGS : carries

    SHIPMENTS ||--o{ SHIPMENT_LEGS : has
    SHIPMENTS ||--o{ SHIPMENT_CONTAINERS : uses
    CONTAINERS ||--o{ SHIPMENT_CONTAINERS : assigned_to
    LOCATIONS ||--o{ SHIPMENT_LEGS : origin_destination
    VESSELS ||--o{ SHIPMENT_LEGS : assigned_to

    SHIPMENTS ||--o{ TRACKING_EVENTS : receives
    SHIPMENT_LEGS o|--o{ TRACKING_EVENTS : contextualizes
    CONTAINERS o|--o{ TRACKING_EVENTS : tracks
    VESSELS o|--o{ TRACKING_EVENTS : tracks
    LOCATIONS o|--o{ TRACKING_EVENTS : occurs_at

    SHIPMENTS ||--o{ CUSTOMS_CLEARANCE : may_have
    LOCATIONS o|--o{ CUSTOMS_CLEARANCE : at_port
    SHIPMENTS ||--o{ EXCEPTIONS : may_raise

    CUSTOMERS {
        bigint customer_id PK
        text name
        text account_code UK
        text contact_email
    }

    CARRIERS {
        bigint carrier_id PK
        text name
        text scac UK
    }

    LOCATIONS {
        bigint location_id PK
        text name
        text unlocode UK
        char country_code
        text tz
        double lat
        double lon
    }

    VESSELS {
        bigint vessel_id PK
        text name
        text imo_number UK
        text mmsi UK
        bigint carrier_id FK
        boolean active
    }

    SHIPMENTS {
        bigint shipment_id PK
        bigint customer_id FK
        text reference_no UK
        bigint origin_id FK
        bigint destination_id FK
        bigint current_location_id FK
        enum status
        timestamptz eta_final
    }

    CONTAINERS {
        bigint container_id PK
        text container_no UK
        enum type
        bigint owner_carrier_id FK
        numeric reefer_setpoint_c
    }

    SHIPMENT_LEGS {
        bigint leg_id PK
        bigint shipment_id FK
        int sequence_no
        text mode
        bigint carrier_id FK
        bigint vessel_id FK
        bigint origin_id FK
        bigint destination_id FK
        timestamptz etd
        timestamptz eta
        timestamptz ata
        enum status
    }

    SHIPMENT_CONTAINERS {
        bigint shipment_id PK_FK
        bigint container_id PK_FK
    }

    TRACKING_EVENTS {
        bigint event_id PK
        timestamptz occurred_at
        timestamptz ingested_at
        bigint shipment_id FK
        bigint leg_id FK
        bigint container_id FK
        bigint vessel_id FK
        bigint location_id FK
        enum event
        enum status_hint
        jsonb details
    }

    CUSTOMS_CLEARANCE {
        bigint clearance_id PK
        bigint shipment_id FK
        bigint port_id FK
        text status
        timestamptz updated_at
        text notes
    }

    EXCEPTIONS {
        bigint exception_id PK
        bigint shipment_id FK
        text severity
        text category
        timestamptz opened_at
        timestamptz closed_at
        text summary
        jsonb details
    }
```

## Agent-Friendly Views

- `v_shipment_latest_event` returns the newest tracking event for each shipment.
- `v_shipment_progress` returns the latest leg, locations, ETA, ATA, and leg status.
- `mv_eta_risk` derives `ON_TRACK`, `AT_RISK`, or `UNKNOWN` ETA risk for shipments.

## Access and Data Characteristics

- The `agent` role receives usage and read-only SELECT access to the schema.
- Shipment deletion cascades to shipment legs, shipment-container links, customs records, and exceptions.
- Tracking events are append-oriented and deduplicated by shipment, timestamp, and event.
- JSONB event and exception details support sensor, EDI, and operational payloads.
- Indexes cover reference/customer lookups, shipment legs, tracking events, customs, exceptions, and ETA risk.
