# Glosario, interesados y reglas del negocio

Fecha: 26/11/2026, actualizado el 28/11/2026 para coincidir con `main` (HU-01 a HU-07 y HU-10 implementadas).
Ámbito: lo implementado hasta HU-10 y el diseño de HU-08, HU-09, HU-11 y HU-12. Los datos del campus son ficticios.

## Términos

| Término | Significado en este proyecto |
|---|---|
| Lugar | Punto identificado del mapa, como ENT o BIB. Clase `Lugar`. |
| Tramo | Conexión bidireccional entre dos lugares, con tipo, metros y disponibilidad. Clase `Tramo`. |
| Preferencias | Restricciones solicitadas al buscar una ruta. Actualmente solo `sinEscaleras`. |
| Recorrido | Lugares y tramos ordenados que llevan del origen al destino; incluye distancia total. |
| Barrera | Obstáculo observado que puede impedir el paso. Todavía no equivale a un cierre confirmado. |
| Incidencia | Reporte asociado a un tramo, con identificador INC-###, descripción, estado y fechas de reporte y revisión. |
| Validación | Decisión del gestor que confirma una barrera y cierra el tramo. Implementada en HU-07. |
| Rechazo | Decisión del gestor que descarta el reporte sin modificar el tramo. Implementado en HU-07. |
| Resolución | Cierre del seguimiento de una incidencia validada. Pendiente de HU-09. |
| Cierre temporal | Restricción programada con inicio y fin sobre un tramo, vigente en [inicio, fin). Implementado en HU-10 (`CierreTemporal`). |
| Grafo | Representación de lugares como nodos y tramos como conexiones ponderadas por metros. |
| Ruta compatible | Recorrido que cumple preferencias y disponibilidad en todos sus tramos. |

## Interesados

| Interesado | Necesidad | Relación con el sistema |
|---|---|---|
| Visitante | Saber por dónde desplazarse y comunicar barreras | Consulta el mapa, pide rutas y reporta |
| Gestor de infraestructura | Revisar barreras y mantener la disponibilidad | Validación, rechazo, resolución y cierres previstos |
| Equipo de desarrollo | Mantener código, pruebas y modelos coherentes | Construye y comprueba el prototipo |
| Docente | Evaluar producto, proceso y evidencias | Revisa entregables y demostración |

## Reglas y alcance

1. Si se pide «sin escaleras», ningún tramo del recorrido puede ser ESCALERA.
2. Un tramo cerrado no se recomienda. Si no hay alternativa, se explica la ausencia de ruta.
3. Reportar no cierra ni reabre un tramo. Solo crea una incidencia REPORTADA con fecha del servidor.
4. El reporte exige descripción no vacía y un tramo existente. No se guardan reportes inválidos.
5. El gestor valida o rechaza una incidencia REPORTADA (HU-07) con `X-Rol: GESTOR`; sin el rol la API responde 403. Validar cierra el tramo. Otra transición responde 409.
6. Solo se resolverá una incidencia VALIDADA (HU-09). No se reabrirá si queda otra validada pendiente.
7. Un cierre temporal vigente impide usar el tramo y deja de aplicar solo al pasar la fecha de fin (HU-10). Cuando exista HU-09, resolver una incidencia no debe ignorar ese cierre.
8. Para HU-10 se propone intervalo [inicio, fin): el inicio está incluido y el fin excluido. El equipo debe acordar el caso inicio = fin; el backlog solo exige rechazar fin anterior al inicio.
9. El rol X-Rol: GESTOR es una simulación académica de autorización para las operaciones del gestor (validar, rechazar y programar cierres); no son cuentas reales.
10. Se conservan los ocho lugares y once tramos. Los datos son ficticios y las rutas no certifican seguridad física.
11. El prototipo guarda datos en memoria; reiniciarlo elimina los reportes.

Implementado: reglas 1 a 5 y 7 (reportar, validar, rechazar y cierres temporales). Pendiente: la regla 6 (resolver, HU-09) y el formulario web para reportar barreras.

## Nombres compartidos con el C4 y el código

| Concepto | Nombre exacto |
|---|---|
| Servicio que registra reportes | `GestorIncidencias`, puerto `IGestorIncidencias` |
| Almacenamiento de reportes | `IIncidenciaRepository`, adaptador `IncidenciaRepositoryEnMemoria` |
| Entrada HTTP de reportes | `IncidenciasController`, `POST /api/incidencias` |
| Planificación | `IPlanificadorRutas`, implementación `PlanificadorRutas` |
| Mapa | `IMapaRepository`, adaptador `MapaCampusEnMemoria` |
| Participantes BPMN / C4 | `Visitante` y `Gestor de infraestructura` |

`Gestor de infraestructura` es una persona; `GestorIncidencias` es un servicio de aplicación. No deben confundirse.
En la versión revisada, `Incidencia` es una clase, su `id` es `String`, y `fechaReporte` y `fechaRevision` son `LocalDateTime`. La fecha de revisión empieza en `null`; el reloj usa America/Guayaquil. El enum `EstadoIncidencia` ya declara REPORTADA, VALIDADA, RECHAZADA y RESUELTA. Están implementados REPORTADA, VALIDADA y RECHAZADA; RESUELTA queda para HU-09.
