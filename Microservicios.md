<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3. Descomposición de Microservicios</h1>
<p>Los cuatro microservicios son completamente autónomos: cada uno tiene
su propio <code>Dockerfile</code>, su propio secreto en Secrets Manager, su
propio rol IAM de mínimo privilegio, y su propio ciclo de despliegue
(versión + alias + Deployment Group de CodeDeploy).</p>
<h2>3.1. Intake &amp; Triage</h2>
<p>Recibe reportes ciudadanos, valida el payload, calcula la prioridad de
atención (P1–P4) mediante una regla <strong>determinística</strong> (no
probabilística/IA), y persiste la emergencia con protección de
idempotencia (<code>idempotency_key</code> único) para evitar duplicados bajo
picos de tráfico.</p>
<p><strong>Regla de priorización:</strong></p>

Tipo de solicitud | Prioridad base | Reglas de escalamiento
-- | -- | --
Búsqueda y Rescate / Médica | P1 | Sin escalamiento posible (ya es la máxima)
Albergue y Refugio | P2 | Escala a P1 si hay riesgo vital, o menores/adultos mayores sin techo
Suministros y Asistencia | P3 | Escala a P2 si son medicamentos crónicos
Daños Estructurales | P4 | Escala a P2 si hay riesgo de colapso sobre vía pública


<p><strong>Ruta:</strong> <code>POST /v1/emergencias</code></p>
<h2>3.2. Dispatch &amp; Assignment</h2>
<p>Asigna atómicamente el recurso (cuadrilla) disponible más cercano a
una emergencia, mediante una función de PostgreSQL/PostGIS que usa
<code>FOR UPDATE SKIP LOCKED</code>. Esto garantiza que, bajo despachos
concurrentes, dos operaciones nunca asignen la misma cuadrilla dos
veces — una condición de carrera real que se resuelve a nivel de base
de datos, no de aplicación.</p>
<p><strong>Rutas:</strong> <code>POST /v1/despachos</code>, <code>PATCH /v1/despachos/{id}</code></p>
<h2>3.3. Geospatial &amp; Zone Aggregation</h2>
<p>Agrupa emergencias activas en clusters geográficos (puntos calientes)
mediante clustering basado en grilla — determinístico y reproducible,
a diferencia de algoritmos como k-means. Adicionalmente, detecta
"zonas aisladas": emergencias activas sin ningún recurso disponible
dentro de un radio de 5 km.</p>
<p><strong>Ruta:</strong> <code>GET /v1/emergencias/zona/{ciudad}</code></p>
<h2>3.4. Notification &amp; Status Broadcast</h2>
<p>Transmite el estado de una emergencia a sistemas externos (organismos
de socorro) vía webhooks HTTP con timeout controlado. Registra cada
intento —exitoso o fallido— en la tabla <code>notificaciones</code>. Un webhook
caído no afecta el envío a los demás destinatarios ni la respuesta
general del servicio.</p>
<p><strong>Ruta:</strong> <code>POST /v1/notificaciones</code></p>
<h2>Estructura común</h2>
<p>Los 4 microservicios comparten la misma estructura interna:</p>
<pre><code>services/&lt;nombre-del-servicio&gt;/
├── Dockerfile
├── package.json
├── .env.local.example
├── src/
│   ├── handler.mjs          Punto de entrada Lambda
│   ├── config.mjs           Lee secretos de AWS Secrets Manager
│   ├── supabaseClient.mjs   Cliente de Supabase
│   ├── validation.mjs       Validación del payload de entrada
│   └── &lt;logica&gt;.mjs         triage.mjs / assignment.mjs / aggregation.mjs / broadcast.mjs
└── test/
    └── local-test.mjs       Prueba local sin necesidad de AWS
</code></pre>
<p>Ver [[Gestión de Secretos]] para el detalle de cómo cada uno obtiene
sus credenciales sin usar archivos <code>.env</code>.</p>
<hr>
<p>◀ [[Arquitectura C4]] &nbsp;|&nbsp; [[Base de Datos y Supabase]] ▶</p></body></html><!--EndFragment-->
</body>
</html>