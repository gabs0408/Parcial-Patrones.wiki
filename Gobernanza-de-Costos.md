# 8. Gobernanza de Costos (AWS Budgets)

Se configuró un presupuesto mensual con límite fijo de **$10.00 USD**
(`emergencias-colombia-monthly`) y dos alertas por correo electrónico:

- **Alerta 1:** consumo real (*Actual costs*) superior al 50% del
  presupuesto.
- **Alerta 2:** consumo proyectado (*Forecasted costs*) superior al
  85% del presupuesto.

La suscripción a las notificaciones por correo fue confirmada
explícitamente — paso frecuentemente omitido, sin el cual las alertas
nunca llegan aunque el presupuesto esté bien configurado.

## Por qué importa

Con 4 microservicios en Lambda, un API Gateway, imágenes en ECR y una
estrategia Canary con CodeDeploy corriendo pruebas de carga, es fácil
perder de vista el consumo acumulado durante el desarrollo. Este
presupuesto actúa como red de seguridad automática, avisando antes de
que el gasto se salga de control.

---
◀ [[Despliegue Canary]] &nbsp;|&nbsp; [[Manual de Despliegue]] ▶