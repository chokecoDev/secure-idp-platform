# Propuesta de Rediseño: Pipeline DevSecOps (40 min → ~4 min)

## Resumen Ejecutivo
El objetivo de este rediseño es reducir el tiempo de feedback de seguridad en Pull Requests (PR) de **40 minutos a ~4 minutos** sin eliminar controles de auditoría. La estrategia se basa en **paralelización**, **filtrado por rutas (*path filtering*)**, **caché distribuido** y la **separación de controles** entre el ciclo de PR (feedback rápido) y la rama `master` (validación exhaustiva previa a Producción).

---

## Arquitectura del Pipeline

### 1. Checkout + Secret Scanning (`4 min` → `1 min`)
* **Optimización:** Se elimina el clonado completo del historial (*full clone*).
* **Implementación:** El workflow calcula dinámicamente la cantidad de commits que contiene el PR y pasa ese valor exacto al parámetro de profundidad (`fetch-depth`) del checkout. Así se escanean únicamente los commits nuevos sin perder visibilidad de secretos introducidos y borrados dentro del mismo PR.

### 2. SAST + Quality Gate (`10 min` → `3 min`)
* **Dependencia:** Se ejecuta inmediatamente después del checkout.
* **En Pull Request:** Análisis incremental (*diff-only*) enfocado exclusivamente en los archivos modificados.
* **En `master` (post-merge):** Análisis estático completo de toda la base de código para detectar vulnerabilidades transversales (*cross-file*).

### 3. SCA + SBOM (`4 min` → `2 min`)
* **Dependencia:** Se ejecuta inmediatamente después del checkout.
* **Desacoplamiento:** Se separa el análisis de dependencias (SCA) de la generación del inventario (SBOM).
* **En Pull Request:** Se mantiene el SCA como gate obligatorio, optimizado con caché de dependencias.
* **En `master` (post-merge):** Se genera y almacena el SBOM una vez aprobado e integrado el cambio.

### 4. Build de Aplicación + Container Scan (`6 min` → `3 min`)
* **Dependencia:** Se ejecuta inmediatamente después del checkout.
* **Unificación:** Se elimina el job independiente de compilación; el proceso ocurre directamente dentro de `Docker Build`.
* **Optimización:** Uso de *Golden Images*, compilación *multi-stage* cuando aplique y gestión de caché de capas (ej. `buildx` con backend remoto) para evitar la descarga repetitiva de dependencias en runners efímeros.

### 5. IaC Scan (`3 min`)
* **Dependencia:** Se ejecuta inmediatamente después del checkout.
* **Alcance:** Sin cambios en la herramienta, pero condicionado estrictamente a modificaciones en archivos de infraestructura mediante *path filtering*.

### 6. Entorno Efímero + DAST (`7 min` → Desacoplado del PR)
* **Dependencia:** Se ejecuta tras el `Docker Build` únicamente al hacer merge a `master`.
* **Ciclo de vida:** El entorno efímero se aprovisiona exclusivamente durante la ejecución del escaneo DAST y se destruye automáticamente al finalizar para evitar costos ociosos.
* **Security Gate:** Aunque no bloquea el merge a `master`, el workflow de despliegue a Producción valida obligatoriamente el resultado aprobatorio de DAST antes de promover el artefacto.

---

## Reglas de Orquestación y Eficiencia
* **Path Filtering:** Los escaneos se disparan únicamente si existen cambios en sus rutas correspondientes (ej. cambios en `src/app/` no ejecutan el `IaC Scan`).
* **Ejecución en paralelo + Fail-Fast:** Tras el checkout, los jobs de SAST, SCA, Docker Build/Scan e IaC Scan corren en paralelo. Si un control crítico falla, los demás se cancelan inmediatamente para ahorrar minutos de cómputo.
* **Ruta crítica resultante en PR:** `Checkout (1 min)` + `max(SAST 3m, SCA 2m, Docker+Scan 3m, IaC 3m)` = **~4 minutos promedio**.