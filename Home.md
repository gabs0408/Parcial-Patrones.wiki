<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Sistema de Gestión de Emergencias — Chocó, Pereira, Cali, Manizales</h1>
<p>Bienvenido a la wiki del proyecto <strong>Arquitectura de Microservicios
Serverless Resiliente para Gestión de Emergencias</strong> — Parcial 1, curso
<strong>Patrones Arquitectónicos Avanzados</strong>.</p>
<p>Esta wiki documenta la arquitectura completa del sistema: una
plataforma serverless que recibe, clasifica, despacha y notifica
emergencias en tiempo real para las ciudades de Chocó, Pereira, Cali y
Manizales, construida con AWS Lambda, Docker, Supabase, y una
estrategia de despliegue progresivo con rollback automático.</p>
<h2>Índice de contenido</h2>

# | Página | Contenido
-- | -- | --
1 | [[Contexto y Objetivo]] | El problema que resuelve el sistema
2 | [[Arquitectura C4]] | Diagramas de Contexto, Contenedores y Componentes
3 | [[Microservicios]] | Los 4 microservicios y sus responsabilidades
4 | [[Base de Datos y Supabase]] | Modelo de datos, RLS, Realtime
5 | [[Gestión de Secretos]] | Secrets Manager, IAM de mínimo privilegio
6 | [[API Gateway]] | Rutas, CORS, throttling
7 | [[Despliegue Canary]] | Estrategia de despliegue progresivo y rollback automático
8 | [[Gobernanza de Costos]] | AWS Budgets
9 | [[Manual de Despliegue]] | Scripts, estructura del repo, orden de despliegue
10 | [[Lecciones Aprendidas]] | Incidentes reales resueltos durante la construcción
11 | [[Frontend]] | Frontend Web (Next.js / Vercel)
12 | [[Conclusiones]] | Cierre del proyecto


<h2>Resumen rápido</h2>
<ul>
<li><strong>Backend:</strong> 4 microservicios Node.js (ESM) empaquetados en Docker,
ejecutándose sobre AWS Lambda.</li>
<li><strong>Base de datos:</strong> PostgreSQL + PostGIS en Supabase, con Row Level
Security habilitado en todas las tablas de negocio.</li>
<li><strong>API:</strong> AWS API Gateway (HTTP API), stage <code>prod</code>.</li>
<li><strong>Secretos:</strong> AWS Secrets Manager — cero archivos <code>.env</code> en el
repositorio.</li>
<li><strong>Despliegue progresivo:</strong> Canary con AWS CodeDeploy y Lambda
Aliases, con rollback automático demostrado en producción real.</li>
<li><strong>Costos:</strong> AWS Budgets con límite de $10 USD y alertas al 50%/85%.</li>
<li><strong>Frontend:</strong> Next.js desplegado en Vercel, con Supabase Realtime.</li>
</ul>
<p>Para el repositorio de código, ve al <a href="https://claude.ai/">README principal</a>.</p></body></html><!--EndFragment-->
</body>
</html># Sistema de Gestión de Emergencias — Chocó, Pereira, Cali, Manizales

Bienvenido a la wiki del proyecto **Arquitectura de Microservicios
Serverless Resiliente para Gestión de Emergencias** — Parcial 1, curso
**Patrones Arquitectónicos Avanzados**.

Esta wiki documenta la arquitectura completa del sistema: una
plataforma serverless que recibe, clasifica, despacha y notifica
emergencias en tiempo real para las ciudades de Chocó, Pereira, Cali y
Manizales, construida con AWS Lambda, Docker, Supabase, y una
estrategia de despliegue progresivo con rollback automático.

## Índice de contenido

| # | Página | Contenido |
|---|---|---|
| 1 | [[Contexto y Objetivo]] | El problema que resuelve el sistema |
| 2 | [[Arquitectura C4]] | Diagramas de Contexto, Contenedores y Componentes |
| 3 | [[Microservicios]] | Los 4 microservicios y sus responsabilidades |
| 4 | [[Base de Datos y Supabase]] | Modelo de datos, RLS, Realtime |
| 5 | [[Gestión de Secretos]] | Secrets Manager, IAM de mínimo privilegio |
| 6 | [[API Gateway]] | Rutas, CORS, throttling |
| 7 | [[Despliegue Canary]] | Estrategia de despliegue progresivo y rollback automático |
| 8 | [[Gobernanza de Costos]] | AWS Budgets |
| 9 | [[Manual de Despliegue]] | Scripts, estructura del repo, orden de despliegue |
| 10 | [[Lecciones Aprendidas]] | Incidentes reales resueltos durante la construcción |
| 11 | [[Frontend]] | Frontend Web (Next.js / Vercel) |
| 12 | [[Conclusiones]] | Cierre del proyecto |

## Resumen rápido

- **Backend:** 4 microservicios Node.js (ESM) empaquetados en Docker,
  ejecutándose sobre AWS Lambda.
- **Base de datos:** PostgreSQL + PostGIS en Supabase, con Row Level
  Security habilitado en todas las tablas de negocio.
- **API:** AWS API Gateway (HTTP API), stage `prod`.
- **Secretos:** AWS Secrets Manager — cero archivos `.env` en el
  repositorio.
- **Despliegue progresivo:** Canary con AWS CodeDeploy y Lambda
  Aliases, con rollback automático demostrado en producción real.
- **Costos:** AWS Budgets con límite de $10 USD y alertas al 50%/85%.
- **Frontend:** Next.js desplegado en Vercel, con Supabase Realtime.

Para el repositorio de código, ve al [[README principal](https://claude.ai/)](../).