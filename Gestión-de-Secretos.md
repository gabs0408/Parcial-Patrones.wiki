# 5. Gestión de Secretos y Seguridad

Restricción aplicada de forma estricta: **ningún archivo `.env`,
credencial, o llave de API existe en el repositorio de código**, ni
siquiera en el historial de commits.

## 5.1. AWS Secrets Manager

Cada microservicio tiene su propio secreto (por ejemplo,
`emergencias/intake-triage`) con la URL y Service Role Key de
Supabase. El cliente lee el secreto en tiempo de cold start y lo
cachea en memoria para invocaciones subsecuentes ("warm"), evitando
llamadas repetidas a Secrets Manager.

```js
// src/config.mjs (patrón usado por los 4 microservicios)
let cachedConfig = null;

export async function getConfig() {
  if (cachedConfig) return cachedConfig; // reutiliza en invocaciones "warm"
  // ... lee de AWS Secrets Manager en cold start
}
```

En desarrollo local, el mismo archivo lee de un `.env.local` (que está
en `.gitignore` y nunca se commitea) cuando `NODE_ENV=local`.

## 5.2. IAM de mínimo privilegio

Cada Lambda tiene un rol de ejecución exclusivo con exactamente dos
permisos:

1. Escribir logs en CloudWatch (`AWSLambdaBasicExecutionRole`).
2. Leer **únicamente** su propio secreto — el `Resource` del permiso
   apunta al ARN específico del secreto, no a un comodín `*`.

Esto se verificó explícitamente inspeccionando la política adjunta a
cada rol en la consola de IAM.

## 5.3. Frontend

El cliente web utiliza exclusivamente el `anon key` público de
Supabase. La Service Role Key jamás se expone al navegador; la
seguridad real de los datos recae en las políticas RLS del backend
(ver [[Base de Datos y Supabase]]), no en mantener en secreto las
credenciales del cliente.

---
◀ [[Base de Datos y Supabase]] &nbsp;|&nbsp; [[API Gateway]] ▶