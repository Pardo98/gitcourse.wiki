# Informe de pruebas — CU08: Gestionar solicitudes de pruebas

<details>
<summary><strong>Informe de pruebas — CU08: Gestionar solicitudes de pruebas</strong></summary>

- **Caso de uso:** CU08 — Gestionar solicitudes de pruebas (RF08).
- **Responsable de las pruebas:** Pablo Pardo Sánchez (pruebas cruzadas, `DEC-052` / `DEC-096`). Implementación: Héctor Espinosa Navarro.
- **Módulos probados:** `comun`, `servidor` y `cliente`.
- **Criterio de diseño:** Clases de Equivalencia (CE) + Análisis de Valores Límite (AVL) + combinación **Each Use**, con aislamiento individual de las clases inválidas.
- **Herramientas:** JUnit 6 · Maven Surefire · JaCoCo (umbral de ramas ≥ 75 %, `DEC-033` / `DEC-060`) · H2 en memoria en modo MySQL (`DEC-093`) · sockets locales mediante `ServerSocket(0)`.
- **Fecha:** 2026-12-11.
- **Rama / issue / PR:** `feature/pruebas-CU08` · issue #114 · PR pendiente.

---

## 1. Valores de prueba

### 1.1. Alcance y fuentes consultadas

- **Especificación:** `docs/casos-de-uso/CU08/CU08_Gestionar_solicitudes_de_pruebas.docx` (v0.1, 07/12/2026): flujos 6.1–6.3, FA-01 a FA-08, apartado 8 (datos y filtros), RN-01 a RN-07 y CA-01 a CA-10.
- **Decisiones aplicables:** `DEC-013`, `DEC-014`, `DEC-033`, `DEC-039`, `DEC-046`, `DEC-047`, `DEC-052`, `DEC-057`, `DEC-059`, `DEC-060`, `DEC-072`, `DEC-081`, `DEC-083`, `DEC-084`, `DEC-087`, `DEC-089`, `DEC-093`, `DEC-095`, `DEC-096`, `DEC-098`, `DEC-108`, `DEC-109` y `DEC-124`.
  - **Nota:** `DEC-124` continúa marcada como pendiente de aprobación, aunque el código y los tests ya la aplican. Debe resolverse su estado antes de publicar el informe como definitivo.
- **Clases bajo prueba:**
  - `comun`: `ProtocoloGestionSolicitudes` y `DetalleSolicitud`.
  - `servidor`: `GestionSolicitudesService` y `OperacionesGestionSolicitudes`.
  - `cliente`: `GestorGestionSolicitudesCliente`, `MensajesGestionSolicitudes`, `FabricaServicioGestionSolicitudes`, `ServicioGestionSolicitudesSocket` y `ServicioGestionSolicitudesEnMemoria`.
- **Clases reutilizadas de CU06 y CU13:** `SolicitudService`, `CitaService`, `CatalogoPruebas`, `ProtocoloSolicitudes`, `ProtocoloCitas`, `ValidadorSolicitud` y `ValidadorPaciente`. No se modifican.
- **Pruebas existentes:** no se modifican las pruebas ya existentes (`GestionSolicitudesServiceTest`, `OperacionesGestionSolicitudesTest`, `ProtocoloGestionSolicitudesTest`, `GestorGestionSolicitudesClienteTest`, `ServicioGestionSolicitudesEnMemoriaTest`, si existe, ni las pruebas de CU06/CU13). Las pruebas cruzadas se implementan en clases nuevas `*PruebasCU08Test`.
- La búsqueda por protocolo `BUSCAR_SOLICITUDES` y el catálogo `LISTAR_TIPOS_PRUEBA_ACTIVOS` son operaciones de CU06. No se duplican sus pruebas de protocolo; de CU08 se prueba el gestor cliente y el servicio reutilizado.
- **Fecha fija en los tests:** 2026-12-11, con `Clock.fixed(...)` y zona `Europe/Madrid` en el servicio en memoria.
- **Base de datos:** H2 nueva en memoria por test (`jdbc:h2:mem:<UUID>;MODE=MySQL;DB_CLOSE_DELAY=-1`), creada con `/sql/01_esquema.sql` y `/sql/02_datos.sql`.

**Fixtures principales:**

| Fixture | Estado y características |
| :--- | :--- |
| `S1` | Solicitud de `medico1`, `PENDIENTE_DE_CITAR`, sin cita, DNI `12345678Z`, tipo 1, prioridad `URGENTE`, fecha `2026-12-11T09:00`. |
| `S2` | Solicitud de `medico1`, `CITADA`, cita `C1` (`PROGRAMADA`, `2026-12-15T10:00`, recurso 2), DNI `X1234567L`, tipo 2. |
| `S3` | Solicitud de `medico1`, `REALIZADA`, cita `C2` (`REALIZADA`), DNI `12345678Z`, tipo 4. |
| `S4` | Solicitud de `medico2`, `PENDIENTE_DE_CITAR`, DNI `12345678Z`, tipo 3. |
| `S6` | Solicitud de `medico1`, `CANCELADA`, sin cita, DNI `12345678Z`, tipo 5. |
| `C1` | Cita de `S2`, `PROGRAMADA`, recurso 2, fecha `2026-12-15T10:00`. |
| `C2` | Cita de `S3`, `REALIZADA`, recurso 4. |

Se utiliza el helper `s1Con(campo, valor)` para aislar cada valor inválido.

**Dobles de prueba iniciales:**

- **Servidor:** `ICitaService` falso para lanzar `CitaException` al cancelar y comprobar que la solicitud no cambia.
- **Cliente:** `ServicioFalso`, que implementa `ServicioGestionSolicitudes`, registra las llamadas y lanza la `ExcepcionServicioSolicitudes` solicitada por cada caso. No se utilizan Mockito ni dependencias nuevas.

**Exclusiones:**

- La capa JavaFX (`es.uclm.esi.iso2.cliente.presentacion`) queda fuera de las pruebas JUnit (`DEC-060`).
- `FA-05` (no confirmar la cancelación) pertenece a la capa JavaFX y se verifica manualmente.
- La consulta de agendas de CU14 queda fuera de CU08 (`DEC-108`).

### 1.2. Variables, precondiciones, clases de equivalencia y valores límite

#### Operación: búsqueda de solicitudes (flujo 6.1)

