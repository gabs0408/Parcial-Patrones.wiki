# 10. Lecciones de Arquitectura e Incidentes Resueltos

Se documentan aquí los hallazgos técnicos reales encontrados durante
la construcción, por su valor como evidencia de comprensión profunda
del sistema (no solo ejecución de comandos).

## 10.1. Las versiones de Lambda son inmutables

Un cambio de configuración (por ejemplo, aumentar el timeout) **no**
afecta versiones ya publicadas. El alias `"prod"` sigue apuntando a la
versión antigua hasta que se publica una nueva versión y se mueve el
alias explícitamente — el mismo ciclo que un cambio de código.

**Cómo se descubrió:** al aumentar el timeout de Geospatial
Aggregation de 15 a 30 segundos, la Lambda seguía fallando por timeout
hasta completar ese ciclo completo (publicar versión + mover alias).

## 10.2. Revertir un alias no revierte el código fuente

Durante la demostración de rollback (ver [[Despliegue Canary]]),
revertir el alias `"prod"` a la versión anterior fue una mitigación
inmediata correcta, pero el bug seguía presente en el archivo fuente.
Al publicar una versión nueva por otro motivo (ajuste de timeout), el
bug "resucitó" en la nueva versión.

> **Lección aplicada:** un rollback de infraestructura y una
> corrección de código son dos acciones independientes que deben
> completarse ambas.

## 10.3. El Canary requiere tráfico real durante la ventana de observación

Sin invocaciones activas contra el alias durante los 5 minutos de
observación, CodeDeploy no tiene datos que evaluar y avanza el
despliegue al 100% igualmente. La estrategia Canary no es una
protección pasiva: requiere que el sistema esté efectivamente en uso
(o se simule tráfico) para que las alarmas puedan cumplir su función.

## 10.4. Permisos de API Gateway hacia Lambda con Alias

El patrón `SourceArn` para autorizar a API Gateway a invocar una
Lambda requiere **tres comodines** (`api-id/*/*/*`) correspondientes a
etapa, método y ruta. Un patrón con solo dos comodines resulta en
invocaciones fallidas con `"Internal Server Error"`, un error genérico
que no señala la causa real — diagnosticado comparando la invocación
directa (exitosa) contra la invocación vía Gateway (fallida).

---
◀ [[Manual de Despliegue]] &nbsp;|&nbsp; [[Frontend]] ▶