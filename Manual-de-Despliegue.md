<html>
<body>
<!--StartFragment--><html><head></head><body><h1>9. Manual de Despliegue</h1>
<p>Todo el proceso de aprovisionamiento es reproducible mediante scripts
de PowerShell versionados en <code>infra/</code>, sin pasos manuales no
documentados. Todos los scripts son <strong>idempotentes</strong>: detectan si un
recurso ya existe y lo reutilizan en vez de fallar o duplicarlo.</p>
<h2>9.1. Scripts disponibles</h2>

Script | Función
-- | --
deploy-service.ps1 | Build de imagen, push a ECR, creación de secreto, rol IAM y función Lambda para un microservicio
setup-api-gateway.ps1 | Crea el API HTTP, integraciones, rutas, stage y CORS
setup-canary-alias.ps1 | Publica versión, crea alias "prod", redirige el API Gateway al alias
setup-canary-alarms.ps1 | Crea las alarmas de CloudWatch (errores y latencia) sobre el alias
setup-codedeploy.ps1 | Crea el rol, Application y Deployment Group de CodeDeploy
deploy-canary.ps1 | Ejecuta un despliegue Canary real, monitoreando el estado en vivo


<h2>9.2. Estructura del repositorio</h2>
<pre><code>.
├── infra/                    Scripts de despliegue (PowerShell)
├── supabase/
│   └── migrations/           Migraciones SQL numeradas (PostgreSQL + PostGIS)
├── services/                 Los 4 microservicios (Node.js ESM, Docker)
│   ├── intake-triage/
│   ├── dispatch-assignment/
│   ├── geospatial-aggregation/
│   └── notification-broadcast/
└── Frontend/                 Frontend web (Next.js / Vercel)
</code></pre>
<h2>9.3. Orden de despliegue desde cero</h2>
<ol>
<li><strong>Base de datos</strong>: aplicar las migraciones SQL en Supabase (carpeta
<code>supabase/migrations/</code>, en orden numérico) — ver
[[Base de Datos y Supabase]].</li>
<li><strong>Microservicios</strong>: ejecutar <code>deploy-service.ps1</code> para cada uno de
los 4 microservicios, cada uno con su propio <code>secret.json</code> local
(no versionado) con la URL y Service Role Key de Supabase — ver
[[Gestión de Secretos]].</li>
<li><strong>API Gateway</strong>: ejecutar <code>setup-api-gateway.ps1</code> — ver
[[API Gateway]].</li>
<li><strong>Despliegue progresivo (opcional/demostrativo)</strong>: ejecutar
<code>setup-canary-alias.ps1</code>, <code>setup-canary-alarms.ps1</code> y
<code>setup-codedeploy.ps1</code> por servicio, y luego <code>deploy-canary.ps1</code> —
ver [[Despliegue Canary]].</li>
<li><strong>Gobernanza de costos</strong>: configurar AWS Budgets desde la consola —
ver [[Gobernanza de Costos]].</li>
<li><strong>Frontend</strong>: desplegar <code>Frontend/</code> en Vercel, configurando las
variables de entorno del API Gateway y Supabase — ver [[Frontend]].</li>
</ol>
<p>Ningún archivo <code>.env</code>, <code>secret.json</code> o credencial vive en este
repositorio — todos los secretos se leen dinámicamente desde AWS
Secrets Manager en tiempo de ejecución.</p>
<hr>
<p>◀ [[Gobernanza de Costos]] &nbsp;|&nbsp; [[Lecciones Aprendidas]] ▶</p></body></html><!--EndFragment-->
</body>
</html>