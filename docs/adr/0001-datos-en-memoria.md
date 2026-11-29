# ADR-0001: datos en memoria para el prototipo

Fecha: 26/11/2026. Estado: decisión existente documentada; pendiente de revisión del equipo. Referencia: PR #16, commit 1e132ea, que incorpora la base de HU-06 del PR #15.

## Contexto

El campus ficticio tiene ocho lugares y once tramos fijos. Se necesita demostrar cálculo de rutas y reporte de barreras sin instalar una base de datos. No se exige persistencia entre reinicios ni cuentas reales.

## Decisión

Conservar `MapaCampusEnMemoria` detrás de `IMapaRepository` y `IncidenciaRepositoryEnMemoria` detrás de `IIncidenciaRepository`. `GestorIncidencias` implementa `IGestorIncidencias`; el controlador usa ese puerto. `ConfiguracionComponentes` conecta las implementaciones e inyecta un `Clock` con zona America/Guayaquil.

En la versión revisada, el repositorio de incidencias usa `ArrayList<Incidencia>` y métodos sincronizados. `Incidencia` es una clase con `id: String`, `fechaReporte: LocalDateTime` y `fechaRevision: LocalDateTime`, inicialmente nula. Se crea en REPORTADA. Validar y rechazar se implementaron en HU-07; resolver sigue pendiente (HU-09).

## Alternativas consideradas

- H2: permite consultas y persistencia configurable, pero requiere esquema y configuración adicionales.
- PostgreSQL: adecuado para almacenamiento duradero y varios procesos, con servicio, credenciales y migraciones.
- Archivo JSON: sencillo de inspeccionar, pero exige tratar escrituras concurrentes y recuperación de archivos incompletos.

## Consecuencias

El prototipo arranca sin servicios adicionales y permite pruebas aisladas. Los reportes se pierden al reiniciar, el consumo de memoria aumenta con los reportes y cada instancia mantiene datos independientes. Los puertos permiten sustituir el almacenamiento sin acoplar dominio y aplicación a Spring.

La sincronización de métodos individuales no hace atómica una operación compuesta. En la base original del PR #15 se detectó que dos reportes concurrentes podían recibir el mismo ID calculado con `todas().size() + 1` y uno sobrescribía al otro. Jeremy lo corrigió en `992cea8`: `GestorIncidencias` usa `AtomicLong.incrementAndGet()` y la prueba `reportesSimultaneos` comprueba IDs distintos y dos reportes almacenados. Esta solución corresponde al único servicio y repositorio en memoria de la aplicación; no define IDs distribuidos ni persistentes entre reinicios. **Riesgo resuelto en HU-07 y HU-10 (actualizado el 28/11/2026).** Validar una incidencia y cerrar su tramo ya no son dos pasos que puedan intercalarse: `GestorIncidencias.validar` y `rechazar` son `synchronized`, así que dos gestores que actúan a la vez nunca dejan una incidencia validada con el tramo abierto. En HU-10, la revisión de Erick encontró que la lista de cierres de un `Tramo` se leía mientras otro hilo la modificaba; se cambió a `CopyOnWriteArrayList` y la prueba `cierresConcurrentesConConsultas` lo comprueba. Queda para HU-09 que resolver una incidencia no reabra un tramo con otra incidencia validada o con un cierre temporal vigente.

## Verificación

`GestorIncidenciasTest.reporteValido` verifica fecha, estado y almacenamiento; `reporteNoCierraElTramo` protege la disponibilidad. `IncidenciasApiIntegracionTest.reporteSinValidarNoCambiaLaRuta` comprueba el recorrido por HTTP. `ArquitecturaTest` comprueba dependencias de capas.

Verificación del 28/11/2026 sobre la rama de este cambio, con `main` después de HU-07, HU-10 y la mejora de la validación: `mvnw verify` ejecutó 59 pruebas, con 0 fallos y 0 errores (comprobado también por Ángel en su revisión del PR #24). Las verificaciones anteriores (35 pruebas en `1e132ea` y 32 en `992cea8`) corresponden a ramas que ya se integraron.