| Variable / precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- |
| `idMedico` (obligatorio, 1–20) | `CEV-1`: `medico1`.<br>`CEV-2`: `"  medico1  "` se normaliza. | `AVL-V1`: 20 caracteres. | `CEI-1`: vacío → `CAMPO_OBLIGATORIO`.<br>`CEI-2`: `null` → `CAMPO_OBLIGATORIO`. |
| `dni` (opcional) | `CEV-3`: `12345678Z`.<br>`CEV-4`: `" 12345678z "` se normaliza.<br>`CEV-5`: NIE `X1234567L`.<br>`CEV-6`: vacío o `null` = sin filtro. | — | `CEI-3`: letra de control incorrecta (`12345678A`). |
| `estado` (opcional) | `CEV-7`: `PENDIENTE_DE_CITAR`.<br>`CEV-8`: `CITADA`.<br>`CEV-9`: `REALIZADA`.<br>`CEV-10`: `CANCELADA`.<br>`CEV-11`: `null` o vacío = sin filtro. | — | — |
| `desde` (opcional) | `CEV-12`: fecha válida (`2026-12-09`).<br>`CEV-13`: vacío o `null` = sin filtro. | `AVL-V2`: mismo día que `hasta`. | `CEI-4`: formato no válido (`11-12-2026`).<br>`CEI-5`: fecha inexistente (`31/02/2026`). |
| `hasta` (opcional) | `CEV-14`: fecha válida (`2026-12-11`).<br>`CEV-15`: vacío o `null` = sin filtro. | `AVL-V2`: mismo día que `desde`. | `CEI-6`: formato no válido (`11-12-2026`).<br>`CEI-7`: fecha inexistente (`31/02/2026`).<br>`CEI-8`: anterior a `desde` → `CAMPO_NO_VALIDO` (`hasta`). |
| Filtros | `CEV-16`: `SIN_FILTROS`.<br>`CEV-17`: `null` se trata como sin filtros. | — | — |
| Precondición: solicitudes | `CEV-18`: sin solicitudes → lista vacía.<br>`CEV-19`: ninguna cumple los filtros → lista vacía.<br>`CEV-20`: solo se devuelven las del médico.<br>`CEV-21`: orden de la más antigua a la más reciente.<br>`CEV-22`: combinación de DNI, estado y rango. | — | `CEI-9`: servicio lanza `SIN_CONEXION` (cliente).<br>`CEI-10`: servicio lanza `CAMPO_NO_VALIDO` (`hasta`) / `CG-1`. |

#### Operación: `obtenerDetalle(idMedico, idSolicitud)` (flujo 6.2)

