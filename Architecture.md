# Architecture

CronWitness runs a namespace-scoped Kopf operator. The operator observes finished Jobs, loads the applicable
Witness, checks the job outputs, and writes the result. Kubernetes resource reads from Headlamp use the viewer's
permissions.

```mermaid
flowchart LR
    CronJob --> Job --> Operator
    Witness --> Operator
    Operator --> Checks[PostgreSQL, MySQL, S3, HTTP]
    Checks --> Operator
    Operator --> Status[Witness status and events]
    Operator --> History[(TimescaleDB)]
    Status --> Headlamp
    History --> API[Read-only history API]
```

Persistent history is optional. The TimescaleDB hypertable stores each run as JSONB under the composite key
of Witness UID, job finish time, and Job UID. It applies a 90-day retention policy.

Python 3.13, Kopf, Pydantic, FastAPI, SQLAlchemy, Alembic, and TimescaleDB make up the backend.
React, TypeScript, and the Headlamp plugin SDK power the cluster UI.
