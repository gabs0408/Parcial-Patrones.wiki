<html>
<body>
<!--StartFragment--><html><head></head><body><h1>1. Contexto y Objetivo</h1>
<p>En 2026, un evento sísmico de alta magnitud afectó de forma crítica a
Chocó, Pereira, Cali y Manizales. La infraestructura convencional de
telecomunicaciones y despacho de emergencias colapsó por picos masivos
de tráfico concurrente, solicitudes duplicadas y falta de resiliencia
en el procesamiento geoespacial.</p>
<p>Este proyecto implementa la arquitectura de software para resolver ese
problema: una plataforma <strong>serverless</strong>, desacoplada en microservicios
contenerizados, capaz de recibir, clasificar (triage), despachar
recursos y notificar actualizaciones de estado a ciudadanos y
organismos de socorro — con mecanismos explícitos de resiliencia
(idempotencia, Row Level Security, despliegue progresivo con rollback
automático).</p>
<h2>Dominio del problema</h2>
<p>El sistema gestiona 4 tipos de solicitudes, cada una con su propia
prioridad de atención:</p>

Tipo de solicitud | Prioridad | Zona geográfica
-- | -- | --
Búsqueda y Rescate Urbano / Emergencia Médica | Crítica (P1) | Chocó, Pereira, Cali, Manizales
Albergue y Refugio Temporal | Alta (P2) | Zonas urbanas y rurales de los 4 nodos
Suministros Básicos y Asistencia Humanitaria | Media (P3) | Chocó, Pereira, Cali, Manizales
Evaluación de Daños Estructurales | Baja / Preventiva (P4) | Infraestructura crítica y residencial


<p>Cada tipo de solicitud fluye por el mismo camino: se recibe, se
prioriza automáticamente, se despacha el recurso más cercano, se
agrupa geoespacialmente para detectar puntos calientes, y se notifica
su estado — ver [[Arquitectura C4]] para el diseño completo.</p>
<hr>
<p>◀ [[Home]] &nbsp;|&nbsp; [[Arquitectura C4]] ▶</p></body></html><!--EndFragment-->
</body>
</html>