| Variable / precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- |
| `idMedico` | `CEV-23`: `medico1`.<br>`CEV-24`: `" medico1 "` se normaliza. | `AVL-V3`: 20 caracteres. | `CEI-11`: vacío → `CAMPO_OBLIGATORIO`.<br>`CEI-12`: `null` → `CAMPO_OBLIGATORIO`.<br>`CEI-13`: otro médico → `SOLICITUD_NO_ENCONTRADA`. |
| `idSolicitud` | `CEV-25`: identificador positivo de una solicitud propia.<br>`CEV-26`: identificador de `S2`. | — | `CEI-14`: 0 → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-15`: negativo → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-16`: `Long.MAX_VALUE` → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-17`: inexistente (999) → `SOLICITUD_NO_ENCONTRADA`. |
| Estado de la solicitud | `CEV-27`: `PENDIENTE_DE_CITAR`.<br>`CEV-28`: `CITADA`.<br>`CEV-29`: `REALIZADA`.<br>`CEV-30`: `CANCELADA`. | — | — |
| Cita | `CEV-31`: sin cita (`idCita = null`).<br>`CEV-32`: con cita (`C1`).<br>`CEV-33`: cita con recurso desconocido → nombre vacío, sin error. | — | `CEI-18`: `idCita` apunta a una cita inexistente → `CITA_NO_ENCONTRADA`. |
| Tipo de prueba | `CEV-34`: tipo existente del catálogo. | — | `CEI-19`: tipo inexistente → `TIPO_PRUEBA_NO_ENCONTRADO`. |
| Recurso | `CEV-35`: recurso existente.<br>`CEV-36`: recurso desconocido → nombre vacío. | — | — |

#### Operación: `cancelarSolicitud(idMedico, idSolicitud)` (flujo 6.3)

| Variable / precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- |
| `idMedico` | `CEV-37`: `medico1`.<br>`CEV-38`: `" medico1 "` se normaliza. | `AVL-V4`: 20 caracteres. | `CEI-20`: vacío → `CAMPO_OBLIGATORIO`.<br>`CEI-21`: `null` → `CAMPO_OBLIGATORIO`.<br>`CEI-22`: otro médico → `SOLICITUD_NO_ENCONTRADA`. |
| `idSolicitud` | `CEV-39`: identificador positivo de una solicitud propia.<br>`CEV-40`: identificador de `S2`. | — | `CEI-23`: 0 → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-24`: negativo → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-25`: `Long.MAX_VALUE` → `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-26`: inexistente (999) → `SOLICITUD_NO_ENCONTRADA`. |
| Estado | `CEV-41`: `PENDIENTE_DE_CITAR`.<br>`CEV-42`: `CITADA`. | — | `CEI-27`: `REALIZADA` → `SOLICITUD_NO_MODIFICABLE`.<br>`CEI-28`: `CANCELADA` → `SOLICITUD_NO_MODIFICABLE`. |
| Cita | `CEV-43`: `PROGRAMADA` y futura.<br>`CEV-44`: solicitud sin cita. | — | `CEI-29`: cita `CANCELADA` → `CITA_NO_MODIFICABLE`.<br>`CEI-30`: cita `REALIZADA` → `CITA_NO_MODIFICABLE`.<br>`CEI-31`: cita ya empezada → `CITA_NO_MODIFICABLE`.<br>`CEI-32`: cita inexistente → `CITA_NO_ENCONTRADA`.<br>`CEI-33`: `CitaException` al cancelar → se propaga y la solicitud no cambia. |
| Motivo | `CEV-45`: «Solicitud cancelada por el médico» (`DEC-109`). | — | — |
| Coherencia estado-cita | — | — | `CEI-34` / `CG-1`: `CITADA` con `idCita = null` → se marca `CANCELADA` sin tocar cita. |

#### Operaciones de protocolo: `OBTENER_DETALLE_SOLICITUD` y `CANCELAR_SOLICITUD`

| Variable / precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- |
| Petición | `CEV-46`: `peticionDetalle("medico1", 1)`.<br>`CEV-47`: `peticionCancelar("medico1", 1)`.<br>`CEV-48`: `idMedico = null` → campo vacío. | `AVL-V5`: 3 campos. | `CEI-35`: faltan argumentos (2 campos).<br>`CEI-36`: sobran argumentos (4 campos). |
| Respuesta de detalle | `CEV-49`: sin cita (12 campos, `n = 0`).<br>`CEV-50`: con cita (22 campos, `n = 1`).<br>`CEV-51`: `nombreTipoPrueba = null` → cadena vacía.<br>`CEV-52`: `nombreRecurso = null` → cadena vacía. | `AVL-V6`: 12 campos sin cita.<br>`AVL-V7`: 22 campos con cita. | `CEI-37`: `n` distinto de 0/1.<br>`CEI-38`: `n = 0` con 22 campos.<br>`CEI-39`: `n = 1` con 12 campos.<br>`CEI-40`: solicitud con campo inválido.<br>`CEI-41`: fecha inválida.<br>`CEI-42`: enum inválido.<br>`CEI-43`: cita con campo inválido. |
| Operaciones del servidor | `CEV-53`: detalle con 2 argumentos.<br>`CEV-54`: cancelar con 2 argumentos. | — | `CEI-44`: 1 argumento → `PETICION_NO_VALIDA`.<br>`CEI-45`: 3 argumentos → `PETICION_NO_VALIDA`.<br>`CEI-46`: ID vacío → `CAMPO_OBLIGATORIO;id`.<br>`CEI-47`: ID no numérico → `CAMPO_NO_VALIDO;id`.<br>`CEI-48`: `SolicitudException` → `ERROR;<código>;<detalle>`. |
| Respuesta y errores | `CEV-55`: `Respuesta.leer("OK;...")`.<br>`CEV-56`: `ERROR;SOLICITUD_NO_ENCONTRADA`.<br>`CEV-57`: `ERROR;CAMPO_NO_VALIDO;id`. | — | `CEI-49`: línea sin `OK`/`ERROR`.<br>`CEI-50`: código desconocido.<br>`CEI-51`: error con 4 campos. |
| Escape | `CEV-58`: campos con `;`, `\` y salto de línea se leen igual tras componer/descomponer. | — | — |

#### Cliente: gestor, mensajes, fábrica y socket

| Variable / precondición | Clases válidas (`CEV`) | Valores límite válidos (`AVL-V`) | Clases inválidas (`CEI`) |
| :--- | :--- | :--- | :--- |
| `Gestor.buscar` | `CEV-59`: filtros válidos.<br>`CEV-60`: filtros vacíos.<br>`CEV-61`: lista vacía → mensaje «No hay solicitudes que mostrar.». | — | `CEI-52`: DNI no válido → campo `dni`.<br>`CEI-53`: fecha no válida → campo `desde`/`hasta`.<br>`CEI-54`: `hasta < desde` → campo `hasta`.<br>`CEI-55`: `SIN_CONEXION`.<br>`CEI-56`: `CAMPO_NO_VALIDO` devuelto por el servicio. |
| `Gestor.obtenerDetalle` / `cancelar` | `CEV-62`: detalle correcto.<br>`CEV-63`: cancelación correcta. | — | `CEI-57`: `SOLICITUD_NO_ENCONTRADA`.<br>`CEI-58`: `SOLICITUD_NO_MODIFICABLE`.<br>`CEI-59`: `CITA_NO_MODIFICABLE`.<br>`CEI-60`: `SIN_CONEXION`.<br>`CEI-61`: `RESPUESTA_NO_VALIDA`. |
| `esCancelable` | `CEV-64`: `PENDIENTE_DE_CITAR` → `true`.<br>`CEV-65`: `CITADA` → `true`.<br>`CEV-66`: `REALIZADA` → `false`.<br>`CEV-67`: `CANCELADA` → `false`. | — | `CEI-62`: `null` → `false`. |
| `confirmacionCancelar` | `CEV-68`: sin cita.<br>`CEV-69`: con cita → incluye fecha y motivo. | — | — |
| `textoCita` | `CEV-70`: sin cita → —.<br>`CEV-71`: con cita y recurso conocido.<br>`CEV-72`: recurso desconocido → recurso `<id>`. | — | — |
| `MensajesGestionSolicitudes` | `CEV-73`: mensajes de `SOLICITUD_NO_ENCONTRADA`, `SOLICITUD_NO_MODIFICABLE` y `CITA_NO_MODIFICABLE`.<br>`CEV-74`: códigos ajenos se delegan en `MensajesSolicitudes`. | — | — |
| `FabricaServicioGestionSolicitudes` | `CEV-75`: modo memoria.<br>`CEV-76`: modo socket.<br>`CEV-77`: valores por defecto `localhost:5050`. | `AVL-V8`: puerto 1.<br>`AVL-V9`: puerto 65535. | `CEI-63`: modo desconocido.<br>`CEI-64`: puerto no numérico.<br>`CEI-65`: puerto 0.<br>`CEI-66`: puerto 65536. |
| `ServicioGestionSolicitudesSocket` | `CEV-78`: detalle correcto.<br>`CEV-79`: cancelación correcta. | — | `CEI-67`: error del servidor → `ExcepcionServicioSolicitudes`.<br>`CEI-68`: respuesta no válida → `RESPUESTA_NO_VALIDA`.<br>`CEI-69`: conexión rechazada → `SIN_CONEXION`.<br>`CEI-70`: el servidor cierra sin responder → `SIN_CONEXION`.<br>`CEI-71`: tiempo de espera agotado → `SIN_CONEXION`. |

### 1.3. Reglas de negocio y flujos alternativos / excepción cubiertos

- **RN-01:** un médico solo consulta y cancela sus propias solicitudes; las de otro médico se tratan como inexistentes (`SOLICITUD_NO_ENCONTRADA`).
- **RN-02:** las solicitudes se devuelven ordenadas por fecha de solicitud y, a igualdad, por identificador, de la más antigua a la más reciente.
- **RN-03:** solo se cancelan las solicitudes `PENDIENTE_DE_CITAR` y `CITADA`; `REALIZADA` y `CANCELADA` son estados finales (`SOLICITUD_NO_MODIFICABLE`).
- **RN-04 / DEC-109:** al cancelar una solicitud `CITADA` se cancela su cita `PROGRAMADA` con el motivo «Solicitud cancelada por el médico». La cita no se elimina.
- **RN-05:** la cancelación es lógica: la solicitud no se borra y no guarda motivo.
- **RN-06:** CU08 no modifica los datos de la solicitud; la única transición es a `CANCELADA`.
- **RN-07 / DEC-108:** la consulta de agendas de realización disponibles queda fuera de CU08.
- **FA-01 y FA-02:** sin solicitudes o sin coincidencias se devuelve lista vacía y el cliente muestra «No hay solicitudes que mostrar.».
- **FA-03:** si «Hasta» es anterior a «Desde», se rechaza con `CAMPO_NO_VALIDO` en `hasta`.
- **FA-04:** una solicitud inexistente o de otro médico se rechaza como inexistente.
- **FA-05:** no confirmar la cancelación es de la capa JavaFX; se verifica manualmente.
- **FA-06:** una solicitud `REALIZADA` o `CANCELADA` no se puede cancelar.
- **FA-07:** si la cita no se puede cancelar, se propaga el error y la solicitud no cambia.
- **FA-08:** sin conexión, el cliente devuelve `sinConexion = true` y conserva los filtros introducidos.
- **CA-01 a CA-10:** se cubren la pertenencia, los filtros, el orden, el detalle con o sin cita, la cancelación, los estados finales, el aislamiento por médico, la persistencia y el uso exclusivo de sockets por el cliente.

---

## 2. Combinarlos

Se aplica el criterio **Each Use** mínimo sobre las clases y límites válidos, y el aislamiento individual de cada clase/límite inválido y regla de negocio, combinándolos con valores válidos nominales en el resto de parámetros.

Cada fila inválida cambia un solo valor respecto al fixture nominal `S1`.

**Solicitud nominal (`S1`):** `id = 1`, `dni = 12345678Z`, `idMedico = medico1`, `idTipoPrueba = 1`, `indicacion = "Dolor torácico"`, `justificacion = "Descartar neumonía"`, `prioridad = URGENTE`, `fechaSolicitud = 2026-12-11T09:00`, `estado = PENDIENTE_DE_CITAR`, `idCita = null`.

### 2.1. Casos de prueba válidos (Each Use)

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clases / límites cubiertos | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU08-01` | `SolicitudService.buscarSolicitudes` | BD con `S1`, `S2`, `S3`, `S4` y `S6` | `medico1`, `SIN_FILTROS` | `CEV-1`, `CEV-6`, `CEV-11`, `CEV-13`, `CEV-15`, `CEV-16`, `CEV-18`, `CEV-20`, `CEV-21` | Devuelve las solicitudes del médico, sin filtros y ordenadas. |
| `CP-CU08-02` | `SolicitudService.buscarSolicitudes` | Igual que el anterior | `medico1`, DNI `" 12345678z "` | `CEV-3`, `CEV-4` | Normaliza el DNI y devuelve las coincidencias. |
| `CP-CU08-03` | `SolicitudService.buscarSolicitudes` | Igual que el anterior | `medico1`, DNI `X1234567L` | `CEV-5` | Devuelve las coincidencias del NIE. |
| `CP-CU08-04` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, estado `CITADA` | `CEV-8` | Devuelve solicitudes citadas. |
| `CP-CU08-05` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, estado `PENDIENTE_DE_CITAR` | `CEV-7` | Devuelve solicitudes pendientes de citar. |
| `CP-CU08-06` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, estado `REALIZADA` | `CEV-9` | Devuelve solicitudes realizadas. |
| `CP-CU08-07` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, estado `CANCELADA` | `CEV-10` | Devuelve solicitudes canceladas. |
| `CP-CU08-08` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, `desde = hasta = 2026-12-10` | `CEV-12`, `CEV-14`, `AVL-V2` | Acepta el mismo día como límite inferior y superior. |
| `CP-CU08-09` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `medico1`, DNI `12345678Z`, estado `PENDIENTE_DE_CITAR`, desde `2026-12-07`, hasta `2026-12-11` | `CEV-22` | Aplica conjuntamente los filtros. |
| `CP-CU08-10` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` devuelve lista vacía | `("", null, "", "")` | `CEV-60`, `CEV-61` | Devuelve lista vacía y el mensaje «No hay solicitudes que mostrar.». |
| `CP-CU08-11` | `GestionSolicitudesService.obtenerDetalle` | `S1` registrada | `("medico1", 1)` | `CEV-23`, `CEV-27`, `CEV-31`, `CEV-34`, `CEV-35` | Devuelve detalle de solicitud pendiente sin cita. |
| `CP-CU08-12` | `GestionSolicitudesService.obtenerDetalle` | `S2` registrada y citada | `("medico1", 2)` | `CEV-24`, `CEV-28`, `CEV-32`, `CEV-34` | Devuelve detalle de solicitud citada con cita. |
| `CP-CU08-13` | `GestionSolicitudesService.obtenerDetalle` | `S3` realizada con `C2` | `("medico1", 3)` | `CEV-29` | Devuelve el detalle de la solicitud realizada. |
| `CP-CU08-14` | `GestionSolicitudesService.obtenerDetalle` | `S6` cancelada | `("medico1", 6)` | `CEV-30` | Devuelve el detalle de la solicitud cancelada. |
| `CP-CU08-15` | `GestionSolicitudesService.obtenerDetalle` | Solicitud con cita de recurso inexistente | `("medico1", id)` | `CEV-33`, `CEV-36` | Devuelve el detalle sin error y con el nombre de recurso vacío. |
| `CP-CU08-16` | `GestionSolicitudesService.cancelarSolicitud` | `S1` pendiente | `("medico1", 1)` | `CEV-37`, `CEV-41`, `CEV-44` | Cancela lógicamente la solicitud sin operar sobre una cita. |
| `CP-CU08-17` | `GestionSolicitudesService.cancelarSolicitud` | `S2` citada con `C1` programada | `("medico1", 2)` | `CEV-38`, `CEV-42`, `CEV-43`, `CEV-45` | Cancela la solicitud y su cita programada con el motivo establecido. |
| `CP-CU08-18` | `GestionSolicitudesService` + H2 | Se cancela `S1` y se crea un servicio nuevo sobre la misma BD | `("medico1", 1)` y nueva consulta | `CA-09` | La cancelación persiste tras crear un servicio nuevo. |
| `CP-CU08-19` | `ProtocoloGestionSolicitudes` | Detalle sin cita | `respuestaDetalle(sinCita(S1, "Radiografía de tórax"))` | `CEV-49`, `CEV-51`, `CEV-52`, `AVL-V6` | Lee correctamente la respuesta de detalle sin cita. |
| `CP-CU08-20` | `ProtocoloGestionSolicitudes` | Detalle con cita | `respuestaDetalle(conCita(S2, "Ecografía abdominal", C1, "Ecógrafo 1"))` | `CEV-50`, `AVL-V7` | Lee correctamente la respuesta de detalle con cita. |
| `CP-CU08-21` | `ProtocoloGestionSolicitudes` | Peticiones | `peticionDetalle("medico1", 1)` y `peticionCancelar("medico1", 1)` | `CEV-46`, `CEV-47`, `AVL-V5` | Compone correctamente las peticiones de detalle y cancelación. |
| `CP-CU08-22` | `OperacionesGestionSolicitudes` | Servicio real con H2 | `ManejadorPeticiones.atender` de detalle y cancelación | `CEV-53`, `CEV-54` | Procesa correctamente las dos operaciones. |
| `CP-CU08-23` | `GestorGestionSolicitudesCliente` | `ServicioFalso` con respuestas correctas | `buscar`, `obtenerDetalle`, `cancelar` | `CEV-59`, `CEV-62`, `CEV-63` | Gestiona correctamente las respuestas del servicio. |
| `CP-CU08-24` | `GestorGestionSolicitudesCliente` | `S1`, `S2`, `S3` y `S6` | `esCancelable`, `confirmacionCancelar`, `textoCita` | `CEV-64` a `CEV-72` | Determina los estados cancelables y compone los textos correspondientes. |
| `CP-CU08-25` | `MensajesGestionSolicitudes`, `FabricaServicioGestionSolicitudes` y `ServicioGestionSolicitudesSocket` | Servidor falso y propiedades válidas | Mensajes, modos memoria/socket, puertos 1 y 65535, socket con detalle y cancelación | `CEV-73` a `CEV-79`, `AVL-V8`, `AVL-V9` | Genera mensajes, selecciona el servicio y realiza las operaciones por socket correctamente. |

### 2.2. Casos de prueba inválidos y de excepción (aislados)

En los casos inválidos de búsqueda, detalle y cancelación se comprueba además que no se modifica nada y que se devuelve el error esperado.

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / límite / RN probado | Resultado esperado |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `CP-CU08-26` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `idMedico = ""` | `CEI-1` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-27` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `idMedico = null` | `CEI-2` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-28` | `SolicitudService.buscarSolicitudes` | BD con fixtures | `idMedico` de 21 caracteres | `AVL-I1` | Rechazo por longitud no válida. |
| `CP-CU08-29` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | DNI `12345678A` | `CEI-52` | Error asociado al campo `dni`. |
| `CP-CU08-30` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | DNI `1234567Z` | `AVL-I2` | Error de validación del DNI. |
| `CP-CU08-31` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | DNI `123456789Z` | `AVL-I3` | Error de validación del DNI. |
| `CP-CU08-32` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | `desde = "11-12-2026"` | `CEI-53` | Error de fecha no válida. |
| `CP-CU08-33` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | `desde = "31/02/2026"` | `CEI-53` | Error de fecha inexistente. |
| `CP-CU08-34` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | `hasta = "11-12-2026"` | `CEI-53` | Error de fecha no válida. |
| `CP-CU08-35` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` | `desde = "11/12/2026"`, `hasta = "10/12/2026"` | `CEI-54` | `CAMPO_NO_VALIDO` en `hasta`. |
| `CP-CU08-36` | `GestorGestionSolicitudesCliente.buscar` | `ServicioFalso` lanza `SIN_CONEXION` | Filtros válidos | `CEI-55` | Devuelve resultado de sin conexión y conserva los filtros. |
| `CP-CU08-37` | `SolicitudService.buscarSolicitudes` | BD con fixtures | DNI `12345678A` | `CEI-10` / `CG-1` | Error de validación del DNI. |
| `CP-CU08-38` | `GestionSolicitudesService.obtenerDetalle` | `S1` registrada | `idMedico = ""` | `CEI-11` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-39` | `GestionSolicitudesService.obtenerDetalle` | `S1` registrada | `idMedico = null` | `CEI-12` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-40` | `GestionSolicitudesService.obtenerDetalle` | `S4` de `medico2` | `("medico1", 4)` | `CEI-13`, `RN-01` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-41` | `GestionSolicitudesService.obtenerDetalle` | `S1` registrada | `idMedico` de 21 caracteres | `AVL-I4` | Error de validación del identificador del médico. |
| `CP-CU08-42` | `GestionSolicitudesService.obtenerDetalle` | BD con fixtures | `idSolicitud = 0` | `CEI-14` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-43` | `GestionSolicitudesService.obtenerDetalle` | BD con fixtures | `idSolicitud = -1` | `CEI-15` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-44` | `GestionSolicitudesService.obtenerDetalle` | BD con fixtures | `idSolicitud = Long.MAX_VALUE` | `CEI-16` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-45` | `GestionSolicitudesService.obtenerDetalle` | BD con fixtures | `idSolicitud = 999` | `CEI-17` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-46` | `GestionSolicitudesService.obtenerDetalle` | `S5` con `idCita = 999` | `("medico1", 5)` | `CEI-18` | `CITA_NO_ENCONTRADA`. |
| `CP-CU08-47` | `GestionSolicitudesService.obtenerDetalle` | `S7` con tipo 99 | `("medico1", 7)` | `CEI-19` | `TIPO_PRUEBA_NO_ENCONTRADO`. |
| `CP-CU08-48` | `GestionSolicitudesService.cancelarSolicitud` | `S1` pendiente | `idMedico = ""` | `CEI-20` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-49` | `GestionSolicitudesService.cancelarSolicitud` | `S1` pendiente | `idMedico = null` | `CEI-21` | `CAMPO_OBLIGATORIO`. |
| `CP-CU08-50` | `GestionSolicitudesService.cancelarSolicitud` | `S4` de `medico2` | `("medico1", 4)` | `CEI-22`, `RN-01` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-51` | `GestionSolicitudesService.cancelarSolicitud` | `S1` pendiente | `idMedico` de 21 caracteres | `AVL-I5` | Error de validación del identificador del médico. |
| `CP-CU08-52` | `GestionSolicitudesService.cancelarSolicitud` | BD con fixtures | `idSolicitud = 0` | `CEI-23` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-53` | `GestionSolicitudesService.cancelarSolicitud` | BD con fixtures | `idSolicitud = -1` | `CEI-24` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-54` | `GestionSolicitudesService.cancelarSolicitud` | BD con fixtures | `idSolicitud = Long.MAX_VALUE` | `CEI-25` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-55` | `GestionSolicitudesService.cancelarSolicitud` | BD con fixtures | `idSolicitud = 999` | `CEI-26` | `SOLICITUD_NO_ENCONTRADA`. |
| `CP-CU08-56` | `GestionSolicitudesService.cancelarSolicitud` | `S3` realizada | `("medico1", 3)` | `CEI-27`, `RN-03` | `SOLICITUD_NO_MODIFICABLE`. |
| `CP-CU08-57` | `GestionSolicitudesService.cancelarSolicitud` | `S6` cancelada | `("medico1", 6)` | `CEI-28`, `RN-03` | `SOLICITUD_NO_MODIFICABLE`. |
| `CP-CU08-58` | `GestionSolicitudesService.cancelarSolicitud` | `S8` citada con cita cancelada | `("medico1", 8)` | `CEI-29` | `CITA_NO_MODIFICABLE`. |
| `CP-CU08-59` | `GestionSolicitudesService.cancelarSolicitud` | `S9` citada con cita realizada | `("medico1", 9)` | `CEI-30` | `CITA_NO_MODIFICABLE`. |
| `CP-CU08-60` | `GestionSolicitudesService.cancelarSolicitud` | `S10` citada con cita ya empezada | `("medico1", 10)` | `CEI-31`, `FA-07` | `CITA_NO_MODIFICABLE`. |
| `CP-CU08-61` | `GestionSolicitudesService.cancelarSolicitud` | `S11` citada con `idCita = 999` | `("medico1", 11)` | `CEI-32` | `CITA_NO_ENCONTRADA`. |
| `CP-CU08-62` | `GestionSolicitudesService.cancelarSolicitud` | `S13` citada e `ICitaService` falso lanza `CitaException(CITA_NO_MODIFICABLE)` | `("medico1", 13)` | `CEI-33`, `FA-07` | Se propaga el error y la solicitud no cambia. |
| `CP-CU08-63` | `GestionSolicitudesService.cancelarSolicitud` | `S12` citada con `idCita = null` (estado incoherente) | `("medico1", 12)` | `CEI-34` / `CG-1` | Se comprueba el comportamiento ante una solicitud citada sin cita asociada. |
| `CP-CU08-64` | `GestorGestionSolicitudesCliente.cancelar` | `ServicioFalso` lanza `SOLICITUD_NO_MODIFICABLE` | `idSolicitud = 3` | `CEI-58` | El cliente representa el error de solicitud no modificable. |
| `CP-CU08-65` | `GestorGestionSolicitudesCliente.cancelar` | `ServicioFalso` lanza `CITA_NO_MODIFICABLE` | `idSolicitud = 2` | `CEI-59` | El cliente representa el error de cita no modificable. |
| `CP-CU08-66` | `GestorGestionSolicitudesCliente.cancelar` | `ServicioFalso` lanza `SIN_CONEXION` | `idSolicitud = 1` | `CEI-60` | El cliente devuelve el resultado de sin conexión. |
| `CP-CU08-67` | `ProtocoloGestionSolicitudes` / `ManejadorPeticiones` | Petición de detalle | `OBTENER_DETALLE_SOLICITUD;medico1` (2 campos) | `CEI-35` / `AVL-I6` | Rechaza la petición con argumentos insuficientes. |
| `CP-CU08-68` | `ProtocoloGestionSolicitudes` / `ManejadorPeticiones` | Petición de cancelación | `CANCELAR_SOLICITUD;medico1;1;extra` (4 campos) | `CEI-36` / `AVL-I6` | Rechaza la petición con argumentos sobrantes. |
| `CP-CU08-69` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | `n = 2` | `CEI-37` | Rechaza el número de elementos de cita no válido. |
| `CP-CU08-70` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | `n = 0` con 22 campos | `CEI-38` | Rechaza la longitud de respuesta incoherente. |
| `CP-CU08-71` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | `n = 1` con 12 campos | `CEI-39` | Rechaza la longitud de respuesta incoherente. |
| `CP-CU08-72` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | 11 campos | `AVL-I7` | Rechaza la longitud inferior al mínimo. |
| `CP-CU08-73` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | 13 campos | `AVL-I8` | Rechaza la longitud no válida. |
| `CP-CU08-74` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | 21 campos | `AVL-I9` | Rechaza la longitud no válida. |
| `CP-CU08-75` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | 23 campos | `AVL-I10` | Rechaza la longitud superior al máximo. |
| `CP-CU08-76` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | `id = "abc"` | `CEI-40` | Rechaza el identificador no numérico. |
| `CP-CU08-77` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | Fecha `2026-13-01T10:00` | `CEI-41` | Rechaza la fecha inválida. |
| `CP-CU08-78` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle | Estado `EN_CURSO` | `CEI-42` | Rechaza el enum inválido. |
| `CP-CU08-79` | `ProtocoloGestionSolicitudes.detalleDesdeCampos` | Respuesta de detalle con cita | Cita con `id = "abc"` | `CEI-43` | Rechaza el identificador de cita no numérico. |
| `CP-CU08-80` | `OperacionesGestionSolicitudes` / `ManejadorPeticiones` | Servicio real con H2 | `OBTENER_DETALLE_SOLICITUD;medico1` | `CEI-44` | `PETICION_NO_VALIDA`. |
| `CP-CU08-81` | `OperacionesGestionSolicitudes` / `ManejadorPeticiones` | Servicio real con H2 | `CANCELAR_SOLICITUD;medico1;1;extra` | `CEI-45` | `PETICION_NO_VALIDA`. |
| `CP-CU08-82` | `OperacionesGestionSolicitudes` / `ManejadorPeticiones` | Servicio real con H2 | `CANCELAR_SOLICITUD;medico1;` | `CEI-46` | `CAMPO_OBLIGATORIO;id`. |
| `CP-CU08-83` | `OperacionesGestionSolicitudes` / `ManejadorPeticiones` | Servicio real con H2 | `OBTENER_DETALLE_SOLICITUD;medico1;abc` | `CEI-47` | `CAMPO_NO_VALIDO;id`. |

