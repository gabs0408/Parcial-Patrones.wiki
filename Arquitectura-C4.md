# 2. Arquitectura de Software (Modelo C4)

## 2.1. Diagrama de Contexto

Muestra el sistema como una caja negra y sus interacciones con los
usuarios (ciudadanos, operadores) y sistemas externos (Supabase, AWS).

```mermaid
graph TB
    Ciudadano["Ciudadano<br/>[Persona]<br/>Reporta emergencias"]
    Operador["Operador de Emergencias<br/>[Persona]<br/>Cruz Roja / Bomberos /<br/>Defensa Civil / UNGRD"]
    Sistema["Sistema de Gestión de Emergencias<br/>[Software System]<br/>Recibe, clasifica y coordina<br/>respuesta en 4 ciudades"]
    Supabase[("Supabase<br/>[Software System Externo]<br/>PostgreSQL + PostGIS + Auth")]
    AWS["AWS<br/>[Software System Externo]<br/>Lambda, ECR, CodeDeploy,<br/>Secrets Manager, API Gateway"]

    Ciudadano -->|"Radica solicitudes de ayuda [HTTPS]"| Sistema
    Sistema -->|"Confirma recepción y estado [HTTPS]"| Ciudadano
    Operador -->|"Consulta mapa y despacha recursos [HTTPS]"| Sistema
    Sistema -->|"Lee/escribe datos, autentica [HTTPS]"| Supabase
    Sistema -->|"Se ejecuta sobre [Serverless]"| AWS
```

## 2.2. Diagrama de Contenedores

Descompone el sistema en sus piezas desplegables de forma
independiente: el frontend, el API Gateway, los 4 microservicios
Lambda, el gestor de secretos, y la base de datos.

```mermaid
graph TB
    Ciudadano["Ciudadano<br/>[Persona]"]
    Operador["Operador<br/>[Persona]"]

    subgraph Sistema["Sistema de Gestión de Emergencias"]
        Frontend["Frontend Web<br/>[Next.js / Vercel]"]
        Gateway["API Gateway<br/>[AWS HTTP API]"]
        L1["Intake & Triage<br/>[AWS Lambda / Docker]"]
        L2["Dispatch & Assignment<br/>[AWS Lambda / Docker]"]
        L3["Geospatial Aggregation<br/>[AWS Lambda / Docker]"]
        L4["Notification Broadcast<br/>[AWS Lambda / Docker]"]
        Secrets["Secrets Manager<br/>[AWS]"]
    end

    DB[("PostgreSQL + PostGIS<br/>[Supabase]<br/>RLS habilitado")]

    Ciudadano --> Frontend
    Operador --> Frontend
    Frontend -->|"Llama API [JSON/HTTPS]"| Gateway
    Frontend -->|"Auth + Realtime [HTTPS/WSS]"| DB
    Gateway -->|"POST /v1/emergencias"| L1
    Gateway -->|"POST/PATCH /v1/despachos"| L2
    Gateway -->|"GET /v1/emergencias/zona"| L3
    Gateway -->|"POST /v1/notificaciones"| L4
    L1 --> DB
    L2 -->|"RPC atómico"| DB
    L3 -->|"RPC geoespacial"| DB
    L4 --> DB
    L1 --> Secrets
    L2 --> Secrets
    L3 --> Secrets
    L4 --> Secrets
```

## 2.3. Diagrama de Componentes — Intake & Triage

Estructura interna del microservicio más representativo, mostrando
cómo se separan las responsabilidades de validación, lógica de negocio
(triage determinístico), y acceso a datos/secretos.

```mermaid
graph TB
    Gateway["API Gateway"]

    subgraph Lambda["Lambda: Intake & Triage"]
        Handler["handler.mjs<br/>Orquesta la petición,<br/>logs estructurados"]
        Validation["validation.mjs<br/>Valida payload"]
        Triage["triage.mjs<br/>Cálculo determinístico<br/>de prioridad"]
        Config["config.mjs<br/>Lee Secrets Manager<br/>(cacheado)"]
        Client["supabaseClient.mjs<br/>Cliente Supabase con<br/>Service Role Key"]
    end

    SecretsManager["AWS Secrets Manager"]
    DB[("PostgreSQL<br/>tabla emergencias")]

    Gateway -->|"Invoca [AWS_PROXY]"| Handler
    Handler --> Validation
    Handler --> Triage
    Handler --> Client
    Client --> Config
    Config -->|"GetSecretValue<br/>[cold start]"| SecretsManager
    Client -->|"INSERT ... ON CONFLICT<br/>(idempotencia)"| DB
```

Los otros 3 microservicios siguen exactamente el mismo patrón interno
(`handler.mjs` → `validation.mjs` + lógica de negocio propia →
`supabaseClient.mjs` + `config.mjs`) — ver [[Microservicios]].

---
◀ [[Contexto y Objetivo]] &nbsp;|&nbsp; [[Microservicios]] ▶