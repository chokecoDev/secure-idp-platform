## Escenario: El cuello de botella de los 40 minutos

Eres el DevSecOps Lead en una empresa financiera que opera sobre Kubernetes y despliega con GitHub Actions. El equipo de ingeniería creció a 40 desarrolladores trabajando sobre un repositorio con varios microservicios críticos y su infraestructura (Terraform + manifiestos K8s).

Actualmente, **cada push a un Pull Request** dispara un pipeline de seguridad que tarda **40 minutos** en completarse de forma bloqueante antes de permitir el merge.

### Desglose del pipeline actual (secuencial)

1. **Checkout + Secret Scanning (4 min):** Clona el historial completo y escanea todo el repositorio.
2. **Build de aplicación (6 min):** Compila el código y descarga dependencias desde cero en runners estándar.
3. **SAST + Quality Gate (10 min):** Ejecuta análisis estático sobre toda la base de código y espera de forma síncrona el resultado.
4. **SCA + SBOM (4 min):** Analiza vulnerabilidades y licencias de todas las dependencias.
5. **Docker Build + Container Scan (6 min):** Construye la imagen y ejecuta el escaneo de CVEs contra la imagen generada.
6. **IaC Scan (3 min):** Evalúa todos los módulos de Terraform y manifiestos de Kubernetes del repositorio.
7. **Entorno efímero + DAST (7 min):** Levanta el servicio y corre un escaneo dinámico contra los endpoints expuestos.

### El problema de negocio y cultura

* Los desarrolladores están perdiendo foco, acumulan PRs gigantes para "esperar una sola vez" (aumentando el riesgo de fallos en producción) y escalaron una queja al VP de Ingeniería pidiendo **desactivar los controles de seguridad en los PRs**.
* El presupuesto mensual de minutos de CI está al límite.

### Restricciones innegociables

* **Objetivo:** El feedback de seguridad en el PR debe bajar a **≤ 8 minutos**.
* **Cumplimiento (Auditoría/CISO):** No puedes eliminar controles. Auditoría exige evidencia trazable de Secret Scanning, SAST, SCA, Container Scan, IaC y DAST antes de que cualquier cambio llegue a producción.
* **FinOps:** No puedes resolverlo simplemente escalando verticalmente todos los runners a instancias masivas sin justificar el costo.

---

### Tu propuesta conceptual

Diseña y justifica tu estrategia respondiendo a estos 3 frentes:

1. **Rediseño del pipeline:** ¿Cómo reestructuras las etapas, qué permanece bloqueante en el PR, qué cambia de momento/frecuencia y qué optimizaciones técnicas aplicas?
2. **Trade-offs de seguridad y FinOps:** ¿Qué riesgo residual introduces al acelerar el PR y qué controles compensatorios (en CI/CD o en runtime) propones para cubrirlo sin disparar el gasto de infraestructura?
3. **Gestión de stakeholders:** En 3 o 4 líneas, ¿cómo le presentas esta propuesta al VP de Ingeniería (que exige velocidad) y al CISO (que teme perder visibilidad)?

Lanza tu arquitectura y la desarmamos juntos.