**Nota de conciliación de los casos CP-CU08-84 a CP-CU08-97:** el diseño inicial contenía descripciones para estos identificadores en operaciones, protocolo, gestor, fábrica y socket. Sin embargo, la auditoría final asigna los CP-CU08-84 a CP-CU08-104 a `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test`. Para evitar una descripción que contradiga la trazabilidad comprobada, no se reproducen aquí las descripciones iniciales de CP-CU08-84 a CP-CU08-97. Es necesario sustituirlas por las descripciones actuales de sus métodos `@DisplayName` antes de publicar la versión definitiva.

### 2.3. Casos adicionales de caja blanca (cobertura de ramas)

El diseño inicial aprobado contenía 97 casos. Durante la implementación se añadieron 7 casos, del `CP-CU08-98` al `CP-CU08-104`, para ejercitar ramas del servicio en memoria que no quedaban cubiertas con los casos de caja negra. El total final es de **104 casos de prueba**.

| ID | Operación / Clase | Precondición / Estado | Valores de entrada | Clase / rama cubierta |
| :--- | :--- | :--- | :--- | :--- |
| `CP-CU08-98` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud 8 `CITADA` con cita 3 `CANCELADA` | `medico1`, solicitud 8 | `CEI-48`; rama `cita.estado() != PROGRAMADA`. |
| `CP-CU08-99` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud 9 `CITADA` con cita 4 `REALIZADA` | `medico1`, solicitud 9 | `CEI-49`; rama `cita.estado() != PROGRAMADA`. |
| `CP-CU08-100` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud 10 `CITADA` con cita 5 `PROGRAMADA` ya iniciada | `medico1`, solicitud 10 | `CEI-50`, `FA-07`; rama `!cita.inicio().isAfter(ahora())`. |
| `CP-CU08-101` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud 11 `CITADA` con cita inexistente (`idCita = 98`) | `medico1`, solicitud 11 | `CEI-51`; rama `cita == null`. |
| `CP-CU08-102` | `ServicioGestionSolicitudesEnMemoria.cancelar` | Solicitud 4 perteneciente a `medico2` | `medico1`, solicitud 4 | `CEI-52`, `RN-01`; rama `solicitud.idMedico() != medico`. |
| `CP-CU08-103` | `ServicioGestionSolicitudesEnMemoria.cancelar` | No existe la solicitud | `medico1`, solicitud 123 | `CEI-53`; rama `solicitud == null`. |
| `CP-CU08-104` | `ServicioGestionSolicitudesEnMemoria.cita` | Existe la cita 1; no existe la cita 99 | `1`, `99` | `CEV-50`; `Optional` presente y vacío. |

