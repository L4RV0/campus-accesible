# Modelos de Ángel

Fecha: 26/11/2026, actualizados el 28/11/2026 para coincidir con `main` después de HU-07 y HU-10.

## Seis entregables

| Entregable | Archivo |
|---|---|
| Glosario, interesados y reglas | `../glosario.md` |
| Diagrama de clases | `01-clases.puml` y `.png` |
| Diagrama de secuencia | `02-secuencia-recorrido.puml` y `.png` |
| Diagrama de estados | `03-estados-incidencia.puml` y `.png` |
| BPMN | `04-proceso-incidencias.bpmn`, `.drawio` y `.png` |
| ADR | `../adr/0001-datos-en-memoria.md` |

El C4 y la matriz son los entregables del equipo en PR #16: `docs/arquitectura/workspace.dsl`, `docs/arquitectura/nivel4-codigo.md` y `docs/matriz-trazabilidad.md`. No se sustituyen por las versiones anteriores del paquete de Ángel.

## Coincidencia de nombres

Los participantes se llaman **Visitante** y **Gestor de infraestructura**, igual que en el C4. Un participante BPMN representa a la persona; no se sustituye por el nombre de una clase Java.

| Actividad o concepto | Código / modelo correspondiente | Alcance |
|---|---|---|
| Registrar reporte | `IncidenciasController` → `IGestorIncidencias` / `GestorIncidencias.reportar` | Implementado (HU-06) |
| Guardar incidencia | `IIncidenciaRepository` / `IncidenciaRepositoryEnMemoria` | En memoria |
| Tramo existente | `IMapaRepository` / `MapaCampusEnMemoria.tramo` | Validación del reporte |
| Pedir recorrido | `RutasController` → `IPlanificadorRutas` / `PlanificadorRutas.planificar` | Implementado |
| Revisar / validar / rechazar | `IncidenciasController` → `GestorIncidencias.validar` / `rechazar` | Implementado (HU-07) |
| Resolver / evaluar reapertura | Gestor de infraestructura; `RESUELTA` | Pendiente (HU-09) |

El BPMN describe el proceso completo. Están implementados el reporte por la API (HU-06) y la validación o el rechazo del gestor (HU-07); faltan el formulario web para reportar y la resolución (HU-09). Las etiquetas de negocio del BPMN se vinculan al código mediante esta tabla.

## Multiplicidades y estados

- Cada Tramo referencia dos lugares por ID. Un Lugar puede ser extremo de muchos tramos.
- Cada Recorrido calculado contiene uno o más lugares y cero o más tramos. Un mismo Tramo puede formar parte de muchos recorridos: asociación `Recorrido "0..*" -- "0..*" Tramo`, sin propiedad exclusiva.
- Con origen igual a destino hay un lugar y cero tramos. El planificador garantiza `lugares = tramos + 1`.
- Cada Incidencia se asocia a un tramo existente; un tramo puede tener muchos reportes.
- El enum declara cuatro estados. Están implementados REPORTADA (HU-06), VALIDADA y RECHAZADA (HU-07), y los cierres temporales con `CierreTemporal` (HU-10). Queda pendiente RESUELTA (HU-09) y el formulario web para reportar.

## Regenerar

Los `.puml` se exportan con Java 21 y PlantUML: `java -jar plantuml.jar -charset UTF-8 -tpng docs/modelos/*.puml`. Usan Smetana y no requieren Graphviz. El `.bpmn` incluye BPMN DI y puede importarse en un modelador BPMN. El `.drawio` es una copia visual editable; el `.bpmn` es la fuente semántica del proceso.
