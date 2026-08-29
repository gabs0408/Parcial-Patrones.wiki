# 7. Estrategia de Despliegue Progresivo — Canary

Se eligió **Canary con AWS CodeDeploy y Lambda Aliases** (Opción A del
enunciado) sobre Feature Flags, dado que aprovecha directamente la
infraestructura AWS ya construida sin requerir modificar código de
negocio ya validado.

## 7.1. Componentes construidos

- Versión publicada + alias `"prod"` por cada Lambda (el API Gateway
  invoca el alias, nunca `$LATEST` directamente — ver
  [[API Gateway]]).
- Dos alarmas de CloudWatch por servicio: errores (≥1 en 60s) y
  latencia (>1500ms, umbral exigido por el enunciado), medidas
  específicamente sobre el alias `prod`.
- Application y Deployment Group en CodeDeploy con configuración
  `CodeDeployDefault.LambdaCanary10Percent5Minutes`: 10% de tráfico
  durante 5 minutos, luego 100% si no hay alarmas activadas.
- Rollback automático habilitado ante `DEPLOYMENT_FAILURE` o
  `DEPLOYMENT_STOP_ON_ALARM`.

Scripts relacionados en `infra/`: `setup-canary-alias.ps1`,
`setup-canary-alarms.ps1`, `setup-codedeploy.ps1`,
`deploy-canary.ps1` — ver [[Manual de Despliegue]].

## 7.2. Flujo de despliegue

```mermaid
graph LR
    A[Desarrollador<br/>publica código nuevo] --> B["Lambda:<br/>publish-version (v_N+1)"]
    B --> C["AWS CodeDeploy<br/>Canary10Percent5Minutes"]
    C --> D["Alias 'prod'<br/>90% v_N / 10% v_N+1"]
    D -->|"Tráfico real<br/>monitoreado"| E["CloudWatch Alarms<br/>Errors >= 1/60s<br/>Latency > 1500ms"]
    E --> F{"¿Sin alarmas<br/>en 5 minutos?"}
    F -->|Sí| G["Alias 'prod'<br/>100% v_N+1<br/>(Succeeded)"]
    F -->|"No (alarma ALARM)"| H["Rollback automático<br/>Alias 'prod' -> 100% v_N<br/>(Stopped)"]
```

## 7.3. Evidencia de rollback automático — cronología real

Se introdujo un bug intencional en el microservicio Intake & Triage
(una excepción no controlada en el cálculo de prioridad) para validar
el mecanismo de rollback end-to-end.

### Primer intento (hallazgo documentado)

Se lanzó el despliegue sin generar tráfico real durante la ventana de
observación. CodeDeploy, sin datos de error que evaluar, completó el
despliegue al 100%, dejando el bug activo en producción
momentáneamente.

> 💡 **Hallazgo clave:** el Canary depende de tráfico real (o
> sintético) durante la ventana de observación — sin invocaciones, las
> alarmas no tienen nada que medir. Ver más en
> [[Lecciones Aprendidas]].

Se confirmó el problema invocando el alias directamente y se revirtió
manualmente con `aws lambda update-alias` mientras se preparaba el
reintento.

### Segundo intento (éxito)

Se relanzó el despliegue generando tráfico real contra el API Gateway
en paralelo. La alarma de errores se activó dentro de la ventana de
evaluación, y CodeDeploy detuvo el despliegue automáticamente:

```
Estado del despliegue: InProgress -> Stopped
Alias "prod" verificado -> versión anterior (sana), sin intervención manual
```

Se confirmó posteriormente, mediante invocación directa, que el alias
`prod` había vuelto exactamente a la versión previa a la introducción
del bug, y que el sistema respondía con normalidad.

---
◀ [[API Gateway]] &nbsp;|&nbsp; [[Gobernanza de Costos]] ▶