Estos siete casos se implementan en `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test.java`. Las ramas comprobadas pertenecen a `ServicioGestionSolicitudesEnMemoria.java`.

---

## 3. Escribir el test

### 3.1. Trazabilidad entre casos de prueba y tests JUnit 6

La auditoría final comprobó la existencia, unicidad y trazabilidad de los 104 identificadores de caso de prueba. Cada método incluye un `@DisplayName("CP-CU08-nn: ...")` para identificar el caso asociado.

**Archivos de referencia:**

| Referencia | Archivo | Ruta en el repositorio |
| :--- | :--- | :--- |
| F1 | `ProtocoloGestionSolicitudesPruebasCU08Test.java` | `comun/src/test/java/es/uclm/esi/iso2/comun/protocolo/ProtocoloGestionSolicitudesPruebasCU08Test.java` |
| F2 | `GestionSolicitudesServicePruebasCU08Test.java` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/gestionsolicitudes/GestionSolicitudesServicePruebasCU08Test.java` |
| F3 | `OperacionesGestionSolicitudesPruebasCU08Test.java` | `servidor/src/test/java/es/uclm/esi/iso2/servidor/red/OperacionesGestionSolicitudesPruebasCU08Test.java` |
| F4 | `GestorGestionSolicitudesClientePruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/GestorGestionSolicitudesClientePruebasCU08Test.java` |
| F5 | `MensajesGestionSolicitudesPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/logica/MensajesGestionSolicitudesPruebasCU08Test.java` |
| F6 | `FabricaServicioGestionSolicitudesPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/FabricaServicioGestionSolicitudesPruebasCU08Test.java` |
| F7 | `ServicioGestionSolicitudesSocketPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioGestionSolicitudesSocketPruebasCU08Test.java` |
| F8 | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test.java` | `cliente/src/test/java/es/uclm/esi/iso2/cliente/servicio/ServicioGestionSolicitudesEnMemoriaPruebasCU08Test.java` |

