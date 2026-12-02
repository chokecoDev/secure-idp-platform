## 2. Riesgos Residuales, Controles Compensatorios y FinOps

Optimizar un pipeline de CI/CD implica gestionar el equilibrio entre velocidad y seguridad. A continuación se detallan los riesgos introducidos y los controles compensatorios en el pipeline, en el clúster y en la gestión de costos.

### Riesgos y Controles dentro del Pipeline (CI/CD)
* **Vulnerabilidades en caché obsoleta:** Las dependencias o capas en caché pueden adquirir nuevos CVEs con el tiempo.
  * *Control:* Escanear siempre la imagen final generada en cada ejecución; nunca reutilizar resultados de escaneos previos.
* **Envenenamiento de caché (*Cache Poisoning*):** Riesgo de inyección de contenido malicioso desde Pull Requests originados en forks.
  * *Control:* Aislamiento estricto del caché por rama y restricción de escritura desde forks no confiables.
* **Excepciones permanentes:** Riesgo de crear bypasses indefinidos para destrabar despliegues urgentes.
  * *Control:* Toda excepción de seguridad debe registrarse con responsable asignado, justificación técnica y fecha de caducidad obligatoria.
* **Ampliación de la superficie de ataque:** Incorporar más herramientas, tokens y permisos incrementa el radio de impacto ante un compromiso.
  * *Control:* Fijar todas las GitHub Actions mediante su *commit SHA* inmutable (*pinning*) y aplicar el principio de mínimo privilegio (`permissions`) a nivel de job.
* **Falsa sensación de seguridad:** Asumir que un pipeline en verde garantiza ausencia de vulnerabilidades.
  * *Control:* Validar periódicamente la eficacia de los escáneres inyectando código vulnerable de prueba (*canary testing*) para confirmar su detección.

### Controles Compensatorios fuera del Pipeline (Zero Trust en Kubernetes)
* **Riesgo de bypass del pipeline o imágenes no autorizadas:** Un actor con permisos podría subir una imagen maliciosa al registry o desplegar manualmente saltándose los gates de CI/CD.
  * *Control:* Implementar un **Admission Controller** en Kubernetes que exija y verifique criptográficamente la firma digital y las *attestations* (SAST, DAST, SBOM) de cada imagen antes de permitir su ejecución. Referenciar imágenes únicamente por su *digest* inmutable (`@sha256`), prohibiendo tags mutables.

### Estrategia FinOps (Control de Costos en CI/CD)

* **Control de concurrencia en PRs:** Cancelar automáticamente ejecuciones obsoletas cuando llegan nuevos commits al mismo Pull Request *(no aplicar en workflows de despliegue a producción o IaC)*:
  ```yaml
  concurrency:
    group: ${{ github.workflow }}-${{ github.event.pull_request.number }}
    cancel-in-progress: true

* **Exclusión de rutas sin código:** Evitar ejecuciones innecesarias en cambios de documentación:
  ```yaml
  on:
    pull_request:
      paths-ignore: ['**/*.md', 'docs/**']

  ```


* **Límites de tiempo (`timeout-minutes`):** Configurar timeouts estrictos en cada job para evitar que runners colgados consuman presupuesto en estado *stand-by*.
* **Shift-Left y cambio cultural:** Fomentar la ejecución de validaciones ligeras de seguridad en el entorno local del desarrollador mediante *pre-commit hooks*, reduciendo ciclos fallidos en los runners remotos.