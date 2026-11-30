# Cloud Incident Detective – Kubernetes / kubectl

Laboratorio de observabilidad y diagnóstico asistido por IA.
**Estudiante:** Nahum Saldivar Zamora · **Fecha:** 30/11/2026

## Resumen
Se simuló una caída del microservicio **pedidos** escalando su Deployment a 0 réplicas
en un clúster minikube (namespace `microservicios`). Se recolectaron evidencias con
kubectl, se analizaron con IA (ChatGPT), se validaron las hipótesis con comandos de
solo lectura y se recuperó el servicio.

| Fase | Resultado |
|---|---|
| Línea base | 3 servicios 2/2, `/health` 200 OK |
| Incidente | pedidos 0/0, sin endpoints, `/health` sin conexión |
| Causa confirmada | Escalado de 2 a 0 réplicas (evento `ScalingReplicaSet`, sin HPA ni CronJobs) |
| Recuperación | `kubectl scale --replicas=2` → 3 servicios 200 OK |
| Tiempo sin servicio | ~16 min (18:14 → 18:30 UTC) |

## Contenido
- `Informe_Cloud_Incident_Detective.docx` – informe completo con capturas
- `01_baseline.txt` a `04_recuperacion.txt` – salidas de los comandos
- Capturas de pantalla del proceso

## Conclusión
La IA ayudó a ordenar hipótesis, pero la causa real solo se confirmó con evidencias
técnicas. Sin datos, la IA propone causas plausibles que pueden ser incorrectas.

> No se incluyen credenciales ni contenido de Secrets.