**Trazabilidad auditada:**

| ID de caso | Módulo | Clase de test |
| :--- | :--- | :--- |
| `CP-CU08-01` a `CP-CU08-12` | `comun` | `ProtocoloGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-13` a `CP-CU08-30` | `servidor` | `GestionSolicitudesServicePruebasCU08Test` |
| `CP-CU08-31` a `CP-CU08-40` | `servidor` | `OperacionesGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-41` a `CP-CU08-61` | `cliente` | `GestorGestionSolicitudesClientePruebasCU08Test` |
| `CP-CU08-62` a `CP-CU08-65` | `cliente` | `MensajesGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-66` a `CP-CU08-71` | `cliente` | `FabricaServicioGestionSolicitudesPruebasCU08Test` |
| `CP-CU08-72` a `CP-CU08-83` | `cliente` | `ServicioGestionSolicitudesSocketPruebasCU08Test` |
| `CP-CU08-84` a `CP-CU08-104` | `cliente` | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test` |

**Nota:** la última fila refleja la trazabilidad de la auditoría. Debe conciliarse con las descripciones del diseño inicial de los casos `CP-CU08-84` a `CP-CU08-97`, indicadas en el apartado 2.2, antes de publicar el informe.

### 3.2. Dobles de prueba, fixtures y notas de implementación

- **Dobles y stubs propios:**
  - `SolicitudesFalsas`, `CitasFalsas` y `CatalogoFalso` en el test de `GestionSolicitudesService`, implementando `ISolicitudService`, `ICitaService` e `ICatalogoPruebas`.
  - `ServicioFalso` en los tests de `OperacionesGestionSolicitudes` y `GestorGestionSolicitudesCliente`, implementando `ServicioGestionSolicitudes`.
  - `ServidorDePrueba` con `ServerSocket(0)` y respuestas guionizadas en el test del servicio por sockets.
  - No se utilizan Mockito ni dependencias nuevas.
- **Fixtures y determinismo:**
  - Fechas fijas: 2026-12-11 a las 09:00 en servidor y 2026-12-11 a las 10:00 en el servicio en memoria.
  - `Clock.fixed(...)` con zona `Europe/Madrid` en el servicio en memoria.
  - Solicitudes y citas nominales reutilizables, sin dependencia de red externa ni del orden de ejecución.
  - Los datos nominales son equivalentes a los incluidos en `02_datos.sql`.
  - Los tests nuevos de servicio y cliente no levantan H2 para no duplicar la integración ya existente.
- **Exclusiones:** `es.uclm.esi.iso2.cliente.presentacion` queda excluido del cálculo de cobertura por `DEC-060`.
- **Casos adicionales:** el test del servicio en memoria incluye los siete casos añadidos, `CP-CU08-98` a `CP-CU08-104`.

---

## 4. Informes

### 4.1. Comandos ejecutados

```bash
mvn -B clean verify
mvn -B surefire-report:report-only
```

La ejecución auditada de `mvn -B clean verify` se realizó el **11/12/2026 a las 20:06:49**, con una duración de **26,111 segundos**, y terminó con `BUILD SUCCESS`.

### 4.2. Resultados de ejecución (Maven Surefire)

**Clases de test de CU08:**

| Módulo | Clase de test |
| :--- | :--- |
| `comun` | `ProtocoloGestionSolicitudesPruebasCU08Test` |
| `servidor` | `GestionSolicitudesServicePruebasCU08Test` |
| `servidor` | `OperacionesGestionSolicitudesPruebasCU08Test` |
| `cliente` | `GestorGestionSolicitudesClientePruebasCU08Test` |
| `cliente` | `MensajesGestionSolicitudesPruebasCU08Test` |
| `cliente` | `FabricaServicioGestionSolicitudesPruebasCU08Test` |
| `cliente` | `ServicioGestionSolicitudesSocketPruebasCU08Test` |
| `cliente` | `ServicioGestionSolicitudesEnMemoriaPruebasCU08Test` |

La auditoría confirma que los **104 casos de CU08 pasan**. Los totales de ejecución de la compilación completa, para todos los tests del proyecto, son:

| Módulo | Tests ejecutados |
| :--- | ---: |
| `comun` | 358 |
| `servidor` | 1051 |
| `cliente` | 820 |
| **Total del proyecto** | **2229** |

El informe Surefire auditado no proporciona un desglose numérico separado de ejecutados, pasados, fallidos, errores y omitidos para las ocho clases de CU08; por ello no se atribuyen cifras individuales que no aparecen en los resultados disponibles.

**Incidencia de recuento en servidor:** el XML de `CitaServiceTest` declara `tests="35"`, pero contiene 36 nodos `<testcase>` (8 + 3 + 3 + 5 + 17). Maven cuenta los 36 casos ejecutados, por lo que el total correcto del módulo servidor es **1051**, no 1050.

### 4.3. Cobertura de código (JaCoCo)

El umbral mínimo exigido es **≥ 75 % de cobertura de ramas (`BRANCH`) por módulo**, de acuerdo con `DEC-033` y `DEC-060`.

Los porcentajes siguientes corresponden a **la cobertura global de cada módulo**, calculada con todos los tests del proyecto, y no exclusivamente a CU08.

| Módulo | Ramas cubiertas | Cobertura de ramas | Umbral mínimo | Estado |
| :--- | ---: | ---: | ---: | :---: |
| `comun` | 682 / 721 | **94,59 %** | 75 % | ✅ |
| `servidor` | 1012 / 1113 | **90,93 %** | 75 % | ✅ |
| `cliente` | 1968 / 2065 | **95,30 %** | 75 % | ✅ |

Los porcentajes anteriores corresponden al resumen global de cada módulo. Las clases que participan en CU08 son:

| Módulo | Paquete / clase bajo prueba |
| :--- | :--- |
| `comun` | `comun.protocolo.ProtocoloGestionSolicitudes` |
| `comun` | `comun.dominio.DetalleSolicitud` |
| `servidor` | `servidor.gestionsolicitudes.GestionSolicitudesService` |
| `servidor` | `servidor.red.OperacionesGestionSolicitudes` |
| `cliente` | `cliente.logica.GestorGestionSolicitudesCliente` |
| `cliente` | `cliente.logica.MensajesGestionSolicitudes` |
| `cliente` | `cliente.servicio.FabricaServicioGestionSolicitudes` |
| `cliente` | `cliente.servicio.ServicioGestionSolicitudesSocket` |
| `cliente` | `cliente.servicio.ServicioGestionSolicitudesEnMemoria` |

La clase con menor cobertura de ramas es `ServicioGestionSolicitudesEnMemoria`, con **40 de 52 ramas cubiertas (76,92 %)**. Aunque es la clase más ajustada, supera el 75 %. El `BUNDLE` del módulo `cliente` alcanza el 95,30 %.

La capa `es.uclm.esi.iso2.cliente.presentacion` está excluida del cálculo por `DEC-060`.

### 4.4. Defectos / No conformidades detectadas

**Defectos funcionales bloqueantes:** ninguno. Los 104 casos de CU08 pasan y la ejecución completa termina con `BUILD SUCCESS`.

**Hallazgo H-CU08-01 — divergencia entre el servicio en memoria y el servidor con datos inconsistentes.**

| Situación | Comportamiento del servidor |
| :--- | :--- |
| Tipo de prueba inexistente en el detalle | `TIPO_PRUEBA_NO_ENCONTRADO`. |
| Cita inexistente en el detalle | `CITA_NO_ENCONTRADA`. |
| Cita inexistente al cancelar una solicitud `CITADA` | `CITA_NO_ENCONTRADA`. |

Con datos válidos, ambas implementaciones cumplen `CA-04`, `RN-01`, `RN-03` y `FA-07`. La divergencia afecta a estados inconsistentes: tipo inexistente o cita inexistente.

`solicitud.id_cita` no tiene clave ajena (`01_esquema.sql:86-87,98`), por lo que una cita ausente es posible si los datos se corrompen, aunque el flujo normal mantiene la coherencia.

El servicio en memoria documenta que aplica «las mismas reglas y devuelve los mismos errores que el servidor», pero en estos tres casos no lo hace.

**Calificación:** hallazgo menor de paridad y defensa, no bloqueante. No se ha demostrado un incumplimiento directo de CA/RN con datos válidos. Si se exige paridad estricta, se debe alinear una de las dos implementaciones o documentar explícitamente el comportamiento ante datos inconsistentes. No se ha corregido durante esta auditoría porque se estableció la restricción de no modificar código ni tests.

**Observaciones de proceso, no defectos funcionales de CU08:**

- `DEC-124` sigue marcada como «Pendiente de aprobación» en `DECISIONS.md`, aunque el código y los tests ya la aplican. Debe aprobarse antes de publicar el informe.
- El posible duplicado editorial `CG-1` no se puede verificar en el repositorio porque el informe de las secciones 1–2 solo existe en el documento de trabajo. Si sigue apareciendo, debe revisarse su numeración.
- Debe conciliarse la descripción de los casos `CP-CU08-84` a `CP-CU08-97` con la trazabilidad final de sus métodos JUnit, tal como se indica en los apartados 2.2 y 3.1.

### 4.5. Rutas a los informes HTML generados

**Maven Surefire:**

- `comun/target/reports/surefire.html`
- `servidor/target/reports/surefire.html`
- `cliente/target/reports/surefire.html`

**JaCoCo:**

- `comun/target/site/jacoco/index.html`
- `servidor/target/site/jacoco/index.html`
- `cliente/target/site/jacoco/index.html`

</details>