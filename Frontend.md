# 11. Frontend Web (Next.js / Vercel)

> **[Sección a completar por el equipo de frontend]**

Esta página debe describir la implementación del frontend: stack
utilizado (Next.js sobre Vercel), la vista de radicación de
emergencias para ciudadanos, el panel de operadores con mapa en tiempo
real (Supabase Realtime), y la integración con el [[API Gateway]].

## Contenido sugerido a incluir

- Descripción de la vista de radicación de emergencias (`/reportar`).
- Descripción del panel de operadores (`/dashboard`) con el mapa
  interactivo.
- Cómo se conecta el frontend al API Gateway (variables de entorno,
  CORS) — ver [[API Gateway]].
- Cómo funciona la suscripción a Supabase Realtime para actualización
  en vivo — ver [[Base de Datos y Supabase]].
- Capturas de pantalla de ambas vistas.
- URL de producción del frontend desplegado en Vercel.

## Recordatorio de seguridad

El frontend usa exclusivamente el `anon key` público de Supabase —
nunca la Service Role Key. Ver [[Gestión de Secretos#53-frontend]]
para el detalle completo.

---
◀ [[Lecciones Aprendidas]] &nbsp;|&nbsp; [[Conclusiones]] ▶