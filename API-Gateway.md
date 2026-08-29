<html>
<body>
<!--StartFragment--><html><head></head><body><h1>6. API Gateway</h1>
<p>Se configuró un HTTP API de AWS (más liviano que un REST API
tradicional) como punto único de entrada, publicado en el stage
<code>prod</code>, con throttling configurado (10 req/s, ráfaga de 20) y CORS.</p>

Método | Ruta | Microservicio
-- | -- | --
POST | /v1/emergencias | [[Microservicios#31-intake--triage\|Intake & Triage]]
GET | /v1/emergencias/zona/{ciudad} | [[Microservicios#33-geospatial--zone-aggregation\|Geospatial & Zone Aggregation]]
POST | /v1/despachos | [[Microservicios#32-dispatch--assignment\|Dispatch & Assignment]]
PATCH | /v1/despachos/{id} | [[Microservicios#32-dispatch--assignment\|Dispatch & Assignment]]
POST | /v1/notificaciones | [[Microservicios#34-notification--status-broadcast\|Notification & Broadcast]]


<p>Todas las Lambdas se invocan a través de su <strong>alias <code>prod</code></strong>, nunca
directamente contra <code>$LATEST</code> — esto es lo que permite el despliegue
progresivo sin interrumpir el tráfico en producción (ver
[[Despliegue Canary]]).</p>
<blockquote>
<p>⚠️ <strong>Nota de seguridad:</strong> el CORS se mantiene abierto (<code>*</code>) durante
el desarrollo del frontend, y debe restringirse al dominio final de
Vercel antes de la puesta en producción definitiva.</p>
</blockquote>
<hr>
<p>◀ [[Gestión de Secretos]] &nbsp;|&nbsp; [[Despliegue Canary]] ▶</p></body></html><!--EndFragment-->
</body>
</html>