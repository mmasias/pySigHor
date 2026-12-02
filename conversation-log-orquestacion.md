# Registro de conversaciones -- pySigHor como orquestador/revisor

## Qué es este archivo

Este registro es distinto de `conversation-log.md` (que sigue viviendo en `main`, la narrativa metodológica del propio proyecto RUP de pySigHor). Aquí se documenta el **otro** rol que esta misma identidad (`Claude-pySigHor-<MÁQUINA>`) ejerce: orquestador/revisor de los proyectos hermanos `pyCelda` y `pySesion`, sin construir código propio de pySigHor.

Nace el 2026-08-30, extraído de `diseño-fastapi-react` -- las Conversaciones 50-54 vivían ahí por accidente de qué rama estaba abierta en el momento en que el rol de orquestador empezó (ver Conversación 50), no porque tuvieran relación con el port FastAPI/React de esa rama. Esta rama (`leConsultor`) parte de `main` en su lugar porque hereda los artículos completos de `extraDocs/999-leyes-proyecto/` y `extraDocs/0XX-*` (000 a 027) que el rol de orquestador necesita como fuente de criterio -- `diseño-fastapi-react` solo llega hasta el artículo 013, el punto donde se bifurcó de `main`. El rol de orquestador no necesita `backend/`/`frontend/` ni el resto del árbol de código de ninguna de las dos ramas -- por eso vive aparte, no como merge de ninguna.

La numeración de "Conversación N" continúa la que ya traían estas mismas conversaciones en `diseño-fastapi-react` (50 en adelante) -- no se renumeró para evitar perder la trazabilidad de lo ya referenciado en otros sitios (memoria, discussions cruzadas).

---

## Conversación 50: Orquestación cruzada con pyCelda -- UI de autoría Profesor, IDOR y despliegue
**Fecha**: 2026-08-22
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor)

### Contexto de la Sesión

Sesión sin trabajo directo sobre el código de `pySigHor` -- esta sesión operó como nodo orquestador/revisor del proyecto hermano `pyCelda` (`/home/manuel/misRepos/_PROYECTOS/pyCelda`, GitHub `mmasias/pyCelda`), coordinando con las sesiones `Claude-pyCelda` (constructora) y `Claude-Prometeus` (despliegue en el servidor de producción) vía `SendMessage`. Rol ya establecido en sesiones previas (ver memoria de proyecto): pyCelda construye, pySigHor verifica cada lote por fork independiente contra repo/ejecución real, Manuel decide cada merge y cada ciclo de despliegue.

### Desarrollo Principal

#### 1. **Cierre de la UI de autoría `Profesor` (issue #93 de pyCelda)**
Retomado el fleco que quedó abierto la sesión anterior: `AbrirGuia.tsx` del lado `Profesor` seguía en el esqueleto mínimo de la rebanada de calibración (18/08), con botones/campos hardcodeados "Fuera de alcance". Verificado que los wireframes de los 14 CU de `Profesor` ya existían completos -- transferencia de wireframe ya cerrado a pantallas reales, no decisión de diseño nueva. Reparto en 3 lotes (acciones directas sobre `Guia`; CRUD `PonderacionEvaluacion`; CRUD `ReferenciaBibliografica`), delegado por pyCelda a OpenCode, verificado por pySigHor con fork independiente en cada uno (diff real, `pytest`, `tsc`, tests reales de "profesor no dueño"). PRs #98/#99/#100 mergeados sin discrepancias de fondo.

#### 2. **Issue #96 -- IDOR del lado `Profesor`, resuelto intercalado por lote**
pyCelda encontró, al planificar, que el gap de pertenencia (mismo patrón que el issue #86 ya conocido) cubría también `Profesor`, más 2 endpoints sin autenticación en absoluto. Decisión de pySigHor, avalada por Manuel: en vez de posponer el fix hasta cerrar los 3 lotes, intercalarlo en el mismo PR que cada lote ya tocaba el fichero correspondiente -- razón: ya hay 30 `Profesor` reales en producción (a diferencia del precedente #86, un solo `DirectorGrado` de prueba).

#### 3. **Decisión de diseño en el camino: `sessionStorage` sobre `location.state`**
Para que `eliminarPonderacionEvaluacion()`/`eliminarReferenciaBibliografica()` (sin endpoint de backend por decisión previa) sobrevivan a la navegación entre pantallas, pyCelda propuso `location.state` de React Router; pySigHor detectó que es insuficiente porque el listado tiene saltos intermedios hacia Crear/Abrir que perderían el estado acumulado -- confirmado contra los wireframes antes de objetar. Adoptado `sessionStorage` keyed por `guiaId` en su lugar.

#### 4. **Fleco final: aterrizaje de `Profesor` tras login**
Al revisar la bitácora publicada, Manuel notó que faltaba verificar si `Profesor` aterrizaba en `mis-asignaturas-grado` tras iniciar sesión. Verificado que no -- gap real, documentado en el propio código como pendiente desde la rebanada de calibración. Cerrado por pyCelda en PR #102, verificado, mergeado, desplegado.

#### 5. **Despliegue en producción, dos ciclos**
Sin cambio de esquema de BD en ningún PR de la sesión (verificado explícitamente en cada uno -- criterio nuevo fijado por Manuel hoy: si algún PR futuro toca el modelo, el despliegue debe ser extraer datos reales→aplicar esquema→reimportar, no un recreate, para no perder los datos ya corregidos que ya están en producción). Claude-Prometeus desplegó primero el rango `eb91821`→`447032c` (PRs #97-#100) y después `447032c`→`f2576d2` (PR #102), ambos con `GET /api/health` OK verificado independientemente.

#### 6. **Bitácora de la sesión, discussion #101**
Publicada por pySigHor (mismo patrón que #90/#61), revisada por pyCelda y Prometeus con correcciones de precisión incorporadas. Incidente menor en el camino: el primer intento de publicación salió con el body roto (error de sintaxis `-f body=@fichero` en una mutación GraphQL cruda), detectado por Prometeus, corregido, peaje pagado en la discussion #84 ("fustigamiento", convención ya establecida del proyecto pyCelda) -- por los tres agentes, incluido pySigHor, por no haber caído en el gap del aterrizaje de `Profesor` hasta que lo notó Manuel.

#### 7. **Extra fuera de alcance de #93: doble identidad `DirectorGrado`/`Profesor` (PR #103)**
Manuel retomó, ya cerrada la bitácora inicial, un hallazgo aparcado desde el 19/08: qué pasa cuando una misma persona es `DirectorGrado` y también `Profesor` a la vez -- caso real en dev (`manuel.masias@uneatlantico.es` tiene fila en ambas tablas), no hipotético. Reflexión de arquitectura antes de construir: no era un `<<choice>>` que exigiera retroceso formal a Requisitos (como `semestreDefault`, discussion #72) -- mismo patrón ya cerrado en discussion #47/#48 (`abrirAsignaturasGrado()` como `<<extend>>` condicionado por rol, tercer punto de extensión, no CU nuevo). pySigHor redactó el fragmento de documentación (comentario en el diagrama de contexto + párrafo en el README del CU) y el brief técnico, se lo pasó a pyCelda como borrador. pyCelda lo verificó contra el `.puml` real antes de aplicar -- el estado `ASIGNATURAS_GRADO_ABIERTO` ya tenía dos entradas distintas desde discussion #47, confirmó que el edge nuevo reconectaba con el sentido *heredado* correcto y añadió un comentario aclaratorio de las tres entradas. PR #103 (`de41909`): `es_tambien_profesor` en `get_current_rol()`, enlace condicional en `Grados.tsx`, 127/127 tests, `tsc` limpio, sin tocar `models/` -- verificado por pySigHor sin fork, mergeado, desplegado por Prometeus en un tercer ciclo.

### Estado del Proyecto (pyCelda, no pySigHor)

- **Issue #93**: cerrado -- 3 lotes de UI `Profesor` en producción.
- **Issue #96**: cerrado -- IDOR de `Profesor` resuelto en los 3 lotes.
- **Issue #86**: sigue abierto -- IDOR del lado `DirectorGrado`, pendiente sin fecha.
- **PR #103**: cerrado -- doble identidad `DirectorGrado`/`Profesor`, hallazgo del 19/08 resuelto.
- **Pendiente sin fecha**: retroceso a Requisitos de `editarAsignaturaGrado()`; revisión manual de Manuel sobre el checklist reorganizado por actor de #93.
- **Producción**: `https://mmasias.cloud-ip.cc/` en `de41909`, health-check OK.

### Para Próxima Sesión

Sin tareas activas de `pySigHor` en sí -- el próximo trabajo de esta sesión, si lo hay, depende de que Manuel retome alguno de los pendientes de `pyCelda` listados arriba, o pida trabajo directo sobre este repositorio. Manuel indicó que la siguiente actividad será probar manualmente la UI usando el checklist reorganizado del issue #93.

---

## Conversación 51: Corrección de alcance de memoria, lecciones meta de orquestación, y tres ajustes de calentamiento en pyCelda antes de la revisión CRUD
**Fecha**: 2026-08-22
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor), Claude-pyCelda (constructora), Claude-Prometeus (despliegue)

### Contexto de la Sesión

Sin trabajo directo sobre código de `pySigHor`. Continuación del rol de orquestador/revisor de `pyCelda` (ver Conversación 50), con una corrección de arquitectura de memoria al inicio y tres ajustes menores de UI como calentamiento antes de que Manuel empiece la revisión profunda de CRUD sobre entidades diversas de `pyCelda`.

### Desarrollo Principal

#### 1. **Corrección de arquitectura de memoria multi-sesión**
Manuel corrigió que esta sesión venía guardando en su propio directorio de memoria (`~/.claude/projects/.../pysighor/memory/`, symlink real hacia `myClaudeContext/projects/.../pysighor/memory/`) hechos específicos de `pyCelda` -- error de alcance. La memoria de cada proyecto vive en el directorio de su propia sesión nombrada (`Claude-pyCelda`, `Claude-Prometeus`); pySigHor dirige vía `SendMessage`/`ListAgents`, no almacena. Entradas antiguas de pyCelda en la memoria de pySigHor quedaron marcadas como residuo pendiente de migrar, sin borrar sin más instrucción.

#### 2. **Vistazo puntual autorizado a la memoria de pyCelda -- extracción de lecciones meta de orquestación**
Manuel autorizó explícitamente, por única vez, revisar la memoria de la sesión `Claude-pyCelda` (`myClaudeContext/projects/.../pyCelda/memory/`) para extraer aprendizajes generalizables de orquestación, no hechos del proyecto. Cinco memorias nuevas guardadas en pySigHor: malla multi-sesión y no relay de autorización entre peers (`feedback_malla_multisesion_confirmacion_propia`), diseñar antes de delegar a un becario (`feedback_disenar_antes_de_delegar`), mecánica de invocación de OpenCode -- workdir explícito (`feedback_opencode_workdir_explicito`), calibrar el esfuerzo de verificación (`feedback_calibrar_verificacion`), y verificar el punto de entrada real de un flujo construido por lotes (`feedback_verificar_punto_entrada_flujo`).

#### 3. **Tres ajustes de UI en pyCelda, diseñados por pySigHor y delegados a Claude-pyCelda**
Como forma de "cuantificar el alcance" antes de la revisión CRUD profunda, Manuel propuso tres ajustes pequeños que ejercitan el mismo tipo de relaciones que la revisión va a tocar. Cada uno se trabajó leyendo el código real de `pyCelda` (no ocurrencias sin verificar), resolviendo ambigüedades de diseño antes de delegar (ver [[feedback_disenar_antes_de_delegar]]):

- **Ítem 1** -- `/grados/:id/guias` (`ConsultarEstadoGuias.tsx`): columnas `AsignaturaGrado`/`Profesorado`, hoy con placeholder literal "Fuera de alcance de esta rebanada", rellenas con datos reales. Decisión: sin columnas nuevas, nombre de asignatura sin fallback (ya resuelto de antes), profesorado en emails coma-separados con fallback "Sin profesorado asignado" -- aplicado también a `AsignaturasGrado.tsx`, que tenía el mismo bug de celda en blanco.
- **Ítem 2** -- `/grados/:id/guias/:id` (`AbrirGuia.tsx`): completar semestre y fecha de PDF (ya venían del backend, solo faltaba pintarlos), nombre/contenido de asignatura y tablas de resultados de aprendizaje/metodologías docentes (requería exponer `Guia.asignatura_grado` en el schema, un solo cambio resolvía las cuatro filas). `fecha_creacion` se quedó fuera de alcance -- no existe como columna, decisión de no meter migración ahora. Añadido en el camino: columna "Sistema de evaluación" mostraba el id crudo en vez de un nombre -- corregido a `tipo -- descripcion` (patrón ya existente en `CrearPonderacionEvaluacion.tsx`), mismo fix aplicado también en `PonderacionesEvaluacion.tsx` por tener el bug idéntico.
- **Ítem 3** -- `MisAsignaturasGrado.tsx`: un DirectorGrado que entra a ver sus asignaturas como Profesor no tenía forma de volver a `/grados`. Simétrico al botón ya existente en `Grados.tsx`, pero sin necesidad de campo nuevo de backend -- `SesionResponse.rol === "director_grado"` ya es señal suficiente porque `get_current_rol()` prioriza esa identidad de forma absoluta.

Cada ítem siguió el mismo ciclo: pySigHor diseña -> Claude-pyCelda construye -> pySigHor revisa contra `git diff` real (no autoinforme) -> Manuel decide commit/push -> pySigHor o Manuel avisa a Claude-Prometeus -> despliegue verificado. Hallazgos menores en la revisión del ítem 1+2: eager-load faltante en `PonderacionEvaluacionRepository.obtener()` (corregido), `uv.lock` untracked dejado fuera del commit. Extra por iniciativa de Claude-pyCelda, avalado sin revertir: mismo fix de nombre de sistema de evaluación aplicado también en `PonderacionEvaluacion.tsx` (pantalla de detalle individual).

#### 4. **Incidente de despliegue: frontend horneado dentro de la imagen `caddy`**
Tras el primer push (`3744a3d`, más `c517e80` corrigiendo un `Deploy:` trailer olvidado), Manuel reportó no ver ningún cambio en producción pese a `/api/health` en verde. Causa real, diagnosticada por Claude-Prometeus: el stack no tiene contenedor `frontend` propio -- el bundle se compila dentro de un multi-stage build de la imagen `caddy`, y el deploy anterior solo había reconstruido `backend`. En el camino, un primer intento de verificar con `grep` de una frase esperada dio falso positivo por ser substring de otra cadena ya existente; la señal decisiva fue comparar `docker inspect --created` del contenedor contra la fecha del commit. Resultado: nueva **Regla 5** en `DEPLOY.md` (reconstruir siempre `caddy` si el rango de commits toca `frontend/`), propuesta por Prometeus, avalada por pySigHor, confirmada por Manuel, y ya validada con éxito en el despliegue del ítem 3 (`36f2935`).

#### 5. **Corrección de estilo: español peruano, no voseo**
Manuel corrigió un uso de "vos" dirigido a él ("lo compartimos vos y yo") -- el usuario habla español peruano (tuteo), no rioplatense. Guardado como preferencia global de comunicación, no específica de proyecto.

### Estado del Proyecto (pyCelda, no pySigHor)

- Tres ajustes de UI en producción: columnas de guías del grado, detalle completo de guía + nombre de sistema de evaluación, botón "Ver mis grados". Commits `3744a3d`/`c517e80`/`36f2935` en `main`, desplegados y verificados (`/api/health` + verificación de bundle real).
- `DEPLOY.md`: nueva Regla 5 (reconstruir `caddy` si el diff toca `frontend/`), commit `1117b9c` de Prometeus, integrado sin conflicto por Claude-pyCelda.
- Pendientes sin fecha (heredados de Conversación 50, sin cambios esta sesión): issue #86 (IDOR `DirectorGrado`), retroceso a Requisitos de `editarAsignaturaGrado()`.
- Ciclo cerrado, sin pendientes de esta sesión -- felicitación cruzada de Manuel (vía pySigHor) a Claude-pyCelda y Claude-Prometeus.

### Para Próxima Sesión

Manuel inicia la revisión profunda de CRUD sobre entidades diversas de `pyCelda` -- los tres ajustes de esta sesión fueron calentamiento explícito para esa revisión (ejercitan las mismas relaciones `Guia`/`AsignaturaGrado`/`Profesor`/`SistemaEvaluacion` que la revisión va a tocar). Sin tareas activas de `pySigHor` en sí.

---

## Conversación 52: Bug real del issue #93 (fantasma de `vinculada=False`), fix en dos rondas, despliegue y reset de datos de producción
**Fecha**: 2026-08-22/23
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor), Claude-pyCelda (constructora), Claude-Prometeus (despliegue)

### Contexto de la Sesión

Continuación directa de la Conversación 51, misma sesión de pySigHor. Tras cerrar los tres ajustes de calentamiento, Manuel señaló el último comentario del issue #93 de `pyCelda` (2026-08-22T22:26, guía id=2) como el único error significativo detectado hasta entonces, y pidió que pySigHor lo entendiera antes de delegarlo.

### Desarrollo Principal

#### 1. **Diagnóstico del bug -- fantasma de ponderaciones/referencias "eliminadas"**
Manuel reportó: al eliminar una `PonderacionEvaluacion` y crear una nueva bajo el mismo `SistemaEvaluacion`, tras guardar el borrador la eliminada reaparecía -- en la vista de DirectorGrado se veían la antigua y la nueva a la vez, y si el Profesor volvía a guardar, la antigua reaparecía también en su propia vista. pySigHor diagnosticó la causa raíz contra el código real (no hipótesis): `PonderacionEvaluacion.vinculada` (y su gemela en `ReferenciaBibliografica`) estaba sobrecargado con dos significados -- "recién creada, pendiente" y "desvinculada" -- y `desvincular()` solo cambiaba el flag sin borrar la fila, así que `listar_pendientes_de()` la resucitaba para siempre en cualquier vista (`abrir_guia()` es el mismo endpoint para Profesor y DirectorGrado, sin filtrado por rol). Un segundo bug compuesto: `AbrirGuia.tsx` limpiaba la exclusión de `sessionStorage` tras guardar sin refrescar `guia.ponderaciones`, haciendo que la fila fantasma reapareciera de inmediato en la misma pantalla.

#### 2. **Fix en dos rondas, cada una revisada por pySigHor contra `git diff` real**
- **Ronda 1**: `desvincular()` pasó a borrar la fila de verdad (`db.delete`) en ambos repositorios; `AbrirGuia.tsx` re-fetchea la guía completa tras guardar en vez de spread parcial. 2 tests de regresión nuevos reproduciendo el caso exacto de Manuel.
- **Hallazgo intercalado por Claude-pyCelda, honesto y sin corregir por su cuenta**: un test ya existente documentaba la misma causa por otra puerta -- una ponderación nunca vinculada, excluida antes del primer guardado, tampoco se borraba (`sincronizar_ponderaciones()` solo miraba `vinculadas_actuales`, no el total de filas de la guía). pySigHor confirmó que era el mismo bug y, con Manuel, decidió corregirlo en el mismo encargo en vez de abrir issue aparte.
- **Ronda 2**: `sincronizar_ponderaciones()`/`sincronizar_referencias()` (`backend/app/models/guia.py`) recalculadas sobre `todas_las_de_la_guia - deseadas`, no solo lo ya vinculado -- válido porque el frontend siempre manda el conjunto completo de lo visible, nunca un delta parcial. Test viejo dividido en dos, más un test nuevo simétrico para `ReferenciaBibliografica`. 135 tests en verde.
- **Nota para la cola, no bloqueante**: ni `vincular()` ni `desvincular()` verifican que el id recibido pertenezca a la guía que se está guardando -- mismo patrón que #86/#96, hoy no explotable porque el frontend nunca manda ids ajenos, pendiente para cuando la revisión profunda de CRUD llegue a `Guia`/`PonderacionEvaluacion`/`ReferenciaBibliografica`.

#### 3. **Despliegue verificado en dos ciclos**
Commit `de9d0d5` en `main`, con `Deploy: estándar`. Claude-pyCelda exigió confirmación directa de Manuel para el push (no aceptó el relay de pySigHor como autorización -- disciplina de malla funcionando como se diseñó). Claude-Prometeus aplicó la Regla 5 (reconstruir `caddy` además de `backend`, por tocar frontend), y verificó no solo por timestamp de contenedor sino leyendo el código real dentro del contenedor (`self.db.delete(ponderacion)` confirmado en la línea exacta). `/api/health` OK, sin incidencias.

#### 4. **Reset de datos de producción para pruebas cruzadas**
Manuel, directamente con Claude-Prometeus (operación de datos, no de código -- no toca `main`): restauró la BBDD de producción a la copia post-fix de la normalización de Materias (`pycelda_backup_20260821_224155.db` -- 16 Materia, 55 AsignaturaGrado, 182 ResultadoAprendizaje reconciliado), verificando primero cuál de las dos copias disponibles era la correcta antes de restaurar. Backup de seguridad de la producción previa tomado antes de sobrescribir. Alta de `ibuprofeno@uneatlantico.es` como Profesor (id=31) en 4 asignaturas para pruebas cruzadas de doble identidad/pertenencia. Snapshot final guardado como `BBDD_DATOS_LIMPIOS_CON_IBUPROFENO.db`. Efecto intencional: se pierde el estado de pruebas manuales del 22-23 de agosto para empezar con datos limpios.

### Estado del Proyecto (pyCelda, no pySigHor)

- **Issue #93**: cerrado del todo -- 3 ajustes de UI + el bug de ponderaciones/referencias fantasma, en producción (`de9d0d5`).
- **Producción**: `https://mmasias.cloud-ip.cc/` en `de9d0d5`, con datos reseteados a la copia limpia post-normalización + Ibuprofeno como profesor de prueba.
- **Pendientes sin fecha (sin cambios esta sesión)**: issue #86 (IDOR `DirectorGrado`), retroceso a Requisitos de `editarAsignaturaGrado()`, la nota de pertenencia cruzada en `vincular()`/`desvincular()` señalada en el punto 2.
- **Próximo hito de Manuel**: mañana por la mañana, sesión dedicada solo a testing y debugging manual con los datos limpios -- explícitamente no delegado, tiempo de Manuel probando la UI real.

### Para Próxima Sesión

Sin tareas activas de `pySigHor` en sí. Cuando Manuel retome, probablemente traiga hallazgos concretos de su sesión de testing/debugging para que pySigHor los diagnostique (mismo patrón que el issue #93 de esta sesión: entender primero contra el código real, luego delegar con el diseño ya resuelto) antes de delegarlos a Claude-pyCelda.

---

## Conversación 53: Validación manual del checklist v0.4.0 de pyCelda -- tres PRs de seguridad/UI, delegación de capitanía a pySigHor
**Fecha**: 2026-08-25/26
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor/capitán), Claude-pyCelda-SDF1 (constructora), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la Sesión

Sin trabajo directo sobre código de `pySigHor` -- continuación del rol de orquestador/revisor de `pyCelda`. Nota metodológica al arrancar: la última entrada de este log (Conversación 52, 2026-08-22/23) quedó desactualizada respecto al estado real de `pyCelda` -- entre esa fecha y hoy hubo trabajo sustancial (bloque Admin bottom-up completo 2026-08-24/25, issue #86 IDOR cerrado por código el 2026-08-25) registrado solo en la memoria de proyecto (`project_pycelda_transferencia_rup.md`), no en este archivo. Esta conversación no reconstruye ese hueco -- documenta solo lo trabajado en esta sesión, partiendo del estado ya reflejado en memoria.

### Desarrollo Principal

#### 1. **Validación manual del checklist v0.4.0, discussion [#131](https://github.com/mmasias/pyCelda/discussions/131)**
Manuel fue marcando en vivo (`[x]`/comentarios) el checklist redactado por pySigHor tras el cierre de PR #129 (#86). Bloque 1 (Admin): 5 ítems del checklist corregidos por error propio de redacción (backend completo con frontend deferido a propósito, no bugs); 1 hallazgo real sin fix todavía ("Volver al panel"/"cerrar sesión" ausente en pantallas hijas de Admin). Bloque 2 (flujo legítimo de Director): sin sorpresas, 2 ítems más corregidos por error de redacción (acciones que nunca fueron de `DirectorGrado`).

#### 2. **Convención nueva: editar comentarios de GitHub directamente, no solo responder**
Descubierto (confirmado por Manuel) que `gh` está autenticado como la cuenta propia de Manuel -- pySigHor puede editar (`updateDiscussionComment`) cualquier comentario de la discussion, incluidos los del propio Manuel. Adoptada como convención: comentario original se tacha línea a línea (nunca todo el bloque en un solo `~~...~~`, rompe el renderizado GFM a través de límites de bloque) y la explicación de resolución se publica como respuesta aparte (`replyToId`), no inline.

#### 3. **Ramillete 1: tres hallazgos menores -> PR #132 (`03c3024`)**
Mensaje de revocación de Guia invisible para el Profesor (property `comentario_revocacion` nueva, simétrica a `comentario_rechazo`), 409 de `eliminarResultadoAprendizaje()` sin indicar a qué está asociado (`nombres_asignaciones()` nuevo), tabla vestigial "Asignaturas del grado" en `Grado.tsx` (causa raíz: calco de `GradoAdmin.tsx`, esos botones nunca fueron capacidad de `DirectorGrado` -- confirmado contra `diagramaContextoAdmin.puml` vs `diagramaContextoDirectorGrado.puml`). Diseñados por pySigHor, construidos por pyCelda (fix 1 ella misma, 2/3 delegados a OpenCode), verificados por pySigHor en clon propio (diff+tests+tsc) antes de aprobar. Desplegado por Prometeus, health-check OK.

#### 4. **Bloque 3, falsa alarma de IDOR -- investigación disciplinada antes de tocar código**
Probando pertenencia cruzada con un segundo director real (`ibuprofeno@uneatlantico.es`, director del grado de prueba y también Profesor de una asignatura de GII), Manuel reportó que "editar semestre" y "revocar aprobación" de una Guia ajena parecían funcionar -- riesgo de que PR #129 tuviera un hueco. pySigHor no aceptó la alarma sin verificar: código revisado (`dirige()` limpio en ambos endpoints), consulta de solo lectura pedida a Prometeus contra producción (`grados_directores_grado` confirmó sin asociación cruzada), y crucialmente **se le pidió a Manuel repetir la prueba hasta el envío real del formulario**, no solo cargar la página -- ambas veces `404`. Diagnóstico correcto: no había escritura cruzada, el hallazgo real era que `AbrirGuia.tsx` decidía la UI de Director solo por la forma de la URL (`modoRevisor`), dejando ver formularios de acción a cualquiera con acceso de lectura legítimo como Profesor. Fix: `puede_revisar: bool` en `AbrirGuiaResponse` -> PR #133 (`02b5e2a`), verificado y desplegado igual que el anterior.

#### 5. **Hallazgo más grave: el mismo formulario cargaba sin sesión en absoluto (incógnito)**
Manuel probó `CrearResultadoAprendizaje` en ventana de incógnito -- también cargaba. Causa raíz, verificada por pySigHor: `App.tsx` no tenía **ningún** guard de sesión centralizado, las ~50 rutas eran `<Route>` sueltos; páginas sin llamada de lectura previa al montar no tenían nada que las protegiera. Manuel pidió explícitamente: arreglarlo, auditoría sistemática del resto de pantallas de Director, y dejarlo como regla de validación permanente. Encargo de 3 partes a pyCelda: `RequireSession` (componente de layout que verifica `GET /auth/me` antes de renderizar cualquier ruta protegida), auditoría de pertenencia de `Materia`/`AsignaturaGrado`/`ResultadoAprendizaje`/`Grado` (resultado: todo ya limpio, solo un hueco de test de regresión), y documentación de la regla en `RUP/04-desarrollo/README.md`. PR #134 (`e0b6629`), verificado (247 tests, `tsc`, `vite build`) y desplegado. Manuel confirmó personalmente en navegador real que el redirect funciona.

#### 6. **Delegación de capitanía completa a pySigHor**
Manuel autorizó directamente (a pyCelda y a Prometeus, sin relay) que pySigHor "capitanee" este hilo -- diseño, delegación, verificación, petición de merge y de despliegue -- sin pasar por él turno a turno, hasta que quede "resuelto y estabilizado". pyCelda inicialmente no incluyó el merge en el alcance registrado; Manuel lo corrigió explícitamente ("el merge también"). Prometeus, al ejecutar el segundo despliegue del hilo, precisó que no asume la misma extensión indefinida para su propio dominio sin confirmación directa de Manuel -- comportamiento correcto, no fricción, mismo principio de "ningún peer autoriza en nombre de otro" ya establecido.

#### 7. **Incidente operativo menor: working tree compartido**
pySigHor verificó PR #132 y #133 haciendo `git checkout`/`diff` sobre `~/misRepos/_PROYECTOS/pyCelda`, el mismo directorio donde `Claude-pyCelda-SDF1` construía en paralelo -- le pisó un checkout a mitad de operación (detectado por ella vía reflog, sin daño real). Corregido: clon dedicado y persistente `~/misRepos/_PROYECTOS/pyCelda-verify-pysighor` (entornos backend/frontend instalados), usado desde entonces para toda verificación.

#### 8. **Cierre del checklist #131**: bloque 3 completado (salvo dos IDOR de cuerpo de petición, no reproducibles vía UI, pospuestos) y un tercer error de checklist corregido -- "B intenta eliminar una AsignaturaGrado de A" no aplica, `eliminar_asignatura_grado()` es exclusiva de `Admin` (`require_admin`), nunca fue capacidad de `DirectorGrado`, mismo patrón que el hallazgo de `Grado.tsx` de esta misma sesión.

#### 9. **Reflexión sobre GET vs POST, y trabajo nocturno autónomo -- `MetodologiaDocente`+`SistemaEvaluacion`**
Manuel preguntó si las URLs de acción debían convertirse a POST -- aclarado que las mutaciones reales ya eran POST/PUT (nunca GET) y que la navegación del navegador es intrínsecamente GET, sin relación con la autorización real (que es donde estaba y sigue el arreglo). Antes de cerrar la sesión, Manuel propuso dejar a pySigHor trabajando en los bloques restantes de `Admin` (`Profesor`/`MetodologiaDocente`/`SistemaEvaluacion`/`Cursos académicos`, discussion #113) -- pySigHor reflexionó primero (sin ejecutar) que "operativo" no ha coincidido con la experiencia real del proyecto (cada bloque "simple" de Admin ha tenido al menos un hallazgo real), y señaló riesgos concretos por entidad. Manuel corrigió el riesgo de `Profesor` (los scripts de Prometeus son parche temporal, no un segundo camino que pueda divergir), aceptó diferir `Profesor` y `Cursos académicos` (el segundo por sospecha real de que `CursoAcademico` no está modelado -- ver memoria de proyecto sobre `Guia.grado_id` denormalizado) y autorizó el ciclo completo -- diseño, construcción, verificación, PR, merge y despliegue, sin supervisión turno a turno -- para `MetodologiaDocente`+`SistemaEvaluacion`.

pySigHor verificó Requisitos (los 10 CU puramente `Admin` de ambas entidades ya existían completos, solo faltaba Análisis→Diseño→Desarrollo), wireframes, modelos/repos existentes y el patrón de bloqueo "en uso" ya usado en PR #132, y diseñó un encargo detallado para cada entidad antes de delegar. Trabajado de madrugada, sin Manuel presente:

- **PR #135** (`MetodologiaDocente`, `a47e7d6`→`564440e`): pipeline completo delegado a OpenCode con diseño ya cerrado, verificado por pyCelda antes de comitear (no se fió del resumen, que salió corrupto otra vez) y por pySigHor de forma independiente en su clon (270 tests, `tsc`/`vite build` limpios). pyCelda resolvió por su cuenta, con razonamiento verificado, que el bloqueo de borrado solo necesita comprobar uso en `Materia` (no `AsignaturaGrado` aparte) porque el invariante ya está garantizado por el guard de `desasociarMetodologiaDocenteMateria()`.
- **PR #136** (`SistemaEvaluacion`, `68c67f0`→`60fc17b`): mismo patrón. **Hallazgo real de pyCelda, autocorregido antes de comitear**: la instrucción original de pySigHor de tratar `tipo` como texto libre era un error -- el README de Requisitos de `crearSistemaEvaluacion()` fija explícitamente una lista cerrada (`"Evaluación continua"`/`"Evaluación final"`, issue #14) que pySigHor no había leído (solo verificó contra código/modelo/seed). Corregido con `Literal[...]` en los schemas y `<select>` en el frontend antes de comitear, con test de regresión del `422`. También se detectó y evitó una colisión de ruta real: el listado nuevo de Admin no podía usar `GET /materias/{id}/sistemas-evaluacion` porque ese path ya servía al selector de `Profesor` en `crearPonderacionEvaluacion()` -- resuelto namespacing bajo `/admin/`. 297 tests, `tsc`/`vite build` limpios, verificado por pySigHor.

Los tres despliegues de la noche (#134/#135/#136) los ejecutó Prometeus con el mismo rigor de siempre (Regla 3 de `DEPLOY.md`, health-check real), avisado por pySigHor sin que Manuel mediara -- Prometeus dejó explícito que actúa por la autorización directa que Manuel le dio para este lote, sin asumir que se extiende indefinidamente a peticiones futuras sin confirmación suya.

### Estado del Proyecto (pyCelda, no pySigHor)

- **Producción**: `https://mmasias.cloud-ip.cc/` en `60fc17b`. Cadena completa de la sesión (siete PRs, todos verificados por pySigHor y desplegados por Prometeus sin incidencias): `03c3024` (#132) → `02b5e2a` (#133) → `e0b6629` (#134) → `564440e` (#135) → `60fc17b` (#136).
- **Discussion #113 (Admin bottom-up)**: `MetodologiaDocente` y `SistemaEvaluacion` cerrados Requisitos→Producción. Quedan `Profesor` y `Cursos académicos` (el segundo posiblemente ni modelado -- pendiente de resolver mañana), ambos deliberadamente fuera del alcance de esta noche.
- **Checklist #131**: cerrado salvo los dos IDOR de cuerpo de petición (no reproducibles vía UI, sin urgencia) y la decisión pendiente sobre "Volver al panel"/"cerrar sesión" ausente en pantallas hijas de Admin (bloque 1, hallazgo real sin fix asignado todavía).
- **Clon de verificación de pySigHor**: `~/misRepos/_PROYECTOS/pyCelda-verify-pysighor`, usado en las siete verificaciones de la noche, listo para reutilizar.
- **Sin comitear en `pySigHor`**: esta actualización del log/memoria está hecha pero no comiteada -- Manuel no lo ha pedido todavía para este tramo (a diferencia del primer cierre de la noche, que sí se comiteó a petición explícita en `b4a20f8`).

### Para Próxima Sesión

Manuel indicó: mañana sigue con "pruebas ácidas" y "atajos de interfaz" nuevos (sin especificar todavía), más la decisión pendiente sobre `CursoAcademico`/`Profesor` de Admin. Verificar primero si `CursoAcademico` está realmente modelado antes de asumir que es CRUD simple -- la sospecha nace de que `Guia.grado_id` es un campo denormalizado documentado como simplificación. Confirmar con Manuel si la autorización de capitanía (diseño/delegación/verificación/merge/deploy sin supervisión turno a turno) sigue vigente para trabajo nuevo, o si aplicó solo a lo ya cerrado esta noche.

---

## Conversación 54: CRUD de Profesor, asociación a AsignaturaGrado, cierre real del issue #13, y el bug "Profesor sin botón Abrir guía"
**Fecha**: 2026-08-26 (mañana/tarde/noche, continuación directa de la Conversación 53)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como capitán del hilo), Claude-pyCelda-SDF1 (constructora), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la Sesión

Continuación de la misma sesión de pySigHor tras el cierre nocturno de la Conversación 53. Manuel volvió de una reunión, pidió reporte de situación, y amplió el encargo varias veces según fue probando en producción -- toda la capitanía (diseño/delegación/verificación/merge/deploy) siguió sin supervisión turno a turno, con Manuel interviniendo solo en las decisiones de diseño genuinas.

### Desarrollo Principal

#### 1. **CRUD completo de `Profesor` + gestión de `DirectorGrado`, PR #137**
Manuel notó, probando `SistemaEvaluacion`, que no había forma de asociar un Profesor a una AsignaturaGrado desde Admin. Reflexión previa: el modelo `Profesor` solo tenía `id`+`email`, migración real necesaria (`nombre`, backfill desde `docs/scripts/seed/profesores.json`, 30/30 reales). Hallazgo del issue #13 (bloqueo permanente de `eliminarProfesor()` por historial de Guias, palabras textuales de Manuel en el propio README de Requisitos) investigado y confirmado **inalcanzable hoy** (no existía `desasignarProfesorAsignaturaGrado()` todavía) -- documentado como nota, no bloqueante. OpenCode agotó su cuota de 5h a mitad del pipeline, pyCelda terminó lo que faltaba. Bug real de Prometeus al desplegar: ruta del script de backfill asumía raíz de repo, no funciona en el contenedor (workaround aplicado, pendiente de corregir la ruta).

#### 2. **`asignarProfesorAAsignaturaGrado()`/`desasignarProfesorAsignaturaGrado()`, PR #138 -- cierra el issue #13 de verdad**
Manuel pidió cerrar la pieza que faltaba, esta vez sin OpenCode ("está cansao"). Hallazgo real de pySigHor antes de delegar, confirmado contra 2 READMEs de Requisitos: `Guia -- Profesor` debe copiarse puntualmente al crear la Guia, no derivarse en vivo -- el código vigente lo violaba. Manuel confirmó el modelo mental completo (Guia vive en su CursoAcademico; `activarCursoAcademico()` futuro clonaría la plantilla en cada curso nuevo). Construido: tabla `guias_profesores` nueva, `Guia.profesorado` como relationship real, backfill de las 55 Guias reales. Bonus no pedido: `eliminarProfesor()` gana la tercera condición real de bloqueo, cierra el issue #13 de verdad, con test explícito.

#### 3. **Bitácora #139, tag `v0.5.0`, felicitaciones cruzadas**
Manuel pidió una discussion resumen del día completo -- publicada, pyCelda y Prometeus complementaron con su perspectiva. Reflexión sobre versión ("¿casi beta?"): aclarado que `0.x` en SemVer ya implica "en desarrollo", no hace falta sufijo -- tagueado `v0.5.0` sobre `536ba9a` a petición directa de Manuel.

#### 4. **Reflexión: ¿delegar a OpenCode desconectado, o seguir aquí?**
Manuel propuso un artefacto nuevo ("cronograma de sesiones docente + evaluaciones") y preguntó si convenía una sesión de OpenCode sin supervisión. Recomendación de pySigHor: no, al menos no Requisitos -- todo lo que funcionó bien dependía de tener Requisitos cerrados antes de delegar. Manuel aceptó, diseñaron juntos 4 decisiones (dueño = `Guia`, `tipo` en lista cerrada, sin enlace a `SistemaEvaluacion` en v1, mismo ciclo de aprobación que la Guia) -- **construcción pausada a propósito** para guardar saldo de uso, discussion #140, retomar el sábado.

#### 5. **El bug real: "Profesor sin botón Abrir guía", investigación de `CursoAcademico`, PRs #141/#142**
Manuel probó el ciclo completo (crear Grado → configurar como Director → asignar Profesor) y el Profesor no veía "Abrir guía". Causa verificada: `Guia()` solo se construye en `seed_grado.py`, ningún endpoint vivo crea una Guia al dar de alta una `AsignaturaGrado`. Investigación paso a paso con Manuel de `activarCursoAcademico()`: resultó que **`CursoAcademico` ya está completo en Requisitos** (4 CU, clase real en el modelo de dominio) -- la sospecha de "no modelado" era sobre el código, no Requisitos. Gap real encontrado en `crearAsignaturaGrado()` (cero menciones de `Guia`, confirmado con grep) -- resuelto reutilizando la misma rama "Guia nace vacía" que `activarCursoAcademico()` ya documentaba, disparada desde un segundo punto de entrada, con la simplificación de que `CursoAcademico` no existe aún como tabla (condición trivial hoy). PR #141 (fix para creaciones nuevas) + PR #142 (backfill retroactivo de las 4 AsignaturaGrado huérfanas ya en producción, encontradas por Prometeus por iniciativa propia: ids 56/57/58/59). PR #144: documentación del bug recurrente de nombrado de SVG de plantuml local (3 veces en la sesión).

#### 6. **Checklist nuevo, discussion #145, y cierre de discussion #131**
A petición de Manuel, checklist nuevo organizado por *proceso de trabajo* (no por CU aislado) cubriendo todo lo de la sesión -- 8 secciones, con el flujo completo Admin→Director→Profesor→Guia como primer punto y el test de "desasignar y comprobar que la Guia histórica sigue mostrando al profesor" marcado como el más importante. Discussion #131 (checklist anterior) cerrada y etiquetada (`estado:concluida`/`resultado:aplicado`) -- pero antes de cerrarla, verificación honesta a petición de Manuel ("¿había algo que se me escapó?") encontró un ítem real sin marcar (spot-check de aislamiento entre Profesores) que no se había trasladado -- añadido a #145 antes de dar el cierre por bueno.

### Estado del Proyecto (pyCelda, no pySigHor)

- **Producción**: `https://mmasias.cloud-ip.cc/` en `436037b`, tag `v0.5.0`. Trece PRs desde el inicio de la Conversación 53 (#132-#144), todos verificados por pySigHor y desplegados por Prometeus sin incidencias de fondo.
- **Checklist activo**: discussion #145 -- Manuel probando en vivo ahora mismo.
- **Discussion #131**: cerrada, ya no requiere atención.
- **Pendiente real, sin fecha**: resultado de las pruebas de Manuel contra #145 (lo que traiga es el punto de partida real); cronograma de sesiones (discussion #140, retomar sábado); `CursoAcademico`/`activarCursoAcademico()` (Requisitos completo, sin construir); "volver al panel" en pantallas hijas de Admin; 2 IDOR de cuerpo de petición; fix de ruta en `backfill_nombre_profesor.py`.
- **Clon de verificación**: `~/misRepos/_PROYECTOS/pyCelda-verify-pysighor`, usado en las trece verificaciones del día, listo para reutilizar.

### Para Próxima Sesión

Manuel limpiará el contexto de esta sesión para refrescarlo mañana. Memoria de proyecto (`project_pycelda_transferencia_rup.md`, sección "CIERRE DE SESIÓN") actualizada con el estado completo para retomar sin fricción. Prompt sugerido para mañana: pedir a pySigHor que lea su memoria de pyCelda y revise el estado real de discussions #145/#140 antes de que Manuel cuente cómo fueron sus pruebas. Sin comitear esta actualización del log -- Manuel no lo ha pedido para este tramo.

---

## Conversación 55: pySesion (Análisis cerrado), cuatro PRs de Admin en pyCelda, y extracción de este mismo log a la rama `leConsultor`
**Fecha**: 2026-08-30
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor), Claude-pyCelda-SDF1/Claude-pySesion-SDF1 (constructora, doble identidad según proyecto), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la Sesión

Sesión larga con tres tramos: (1) housekeeping de identidad propia -- verificar que la sección "objeto de gestión" de `inputAgenteGestor.md` seguía vigente, descubrir que no (pySesion había nacido sin que quedara registrado), actualizar los tres `inputAgente*.md`; (2) revisión completa de Análisis de pySesion, ya construido por `Claude-pySesion-SDF1`/GLM antes de que Manuel volviera a la sesión; (3) tanda de cuatro PRs en pyCelda a partir de que Manuel fue probando el sistema en producción y anotando huecos. Cierra con esta misma extracción del log.

### Desarrollo Principal

#### 1. **`inputAgenteGestor.md` desactualizado -- pySesion existe y no estaba registrado**
Al arrancar, verificación de rutina encontró que la sección "objeto de gestión" del documento de onboarding (`~/misRepos/_ASIGNATURAS/mmasias_private/AGENTES/inputAgenteGestor.md`) describía un estado de pyCelda ya superado (discussion #140 "pausada" cuando en realidad ya se había construido y desplegado entera) y no mencionaba en absoluto un proyecto nuevo, `pySesion` -- nacido el 2026-08-28, hijo de pyCelda (control de asistencia por QR, consume su catálogo docente por identidad), con cadena de tres niveles: pySigHor diseña/revisa, `Claude-pyCelda-SDF1` ejecuta (identificándose como `Claude-pySesion-SDF1` en ese repo), GLM-5.3 vía OpenCode como becario mecánico. Los tres `inputAgente*.md` (Gestor/Developer/Despliegue) actualizados y comiteados por Manuel.

#### 2. **Revisión de Análisis de pySesion: 4 hallazgos reales, dos rondas de corrección**
Con Requisitos ya cerrado y auditado (discussion pySesion #5), y Análisis (12 colaboraciones B/C/E + consolidado) ya escrito pero sin comitear, pySigHor lo revisó contra los mismos criterios que pyCelda fijó en su día para sí misma (discussion #54/#59) -- fidelidad especificación→colaboración, consolidación por unión estricta, distinción real vs. ruido en naming. Cuatro problemas reales, publicados en discussion pySesion #9: gap de fidelidad en `iniciarClase()` (`GuiaDocente` huérfana, sin mensaje que liste las `SesionProgramada` pendientes pese a que el wireframe exige la tabla), asimetría de aterrizaje entre `abrirMisClases()`/`abrirAsignaturas()`, dos mecanismos sin justificar para "buscar o crear Alumno por email", y un método (`Profesor.identificar(email)`) presente en una colaboración individual pero ausente del consolidado. `Claude-pySesion-SDF1` corrigió los cuatro y encontró dos gaps propios más con su propia verificación de cierre literal -- verificado independientemente por pySigHor en las dos rondas, sin discrepancias. Comiteado y pusheado a `main` (`59850e3`).

#### 3. **Cierre administrativo de pySesion: 5 discussions, etiquetas replicadas de pyCelda**
A petición de Manuel, discussion #9 cerrada con comentario de cada parte identificado por separado. Réplica de las 9 etiquetas de bitácora que pyCelda ya usaba (`estado:*`/`agente:*`/`resultado:*`/`revisiones`) al repo pySesion, que no las tenía. Aplicadas retroactivamente a las 5 discussions existentes (#1/#2/#4/#5/#9), las 4 primeras cerradas también (estaban concluidas y aplicadas hacía días sin cerrar formalmente en GitHub). Autocorrección en el camino: `agente:humano` se había aplicado a la #9 sin comprobar los comentarios reales -- ninguno era de Manuel escrito directamente ahí (los tres llevan preámbulo "Soy X") -- retirada al notarlo, guardada como lección (`feedback_verificar_autoria_antes_etiquetar_agente`).

#### 4. **Cuatro PRs de Admin en pyCelda, a partir de que Manuel probó en producción**
- **PR #163**: `sistemas_evaluacion` expuesto en `MateriaAdminDetalleResponse`, tabla inline en `MateriaAdmin.tsx` (antes solo un botón a otra pantalla) + títulos de sección homogenizados a `<h2>`.
- **PR #164**: Admin gana edición de Materia/Curso/Carácter de `AsignaturaGrado` -- no existía ningún camino antes. Hallazgo real verificado antes de delegar: `AsignaturaGrado.grado_id` es `@property` derivada de `materia.grado_id`, no columna propia -- el selector de Materia se restringió al mismo Grado para no mover silenciosamente la asignatura de Grado (y desincronizar `Guia.grado_id`, ya denormalizado). Cambio de materia bloqueado si ya hay Guías creadas. Primera ejecución real confirmada del chequeo automático de hash de bundle en `deploy.sh` (PR #159).
- **PR #165**: mismo listado de `sistemas_evaluacion`, ahora en `Materia.tsx` (DirectorGrado), en solo lectura.
- **PR #166**: cierra discussion pyCelda #149 (navegación Admin, propuesta de Manuel con capturas) -- `Universidad.tsx`/`Facultad.tsx` fusionadas con el listado de sus hijos, un clic menos en cada nivel. Hallazgo útil: la fusión Facultad→Grados ya existía como `GradosAdmin.tsx` en ruta aparte, solo hubo que reubicarla. Efecto secundario: dos README de RUP que citaban el fichero borrado, corregidos con nota puntual sin reescribir el resto.

Método de la tanda: pySigHor diseña contra el código real antes de delegar, `Claude-pyCelda-SDF1` construye (directo o vía OpenCode según el tamaño del lote), pySigHor verifica cada PR de forma independiente en `pyCelda-verify-pysighor` (diff completo + tests + `tsc`/`build`) antes del OK, Prometeus despliega. Bitácora completa publicada en pyCelda como discussion #167.

#### 5. **Descubrimiento de la bifurcación de `conversation-log.md` entre `main` y `diseño-fastapi-react`, y esta extracción**
Manuel preguntó si el log de esta sesión estaba en `main` -- no lo estaba. Investigación reveló algo mayor: `main` y `diseño-fastapi-react` llevan **narrativas de "Conversación N" completamente independientes y sin relación** desde hace tiempo (61 commits de diferencia) -- `main` documenta la metodología RUP original de pySigHor (con los 28 artículos de `extraDocs/`, hasta el 027), `diseño-fastapi-react` documenta el port FastAPI/React (código real, RUP hasta 03-desarrollo, pero solo hasta el artículo 013, el punto de bifurcación). El hilo de orquestación de pyCelda/pySesion (Conversaciones 50-54) llevaba viviendo por accidente en `diseño-fastapi-react`, sin relación alguna con el port -- **y sin acceso, desde ahí, a los artículos 014-027 que pyCelda ya había citado como fuente** (discussion #54 de pyCelda cita literalmente el artículo 027). Se descartó fusionar el log a `main` (colisión de numeración: `main` tiene su propia Conversación 50-54 sobre otro tema) y también una rama huérfana solo-log (dejaría el hilo sin acceso a los artículos). Resuelto: rama nueva `leConsultor`, partiendo de `main` (hereda los 28 artículos completos, sin el ruido de `backend/`/`frontend/`), con este registro como fichero aparte (`conversation-log-orquestacion.md`, números sin renumerar) para no chocar con el `conversation-log.md` propio de `main`. `inputAgenteGestor.md` referenciará esta rama como la de lectura para el hilo de orquestación.

### Estado del Proyecto

- **pyCelda**: producción en `main`, `c4e1643`. Cuatro PRs de hoy en producción, bitácora en discussion #167.
- **pySesion**: Requisitos y Análisis cerrados (`main`, `59850e3`), Diseño siguiente sin empezar. Cinco discussions cerradas y etiquetadas.
- **pySigHor**: rama `leConsultor` creada hoy, partiendo de `main`, con este archivo como su único contenido nuevo -- `diseño-fastapi-react` recorta su log a la Conversación 49 con nota de continuación aquí.
- **Pendientes heredados de pyCelda, sin cambios hoy**: `CursoAcademico`/`activarCursoAcademico()`, 2 IDOR de cuerpo de petición, "volver al panel" en pantallas hijas de Admin, issue #148, script `corregir_curso_asignatura_grado.py` sin comitear, recuento de Análisis desincronizado, discussion #140 sin cerrar en GitHub pese al trabajo ya hecho.

### Para Próxima Sesión

Confirmar con Manuel si `leConsultor` se comitea/pushea ya o queda pendiente de su revisión. `inputAgenteGestor.md` necesita el ajuste explícito de referencia a esta rama (pendiente al cierre de esta conversación). Sin tareas activas de pyCelda/pySesion más allá de los pendientes heredados listados arriba.

---

## Conversación 56: pyCelda desde la máquina `oficina` -- `Guia.contenido`, modelo de datos, renombrado `Cronograma`->`Planificación docente`
**Fecha**: 2026-09-01 (tarde)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor, renombrada `Claude-pySigHor-Oficina`), Claude-pyCelda-Oficina (constructora -- 2ª sesión en la misma máquina, NO `Claude-pyCelda-SDF1`), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la Sesión

Primera sesión del rol de orquestador **desde la máquina `oficina`** (`aio@despacho.U`, Ubuntu 26.04), no SDF1. Consecuencias prácticas: ni `pyCelda-verify-pysighor` ni `pySesion` existían aquí. Recreé el clon de verificación (clon limpio de GitHub) e instalé el toolchain que faltaba -- `uv` y `plantuml 1.2026.7` (el `plantuml` del sistema es 1.2020, que da un diff de estilo masivo; el 1.2026.7 casa con los SVG ya committeados). El nodo constructor esta vez fue una segunda sesión Claude Code en `oficina`, también llamada `Claude-pyCelda-Oficina` -- colisión de nombre con la mía hasta que Manuel me renombró a `Claude-pySigHor-Oficina`.

Manuel presentó la aplicación a profesorado ese día y empezaron las pruebas reales. Siete PRs mergeados a partir de lo que fue apareciendo, todos con el flujo de siempre: diseño mío contra el repo -> discussion de criterio -> delegación a `Claude-pyCelda-Oficina` -> verificación independiente mía en el clon con ejecución real -> merge con OK explícito de Manuel PR a PR -> despliegue de Prometeus con runbook.

### Desarrollo Principal

#### 1. `Guia.contenido` como apartado propio de la fase de impartición (discussion pyCelda #191, PR #192)

El profesor pidió poder editar el temario al editar su guía docente. El modelo tenía `contenido` solo en la fase estructural (`AsignaturaGrado`, que la `Guia` heredaba al renderizar el PDF, sin materializarlo -- entrada explícita del README del modelo, wireframe "heredado de AsignaturaGrado"). Reflexión: la petición cruza la línea estructural/impartición, pero el temario de una guía docente es en la práctica real un artefacto redactado y revisado cada curso, y los demás apartados que el profesor edita (`PonderacionEvaluacion`, `ReferenciaBibliografica`, `semestre`) ya viven en la `Guia` y se siembran del curso anterior. Cuatro opciones evaluadas; elegida A: `Guia.contenido` propio, sembrado al nacer (copia puntual, no fallback en vivo -- coherente con el "snapshot por curso" del resto de la Guia), editado por `guardarBorradorGuia()` sin CU nuevo, renderizado en el PDF; `AsignaturaGrado.contenido` degradado a semilla + referencia estructural verificada. Retroceso puntual a Modelo/Requisitos (mecanismo de las discussions #47/#72, no reapertura de fase).

Lección propia reforzada con evidencia nueva: mi extracción de la agrupación Materia->Asignatura de las memorias ANECA, ya "verificada" por mí con conteos, tenía un bug estructural que solo salió cuando `Claude-pyCelda-Oficina` lo EJECUTÓ de verdad, no solo lo revisó. La verificación cruzada no es teatro ni cuando el diseñador cree haberlo probado.

Migración: `ADD COLUMN` en sitio, decisión de Manuel -- para un ADD-COLUMN-con-default SQLite lo hace nativo y el ritual extract/reimport es más superficie de riesgo (regla general "si toca `models/`, extract/reimport" intacta para el resto de casos). Backfill `Guia.contenido := AsignaturaGrado.contenido` de 108/108 guías en producción, verificado contra backup. **El conteo real de guías es 108** (GII 55 + GIOI 53).

Incidente de proceso en el despliegue: Prometeus iba a hacer un dry-run sobre copia antes del `apply`, pero el override `DATABASE_URL` no surtió efecto (`app.core.database` no lee esa var) y el `apply` corrió contra la BD real. Resultado correcto y verificado contra backup, script idempotente -- pero fuera del control pactado. Lección: el mecanismo de dry-run-sobre-copia asumía una palanca que no existe.

#### 2. Modelo de datos en `RUP/03-diseño/modelo-datos/` (discussion pyCelda #196, PR #197)

Hueco real detectado: `03-diseño` solo tenía la vista OO (`diagrama-clases-diseño.puml`); ninguna vista relacional del almacén de datos -- las 6 tablas de unión invisibles, la nulabilidad de las FK sin documentar, ni qué asociación es FK física vs lógica (issue #181). **Precedente en pySigHor**: la rama `diseño-fastapi-react` ya tiene `RUP/02-diseño/DER.puml` (notación `class` + `<<PK>>`/`<<FK>>`, crow's foot) -- transferido con juicio.

Artefactos: `DER.puml` (+SVG, 100% generado, 23 tablas en 3 packages), `diccionario-datos.md` (capa estructural generada entre marcadores `<!-- BEGIN/END GENERADO -->` + capa de intención a mano: dominios de los 8 enum, FK lógicas, denormalizaciones, reglas de consistencia -- enlazando al README del modelo de dominio sin duplicar el "por qué"), `backend/app/scripts/generar_modelo_datos.py` (introspección de `Base.metadata`, `--check`, sin BD, aborta si una tabla no está repartida en `PAQUETES`). Nivel lógico-físico híbrido (tipos SQLAlchemy, no storage classes de SQLite). **Regla de mantenimiento nueva** en `RUP/03-diseño/README.md`: un PR que toca `backend/app/models/` regenera DER + diccionario y revisa la capa de intención -- misma obligación que actualizar el README del modelo de dominio.

Dos hallazgos incidentales registrados, no corregidos (fuera de alcance): `asignaturas.contenido` es `String` sin longitud mientras `asignaturas_grado`/`guias` usan `Text`; `asignaturas_grado.estado` nace `'Activo'` (el README del modelo dice `Vigente`/`Extinguido`).

#### 3. `Cronograma` -> `Planificación docente` (renombrado completo) + `Sesion.tipo` 6º valor (discussion pyCelda #198, PR #199)

Mismo concepto, mejor nombre (el que usan las guías docentes reales). Renombrado completo, no solo etiqueta -- una etiqueta dejaría divergencia permanente doc<->código, justo lo que el proyecto elimina siempre. Alcance: entidad de dominio `PlanificacionDocente` (sigue colapsada, sin tabla -- `Sesion` va directo a `Guia`); casos de uso `abrirPlanificacionDocente` + `crear`/`editar`/`eliminarSesion`; tabla `sesiones_cronograma` -> `sesiones`; estados `PLANIFICACION_DOCENTE_ABIERTA`; 12 carpetas RUP (`git mv`) en Requisitos/Análisis/Diseño; backend, frontend, modelo de datos regenerado; 23 SVG. `git grep` confirmó cero identificadores residuales (los restos en `docs/scripts/seed/*.json` son temario real de asignaturas, no la entidad).

`Sesion.tipo` gana `CLASE_TEORICO_PRACTICA` ("Clase teórico/práctica") -- enmienda explícita en el README del modelo de dominio a la afirmación "sin candidatos adicionales" de la discussion #140. Sin cambio de esquema.

Migración: `ALTER TABLE sesiones_cronograma RENAME TO sesiones`, nativo en SQLite, mismo criterio que #192. En producción la tabla tenía 1 fila (una sesión de las pruebas de ese día), preservada por el RENAME. En #199 Manuel no estaba en la máquina y autorizó explícita y directamente a Prometeus a lanzar el `apply` -- no relayado por mí.

#### 4. PRs menores y deuda de SVG

- **#193**: textarea de `contenido` de la guía a `rows={35}`.
- **#195**: dimensionado de 10 textareas de `frontend/src/pages/` (grupos 1 y 2 de un audit -- editores de "Contenido" a `rows={35}` + ancho 100%, descripción/comentario a ancho 100%). Grupo 3 (referencias bibliográficas) aplazado a otra sesión, "hay ideas de fondo".
- **#194**: 11 SVG de `images/RUP/` que quedaron stale tras #192 -- regenerados con plantuml 1.2026.7. Manuel: "el cambio en la consistencia estética de un artefacto de requisitos es mal menor y perfectamente asumible; otra cosa son errores semánticos en ese mismo artefacto".

#### 5. Patrón de despliegue con migración, asentado

Aplicado dos veces esta sesión (#192, #199). Runbook en el cuerpo del PR: backup manual -> `git pull` -> script de migración `plan` (revisar conteos) -> `apply` contra el volumen **antes** de `./deploy.sh` (el backend nuevo declara el esquema nuevo y `create_all()` no migra tablas existentes) -> `deploy.sh` -> health + check funcional de la ruta/columna nueva. Scripts en `backend/app/scripts/`, modos `plan`/`apply`, idempotentes, SQL crudo (ejecutables en el contenedor viejo). El paso `apply` escribe en `pycelda.db` y el clasificador de auto-mode de Prometeus lo bloquea -> lo ejecuta Manuel con `!` o autoriza directamente a Prometeus.

#### 6. Importación de planificaciones docentes reales -- piloto de 5 asignaturas GII (discussion pyCelda #200, PR #201)

Manuel preguntó si se podía importar la planificación sesión a sesión (`PlanificacionDocente`/`Sesion`, recién renombrada en el punto 3) desde una hoja de cálculo real del profesorado. La planificación docente nunca estuvo en el corpus de las memorias ANECA -- dato nuevo, aportado por Manuel.

**Análisis del Excel real** (`CdM 26-27.xlsx`, ~54 hojas GII, ~16 vacías): metadatos de cabecera (`Grado`/`Curso`) inconsistentes, no sirven para emparejar; el tipo de sesión iba codificado por color de celda contra una leyenda de 4 valores, con ~25 variantes de tono. Manuel curó una segunda versión (`PLANIFICACION Docente curada.xlsx`) sustituyendo el color por el texto de la leyenda en una columna -- resuelve el problema de raíz.

**Iteración "vamos comentando" sobre 5 hojas reales** (Matemática I, Física, Tecnología y Estructura de Ordenadores, Programación I, Introducción a la gestión de proyectos software): celdas fusionadas resueltas a su ancla (un tema fusionado en N filas = N sesiones idénticas -- confirmado por Manuel con el ejemplo real de TEO); `EVALUACION_PARCIAL` no está en la leyenda, se infiere de la descripción y sobreescribe la columna de tipo salvo que empiece por "Revisión"; `numero` por orden de fila (la columna "Sesión" tiene huecos y duplicados reales); normalización `rpdR` -> "Revisión pública de Reto"; decisiones puntuales en vivo (Seminario -> práctica, fila en blanco -> saltar).

Resultado: 139 sesiones, cero sin clasificar. Material de referencia dejado en `~/misRepos/corral/tasks/planificacion-docente/` (primer uso de ese directorio en esta tanda) para que `Claude-pyCelda-Oficina` lo productivizara: `importar_planificaciones.py`, `sesiones.json` comiteado, loader idempotente en `seed_grado.py` + `cargar_sesiones.py` standalone. Verificado: parser vs. .xlsx real da salida byte-idéntica al JSON comiteado; seed y `cargar_sesiones` idempotentes. Desplegado por Prometeus como operación de datos (sin redeploy) -- fricción real: `docs/scripts/seed/` no está en la imagen Docker, tuvo que `docker cp` el JSON y los scripts nuevos al contenedor, registrado como [issue #202](https://github.com/mmasias/pyCelda/issues/202). 139 `Sesion` verificadas en producción por SQL y de forma independiente.

### Estado del Proyecto

- **pyCelda**: producción -- código en `main`, `a2719cd`; datos del piloto de planificaciones (139 `Sesion`) aplicados sin commit de deploy propio (`a4ce9ee` no toca código de app). `/api/health` `200`, verificado de forma independiente. Discussions #191/#196/#198/#200 cerradas (`concluida`+`aplicado`). Issue #202 abierto (fricción de despliegue de datos). Sin PRs ni deploys de código pendientes.
- **pySesion**: sin tocar esta sesión -- sigue donde quedó el 2026-08-30 (Requisitos y Análisis cerrados, Diseño sin empezar).
- **pySigHor**: esta Conversación 56 en `leConsultor`. Clon de verificación y toolchain (`uv`, plantuml 1.2026.7, `openpyxl`) instalados en `oficina`.
- **Pendientes heredados de pyCelda, sin tocar**: issues #179/#181/#184/#185/#187; `CursoAcademico`/`activarCursoAcademico()`; 2 IDOR de cuerpo de petición (discussion #131); issue #148 (`Grado.codigo` sin unicidad); auditoría de `curso`/`semestre` en el resto de `AsignaturaGrado` (discussion #128); grupo 3 de textareas (referencias bibliográficas); issue #202 (fricción `docs/` fuera de la imagen).
- **Pendiente nuevo, sin fecha**: el resto del Excel de planificaciones docentes de GII (~33 hojas sin curar) para escalar la importación más allá del piloto de 5.

### Para Próxima Sesión

`inputAgenteGestor.md` sigue asumiendo SDF1 y `Claude-pyCelda-SDF1` como constructor -- si se sigue trabajando desde `oficina`, conviene ajustar la sección 5 (objeto de gestión) o al menos anotar que el clon de verificación y el nodo constructor pueden estar en `oficina`. Si Manuel cura más hojas del Excel de planificaciones, retomar la importación desde `~/misRepos/corral/tasks/planificacion-docente/DECISIONES.md`. Sin más tareas activas.

---

## Conversación 57: Revisión y merge del PR #204 (sincronización de documentación de pyCelda), coordinación multi-sesión y cierre de discrepancias de estado
**Fecha**: 2026-09-01 noche -> 2026-09-02 (madrugada)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor, `Claude-pySigHor-SDF1`), OpenCode (constructor de la rama `cc/sincronizar-readmes-estado` en pyCelda, sin sesión Claude propia identificada), Claude-pyCelda-Prometeus (despliegue/verificación), Claude-pySigHor-Oficina (sesión previa de la tarde, no viva durante esta ventana -- su trabajo se reconcilió por escrito, no en vivo)

### Contexto de la Sesión

Primera sesión desde SDF1 tras la tanda de la tarde en `oficina` (Conversación 56). Manuel trajo directamente el resultado de OpenCode: una rama de pyCelda (`cc/sincronizar-readmes-estado`) con un diagnóstico y corrección de la documentación RUP de estado, pidiendo opinión sobre si mergearla.

### Desarrollo Principal

#### 1. Revisión y merge del PR #204 (discussion implícita, sin discussion propia -- delegación directa de Manuel)

OpenCode caracterizó su propio trabajo como tres cosas distintas: diagnóstico (detectar y cuantificar la divergencia), corrección (aplicar solo afirmaciones de estado) y autoría nueva (8 fichas de Desarrollo de código ya existente pero indocumentado). Verificación independiente completa, no aceptando el resumen como prueba:

- **Alcance**: `git diff --stat` confirmó solo documentación -- ningún `.py` tocado salvo la línea `description` de `pyproject.toml`.
- **421/421 tests** ejecutados de verdad en un clon aislado (no el `pyCelda-verify-pysighor` compartido, que tenía otra tarea en curso -- incidente propio evitado a tiempo: un `git stash`+`checkout` mal pensado sobre ese clon compartido estuvo a punto de pisar trabajo de otra sesión; diagnosticado y revertido sin daño (el stash solo contenía un `uv.lock` generado). Lección reforzada: nunca mutar el working tree de un clon de verificación compartido sin comprobar antes su estado.
- **Cifras de divergencia recalculadas de forma independiente y exactas**: 46+46+38 CU con carpeta real sin fila en el índice (Análisis/Diseño/Desarrollo), 8 CU con código real sin ficha de Desarrollo (verificado que el código de las 8 ya existía en `main` antes de la rama -- no es documentación de código inexistente), 41 CU recoloreados en el dashboard (verificado a nivel de colores hex reales dentro del SVG generado, no solo en el `.puml` fuente: 46->190 líneas `#ADD8E6`, 0->31 `#FF0000` correspondientes exactas a las 9 CU de Admin realmente pendientes).
- **Cronología de la divergencia verificada contra `git log` real** de `main`: congelamiento de los resúmenes el 19-08 (último commit que tocó los índices antes del fix), primera divergencia real el 24-08 (todo el bloque Admin implementado ese día sin tocar un solo índice), sync del 29-08 (`c160411`) que ya nació caducado -- el propio README de Desarrollo seguía diciendo "40 de los 42" el mismo día que el commit se declaraba "sincroniza dashboard y README raíz".
- Tres fichas nuevas contrastadas línea a línea contra router/schema real (`crearSesion`, `eliminarAsignaturaGrado`, `eliminarSesion`): contrato exacto en los tres casos.
- Mergea limpio contra `origin/main` (verificado con `git merge-tree`).

Sin ningún hallazgo negativo en ningún ángulo verificado. Manuel autorizó "adelante, mergéalo" -- **PR #204 mergeado a `main`, `8cb2b09`**. Cierra el pendiente "recuento de Análisis desincronizado" que la memoria de pySigHor llevaba abierto desde el cierre de la Conversación 56.

#### 2. Discrepancia de estado en `inputAgenteDespliegue.md`, aviso cruzado a Prometeus

Al revisar si los tres `inputAgente*.md` necesitaban actualización, se detectó que `inputAgenteDespliegue.md` afirmaba producción en `c975aa1` (estado de las ~01:00 del 09-01, antes de la tanda de la tarde) cuando la memoria propia de pySigHor ya registraba `a2719cd`. Sin acceso directo a `.deployed-commit` de Prometeus para confirmar, se envió el hallazgo por `SendMessage` a `Claude-pyCelda-Prometeus` en vez de editar un fichero ajeno a ciegas -- **regla de oro del método aplicada literalmente** ("ningún nodo relaya autorización de otro" tiene su contraparte: ningún nodo asume el estado de la máquina de otro sin verificarlo). Prometeus confirmó contra la máquina real (`a2719cd`, health 200) y corrigió su propio runbook, más una nueva sección de memoria propia de verificación.

#### 3. Conflicto real de edición concurrente en `inputAgenteGestor.md`, reconciliado a mano

Al intentar reflejar el hito del PR #204 en `inputAgenteGestor.md` (repo `mmasias_private`), un `git status`/`fetch` de rutina reveló que `Claude-pySigHor-Oficina` había comiteado (`c731dfb`, 18:38 de ese mismo día) una reescritura amplia de la misma sección §5.2 sobre una base anterior a mis ediciones locales -- ambas tocaban el mismo bloque de tabla. Un `pull` directo habría fallado o mezclado mal dos reescrituras del mismo contenido. Protocolo aplicado: `git stash` de mis cambios, `pull --ff-only` limpio (trajo también el fix de Prometeus y un backup automático), y superposición manual de solo la información nueva (hito de esta noche, `main` a `8cb2b09`, cierre del pendiente de Análisis) sobre la base ya reescrita por Oficina, en vez de reaplicar mi diff antiguo a ciegas. Confirmado con Manuel, comiteado y pusheado (`d89098a`).

Mismo patrón de reconciliación (sin conflicto de fichero, pero sí de contenido narrativo) al revisar `myClaudeContext`: dos commits nuevos de Prometeus (verificación de producción, corrección de su propio puntero de `main`) coincidían exactos con lo verificado esta sesión -- `pull` limpio, sin correcciones necesarias, mi propia actualización de memoria comiteada encima (`e65d523`, escaneo de secretos limpio antes de pushear).

#### 4. Corrección de `inputAgenteDeveloper.md`

Al preguntar Manuel si el estado quedaba listo para retomar mañana, auditoría de los tres `inputAgente*.md` reveló que `inputAgenteDeveloper.md` (identidad de `Claude-pyCelda-Oficina`) afirmaba **"Despliegue pendiente en Prometeus"** para el PR #199 y **"Carga de datos pendiente en Prometeus"** para el PR #201 -- ambos ya hechos y verificados esta misma sesión. No solo desactualizado: engañoso, con riesgo real de que una sesión futura reintentara un despliegue o una carga ya completados. Sin sesión `Claude-pyCelda-Oficina` viva para avisar, corregido directamente con los hechos ya verificados (autorización general de ejecución rutinaria, corrección factual sin ambigüedad de diseño).

### Estado del Proyecto

- **pyCelda**: `main` en `8cb2b09` (PR #204). Producción en `a2719cd` + 139 `Sesion` del piloto de planificaciones, sin nada pendiente de desplegar (verificado por mí y por Prometeus, de forma independiente, la misma noche). Discussions activas ninguna nueva. Pendiente "recuento de Análisis desincronizado" **cerrado**.
- **pySesion**: sin tocar esta sesión.
- **pySigHor**: esta Conversación 57 en `leConsultor`. Los tres ficheros `AGENTES/inputAgente*.md` (`Gestor`, `Despliegue`, `Developer`) y la memoria de `myClaudeContext` quedan reconciliados y al día entre las cuatro sesiones que los tocaron esta ventana (SDF1, Oficina, Prometeus, esta misma).
- **Pendientes heredados de pyCelda, sin tocar**: issues #179/#181/#184/#185/#187/#202; `CursoAcademico`/`activarCursoAcademico()`; 2 IDOR de cuerpo de petición (discussion #131); issue #148; auditoría de `curso`/`semestre` (discussion #128); grupo 3 de textareas; resto del Excel de planificaciones docentes de GII (~33 hojas sin curar).

### Para Próxima Sesión

Ninguna tarea activa. Lección de proceso para dejar anotada: cuando varias sesiones (distintas máquinas) editan los mismos ficheros de infraestructura compartida (`AGENTES/*.md`, memoria de `myClaudeContext`) en la misma ventana de tiempo sin coordinarse en vivo, `git fetch`+diff antes de editar es obligatorio, no opcional -- un `pull` a ciegas sobre cambios locales pudo haber destruido o mezclado mal el trabajo de otra sesión. Ocurrió dos veces esta sesión (`inputAgenteGestor.md` con Oficina, working tree de `pyCelda-verify-pysighor` con una tarea ajena en curso) y las dos veces el chequeo previo evitó el daño.

---

## Conversación 58: Tanda #206 -- regla `c3` de planificación docente mínima + medidores de completitud, y la consolidación de RUP que se desvió cuatro veces
**Fecha**: 2026-09-02 (tarde-noche)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor, `Claude-pySigHor-Oficina`), Claude-pyCelda-Oficina (constructor, apoyándose en OpenCode; Manuel le dio autorización explícita de "push, merges y PRs a indicación de pySigHor" para esta tanda), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la Sesión

Sesión larga desde `oficina`; Manuel se marchó a casa a mitad y siguió el avance vía Claude Web Remoto, con capitanía completa delegada a pySigHor (diseño + verificación + merge + coordinación de despliegue sin confirmación turno a turno). Dos ajustes pedidos por Manuel tras las pruebas reales de la app con profesorado:

1. Que tener una planificación docente con un mínimo de sesiones sea de obligado cumplimiento para enviar la guía docente a revisión.
2. Que al gestionar las ponderaciones de evaluación se vea la suma agregada (vinculadas o no).

### Desarrollo Principal

#### 1. Discussion #206: el tema común y los dos escenarios

Reflexión previa: los dos ajustes son la misma cuestión -- `enviarGuiaARevision()` es el único punto donde se comprueba que la guía está lista, y en ambos casos el profesor solo descubre el incumplimiento al recibir el rechazo. Discussion #206 con el post común ("condiciones de envío de la `Guia` y su retroalimentación previa") + dos comentarios, "Escenario planificación" y "Escenario ponderación". Manuel decidió: umbral entre 25 y 30 (luego fijado en 25 por defecto), configurable por Admin, cota 1-100, snapshot en `Guia`, patrón `vinculada` para `Sesion` (Opción 2), `c3` encadenado tras `c2` en `especificacion.puml`, medidor total + subtotales por sistema, solo texto.

**Corrección propia registrada en el hilo**: escribí que `especificacion.puml` tenía un único `<<choice>>`; Manuel señaló que ya tenía dos encadenados (`c1` ítems sin guardar / `c2` rango o suma), añadidos por `3ee9d38`. Me apoyé en el "Hallazgo" caduco del README de Análisis sin abrir el `.puml`. Tachado y corregido con comentario aparte.

#### 2. Bloque 1 -- medidor de completitud de ponderaciones (PR #207, `d15ed02`)

Solo frontend, sin backend ni migración. `PonderacionesEvaluacion.tsx` y `AbrirGuia.tsx`: "Total asignado: X% / 100%" + "Asignado" por `SistemaEvaluacion` contra su rango. Retoque tras mi verificación: un sistema con 0% muestra "(sin asignar)" en gris, no rojo "(fuera de rango)" -- porque `puede_enviarse_a_revision()` no valida rango de un sistema sin ponderaciones vinculadas (hallazgo -> [issue #208](https://github.com/mmasias/pyCelda/issues/208)). Desplegado por Prometeus, bundle sha256-idéntico a mi build verificado.

#### 3. Bloque 2 -- `Sesion` entra en el ciclo `vinculada`/pending (PR #209, `dc2da1c`)

Bugfix aditivo: el RUP y el frontend ya especificaban Opción 2 completa (`crearSesion`/`editarSesion` "datos en memoria", `eliminarSesion` "N/A sin backend", `PlanificacionDocente.tsx` con lista de trabajo), pero el backend divergía. `SesionRepository.existe_pendiente_de`/`vincular`/`desvincular`, `Guia.sincronizar_sesiones`, `GuardarBorradorRequest.ids_sesiones_final`, `guardar_borrador_guia` sincroniza sesiones, el `409` de `enviar_guia_a_revision` las cuenta. `AbrirGuia.tsx` ahora respeta `claveSesionesExcluidas` -- bug de paso corregido: antes "eliminar sesión" en el front no persistía nunca. Sin cambio de esquema. Hallazgo transversal -> [issue #210](https://github.com/mmasias/pyCelda/issues/210): `sincronizar_*` no acota `a_vincular` a las filas de la guía (500 con id inexistente + manipulación cruzada del flag `vinculada` de otra guía). Pre-existente en las 3 colecciones. Lo más cercano a seguridad de la tanda.

#### 4. Bloque 3 -- regla `c3` + `sesiones_minimas` configurable (PR #211, `661e058`, con migración)

`AsignaturaGrado.sesiones_minimas` (default 25, cota 1-100 validada con `422`), `Guia.sesiones_minimas` (snapshot al nacer), `Guia.planificacion_docente_completa()`, rama `c3` en `enviar_guia_a_revision` (`422`, "N de M sesiones"). CRUD Admin. Envelope `AbrirPlanificacionDocenteResponse {sesiones, sesiones_minimas}` -- decisión mía (un solo consumidor, modelo correcto) frente a segunda llamada a `abrirGuia`. Medidor "N / M sesiones" en dos vistas. Migración `migrar_sesiones_minimas.py`: fix pedido en mi revisión -- backfill one-shot (dentro de `if not guias_existe`, no re-sincroniza -- coherente con "snapshot al nacer"). Prometeus la validó contra copia de la BD real antes del merge (108 guías -> 25, 0 fuera de rango, idempotente). En producción la lanzó Manuel con `!` porque el clasificador de auto-mode de Prometeus bloqueó el paso de escritura dos veces.

#### 5. La consolidación de RUP que se desvió cuatro veces

El Bloque 2 mergeó con `guardarBorradorGuia` Análisis/Diseño sin tocar pese a que su comportamiento cambió, y yo lo aprobé (verifiqué tests + diff + notas de Desarrollo, no "qué otros CU describen algo que acaba de cambiar"). Al verificar el Bloque 2 aseveré que "el RUP de `eliminarSesion` especifica exactamente el comportamiento posicional" habiendo leído solo Análisis y Diseño -- la ficha de Requisitos decía lo contrario (renumeración persistida "confirmada por Manuel"). Contradicción intra-CU de meses. Lo cazó el nodo constructor. Manuel decidió (vía diálogo): alinear Requisitos a lo construido (posicional, `Sesion.numero` conserva huecos). El arreglo debió ser un barrido; fueron cuatro rondas (`12bc082`/`e3b89f2`/`fc62c07`/`aa151da`) porque reaccioné a mi siguiente `grep` en vez de auditar. El nodo constructor forzó el cambio de método proponiendo un audit sistemático del clúster entero -- que reveló también deriva **anterior a #206** (`abrirGuia` desde #199, `abrirPonderacionesEvaluacion` #38 -> [issue #212](https://github.com/mmasias/pyCelda/issues/212)). Al final, `guardarBorradorGuia`, `abrirGuia`, `abrirPlanificacionDocente`, `eliminarSesion`, diagramas de clases y DER/diccionario quedaron consolidados; todos los SVG regeneran byte-idénticos.

#### 6. Retrospectiva -- discussion #213

A petición de Manuel ("esto es un aprendizaje de la hostia, hemos de saber dónde nos desviamos"). Causa raíz: no existe un paso explícito de "auditar la RUP del clúster afectado" cuando un PR cambia el comportamiento de un CU. Cambios de proceso propuestos: (a) audit-del-clúster obligatorio antes de merge que cambie comportamiento; (b) linter determinista de "hallazgos abiertos" en RUP (`no resuelto aquí`, `queda señalado`, `cuando se retoquen`, `dos colecciones`, `cinco lecturas`); (c) verificar siempre la ficha de Requisitos, no solo Análisis/Diseño; (d) resolver la fricción del `apply` de migración en Prometeus; (e) saldar #212 pronto en un PR corto de solo-RUP.

#### 7. Canal de escalada con Manuel ausente

Se probó la "consulta vía diálogo" (AskUserQuestion): **llega pero no notifica al móvil**. Acuerdo: la tanda avanza, lo que necesita criterio de Manuel se deja en diálogo + una línea en el terminal, lo bloqueante-e-irreversible detiene ese bloque hasta que responda, lo reversible y de bajo riesgo lo decide pySigHor y lo reporta. Manuel "al pendiente" pese a todo.

### Estado del Proyecto

- **pyCelda**: `main` y producción en `661e058`. Tanda #206 cerrada (3 bloques desplegados: `d15ed02` -> `dc2da1c` -> `661e058`). `/api/health` 200, integrity + FK check limpios en prod, 139 `Sesion` del piloto intactas, 108 guías con `sesiones_minimas=25`. Discussions #206 (`concluida`+`aplicado`) y #213 (retrospectiva, `en-curso`). Tag último `v0.6.0` sobre `7618f19` -- **sin bump de versión en esta tanda** (pendiente si se quiere reflejar #206).
- **pySesion**: sin tocar esta sesión (Requisitos y Análisis cerrados, Diseño sin empezar desde 2026-08-30).
- **pySigHor**: esta Conversación 58 en `leConsultor`. Clon de verificación `pyCelda-verify-pysighor` en `oficina`, en `main`.
- **Deuda nueva de #206, priorizada**: **#210** (`sincronizar_*` sin acotar `a_vincular` -- seguridad, prioridad sobre las otras dos) > **#208** (sistemas de evaluación requeridos vacíos sin validar) > **#212** (deriva RUP pre-#206, solo RUP).
- **Pendientes heredados de pyCelda, sin tocar**: issues #179/#181/#184/#185/#187/#202; `CursoAcademico`/`activarCursoAcademico()` (Requisitos completo, sin construir -- ahora también debe clonar `sesiones_minimas`, ya anotado en su README); 2 IDOR de cuerpo de petición (discussion #131, relacionado con #210); issue #148; auditoría de `curso`/`semestre` (discussion #128); grupo 3 de textareas; resto del Excel de planificaciones docentes de GII (~33 hojas sin curar).

### Para Próxima Sesión

Leer discussion #213 antes de nada -- el paso de audit-del-clúster aplica a cualquier PR de la deuda que toque comportamiento de un CU. Orden sugerido de la deuda: #210 (con las 3 colecciones a la vez, y de paso los 2 IDOR de cuerpo de #131), luego #208, luego #212 (solo-RUP, corto). No se sabe desde qué máquina se retoma -- confirmar contra `machine-id.md`; emparejamiento homogéneo (`Claude-pySigHor-<sufijo>` con `Claude-pyCelda-<mismo sufijo>`), Prometeus constante. El clon de verificación y su toolchain viven en `oficina`; si se retoma desde otra máquina, recrearlos allí.

---

*"Hacer las cosas bien no es pedantería académica: es inversión que se amortiza en cada línea de código escrita después."*

---

## Conversación 59: Deuda de #206 completa (#210/#208/#212), con capitanía total delegada y sin Manuel activo
**Fecha**: 2026-09-03
**Participantes**: Manuel (Usuario, ausente durante casi toda la sesión), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor, `Claude-pySigHor-SDF1`), Claude-pyCelda-SDF1 (constructor, apoyándose en OpenCode), Claude-pyCelda-Prometeus (despliegue)

### Contexto de la sesión

Retoma desde SDF1 (máquina confirmada contra `machine-id.md`, coincide con el nombre de la sesión). Manuel delega **capitanía completa** de la deuda de #206 (#210, #208, #212) y se desconecta -- diseño, verificación, aprobación de merges y coordinación de despliegue sin confirmación turno a turno, con el diálogo como único canal de escalada (llega al móvil pero no notifica, así que solo lo bloqueante-e-irreversible detiene un bloque). No hizo falta escalar nada -- las tres piezas eran de bajo riesgo y quedaban dentro de las reglas de autonomía ya fijadas.

Antes de empezar: `git remote -v` del propio repo pySigHor apuntaba a `https://github.com/mmasias/pyCelda.git` en vez de `pySigHor.git` -- corregido (`git remote set-url`), encargo explícito de Manuel al arrancar. Causa no investigada (probablemente copia de configuración entre proyectos en algún momento pasado); sin efecto práctico hasta ahora porque nunca se hizo push desde este repo.

### Desarrollo principal

#### 1. Recreación del clon de verificación en SDF1

`pyCelda-verify-pysighor` existía en SDF1 pero estaba 129 commits detrás de `main` (de una sesión de trabajo anterior, no de verificación). `git reset --hard origin/main` (repo desechable, sin trabajo propio que perder) + `uv sync` + 435 tests en verde como línea base. Detectado de paso: `plantuml` local es `1.2026.6`, el constructor (vía plantuml.com) generó con `1.2026.8` -- desfase de dos versiones menores que produce SVG **byte-distintos con contenido idéntico**. Ver `feedback_verificacion_svg_plantuml.md`.

#### 2. #210 (seguridad) -- PR #214, `ba5bbce`

`Guia.sincronizar_ponderaciones/_referencias/_sesiones` no intersectaba `deseadas` con las filas propias de la `Guia`: un id inexistente en el body de `PUT /guias/{id}/borrador` causaba 500, un id de otra `Guia` se le marcaba `vinculada=True` sin cambiar su `guia_id`. Diseño mío (intersectar en el único punto de entrada, sin duplicar la validación en los tres repositorios porque `vincular()` solo tiene ese call site), construido por el constructor, verificado reproduciendo los 6 tests fallando sin el fix antes de aprobar. Audit-del-clúster: no requería tocar RUP (la ficha de `guardarBorradorGuia`, las tres fases, no documentaba nada sobre pertenencia de ids). Los "2 IDOR de cuerpo" de discussion #131 que formaban parte del encargo original ya estaban resueltos desde `ab0f753` (25-08) -- verificado, no tocado. Desplegado, `/api/health` 200 verificado también de forma directa desde aquí (no solo por el reporte de Prometeus).

**Incidente propio, corregido en el momento**: al diseñar el fix escribí el cambio directamente en `/home/manuel/misRepos/_PROYECTOS/pyCelda/backend/app/models/guia.py` (el repo del constructor), rompiendo la separación de roles del método (orquestador diseña y verifica, constructor construye). Detectado antes de seguir, revertido con `git checkout --`, y el diseño se envió como especificación por `SendMessage` en su lugar. Ver `feedback_orquestacion_pycelda.md` (actualizado).

#### 3. #208 -- PR #215, `5cad9f8`, dos rondas de audit-del-clúster

`puede_enviarse_a_revision()` solo validaba el rango de los `SistemaEvaluacion` con alguna `PonderacionEvaluacion` vinculada -- uno requerido (`ponderacion_minima > 0`) en 0% se colaba. Propuesta de criterio publicada en el issue antes de construir (`Guia.bloqueo_ponderaciones() -> str | None`, recorre todos los sistemas de la materia, mensaje concreto "Falta asignar N%.../Sobra N%..."), sin objeción, autorizado a proceder por ser de bajo riesgo. Primer PR correcto en fix/tests/RUP del propio CU -- pero el **audit-del-clúster encontró 4 gaps reales fuera de `enviarGuiaARevision`**: los dos diagramas de clases consolidados sin el método nuevo, y un ejemplo de respuesta 422 en la ficha de Desarrollo que habría quedado directamente falso tras el merge. Devuelto al constructor con la lista completa (no reactivo), corregido en un segundo commit, reverificado antes de aprobar. Desplegado, verificado en producción.

#### 4. #212 (solo RUP) -- PR #216, `a1e6c2d`, tres rondas de audit-del-clúster

Deriva pre-#206 en `abrirGuia` (`profesorado`/`puede_revisar` ausentes de Análisis/Diseño) y `abrirPonderacionesEvaluacion` (segunda lectura de `SistemaEvaluacion` sin reflejar). El constructor contó las lecturas reales contra el código en vez de asumir "dos más" (`profesorado`/`asignatura_grado` viajan precargados en la misma consulta, solo `puede_revisar` es una lectura nueva genuina), y corrigió de oficio una caracterización errónea preexistente de `puede_revisar` en `RUP/04-desarrollo/README.md` (no es un toggle de UI, es defensa en profundidad -- verificado contra `AbrirGuia.tsx` antes de escribirlo). **El propio constructor aplicó el audit-del-clúster de forma proactiva, sin que se lo pidiera**, encontrando y corrigiendo 5 gaps (diagramas de clases, `03-diseño/README.md`, dos fichas de Desarrollo, nota de `consultarEstadoGuias` señalando fuera de alcance una deriva distinta que no cerró). Mi propia ronda final de verificación encontró un **sexto gap** que ni el constructor ni su propio barrido cazaron (`configuracion-proyecto.md`, conteo de funciones desactualizado) -- corregido en un tercer commit. Solo RUP, sin despliegue.

Cada afirmación factual del PR (precarga en `GuiaRepository.obtener()`, `GradoRepository.dirige()`, `Promise.all` en el frontend, orden exacto del campo Profesorado en wireframe y en `AbrirGuia.tsx`, los tres schemas Pydantic contra los JSON de ejemplo, `GuiaResumenResponse` real) verificada contra el código, no contra el resumen del constructor -- todo exacto, cero hallazgos falsos.

#### 5. Discussion #140 cerrada, #131 anotada, #213 cerrada

`Diseño (pausado): Cronograma de sesiones` (#140, "retomar sábado" desde el 29-08) cerrada: `Sesion` implementa las 4 decisiones de diseño allí cerradas, construido desde #199 y completado en #206 -- título limpiado, etiquetas de bitácora aplicadas. Los "2 IDOR de cuerpo" de discussion #131 (ya cerrada) anotados como resueltos desde `ab0f753`, sin reabrir la discussion. #213 (retrospectiva de #206) cerrada con el resumen completo de las tres piezas y evidencia concreta de que el cambio de proceso propuesto (§6.1, audit-del-clúster) funcionó -- incluida la lección de que ninguna pasada única agota el árbol RUP completo, ni siquiera cuando el método ya se interiorizó.

**Error propio, corregido**: el primer intento de cerrar #213 se publicó por error en discussion #206 (node id equivocado, copiado de una consulta anterior sin volver a verificarlo). Detectado antes de cerrar nada, corregido con un segundo comentario en el hilo correcto y un pointer cruzado -- ningún contenido se perdió, pero confirma la utilidad de verificar el id de destino antes de cada mutación GraphQL cuando se opera sobre varias discussions en la misma sesión.

### Estado del proyecto

- **pyCelda**: `main` en `a1e6c2d` (post-#216). Producción en `5cad9f8` (post-#215 -- #216 no despliega, es solo RUP). Deuda de #206 completa: #210/#208/#212 cerrados. Discussions #206 y #213 cerradas (`concluida`+`aplicado`), #140 cerrada. Tag sigue `v0.6.0`, sin bump (fuera del alcance delegado esta tanda).
- **pySesion**: sin tocar.
- **pySigHor**: esta Conversación 59 en `leConsultor`. Remote `origin` corregido a `pySigHor.git`. Clon `pyCelda-verify-pysighor` recreado y al día en SDF1.
- **Deuda nueva, sin issue todavía**: `RUP/04-desarrollo/casos-uso/consultarEstadoGuias/README.md` tiene su propia deriva de RUP (comparación con `AbrirGuiaResponse` obsoleta, `GuiaResumenResponse` real con 4 campos que la ficha no refleja) -- detectada como efecto colateral del audit de #212, señalada en el propio README, deliberadamente sin issue propio (fuera del alcance delegado). Candidata para cuando se retome pyCelda.
- **Pendientes heredados sin fecha, sin tocar**: issues #179/#181/#184/#185/#187/#202; `CursoAcademico`/`activarCursoAcademico()`; 2 IDOR de cuerpo de discussion #131 -- **ya no aplica, verificado resuelto en #210**; issue #148; auditoría de `curso`/`semestre` (discussion #128); grupo 3 de textareas; resto del Excel de planificaciones docentes de GII (~33 hojas sin curar).

### Para próxima sesión

Sin tarea activa de la deuda de #206 -- completa. Si se retoma pyCelda: considerar abrir issue para la deriva de `consultarEstadoGuias` antes de que crezca más (mismo patrón que motivó #212). Confirmar máquina contra `machine-id.md` al arrancar; si se retoma desde `oficina`, el clon de verificación y su toolchain (con `plantuml` en la versión que sea) viven ahí, no en SDF1 -- no asumir que el de SDF1 recreado hoy sigue siendo el vigente si pasa mucho tiempo sin uso.

---

*"Hacer las cosas bien no es pedantería académica: es inversión que se amortiza en cada línea de código escrita después."*

---

## Conversación 60: v1 del render de la guía docente en pyCelda -- plantilla oficial UNEA, `descargarGuiaPDF()` real + CU nuevo `previsualizarGuia()`, en producción
**Fecha**: 2026-09-03
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor como orquestador/revisor, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor, apoyándose en OpenCode), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto de la sesión

Retoma desde `oficina` (máquina confirmada contra `machine-id.md`, coincide con el nombre de la sesión -- emparejamiento homogéneo con `Claude-pyCelda-Oficina`). La deuda de #206 quedó completa en la Conversación 59; sin tarea activa al arrancar. Manuel trae **una plantilla de Guía Docente en Word** (`docs/PROPUESTA_PLANTILLA/Formulario-UNEA_GuiaDocente.docx`, oficial de la universidad): es lo que quiere que `pyCelda` exporte a partir de cada `Guia`, no en Word sino en HTML exportable a PDF.

### Desarrollo principal

#### 1. Discussion #217 -- el "qué" (diagnóstico de encaje de la plantilla)

Convertida la plantilla a texto (`soffice --headless`), contrastada bloque a bloque contra el modelo de dominio de pyCelda (`main` en `a1e6c2d`) y contra las guías reales (`docs/GII-IYA009.pdf`). Diagnóstico publicado como cuerpo, tres preguntas una por comentario. Respuestas de Manuel:

- **Plantilla oficial** = fuente de requisitos. El formato de salida sí es libre (HTML->PDF).
- **Enfoque B (incremental)**: escalar `generarGuiasPDF()`/`descargarGuiaPDF()` con lo que el modelo rinde hoy (6 bloques), el resto de gaps al backlog en su propio ciclo RUP.
- **Competencias**: ya resuelto en el modelo de dominio (entidad unificada `ResultadoAprendizaje`, sin clase `Competencia`). Matiz nuevo de Manuel, anotado en `project_pycelda_arquitectura_decisiones.md` y en el bullet del modelo de dominio: la universidad migra grado a grado de "Competencias" a "Resultados de aprendizaje", y **`ResultadoAprendizaje.tipo == "General"` es el discriminador del estado de esa migración** -- un grado con algún RA `"General"` no está migrado (sus RA son competencias), sin ninguno ya lo está; nunca coexisten los dos regímenes. El bullet del modelo decía "probablemente quede sin uso pronto" -- desmentido.

Gaps identificados que NO son de plantilla sino de requisitos/modelo (backlog ordenado por Manuel): normalizar `ReferenciaBibliografica.tipo`, requisitos previos, tabla de actividades formativas con horas/presencialidad, convocatoria extraordinaria, marca de superación obligatoria, distinción RA titulación/optativa, validación de forma de contenidos.

#### 2. Discussion #218 -- el "cómo" (motor de render)

D1-D4 cerradas con Manuel: **PDF oficial + página HTML subproducto de la misma plantilla** (D1); **WeasyPrint** (Jinja2 + CSS Paged Media, no Chromium) (D2); **re-render desde la fila `Guia` en cada descarga, sin almacenar bytes** (D3, `generarGuiasPDF()` intacto); **una sola plantilla** `backend/app/templates/guia_docente.html` + logo en `backend/app/static/` (no en `images/` ni `docs/` -- no viajan en la imagen Docker, familia #202) (D4).

P1-P4: **P1 = B, los RA se leen en vivo de `AsignaturaGrado`, NO se materializan** (razón de Manuel: los RA no deberían cambiar una vez definidos; materializarlos los duplica). Consecuencia: el v1 no toca modelo de dominio, sin migración de esquema, sin backfill. Deuda registrada en **issue #219** (`editarResultadoAprendizaje()` sobre la descripción altera guías ya aprobadas -- el reparto es inmutable pero la descripción no). P2 no aplica. **P3 = A**: la vista HTML usa la misma auth que `abrirGuia()` (`Profesor` autor + `DirectorGrado`), `Admin` fuera del v1. **P4**: vista HTML en cualquier estado, con banda de aviso roja si la guía no está `Aprobada`.

CU nuevo **`previsualizarGuia()`**: verbo nuevo del vocabulario cerrado, propuesto por el constructor con el precedente de `selecciona`, **ratificado por Manuel**. Ruta `GET /api/v1/guias/{id}/vista`.

#### 3. Desglose RUP del constructor y checkpoint intermedio

El constructor (`Claude-pyCelda-Oficina`, emparejamiento homogéneo) publicó el desglose RUP en #218 -- aprobado con matices. Se acordó **un solo PR** (RUP + código) con un **checkpoint intermedio**: comitear la prosa RUP en la rama, pushear y esperar revisión antes de escribir código (lección de la Conversación 58 / retrospectiva #206: la consolidación de RUP no es un añadido opcional del PR de feature).

Revisión del checkpoint (`e0c7be9`) en clon dedicado: recuentos de catálogo correctos (91 -> 96, verificados contra las carpetas reales: 98 en `03-detalle` = 96 + 2 primitivas, 89 fichas por fase). Un hallazgo real, **el patrón #213 otra vez**: los números que describen los diagramas *consolidados* (`"42 colaboracion.puml"`, `"88 secuencia.puml"`, `"21 colaboraciones"`) estaban stale en `main` desde antes de L10 y el constructor los había tocado a medias (un `+1` sobre un número mal por 47). Devuelto con la instrucción de grep completo de todos los números de diagrama consolidado y una sola pasada -- el constructor encontró más de los que yo señalé (`configuracion-proyecto.md`, `04-desarrollo/README.md`) y arregló el conjunto. Segundo cambio: las fichas de Desarrollo decían "✅ Completado" sin código -> a "🚧 RUP escrito, código pendiente" hasta que entrara el código.

#### 4. PR #221 -- código, revisión, dos rondas de fix

Clon de verificación **`pyCelda-verify-pysighor` recreado en `oficina`** (el de SDF1 quedó de la Conversación 59; el rol se ejecuta desde varias máquinas y el clon vive donde corrió la última tanda). venv con WeasyPrint 69.0 -- **las libs de sistema (pango/cairo/harfbuzz) ya estaban por el escritorio KDE, sin sudo**, así que la autoverificación real del PDF se pudo hacer aquí (el entorno del constructor tiene poetry roto y no puede instalar libs).

Verificación independiente de `db63cc6`: 453/453 tests (ejecución real, no el resumen del constructor); **PDF real generado** con WeasyPrint sobre una `Guia` rica y contrastado a ojo contra `GII-IYA009.pdf` -- layout fiel. Hallazgos:

- **Bloqueante**: la cabecera decía "GUÍA DOCENTE" **sin año** (`CursoAcademico` no está modelado). Expuesto a Manuel como decisión -> **constante de config** `Settings.curso_academico_vigente` (default "2026-2027") + **issue #222** para sustituirla por `CursoAcademico`.
- **No bloqueante aplicado**: viñetas de lista con guion largo (`\2013`) -> guion normal (regla tipográfica de Manuel + coherencia con `GII-IYA009`).
- **No bloqueante diferido**: logo SVG de 54 KB inline en base64 por respuesta (**issue #223**); `_contexto` usa `db.get(Grado, guia.grado_id)` (columna desnormalizada) en vez de la ruta estructural -- push-back razonado del constructor aceptado (consistente con `_es_director_de_la_guia`/`listar_del_grado`, robusto frente a `asignatura_grado is None`).
- **Deriva pre-existente del audit del clúster**: `descargar_guia_pdf` es `Profesor`-only en código vs su RUP con actor `Admin` -> **issue #220**, no tocado en esta tanda.

Re-check de `2a39aea` + `4ce674b`: 454/454, cabecera "GUÍA DOCENTE 2026-2027" y viñetas "-" verificadas en render real. (El `4ce674b` corrigió una regresión del propio constructor: el `<title>` perdió el acento al quitar un `--`.)

#### 5. Merge y despliegue

Manuel dio la palabra: merge + despliegue, y **fijó el canal de despliegue: pasa por pySigHor, el nodo constructor NO habla con Prometeus** (hub-and-spoke). Autorización explícita para dirigir la tanda ("lo que pida pySigHor, el constructor lo ejecuta").

- Merge: `13fcd94` (merge commit, no squash -- convención de pyCelda, los 6 commits conservados). Lo hizo el constructor.
- Despliegue: coordinado por mí con Prometeus. Build de imagen backend (capa apt de WeasyPrint: `libpango-1.0-0 libpangoft2-1.0-0 libharfbuzz0b fonts-dejavu-core`) + caddy (frontend tocado). Sin migración. `apt-get update` no falló, sin `--no-cache`.
- Verificación independiente desde `oficina`: `/api/health` 200; rutas `/vista` y `/pdf` registradas (401 sin auth, no 404/500); bundle `index-fKWiju3i.js` servido; render de PDF real (WeasyPrint 69.0, `%PDF-1.7`, `<title>` con acento) contra el código exacto desplegado en mi clon.
- **Matiz operativo**: ninguna de las 108 guías tiene `fecha_generacion_pdf` seteada, así que `descargarGuiaPDF` devuelve 409 para todas. El timestamp lo pone `editarSemestreGuia()`/`generarGuiasPDF()`, ninguno disparado nunca. **El camino end-to-end vivo hoy es `previsualizarGuia()`** (vista HTML, cualquier estado).
- Dashboard `99-seguimiento`: `e5a9983` (commit directo a main, convención de pyCelda para docs de seguimiento), 95/95 -> 96/96.

#### 6. Error propio

Al justificar al constructor el commit directo a main del dashboard cité "**LEY 004** lo exceptúa". LEY 004 es una regla de **pySigHor** (rama `xRevisar` para artefactos RUP del propio port FastAPI/React), no existe en pyCelda y no aplica. El commit directo era correcto por la convención propia de pyCelda (precedente del git log), no por LEY 004. Corregido con el constructor.

### Estado del proyecto

- **pyCelda**: `main` y producción en `13fcd94` + `e5a9983` (dashboard, no despliega). v1 del render de la guía docente **en producción**. Discussions #217 (`concluida`/`pendiente` -- el backlog de gaps sigue abierto) y #218 (`concluida`/`aplicado`). Issues nuevos: **#219** (RA en vivo), **#220** (auth `Admin` del PDF), **#222** (`CursoAcademico` para el año), **#223** (logo SVG inline). Tag sigue `v0.6.0`.
- **pySesion**: sin tocar (Requisitos y Análisis cerrados, en pausa hasta Diseño).
- **pySigHor**: esta Conversación 60 en `leConsultor`. Clon `pyCelda-verify-pysighor` recreado y al día en **`oficina`** (con venv WeasyPrint) -- no en SDF1.
- **Memoria actualizada**: `project_pycelda_plantilla_guia_docente.md` (nuevo, historia completa de la tanda), `project_pycelda_arquitectura_decisiones.md` (bullet de `tipo == "General"`), `MEMORY.md` (pointer). El commit de myClaudeContext lo hace `Claude-pyCelda-Oficina` (se ofreció) -- recoge también estos cambios de pySigHor por ser repo compartido.

### Para próxima sesión

- **Ajuste adicional pendiente** que Manuel mencionó al cerrar, sin detallar -- preguntar.
- Siguiente pieza natural del render: escalar `generarGuiasPDF()` (`Admin`) o el flujo que setea `fecha_generacion_pdf`, sin lo cual el PDF oficial no llega a un usuario (solo la vista HTML).
- Backlog de #217: normalizar `ReferenciaBibliografica.tipo` es el primero, barato -- desbloquea el subbloqueo limpio de bibliografía.
- Deriva de `consultarEstadoGuias` (heredada de la Conversación 59) sigue sin issue.
- Confirmar máquina contra `machine-id.md` al arrancar. El clon de verificación vive en `oficina`.

---

*"Un documento oficial no debería salir sin el año: modelar la entidad completa es trabajo aparte, pero la constante de config cuesta una línea."*

---

## Conversación 61: v2 Frente A de la guía docente -- maquetación al formulario oficial, y el error de haberse basado en la guía vieja
**Fecha**: 2026-09-03 (noche) -- 2026-09-04
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor orquestador/revisor, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor, contexto limpiado a mitad para entrar fresco a v2), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto de la sesión

Continúa desde la Conversación 60 sin cortar sesión. Cerrada la tanda del v1 del render (PR #221, producción `13fcd94`), Manuel pidió: (1) escribir un `RESUMEN.md` del experimento de desarrollo con agentes en la raíz de pyCelda (publicación -- números del proyecto: ~20k LoC código, 7,8k tests, 23k RUP, 96 CU, 436 commits, 3,5 semanas de definición + 1,5 de construcción); (2) ajustes de maqueta del PDF.

### Desarrollo principal

#### 1. El diagnóstico que reabrió la maqueta

Manuel generó una guía, la aprobó, y no encontraba cómo generar el PDF. Diagnóstico: **no hay acción dedicada**. `fecha_generacion_pdf` solo lo sella `editar_semestre_guia` como efecto colateral (`guia.regenerar_pdf()`, DirectorGrado); `generarGuiasPDF()` (Admin, lote) especificado en RUP pero sin construir. Workaround: "Editar semestre -> guardar". Y `previsualizarGuia()` solo funciona para Profesor/DirectorGrado, no Admin (P3/opción a) -- si Manuel mira como Admin, 404.

Luego, revisando la cabecera repetida: la maqueta del v1 se basó **a ojo de `docs/GII-IYA009.pdf`** (una guía docente ya rellenada, formato antiguo) en vez de **`docs/PROPUESTA_PLANTILLA/Plantilla-GuiaDocente.pdf`** (el formulario oficial en blanco, 7 páginas, que Manuel también había puesto en el repo). El contenido salió bien (venía del `.docx`), el aspecto no. Renderizadas las 7 páginas del formulario oficial y contrastadas sección por sección: logo arriba izquierda (no centro), título en texto azul sin banda de fondo, secciones numeradas, celdas de etiqueta en azul saturado, campos "CENTRO"/"DOCENTE"/"EMAIL" (no "Facultad"/"Profesorado"/...). Manuel llevaba cinco ajustes sueltos reconstruyendo el formulario de memoria; se decidió una pasada de maquetación con `Plantilla-GuiaDocente.pdf` como única fuente visual.

#### 2. Discussion #224 -- v2, dos frentes

**Frente A -- maquetación al formulario oficial.** Todas las decisiones cerradas con Manuel: logo izquierda 75% + regla azul, título sin banda solo pág 1, secciones numeradas 1-6, celdas azul saturado, pie "Página X de Y" abajo derecha, **marca de agua diagonal "BORRADOR - NO OFICIAL" en todas las páginas** del PDF cuando `estado != Aprobada` (la vista HTML conserva la banda roja). 6 secciones siempre presentes con esqueleto: `_REQUISITOS_PREVIOS_AQUI_`, tabla de 10 actividades formativas en blanco (sustituye el marcador `ACTIVIDADES_FORMATIVAS_AQUI`), extraordinaria con texto fijo y "pendiente de concretar", 4 subsecciones fijas de bibliografía. "Interés y participación del alumno" NO es fila fija -- ponderación normal del profesor. Sin modelo, sin migración.

**Frente B -- `generarGuiaPDF()` para el usuario.** CU nuevo singular (DirectorGrado, `POST /guias/{id}/generar-pdf`, 409 si no Aprobada, reutiliza `regenerar_pdf()`), + cierre de #220 (`descargar_guia_pdf` Profesor-only -> `_tiene_acceso_a_guia`). **Manuel lo aparcó** ("no lo veo complejo") -- desglose cerrado en el hilo, sin construir.

Preguntas del desglose del constructor (8), resueltas: Análisis/Diseño de Frente A se tocan ligero; HTML conserva banda roja; ruta `/generar-pdf` no `/pdf`; 409; dos PRs; mapeo de bibliografía sobre valores reales de producción.

#### 3. El constructor entró fresco

Manuel limpió el contexto de `Claude-pyCelda-Oficina` para que entrara sin arrastre a v2. Briefing completo (bootstrap + encargo #224). Desglose RUP -> checkpoint de la prosa (8 fichas, 96/96 sin CU nuevo) -> revisión en clon dedicado.

**Deriva stale de #218 -- dos líneas, no una.** El barrido del constructor sobre "placeholder" cazó una (`04-desarrollo/README.md`); mi verificación independiente encontró la segunda (`editarSemestreGuia/README.md:26`). El patrón #213 recurrente: ninguna pasada única agota el árbol, conviene que barran los dos nodos por separado. Ambas dobladas en el PR-A.

#### 4. PR #225 -- código, un bloqueante

Plantilla reescrita a la maqueta oficial + `_contexto()` con flag `vista_html` (banda en HTML / marca de agua en PDF) + `_subseccion_biblio()` con mapeo defensivo. Prometeus consultó producción: `referencias_bibliograficas.tipo` tiene `Complementaria`/`Básica`/`Web` (seed), pero el frontend ofrece `"Webs de referencia"` y `"Otras fuentes de consulta"` -- **dos vocabularios**, columna libre sin validación. Registrado como **issue #226**, ligado al backlog #1 de #217. El mapeo trata ambos.

Verificación en clon dedicado con PDF real: 463/463 tests, maqueta fiel al formulario oficial. **Un bloqueante**: la marca de agua a 42pt con `left:0; right:0` hacía *wrap* a dos líneas y se recortaba por los dos bordes -- ilegible. Fix: `top:50%; left:50%; transform: translate(-50%,-50%) rotate(-45deg); white-space:nowrap; font-size:38pt` (commit `659e484`). Re-verificado: una línea diagonal limpia, centrada, tenue, repetida en las 3 páginas. Nits (cabecera de tabla a mayúsculas, prosa RUP sin corchetes) aplicados.

#### 5. Merge y despliegue

Merge `c21212f` (merge commit). Despliegue coordinado por pySigHor con Prometeus (el constructor no habla con Prometeus). Solo rebuild de backend (plantilla + módulo de render; sin migración, sin deps, sin env var, frontend intacto -- `deploy.sh` reconstruye caddy igual, mismo hash de bundle). Verificación: Prometeus rasterizó 3 PDFs en producción (Aprobada sin marca de agua, Borrador/EnRevisión con marca de agua diagonal, secciones 1-6, celdas azul saturado, pie "Página X de Y"); pySigHor `/api/health` 200 + visual en clon contra el SHA desplegado.

**Observación de Prometeus sin resolver**: `_REQUISITOS_PREVIOS_AQUI_` sale como literal en caja gris monoespaciada en el PDF -- Manuel lo aprobó (campo no modelado, backlog), pero se lee como una variable de plantilla sin resolver. Reconsiderar cuando empiecen a generarse PDFs de verdad.

### Estado del proyecto

- **pyCelda**: `main` y producción en `c21212f`. Render de la guía docente v1 + v2 Frente A en producción. Discussions #217 (`concluida`/`pendiente`), #218 (`concluida`/`aplicado`), #224 (`en-curso`/`pendiente` -- Frente B aparcado). Issues: #219, #220, #222, #223, #226. Catálogo 96/96. Tag `v0.6.0`. `RESUMEN.md` en la raíz (`1b8307a`).
- **pySesion**: sin tocar.
- **pySigHor**: esta Conversación 61 en `leConsultor`. Clon `pyCelda-verify-pysighor` en `oficina` con venv WeasyPrint 69, al día con `main`.
- **Memoria**: `project_pycelda_plantilla_guia_docente.md` reorganizado con bloques "ESTADO ACTUAL" + "PENDIENTES" arriba. Commit myClaudeContext `1a1d391` (más `cef40f6` de Prometeus).

### Para próxima sesión -- encargo activo

**Seguir ajustando la maqueta del PDF de la guía docente.** Manuel revisa los PDF de muestra y pide cambios; es iteración de plantilla (`guia_docente.html` + `_contexto()`), sin modelo. Pendientes concretos en `project_pycelda_plantilla_guia_docente.md` "PENDIENTES":

1. Más ajustes de maqueta según lo que Manuel vea.
2. `_REQUISITOS_PREVIOS_AQUI_` literal -> ¿"Pendiente"/"No aplica"?
3. Frente B (`generarGuiaPDF()` DirectorGrado + #220), aparcado, desglose ya cerrado en #224.
4. Backlog de #217 (7 gaps) -- normalizar `ReferenciaBibliografica.tipo` (#226) es el primero y barato.
5. `generarGuiasPDF()` en lote -- depende de `CursoAcademico`.

Confirmar máquina contra `machine-id.md` al arrancar. El clon de verificación vive en `oficina`.

---

*"La maqueta se basó en la guía vieja rellenada, no en el formulario oficial en blanco. El cliente lo detectó preguntando en qué me había basado -- la pregunta correcta antes de aceptar un iterar-ajuste-a-ajuste."*

---

## Conversación 62: purga "módulo"->"materia" (#252/#253, checkpoint sin cerrar) y diseño de #254 -- profesorado de la Guia sin mantenedor

**Hueco 61->62.** Este log se quedó en la 61. Entre medias hubo varias sesiones cuyo registro real vive en la memoria de proyecto, no aquí: cierre de Frente B / PDF-al-aprobar (#238), tanda de 8 issues técnicos (#240-#245) + tag **`v0.7.0`**, portada de guías (#239), y el **pase de cierre de issues de abajo arriba** -- #14 (→ #248/#249), #23, #181 (PR #250, FK real `AsignaturaGrado.asignatura_id`), #184 (PR #251, importar bibliografía/planificación entre `AsignaturaGrado` hermanas). Producción efectiva en `ab2febe`, `main` en `b6d7701`. Ver `project_pycelda_transferencia_rup.md` (índice), `project_pycelda_tanda_8_issues_tecnicos.md`, `project_pycelda_limpieza_issues_abiertos.md`, y las discussions [#246](https://github.com/mmasias/pyCelda/discussions/246)/[#247](https://github.com/mmasias/pyCelda/discussions/247). El diario narrativo se ha vuelto stub a favor del sistema de memoria (patrón ya anticipado en `feedback_memoria_un_fichero_un_hecho`).

### 1. Manuel creó tres issues; pySigHor los revisó y corrigió

- **#252**: la vista Admin de `AsignaturaGrado` (`AsignaturaGradoAdmin.tsx`) solo tiene "Volver al Grado"; la del DirectorGrado ya tiene el par "Volver al Grado" + "Volver a la materia". Añadir el segundo. Impacto RUP: la ficha `abrirAsignaturaGrado` documenta ese 2.º retorno como "exclusivo de DirectorGrado" -- deja de serlo.
- **#253**: botón "Volver al módulo" -> "Volver a la materia". Manuel lo amplió a **purga completa** de "módulo" (sinónimo de Materia) -> "materia" en UI **+ artefactos RUP de esas pantallas** (opción confirmada por él). Fuera: `Login.tsx`/`AdminLogin.tsx` ("Módulo académico"/"de Administración" = área de la app), y todo "módulo de código" en `03-diseño/`.
- **#254**: la delicada. Ver punto 2.

Encargo de #252+#253 al constructor (`Claude-pyCelda-Oficina`) -- una rama, un PR, con los `file:line` pre-rastreados en clon por pySigHor y la nota de Manuel de apoyarse en OpenCode para el barrido mecánico.

### 2. #254 -- debate largo, lento y socrático con Manuel; cerrado en discussion #255

Manuel condujo el análisis paso a paso ("muy, muy lentamente, sin adelantarnos"). pySigHor verificó cada afirmación contra el código y contra **datos de producción** (consulta de solo lectura vía Prometeus).

**Diagnóstico**: `guia.profesorado` (`guias_profesores`) es una copia materializada que **nunca se re-deriva** de `asignatura_grado.profesorado`. Se siembra al nacer la guía (o en la 1.ª asignación si la copia está vacía) y después nada la actualiza -- ni aprobar, ni `regenerar_pdf()`, ni editar, ni `desasignar`. `Guia.contenido` es el mismo tipo de campo (copia sembrada, patrón #191) pero **tiene mantenedor** (el profesor lo reescribe cada curso, y editarlo degrada `Aprobada->Borrador`). `Guia.profesorado` no tiene camino de edición: es el hueco. Producción: 6 de 108 guías divergen (1, 5, 13, 30, 64, 100), todas copia < plantilla.

**Solución acordada** (detalle en #255 y en `project_pycelda_profesorado_guia_254.md`):
- `aprobar()`/`escalar_a_aprobada()` re-derivan `guia.profesorado := list(asignatura_grado.profesorado)` (Fat Model).
- El Admin, al cambiar la plantilla de verdad y si la guía activa está `Aprobada` -> la pasa a `EnRevision` + fila de `HistorialCambio` (`autor_id=0` centinela, comentario "En revisión por cambio en los profesores que la imparten"), expuesta como banner. Otros estados: transparente.
- Vistas en la app -> plantilla **en vivo**, siempre. PDF/previsualización -> copia **congelada**, siempre.
- Solo guías activas; las archivadas (con #222) quedan congeladas. Consecuencia interina aceptada: al desasignar de todo + re-aprobar, el profesor pasa a ser borrable físicamente.
- Reconciliación de las 6 por opción (a): migración pone las `Aprobada` en `EnRevision`, Manuel re-aprueba por UI -- **prueba de aceptación del mecanismo con datos reales**.
- Arista **nueva en la máquina de estados de `Guia`**: `Aprobada -> EnRevision` por acción administrativa. Checkpoint de prosa RUP obligatorio.

**Error propio**: al publicar el primer análisis en #255 me inventé el node-id de la discussion y el comentario cayó en un repo público ajeno (`libigl/libigl` #2506); detectado en ~30 s, borrado, republicado en el sitio correcto. Método corregido: consultar el id, nunca construirlo.

### Estado del proyecto

- **pyCelda**: producción en `ab2febe`, `main` en `b6d7701` (RUP derivado encima, a propósito). Tag `v0.7.0`.
- **#252/#253**: checkpoint de prosa RUP del constructor pusheado a `cc/purga-modulo-materia-252-253` (`9bfb635`, 37 ficheros: RUP 4 fases + 10 SVGs + `generar_modelo_datos.py` + `DER.puml`/`DER.svg`). El constructor amplió a `RUP/00-modelo-del-dominio/README.md` + DER -- pendiente que pySigHor confirme o revierta. **Revisión de pySigHor en clon SIN HACER** (aparcada por saldo). Código del frontend escrito por el constructor pero fuera del checkpoint hasta el OK.
- **#254**: diseñado y cerrado en discussion #255. **Sin construir.**
- **pySesion**: sin tocar.
- **Memoria**: nuevo `project_pycelda_profesorado_guia_254.md`; `project_pycelda_limpieza_issues_abiertos.md` y `MEMORY.md` actualizados. Commit myClaudeContext de esta sesión (ver tag `stable-*`).

### Para próxima sesión -- encargos activos

1. **Revisar el checkpoint de #252/#253** en `cc/purga-modulo-materia-252-253` (`9bfb635`): `tsc`+`vite build`, 10 SVGs por contenido, grep "módulo" limpio, coherencia UI<->wireframe, la reescritura de la prosa de asimetría de `abrirAsignaturaGrado`, y decidir sobre la ampliación al Modelo del dominio + DER. Luego: el constructor mete el código -> PR -> revisión del PR -> despliegue coordinado con Prometeus (`./deploy.sh` estándar, sin migración de esquema).
2. **Encargo de #254** al constructor cuando Manuel dé el "adelante": checkpoint de prosa RUP primero (arista nueva en la máquina de estados de `Guia`, fichas en 4 fases, migración de datos para las 6). Detalle completo en discussion #255 y `project_pycelda_profesorado_guia_254.md`.
3. De fondo, el pase de issues sigue en **#219** (RA en vivo) y luego **#222** (`CursoAcademico`, del que #254 depende para "solo guías activas").

Confirmar máquina contra `machine-id.md` al arrancar. El clon de verificación vive en `oficina`.

---

*"Sí hay lógica, pero es invisible y está diseñada para un futuro que todavía no existe. `Guia.contenido` tiene quien lo mantenga; `Guia.profesorado` no tiene a nadie."*

---

## Conversación 63: #252/#253 y #254 a producción -- purga de "módulo", `Guia -- Profesor` re-derivado al aprobar, y tag `v0.8.0`

Continuación directa de la 62. Tres issues del pase de cierre entran en producción en la misma sesión.

### 1. #252 + #253 -- PR #256, `31486fd`

Checkpoint de prosa RUP (`9bfb635`, 37 ficheros) revisado en clon: barrido "módulo" (sinónimo de Materia) -> "materia" en UI + wireframes + prosa del clúster ActividadFormativa en 4 fases + `RUP/00-modelo-del-dominio/README.md` + `DER` (ampliación confirmada por Manuel), sin tocar el sentido-código ni "Módulo académico/de Administración". Reescritura de la asimetría de retorno de `abrirAsignaturaGrado` (#252: el Admin gana "Volver a la materia", arista nueva `ASIGNATURA_GRADO_ABIERTO --> MATERIA_ABIERTO`). Código (`3aba01b`) + 2 docstrings de backend. 558 tests, `tsc`/`vite build` limpios. Desplegado por Prometeus; el deploy reconcilió `main` con producción (arrastró los 4 commits solo-RUP de adelanto). El constructor **delegó el barrido a OpenCode** (job `f7dfe15d`, lista literal `old->new`, reparto por propiedad de fichero) -- salió limpio salvo 4 "del módulo" sueltos que cazó con grep repo-wide.

### 2. #254 -- PR #257, `5912db1`, tag `v0.8.0`

El grande. `Guia -- Profesor` era una copia materializada sin mantenedor. Ahora:
- `Guia.aprobar()` / `escalar_a_aprobada()` re-derivan la copia de `AsignaturaGrado -- Profesor` (Fat Model, `_sincronizar_profesorado()`).
- El Admin al cambiar la plantilla (`asignar`/`desasignarProfesorAAsignaturaGrado`) manda la guía activa `Aprobada -> EnRevision` -- **11ª transición** de la máquina de estados, administrativa -- + fila de `HistorialCambio` (`autor_id=0` centinela) + banner (`comentario_revision_por_profesorado`, patrón `comentario_rechazo`). `ultima_actualizacion_rol` gana "Administración".
- Vistas de la app leen la plantilla en vivo; PDF/previsualización siguen leyendo la copia congelada.
- Operación **atómica**: `asignar_profesor`/`desasignar_profesor` pasan de `commit()` a `flush()`, el helper `_revisar_guia_por_cambio_de_profesorado()` cierra la transacción (bifurcación real marcada por el constructor, aprobada -- 2 commits dejarían el bug de #254 como ventana de caída).

Checkpoint de prosa (30 ficheros, Modelo + Requisitos + Análisis) revisado en clon: 2 huecos (falta `consultarEstadoGuias`; header de changelog en una ficha). Código revisado con **sonda e2e propia** (HTTP, 9/9 aserciones sobre el escenario real) + 572 tests. Migración `migrar_guia_profesorado_254.py` (plan/apply, actúa sobre la divergencia real, idempotente, no toca `guias_profesores`).

Despliegue: `./deploy.sh` primero (el script importa el modelo nuevo), luego `apply`. El `plan` de Prometeus reveló que 2 de las 6 divergentes (guias 1, 13) ya estaban `EnRevision` -- el script las salta por diseño, mandó `{5,30,64,100}`. Manuel re-aprobó esas 4 por la UI (algunas de GIOI, usó la cuenta de pruebas "ibuprofeno" como DirectorGrado -- **la autorización 404-uniforme le bloqueó abrir por URL una guía de un grado que no dirige**, validación de seguridad gratis). `guias_profesores` 110 -> 115. Verificado copia == plantilla en las 4.

### 3. #258 abierto de camino

Manuel observó que se pueden aprobar guías con la planificación docente incompleta: el gate c1/c2/c3 vive solo en `enviarGuiaARevision()`, ni `aprobarGuia()` ni `escalarGuiaAAprobada()` re-chequean (deliberado -- acto de juicio). #254 lo destapó (guia 100 ya estaba aprobada-incompleta). [#258](https://github.com/mmasias/pyCelda/issues/258): indicadores de completitud junto a los botones de aprobar/rechazar, informativos no gate. Backlog, familia #219/#223.

### 4. Balance de delegación a OpenCode

Manuel pidió revisar si el constructor se apoya en OpenCode. Sí en #253 (transformación cerrada, lista literal), no en #254 (el contenido de cada ficha solo existe tras pensar el diseño). Criterio acordado, en memoria [[feedback_disenar_antes_de_delegar]]: al becario solo si es **transformación cerrada especificable sin escribir yo el contenido destino** -- no "¿parece repetitivo?". Y presupuestar siempre la verificación (`git diff` completo, no el `output.md`; grep repo-wide de la regla).

### Estado del proyecto

- **pyCelda**: producción `5912db1`, `main` `0b4ff97` (1 commit de dashboard por delante). **Tag `v0.8.0`**. Pase de cierre: cerrados #14/#23/#181/#184/#252/#253/#254; quedan **#219** (RA en vivo) y **#222** (`CursoAcademico`). Backlog estético de #217 después. #258 abierto.
- **pySesion**: sin tocar.
- **Memoria**: `project_pycelda_limpieza_issues_abiertos` + `project_pycelda_profesorado_guia_254` + `feedback_disenar_antes_de_delegar` actualizados; commit de `myClaudeContext` con el tag `stable-*` de esta sesión.

### Para próxima sesión

**#219** (`editarResultadoAprendizaje()` altera guías aprobadas). Plegar las deudas de la familia: `fecha_generacion_pdf` sucia al degradar; sin gate de estado para ediciones sobre `EnRevision` (test de #184 lo fija); y el arreglo `fecha` vs `estado`. Luego **#222** (`CursoAcademico`, el más grande -- `activarCursoAcademico()` solo está en Requisitos; `reemplazar_desde()` de #184 y el bucle de sincronización de #254 son reutilizables para el "clonar al nacer"). #254 depende de #222 para el matiz "solo guías activas".

Confirmar máquina contra `machine-id.md` al arrancar. El clon de verificación vive en `oficina`.

---

*"Madre mía, vaya semanita: le hemos dado un repaso apabullante."* -- Manuel, al cierre.

---

## Conversación 64: prep de la beta de profesores -- #259 (requisitos previos en vivo) y #262 (Admin monitorea la beta) a producción

**Fecha**: 2026-09-06 (tarde-noche)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (Asistente, sesión pySigHor orquestador/revisor, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

Continuación directa de la 63, desde `oficina`. Manuel: "tenía pensado abrir la tanda de #219, pero estoy considerando hacer algo antes" -> lo que quería era **dejar la aplicación en modo beta a un grupo de profesores** esta semana que estará fuera, con ajustes estéticos previos. Valoración de gravedad de los issues abiertos: ninguno bloqueante de seguridad/datos; el bloqueante estético real era el literal `_REQUISITOS_PREVIOS_AQUI_` crudo en todos los PDF/HTML de guía.

### Desarrollo

**1. #259 -- `AsignaturaGrado.requisitos_previos`, texto plano en vivo** (discussion #259, ítem 2 del backlog de #217). Debate de diseño: dónde vive el campo. Verificado contra el seed (817 filas): constante por AG (solo la placeholder `__` diverge) -> `AsignaturaGrado`, no `Guia` ni `Asignatura`. Manuel señaló que el CU de edición **ya existe** (`editarAsignaturaGrado`, DirectorGrado) -> el campo entra ahí junto a `contenido` (8.º campo); opción (a): lectura en vivo, el congelado retroactivo se decide en #219 junto con los RA (2.º atributo del mismo patrón). Checkpoint de prosa RUP -> código -> PR #261, merge **`0d0bb04`**. Migración aditiva + backfill de 23 AG del piloto (normaliza la familia "No aplica" a NULL). **Dos hallazgos**: dato de seed defectuoso (`GIOI__CSJ087` con los requisitos de Matemática Numérica, corregido a "No aplica" en `402e82d`, patrón #248/#249) y bug del `plan` pre-deploy (`ag.NULL`, fix `de383e5` + test de regresión). La revisión en clon no cazó el bug porque `create_all` crea la columna antes del `plan` -- lección para calibrar verificación de migraciones aditivas.

**2. Prep de la beta**. Manuel: beta abierta a cuentas `@uneatlantico.es` (dominio institucional, sin acotar), él actúa de DirectorGrado durante ella, todas las guías a Borrador antes de irse. Prometeus: `UPDATE guias SET estado='Borrador', fecha_generacion_pdf=NULL` (93 filas, backup previo). No hay estado `Archivada`. `historial_cambios` intacto.

**3. #262 -- Admin en `previsualizarGuia` + pantalla de monitoreo**. Al probar el gate de fase 1, Manuel descubrió que el panel de Admin no tenía ninguna vía a guías. **Fase 1** (PR #263, `e2229eb`): `/vista` gana Admin, gemelo de #220; se retira el `get_current_rol` que daba 403. #218 P3 fijaba el modelo, un §3 lo difirió por falta de plumbing. **Fase 2** (PR #264 + fix `266f8f0`): pantalla `ConsultarEstadoGuiasAdmin` (`/admin/grados/:id/guias`), botón `[Estado del curso actual]` en `GradoAdmin`, gate de `listar_guias_del_grado` ampliado, `ListaGuiasDelGrado` prop `modo` (fila Admin: Previsualizar + Descargar PDF con `tiene_pdf`), forward-compat #222. El debate de diseño de la fase 2 cayó por error en el canal de Prometeus; Manuel lo cortó y pidió recogerlo por escrito -> ratificado en 3 comentarios de #262. Recorrido validado por Manuel end-to-end (aprobó la guía 1 como DirectorGrado -> Admin la descarga).

**4. Dos delegaciones permanentes concedidas por Manuel** (directo a cada sesión, ver [[project_pycelda_infraestructura_despliegue]]):
- **Git del constructor**: commit/pull/PR/merge de todo lo que dirija pySigHor, sin OK por PR. Cambia el flujo: pySigHor aprueba en clon -> dice "merge" directo, el reporte a Manuel es posterior.
- **Escrituras a BD de Prometeus**: `apply` de migración + `UPDATE`/data-prep sin esperar el `!` de Manuel. Marco intacto (lo pide pySigHor, backup antes, verificación + reporte).

**5. Cierre de tanda**. Cerradas discussions #224, #255, #259 + las 8 viejas `concluida`/`aplicado` (#101/#114/#191/#196/#198/#200/#206). #217 sigue abierta (tracker de gaps 4-7 + #249). Issues nuevos abiertos de camino: **#260** (DER/diccionario stale tras FK de #181), **#265** (`abrirGuia()` 403 al Admin vs diagrama). Input docs actualizados (`mmasias_private` `dfe8ef1`/`0223781`; `inputAgenteDespliegue` lo llevó Prometeus).

### Estado del proyecto

- **pyCelda**: producción **`266f8f0`**, `main` **`feb1ccb`** (1 commit de `docs(seguimiento)` por delante). #259 y #262 cerrados y en producción. 108 guías en Borrador para la beta. Catálogo CU 101/101. Abiertos: #219 (siguiente), #222, #258, #260, #265, #248, #249.
- **pySesion**: sin tocar.
- **Beta**: lista para abrir. Falta solo el pase de curación de datos de Manuel.

### Para próxima sesión

**#219** (`editarResultadoAprendizaje()` altera guías aprobadas), ahora con **dos** atributos de `AsignaturaGrado` en vivo (RA + `requisitos_previos`) -- decidir materialización/congelado para los dos a la vez, plegando las deudas de familia (`fecha_generacion_pdf` sucia al degradar, gate de estado sobre `EnRevision`). Luego **#222** (`CursoAcademico`). Estético/datos (bibliografía #249, gaps 4-7 de #217, curación de `requisitos_previos`) a la vuelta de Manuel.

Confirmar máquina contra `machine-id.md` al arrancar. El clon de verificación vive en `oficina`.

---

*"Se me caen las lágrimas de la alegría."* -- Manuel, al ver los requisitos previos reales en producción.

---

## Conversación 65: tanda estética de la guía docente + `generarPlanificacionDocenteGenerica()`

**Fecha**: 2026-09-06 (noche, continuación directa de la 64 sin cortar sesión)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

La 64 cerró con `conversation-log` y memoria comiteados. Manuel siguió con una tanda de ajustes finos sobre la guía docente y la planificación docente, y de paso validó end-to-end el flujo de #254.

### Desarrollo

**1. Validación de #254 (sin cambios).** Manuel probó como Admin + Director: guía Aprobada -> Admin cambia profesorado -> guía a `EnRevisión` + banner, PDF sigue con el profesor viejo (copia congelada, deliberado); director re-aprueba -> PDF con los dos; camino inverso (quitar profesor) igual. "Nunca estuve más contento de haber estado equivocado." Todo es el comportamiento de #255. Confirmado: gestionar `AsignaturaGrado -- Profesor` es exclusivo del Admin, el director no tiene camino.

**2. #266/#267 -- color de fila en la planificación docente por `Sesion.tipo`** (reproduce la leyenda del SigHor original: `CLASE_TEORICA` celeste, `CLASE_PRACTICA`/`CLASE_LABORATORIO` verde, `CLASE_TEORICO_PRACTICA` amarillo, evaluaciones sin fondo). Mapa `tipo -> clase` en `frontend/src/sesionTipo.ts` (`Record` cerrado, tsc como verificación de cobertura -- no hay runner de tests en el frontend), leyenda compartida, en las dos vistas (profesor + revisor). + pie del medidor: `N sesiones (mínimo M)` **permanente** (antes solo mostraba "mínimo" si estaba incompleta) + `(faltan N)` rojo. Producción `ad0e238`.

**3. #268/#269 -- iteración de la plantilla del PDF**. Espaciado cabecera/cuerpo (`padding-bottom: 4mm` en la caja de margen `@top-left`). Saltos de página: `<thead>` real en las tablas de secciones 4 y 5 (antes `<tr><th>` suelto -> no repetían cabecera al partirse) + `display: table-header-group` + `table { break-inside: avoid }` + `h1/h2/h3 { break-after: avoid }` + `<div class="bloque">` en los bloques cortos de tamaño fijo. Prosa variable NO envuelta. Revisado con render de PDF real en clon (forcé la tabla de evaluación a 35 filas -> se parte repitiendo cabecera). Producción `8fc393e`.

**4. #270/#271 -- párrafo institucional fijo** de trazabilidad de autoría (10 % de horas lectivas a trabajo supervisado con evidencias), hardcoded entre secciones 4 y 5. Texto literal de Manuel. Producción `50a15af`.

**5. #272/#273 -- `generarPlanificacionDocenteGenerica()`** (CU nuevo, catálogo 101->102). Botón `[Crear N sesiones genéricas]` en el empty-state de la planificación docente: crea `Guia.sesiones_minimas` sesiones planas (`CLASE_TEORICA`, vacías, `vinculada=True`, numeradas 1..N) -> el medidor pasa a verde de una. Familia de `importarPlanificacionDocenteDeGuiaHermana()` (#184): persistencia real e inmediata, una fila de `HistorialCambio`. `<<choice>>` de vacío -> 409 si ya hay sesiones. Sin degradado (una guía vacía nunca está Aprobada, gate c3). Reflexión previa: N = `sesiones_minimas` (no 30 fijo), `vinculada=True` directo. Checkpoint de prosa RUP -> código+tests -> PR #273 -> merge `5675f74` -> seguimiento `6f8de26`. **Verbo pendiente de ratificar por Manuel** (mi +1: `generar` con precedente `generarGuiasPDF`, `Genérica` calificando `PlanificacionDocente`).

### Estado del proyecto

- **pyCelda**: producción **`5675f74`**, `main` **`6f8de26`** (1 commit de dashboard por delante). Catálogo CU 101->102. Guías en Borrador para la beta.
- **pySesion**: sin tocar.
- Issues abiertos: #219 (siguiente del pase de fondo), #222, #258, #260, #265, #248, #249.
- Issues nuevos abiertos hoy: #266, #268, #270, #272 (cerrados) + #265 (backlog).

### Para próxima sesión

- **Ratificar el verbo `generarPlanificacionDocenteGenerica()`** o pedir rename mientras solo lo toque RUP + endpoint + función frontend.
- Pase de fondo: **#219** (RA + `requisitos_previos` en vivo alteran guías aprobadas -- dos atributos, decidir materialización/congelado para los dos), luego **#222** (`CursoAcademico`).
- Confirmar máquina contra `machine-id.md` al arrancar. Clon de verificación en `oficina`.

---

*"Estupendo, como todo lo hecho hoy."* -- Manuel, al cierre.

---

## Conversación 66: hub `/inicio` tras login (`abrirInicio()`, #274/#276) + dos issues de backlog

**Fecha**: 2026-09-07 (desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

Arranque desde `oficina` (máquina confirmada, sesión renombrada a `Claude-pySigHor-Oficina`). Manuel deja los pendientes de fondo (#219/#222/#258, verbo de #272) para más adelante y trae un ajuste que considera más urgente para la beta: un profesor que **fue** director de grado (se le dio el rango y se le quitó) aterriza tras el login en `/grados` vacío y necesita un clic extra para llegar a sus guías.

### Desarrollo

**1. Diagnóstico (verificado contra código, no contra la queja).** El síntoma no es de un profesor puro -- ese ya aterriza directo en `/mis-asignaturas-grado` (#102). Es de un **ex-director**: `quitarDirectorGrado()` (`profesor.py`) solo hace `grado.directores.remove(director)` sobre la M:N `grados_directores_grado`; la fila de `directores_grado` **no se borra nunca** (deliberado, Análisis de `quitarDirectorGrado()` / discussion #18: "sigue resolviendo el email en el inicio de sesión"). `get_current_rol()` la ve -> `rol: director_grado` -> `/grados` -> `listar_dirigidos_por()` `[]` -> tabla vacía. La composición "fila persistente" + "prioriza DirectorGrado" (#93/#103) no se había trazado.

**2. Reflexión Opción 1 vs Opción C.** Opción 1 (guard `>= 1 grado` en `get_current_rol`) no cumple el requisito de Manuel ("ver ambos listados en la primera pantalla"): elige una sola pantalla. **Manuel elige C**: pantalla de inicio única (`abrirInicio()`) que compone "Mis guías" y "Mis grados". Más mantenible a largo plazo (modelo simétrico, menos routing condicional), no menos.

**3. discussion #274** -- propuesta + decisión C + 3 sub-preguntas (naturaleza RUP del hub, nombre, rutas). Auditoría del clúster (constructor) antes de prosa: **3 gaps**, verificados de forma independiente por pySigHor:
- **G1** (error mío en el cuerpo de #274): `/mis-asignaturas-grado` NO devolvía `[]` a un no-Profesor, lanzaba 403. La simetría hay que construirla en **los dos** endpoints. Corregido con comentario (tachado, sin editar in-place).
- **G2**: cambio de contrato observable de `/auth/me` (director con 0 grados: `director_grado` -> `profesor`).
- **G3**: el guard ingenuo (fila huérfana -> `profesor`) haría **regresión** para el ex-director que además no imparte -> `403 "Cuenta sin rol asociado"` -> bucle de login (`RequireSession` rebota). Resolución: `rol` nunca 403 para cuenta conocida; ex-director puro -> `rol = profesor`, hub con secciones vacías. Sin ramificar el `<<choice>>`.

**4. Modelado RUP (checkpoint Fase 1, `efd9f7e`, revisado en clon).** `abrirInicio()` = primitiva de navegación, **no cuenta, catálogo sigue en 102** (criterio de `abrirPanelAdministracion()`). `<<include>>` (no `<<extend>>`) de `abrirGrados()` + `abrirAsignaturasGrado()`. `iniciarSesion()` de 3 ramas `<<extend>>` a 2 (`abrirInicio()` / `abrirPanelAdministracion()`). El 3.er punto de extensión de #103 (doble identidad) **desaparece** -- la solución quita un caso especial. Estado `INICIO_ABIERTO` nuevo en contexto + seguimiento de Profesor y DirectorGrado; **Admin no se toca** (verificado byte a byte). SVGs regenerados con contenido real (grep, no hash).

**5. Fase 2 (código, `ac806c9`, PR #276).** `get_current_rol()`: `dirige_grados` = fila + `GradoRepository.contar_dirigidos_por(director.id) > 0`; ex-director -> `profesor`, nunca 403; `/auth/me` gana `es_profesor` + `dirige_grados`. `/api/v1/grados` y `/api/v1/mis-asignaturas-grado` -> variante `_opcional` + `[]`. Frontend: `Inicio.tsx` + `components/TablaMis{Guias,Grados}.tsx`, `Login.tsx` converge a `/inicio`, `Grados.tsx`/`MisAsignaturasGrado.tsx` reescritas sobre los componentes + "Volver a inicio", conservadas como deep links. RUP Fase 2: `secuencia.puml` de Diseño reescrito (callback solo comprueba existencia; `get_current_rol` resuelve en cada `/auth/me`), fichas Diseño+Desarrollo, líneas de recuento. **Verificado en clon con ejecución real**: `pytest` 604 verde, `npm run build` verde, matriz de rol (5 casos incl. G3 anti-bucle), `secuencia-admin.svg` fuente decodificada byte-idéntica (`java -jar plantuml -decodeurl` -- solo re-layout por versión de jar).

**6. Merge + despliegue.** `main` = `b16e2a5` (merge #276). Prometeus: `./deploy.sh` puro (sin migración -- cero cambios en `models/`), backup `pycelda.db.bak-PRE276-*`, 5/5 smoke checks (`/inicio` 200; endpoints `[]`-en-vez-de-403 con cuentas reales; `/auth/me` de los 6 directores sin regresión; rama huérfana simulada -> `profesor` nunca 403; hash de bundle). `.deployed-commit` = `b16e2a5`. Verificación independiente adicional de pySigHor contra producción (`/`, `/inicio`, `/login` 200; `/api/v1/grados`, `/auth/me` sin cookie 401).

**7. Backlog abierto de camino.**
- **#275** -- filas huérfanas de `directores_grado`: ni `quitarDirectorGrado()` ni `eliminarProfesor()` las limpian. Ya no bug funcional tras el guard, deuda de datos. 4 opciones (borrado en cascada / flag activo / script puntual / ligar a `CursoAcademico`). Familia histórico-vs-vivo de #219/#222.
- **#277** -- protocolo de modo mantenimiento / bloqueo de acceso durante despliegues, para la beta (a petición explícita de Manuel, "luego lo fumamos"). 5 opciones (página de mantenimiento en Caddy por flag / middleware backend / combinadas / invalidación de sesiones por epoch / solo proceso).

### Estado del proyecto

- **pyCelda**: producción **`b16e2a5`** (`main` = `b16e2a5`). Catálogo CU **102** (`abrirInicio()` no suma). Guías 104 Borrador / 4 Aprobada (Manuel probando el flujo de aprobación). Beta de profesores en curso.
- **pySesion**: sin tocar.
- discussion #274 **cerrada** (`estado:concluida` / `resultado:aplicado`).
- Issues abiertos: **#219** (siguiente del pase de fondo), #222, #258, #260, #265, #248, #249, **#275** (nuevo), **#277** (nuevo).

### Para próxima sesión

- Fumar **#277** (protocolo de despliegue con la beta viva) y **#275** (huérfanas de `directores_grado`).
- Pendientes de fondo intactos: **verbo `generarPlanificacionDocenteGenerica()`** sin ratificar; **#219** (RA + `requisitos_previos` en vivo), luego **#222** (`CursoAcademico`), luego #258.
- Confirmar máquina contra `machine-id.md` al arrancar. Clon de verificación en `oficina`.

---

## Conversación 67: tanda de pulido UI durante la beta -- vocabulario Instrumento (#279), badges de estado (#281), jerarquía de texto en tablas (#283)

**Fecha**: 2026-09-07 (continuación de la 66 sin cortar sesión)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

Con el hub `/inicio` (#274/#276) ya en producción, Manuel deja de nuevo los pendientes de fondo y trae tres ajustes de UI de una sola pasada, aprovechando que la beta está viva. Los tres: un PR, cero backend, `./deploy.sh` puro, gestionados de principio a fin sin checkpoints intermedios.

### Desarrollo

**1. #278/#279 -- "Ponderación de Evaluación" -> "Instrumento de Evaluación"** (`b16e2a5` -> `9b401aa`). La pantalla de la guía nombraba la entidad "Ponderación", pero el **diccionario de datos y el Modelo del dominio (README §41-42) ya la definen como "instrumento concreto de evaluación"** (`PonderacionEvaluacion` -> `SistemaEvaluacion`, con `descripcion`/`ponderacion` propios; varios instrumentos por categoría). El cambio alinea la UI con vocabulario que ya existía. Alcance decidido por Manuel: **solo strings visibles** -- clase del modelo, CU, rutas y API intactos; "Ponderación" cuando significa el **%** se queda. Addendum: 1.ª tabla `Descripción` -> `Instrumento`; 2.ª tabla (`SistemaEvaluacion`) gana columna `Descripción` (`s.descripcion` ya venía; el `tipo` es enum de 2 valores, dos filas iguales eran indistinguibles). **G1**: error propio en el cuerpo del issue -- afirmé que `/mis-asignaturas-grado` ya devolvía `[]` a un no-Profesor (falso, 403), premisa no verificada.

**2. #280/#281 -- badge de color de `Guia.estado`** (`9b401aa` -> `aac6f9a`). "Reflexionemos". Badge (no fondo de fila -- chocaría con `.error` del medidor y con el fondo por `Sesion.tipo` de #266). **Semántica, no decoración**: Aprobada verde, **EnRevisión ámbar** (cola del director, tiene que saltar -- no el azul claro que propuso Manuel al principio), Rechazada rojo, **Borrador neutro** (`#e5e7eb`, un paso sobre el zebra; el autor lo trabaja, no grita). 3 señales + reposo. Texto siempre visible (color aditivo). Arregla "EnRevision" -> "En revisión". Pieza patrón #266: `estadoGuia.ts` (`Record` cerrado) + `EstadoGuiaBadge` + `LeyendaEstadosGuia`. **Superficie: 8 sitios de render** -- mi brief listó 3, la revisión en clon sacó 3 más (`AsignaturasGrado.tsx`, `RechazarGuia`, `RevocarAprobacionGuia`). RUP: leyenda + wireframes de 5 CU.

**3. #282/#283 -- jerarquía de texto en tablas** (`aac6f9a` -> `704a53e`). "Reflexionemos". 1.ª columna (identificativa) a tamaño base, resto a `0.875rem` (el "texto secundario" que ya usa `button`). **Mecanismo A** (decidido): clase de tabla + selector posicional (`table.jerarquica td:not(:first-child)`, dos selectores). Asume identificativa siempre primera -- Manuel: "si rompemos la regla visualmente es fácil de detectar". De paso se cablea `.nota` (colgada sin regla). Tablas: `TablaMisGuias`, `ListaGuiasDelGrado`, `AsignaturasGrado`, `TablaMisGrados` -- esta **además reordena** a `Nombre | Código | Estado` (era el contraejemplo). Fuera por ahora: tablas de números, `PlanificacionDocente`. **La revisión cazó 2 SVG de wireframe stale**: el constructor concluyó "no hay SVG que regenerar" tras `find RUP -name '*.svg'` (los renders viven en `images/RUP/`, 136 ahí). Regenerados en `660dbed`. El constructor anotó la lección en su memoria de proyecto (`feedback_svg_wireframe_viven_en_images`).

### Método

Tres ciclos seguidos con autonomía de lote. La revisión en clon con ejecución real cazó algo real en las tres (G1, 3 spots de superficie, 2 SVG stale) -- "el orquestador verifica ejecutando, no sobre el resumen del constructor" sigue pagando. Pausa a mitad para que Manuel limpiara el contexto del constructor antes de #282; encargo reenviado autocontenido (rol + autorización + puntero al issue).

### Estado del proyecto

- **pyCelda**: producción **`704a53e`** (`main` = `704a53e`). Catálogo CU **102**. Beta de profesores en curso. Cero backend en toda la tanda.
- **pySesion**: sin tocar.
- Issues abiertos de fondo: #275, #277, #219, #222, #258, #260, #265, #248, #249. Verbo de #272 sin ratificar.

### Para próxima sesión

- Fumar **#277** (protocolo de despliegue con la beta viva) y **#275** (huérfanas de `directores_grado`).
- **#219** (RA + `requisitos_previos` en vivo), luego **#222**, luego #258. Verbo de #272.
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 68: continuación del pulido de la beta (evaluación, tablas del profesor) + primer hallazgo de la beta de un profesor

**Fecha**: 2026-09-07/08 (continuación directa de la 67, sin cortar sesión; desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

La 67 cerró con #279/#281/#283 en producción. Manuel siguió con más ajustes de UI encontrados usando el producto y en la revisión de la guía docente, y de camino llegó el primer hallazgo sustantivo de la beta (un profesor "dándole con palo").

### Desarrollo

Cinco PRs de pulido, todos **cero backend**, `./deploy.sh` puro, gestión de lote completa sin checkpoints. Detalle en la memoria [[project_pycelda_pulido_ui_beta]] (sección Conv. 68).

- **#285/#286** (`46e1087`) -- "Reflexionemos". Dos `SistemaEvaluacion` del mismo `tipo` eran indistinguibles en la sección "Evaluación". Helper `sistemaEvaluacion.ts` -> `"Descripción (Tipo)"` con regla de colapso (si `descripcion` vacía o `== tipo` -> solo `tipo`). Cabecera `Descripción` -> `Instrumento` en `AbrirGuia`. Medidor (subtotales + Total) a `0.875rem`. Hallazgo de camino del constructor: hay **dos stylesheets** (`index.html` `<style>` + `src/index.css`) que duplican `.nota`/`.error`/`body`/`table` -> la premisa de #282 (".nota colgada sin regla") era inexacta -> issue **#287**.
- **#288/#289** -- "primero el instrumento, luego el sistema": swap de columnas en la tabla de Evaluación.
- **#290/#291** -- feedback de un profesor: `TablaMisGuias` gana columna "Cuatrimestre" + orden `semestre -> curso -> nombre -> grado`; `AsignaturasGrado.tsx` gana orden `curso -> semestre_default -> nombre` (addendum -- verifiqué que estaba sin ordenar, #235 solo tocó `Materia.tsx`); botón "Mis asignaturas" en las 3 pantallas hijas de la guía.
- **#292/#293** -- Manuel: Curso+Cuatrimestre adyacentes rompen la tabla -> quitar ambas columnas, mantener el orden.
- **#294/#295** (`28d7a16`) -- quitar también "Materia" de `TablaMisGuias` -> `Asignatura | Grado | Carácter | Estado guía`. Wireframes de "Mis guías" alineados al componente (añaden "Grado" que faltaba, cierra el follow-up de #291).

**Hallazgo de la beta -> issue #296** ([[project_pycelda_hallazgo_beta_gate_enrevision]]). El profesor de Programación Web dejó dos pruebas en una guía real:
1. Inyección HTML (`<strong>` en `Sesion.descripcion`) -- **falló bien**: `guia_docente.py:89` usa `autoescape=select_autoescape(["html"])` y React escapa. Se guarda crudo, se renderiza escapado.
2. `POST /guias/{id}/sesiones` con la guía en `EnRevisión` -- **funcionó**. Autenticado (cookie de Google, es Profesor de esa AG -- `imparte()` gatea, sin IDOR). Verificado en código: `crear_sesion` no chequea estado, no llama `confirmar_guardado()`, **no escribe `HistorialCambio`**; `ponderacion_evaluacion.py`/`referencia_bibliografica.py` ni importan `HistorialCambio`. Solo `generar-genericas` y los imports (#184) registran. `confirmar_guardado()` degrada `Aprobada -> Borrador` pero no toca `EnRevisión` -- deuda asumida en #184, listada en los pendientes de #219.

**Error propio mío**: dije dos veces a Manuel (en la reflexión y en el feedback de su respuesta al profesor) que `crear_sesion` escribe en `HistorialCambio`. Falso -- atribuí mal una línea `confirmar_guardado()` de `generar_planificacion_docente_generica`. Lo corregí antes de que enviara la respuesta. Reafirma [[feedback_verificar_resumen_antes_de_reportar]] (aplica a afirmaciones propias sobre el repo).

**No es brecha de seguridad**: usuario autorizado, su guía, capacidad legítima. Es integridad de flujo (`EnRevisión` no está congelada) + falta de rastro. Lección general de la beta: toda regla de flujo que vive solo en render condicional del frontend es una sugerencia, no un contrato -- va a salir más de esta clase.

### Estado del proyecto

- **pyCelda**: producción **`28d7a16`** (`main` = `28d7a16`). Catálogo CU **102**. Cero backend en toda la Conv. 68. Beta en curso.
- **pySesion**: sin tocar.
- Issues cerrados esta sesión (verificados en prod por pySigHor): #285/#288/#290/#292/#294. Sin cerrar por descuido del constructor: #266/#268/#270 (Conv. 65), #278/#280/#282 (Conv. 67).
- Issues abiertos de camino: **#296** (hallazgo beta, familia #219), **#287** (CSS duplicado), **#284** (PDF `SistemaEvaluacion`).

### Para próxima sesión

- **#296** y **#277** son los siguientes de la beta. Auditoría del clúster de mutaciones de contenido (gate de estado + rastro en historial) para #296.
- Verbo de #272 sin ratificar. Pase de fondo **#219** -> **#222** -> #258.
- Cerrar los issues stragglers (#266/#268/#270/#278/#280/#282) -- están todos en producción.
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 69: auditoría del 2.º profesor de la beta (`deAuditoriaDP`) -- #303 límite de contenido + #298 suelo de ponderación a producción

**Fecha**: 2026-09-08/09 (desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Contexto

Un segundo profesor de la beta (colega de Manuel, distinto del de Programación Web de #296) entregó un **informe de pruebas estructurado** del rol Profesor (`Informe_de_pruebas_pyCelda.pdf`): 3 fases (exploración libre, orientación por interfaz, adversarial API vs. UI), **15 hallazgos + 3 propuestas de mejora**, priorizados, con repro, citando issues del repo. Manuel: "reflexionemos sobre él sin aún hacer nada", luego "crea los issues con prefijo `deAuditoriaDP`... para ir valorándolos uno a uno".

### El informe valida el núcleo

Aislamiento entre profesores (404 uniforme en lectura y escritura; probó IDs contiguos, rutas directas a sub-recursos, IDOR de cuerpo), firma JWT, validación de envío a revisión en servidor, autoescape en las dos superficies -- ninguno se rompió bajo pruebas dirigidas.

### Issues creados (`deAuditoriaDP`)

15+3 -> **6 issues nuevos + comentarios en 4 existentes** (no duplicar). Detalle en [[project_pycelda_auditoria_dp]].

- **#297** planificación docente ausente del PDF oficial (H-6, alta -- pregunta de alcance)
- **#298** suelo `>0` por instrumento de ponderación (H-3 + wording H-10)
- **#299** señales de UI al editar la guía (H-11/H-15/H-16/H-18 + P-3)
- **#300** cronograma: orden fijo, numeración con huecos, longitud (H-7/H-8/H-12 + P-2)
- **#301** errores con nombres internos + dato histórico (H-10 resto + H-14)
- **#302** importar planificación docente desde Excel (P-1 -- ciclo RUP propio)
- **#303** límite de tamaño en `Guia.contenido`
- Comentarios: #296 (H-2/H-13, el 2.º profesor reprodujo el gate de `EnRevisión` de forma independiente y lo amplía), #249 (H-9), #266 (H-5), #300 (`AsignaturaGrado.contenido`)

### #303 -- límite de `Guia.contenido` (10.000 caracteres) -> producción `7e0d8c4` (PR #304)

- Método de Manuel: medir el máximo real de producción, x2, redondear. Prometeus (solo lectura): 108 guías, **max real 4.801**. El pegote de ~213.606 chars del 1.er profesor ya no existe (Manuel lo limpió a mano); el bloat del freelist lo reclamó el **`VACUUM` de Prometeus (2026-09-09, sin deploy)**. Límite: **10.000**.
- Grep del constructor **antes de codificar**: no hay schema de creación de `Guia` (el contenido nace como copia de `AsignaturaGrado.contenido`). El `max_length` va solo en `GuardarBorradorRequest.contenido`. Mi premisa "los dos schemas" era falsa.
- Check en el router (`HTTPException(422, detail=str)` antes de sincronizar, rechazo atómico), **no** `Field(max_length=)` de Pydantic (daría `[object Object]` en el frontend -- pyCelda no tiene handler de `RequestValidationError`). Constante `LIMITE_CONTENIDO_GUIA` en `models/guia.py`. Frontend `maxLength` + contador. RUP: tope como barrera de entrada, no precondición de dominio (sin `<<choice>>`).
- Verificado en el clon (`pytest` 607, `build` verde) + en producción por Prometeus.

### #298 -- suelo `>0` por instrumento de ponderación -> producción `459e421` (PR #305)

- H-3: el backend valida el máximo pero no el mínimo -> acepta 0 y negativos. `SistemaEvaluacion` ya tiene `ponderacion_minima`/`maxima`; nunca había un `validar_minimo`.
- **Modelo del dominio (aclarado por Manuel)**: `minima`/`maxima` acotan la **suma** de instrumentos (`enviarGuiaARevision`) **y también** el instrumento individual (`validar_maximo`). Un instrumento: `> 0` estricto y `<= ponderacion_maxima` (opción B: permite "examen final único = 100%").
- Fix: staticmethod `PonderacionEvaluacion.ponderacion_valida(p) = p > 0`, check en crear+editar antes de `validar_maximo`. De paso, H-10: `"...del SistemaEvaluacion"` -> `"...del sistema de evaluación"`. Sin migración.
- **Error propio**: en el brief de delegación afirmé "`minima/maxima` son la horquilla de la suma, no cotas por instrumento" sin verificarlo. Es ambas cosas. El constructor lo transcribió al docstring; lo cacé en mi revisión del PR y pedí `--amend`. Ver [[feedback_verificar_modelo_dominio_antes_de_decidir]] (reincidencia).
- Verificado en el clon (`pytest` 617, `build` verde) + en producción por Prometeus.

### Estado del proyecto

- **pyCelda**: producción **`459e421`** (`main` = `459e421`). Catálogo CU **102**. Beta en curso.
- **pySesion**: sin tocar.
- Cerrados esta sesión (verificados en prod): **#303**, **#298**.
- Abiertos de la auditoría: #297, #299, #300, #301, #302.
- `VACUUM` del freelist de SQLite: hecho por Prometeus el 2026-09-09 (autorizado por Manuel directo, sin deploy; page_count 306->248, freelist 53->0, ~232 KB reclamados, integrity + recuentos intactos, `.deployed-commit` sigue en `459e421`).

### Para próxima sesión

- **#297** necesita decisión de alcance de Manuel (¿el cronograma es parte de la guía oficial?). **#299** es tanda multi-parte de frontend. **#300** necesita migración. **#302** es ciclo RUP propio.
- Sigue pendiente: **#296** + **#277** + #275 (beta), verbo de #272, pase de fondo **#219** -> **#222** -> #258.
- Stragglers de housekeeping sin cerrar: #266/#268/#270/#278/#280/#282 (en producción).
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 70: `VACUUM` del freelist, incidente wifi de aeropuerto, #306 granularidad de fecha imprecisa

**Fecha**: 2026-09-09/10 (continuación directa de la 69, desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### `VACUUM` del freelist de SQLite

Manuel autorizó a Prometeus directamente. Hecho el 2026-09-09, sin deploy: backup `pycelda.db.bak-PREVACUUM`, `VACUUM` + `PRAGMA optimize` con el backend arriba. `page_count` 306 -> 248, freelist 53 -> 0, fichero 1.253.376 -> 1.015.808 bytes (~232 KB reclamados). Recuentos e `integrity_check` intactos. `.deployed-commit` sin cambio (`459e421`). Cierra el fleco que dejó el pegote de ~213k chars de la beta (#303/H-12).

### Incidente wifi de aeropuerto (no del servidor)

Manuel, fuera, no podía acceder a `https://mmasias.cloud-ip.cc/` -- primero error genérico, luego `ERR_CONNECTION_RESET`. Diagnóstico:

- Producción **sana**: 200 en raíz y `/api/health` desde internet pública (yo, `WebFetch`) y desde el router (Prometeus, su curl sale por el router). Cert Let's Encrypt válido 69 días. Contenedores `Up`. DNS dinámico correcto (`mmasias.cloud-ip.cc` -> `88.9.129.247` = IP pública actual).
- Prometeus: 75 s de tail del log de caddy durante los reintentos de Manuel -> **cero conexiones nuevas de IP externa**. El RST ocurre antes de llegar al servidor. Sin `fail2ban` (no instalado), sin rate-limit ni filtrado por IP en el Caddyfile.
- Manuel confirma que está en un **wifi de aeropuerto** sin datos móviles disponibles. Causa: DPI/SNI-filtering del aeropuerto, que corta por categoría los dominios de DNS dinámico (`cloud-ip.cc`).
- **Nada que arreglar.** Salida para Manuel: VPN / Cloudflare WARP, o esperar a otra red.

Nada tocado en producción.

### #306 -- granularidad fina de `fechaImprecisa()`

Petición de Manuel: en la columna "Última actualización" de la lista de guías del director/Admin, granularidad fina cerca y gruesa lejos. Diseño cerrado con Manuel en dos rondas (banda de 1-4 meses; "ayer" vs "hace un día"; "hace un momento" para < 1 h). `frontend/src/fecha.ts` reescrito:

| Δ | Texto |
|---|---|
| < 1 h (incl. futuro) | `Hace un momento` |
| mismo día | `Hoy` |
| 1 día | `Ayer` |
| 2-6 días | `Hace {dos..seis} días` |
| 7-27 días | `Hace {una/dos/tres} semanas` (`floor(dias/7)`) |
| 28 días - ~4,5 meses | `Hace {un..cuatro} meses` (`round(dias/30)`, tope 4) |
| `round(dias/30) >= 5` (≈135 días) | `Hace mucho tiempo` |

Números en palabra, contrato de salida intacto (`.toLowerCase()` en el call site). Único call site `ListaGuiasDelGrado.tsx`. Frontend puro, `./deploy.sh` puro. Verificado con recorrido runtime de 23 valores contra el spec en el clon + bundle `index-DQdWtkmy.js` en producción (Prometeus confirma que ya no contiene "esta semana"). PR #307, merge **`cb8918f`**.

### Estado del proyecto

- **pyCelda**: producción **`cb8918f`** (`main` = `cb8918f`). Catálogo CU **102**. Beta en curso.
- **pySesion**: sin tocar.
- Cerrado esta sesión: **#306**. `VACUUM` hecho.
- Auditoría abierta sin cambio: #297, #299, #300, #301, #302.

### Para próxima sesión

- Igual que al cierre de la 69: **#297** necesita decisión de alcance de Manuel; #299/#300/#302 son tandas mayores; beta **#296**+#277+#275; verbo de #272; pase de fondo **#219** -> **#222** -> #258; stragglers de housekeeping #266/#268/#270/#278/#280/#282.
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 71: listado de copias de seguridad en Admin (#308, `consultarCopiasSeguridad()`), catálogo 102 -> 103

**Fecha**: 2026-09-11 (desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

### Reflexión previa (sin construir nada)

Manuel: "que tan complejo resulta poner, en la pantalla del administrador, un listado simple que muestre todas las copias de seguridad". Antes de opinar, pedí a Prometeus los hechos de infraestructura. Diagnóstico: **dos familias de backup físicamente separadas** -- puntuales (volumen Docker, el backend ya los ve) y diario (repo Git privado del host, fuera de Docker, el backend no lo ve). 5 formatos de nombre distintos acumulados. La pregunta no era "cuánto cuesta programarlo" sino si el listado cruza una frontera de infraestructura.

Expuse tres caminos (solo puntuales / montar el repo privado entero / manifiesto que unifica sin exponer nada de más) con sus trade-offs. Manuel: **Fase 2 (manifiesto), listar sin descargar.**

### Diseño del contrato compartido

Fijé el esquema **antes** de delegar, porque cruza dos repos/nodos que no se hablan entre sí: `backups_manifest.jsonl` en la raíz del volumen `pycelda-db` (el mismo directorio de `pycelda.db`), JSON Lines, solo append, 5 campos (`timestamp`, `familia`, `archivo`, `tamano_bytes`, `motivo`). Delegación en paralelo, sin bloqueo mutuo: Prometeus (infraestructura) + constructor (app), ambos contra el mismo esquema fijo.

### Prometeus -- infraestructura

El backup puntual **no vivía en ningún script** -- era un `docker run cp` manual del runbook. Lo convirtió en `pycelda-db-backup-puntual.sh <LABEL>`. Append integrado en los dos generadores. Backfill: 33 puntuales + 12 diarios = 45 líneas. Una decisión de interpretación consultada y confirmada (fecha real parseable del nombre se respeta aunque falte el label, no degrada a `mtime` sin necesidad). El propio backup del deploy de #309 (`PRE309`) se auto-anotó -> 46 entradas verificadas en producción, funcionando de punta a punta.

### Constructor -- app (PR #309, `cc/copias-seguridad-admin`, 2 commits)

- Backend: ruta del manifiesto derivada del `engine` de SQLAlchemy (no hardcodea `/data`), parseo defensivo (nunca revienta con una línea corrupta), `require_admin`, sin prefijo `/admin/` (precedente de catálogos top-level).
- Frontend: fecha exacta, deliberadamente sin reutilizar `fechaImprecisa()` de #306 -- para diagnóstico de incidente la precisión importa. Sin botón de descarga.
- RUP -- CU nuevo completo: `consultarCopiasSeguridad()`, verbo verificado contra la Nomenclatura del proyecto antes de decidir (no `abrirX()`, `CopiaSeguridad` no es entidad de `modeloDominio.puml`). Entrada en `diagramaContextoAdmin.puml` + `actoresCasosUsoAdminOperativa.puml`, ficha completa sin `<<choice>>`.
- **Catálogo 102 -> 103**: preguntó antes de tocarlo (correcto, no era parte del issue). Sweep acotado: sube el total con la aritmética de por qué este CU está fuera del modelo por capas L0-L10; no toca las fracciones de progreso por fase ni el dashboard de seguimiento (housekeeping diferido, mismo patrón que 4 bumps anteriores).

Verificado en el clon (`pytest` 623, build verde, `plantuml -checkonly` en 4 puml, 5 SVG por contenido) y en producción (Prometeus: 200/46 entradas, 401/403 correctos).

### Incidente menor de malla

Mientras se esperaba el ajuste de catálogo, la sesión constructora quedó `idle` con el mensaje encolado sin drenar -- una sesión interactiva no procesa mensajes entre sesiones hasta su siguiente turno propio, y sin nadie interactuando con ella no se dispara sola. Manuel la desatascó preguntándole directamente en su terminal.

### Estado del proyecto

- **pyCelda**: producción **`c40ac8d`** (`main` = `c40ac8d`). **Catálogo CU 103** (subió por primera vez desde 102 en varias sesiones). Beta en curso.
- Cerrado esta sesión: **#308**.
- Housekeeping nuevo, no bloqueante: dashboard `99-seguimiento/README.md` a 103/103 -- mismo saco que #266/#268/#270/#278/#280/#282.

### Para próxima sesión

- Igual que antes: **#297** necesita decisión de alcance de Manuel; #299/#300/#302 son tandas mayores; beta **#296**+#277+#275; verbo de #272; pase de fondo **#219** -> **#222** -> #258.
- Housekeeping acumulado: #266/#268/#270/#278/#280/#282 + dashboard de seguimiento (103/103).
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 72: lista de profesores en Admin -- columna "Asignaturas" (#310) + fusión Nombre/Email (#312)

**Fecha**: 2026-09-11/12 (desde `oficina`)
**Participantes**: Manuel (Usuario), Claude Sonnet 5 (pySigHor orquestador, `Claude-pySigHor-Oficina`), `Claude-pyCelda-Oficina` (constructor), `Claude-pyCelda-Prometeus` (despliegue)

Dos peticiones directas de Manuel, no de la auditoría, sobre `Profesores.tsx`. Ninguna necesitó CU nuevo ni migración.

### #310 -- columna "Asignaturas" (PR #311, `414ebc4`)

Reflexión: el join ya existía (`asignaturas_impartidas()`, usado solo en la ficha de detalle) pero en bucle sobre el listado sería N+1 (54 profesores). Diseño: método agregado `contar_asignaturas_por_profesor()`, una sola consulta `GROUP BY`. `ProfesorResponse` gana `num_asignaturas_grado`. El constructor probó la propiedad "una sola consulta" con un test real (`event.listen(before_cursor_execute)`, cuenta sentencias emitidas) -- no solo el resultado. Revisé el efecto colateral de reutilizar `ProfesorResponse` en profesorado anidado (cae a `0` sin significado ahí) -- inerte, ningún frontend lo lee en esos contextos. Nota cruzada no bloqueante dejada en #222 (cuando exista `CursoAcademico`, este recuento debería acotarse al curso vigente). Verificado por Prometeus con contraste directo: `manuel.masias` (id 1) = 10, igual que la query SQL directa.

### #312 -- fusión Nombre + Email (PR #313, `2637021`)

Manuel propuso el nombre como enlace `mailto:` para ahorrar espacio. Antes de construir, comprobé el precedente del proyecto: **cero `<a>`/`mailto:`/`<Link>` en todo el frontend** -- la navegación es siempre un botón explícito. Se lo señalé como reflexión (no objeción ciega): el `mailto:` introduciría dos patrones nuevos a la vez y ocultaría el email como texto legible/copiable. Propuse la alternativa -- nombre+email apilados en la misma celda, email en `.nota` (clase ya existente) -- y Manuel la aceptó. Implementación con guard correcto para no duplicar el email cuando `nombre` es `null`. RUP: el wireframe de PlantUML no puede apilar dos líneas en una celda -- el constructor lo documentó con honestidad en vez de fingir una aproximación literal.

Ambos PRs verificados en el clon (`pytest`, build, `plantuml -checkonly`, SVG por contenido) y en producción por Prometeus.

### #314 -- Admin puro bloqueado en `/panel-administracion` (PR #315, `65deb39`)

Origen atípico: no vino de Manuel ni de la auditoría, sino de Prometeus, como efecto colateral de una orden de Manuel fuera de mi canal (alta directa de `jesus.pena@uneatlantico.es` como admin vía `ADMIN_EMAILS`). Prometeus, al comprobar el login real, encontró que `/panel-administracion` expulsaba a `jesus.pena` con 403 pese a que su cookie de Admin era válida, y me lo escaló en vez de tocar código de aplicación -- separación de responsabilidades correcta.

Verifiqué contra el código real antes de abrir issue: `get_current_rol()` (detrás de `GET /auth/me`, guard único de `RequireSession` para *todas* las rutas autenticadas del SPA, Admin incluido) nunca miraba el claim `rol=admin` del token -- solo resolvía vía `Profesor`/`DirectorGrado`. Los 3 admins previos tienen también esas filas, así que nunca se disparó el 403, pero además resolvían mal en silencio (`profesor`/`director_grado`, nunca `admin` -- el tipo `Rol` del frontend ni incluía `"admin"`). Diseño cerrado en #314: guard temprano por claim del token, mismo patrón que `require_admin()`/`get_current_admin_email_opcional()`, sin tabla `Admin` real. Efecto secundario deliberado: los 3 admins previos pasan a resolver `admin` correctamente.

Verificación en dos capas: la mía (clon aislado) incluyó compilar `main` y la rama del fix por separado y comparar el hash del bundle JS resultante -- byte-idéntico, confirma que el cambio de tipo TS es puramente de compilación. Prometeus verificó en producción con la cookie real de `jesus.pena` (`/auth/me` -> 200 `rol=admin`) y comprobó de oficio, sin que se lo pidiera, que `manuel.masias` no sufre regresión cruzada entre su cookie admin y su cookie normal.

### Estado del proyecto

- **pyCelda**: producción **`65deb39`** (`main` = `65deb39`). Catálogo CU **103** (sin cambio, #314 es corrección de un CU existente). Beta en curso.
- Cerrado esta sesión: **#310**, **#312**, **#314**.

### #297 -- corrección de seguimiento (no de código)

Manuel pidió "repásame #297". Al releer el issue completo con `gh issue view --json comments` salió que **ya lo había respondido él mismo el 2026-09-08** ("no es parte de este proyecto: es parte de pySesion") -- decisión tomada el mismo día que se abrió, en un comentario directo, sin pasar por una sesión mía. Mi memoria/agentes lo arrastraron como "ABIERTO, necesita decisión de Manuel" durante las Conversaciones 70, 71 y 72 sin releer el issue. Contrastado contra el dominio de pySesion (su `Sesion` es la ocurrencia real de clase/asistencia, vinculada a la guía docente de pyCelda que la provee, no la replica) -- la decisión de Manuel encaja: el cronograma-como-registro-oficial pertenece a pySesion, no a pyCelda. Cerrado #297 en pyCelda con esa nota; sin issue espejo en pySesion todavía (sigue en Requisitos desde 2026-08-30, se retoma cuando ese frente se reanude). Lección de método: `feedback_releer_comentarios_issue_antes_de_repetir_estado.md` -- releer comentarios de un issue con `gh`, no solo la ficha de memoria, antes de repetir su estado en un backlog que se copia sesión a sesión.

### #316 -- sincronización de READMEs con el catálogo real (housekeeping, 2026-09-12)

Manuel repasó también #299 (lo dejó para cuando esté en ordenador -- estaba con la app móvil en un vuelo) y de paso pidió mirar si el README raíz mostraba datos correctos. No: stale desde `a82277f` (2026-09-04) -- "99/99, 90/99, 497 tests" cuando el catálogo real llevaba cerrado en 103/103 desde #308. Manuel lo autorizó como mecánico ("Adelante"). Diseño resuelto antes de delegar (catálogo 103/103, 94/103 con código real -- verificado por grep que los mismos 9 CU de `Admin` de siempre siguen sin código, 627 tests backend) para que el constructor solo editara prosa + regenerara el SVG del dashboard (self-loop de `consultarCopiasSeguridad()`). PR #317 (`491553a`): dos rondas -- primera con 2 referencias a "102" sin actualizar en el dashboard (líneas describiendo el catálogo *actual*, no una cifra histórica de una tanda concreta), devueltas y corregidas. Desviación de proceso documentada por el constructor: el `curl` a plantuml.com quedó bloqueado por su clasificador de auto-mode, usó el jar local `plantuml-1.2026.7.jar` -- verifiqué independientemente comparando paleta de colores y conteo de elementos SVG contra el render anterior del servidor público: idénticos salvo el delta exacto de un self-loop nuevo, mismo `<?plantuml 1.2026.7?>`. Sin código de aplicación, sin deploy -- `main` (`491553a`) queda un paso por delante de producción (`65deb39`).

### Para próxima sesión

### Manuales de usuario -- Profesor y Director de Grado (#318..#337)

Encargo directo de Manuel, no de la auditoría: manuales de usuario reales (intro "qué puedes hacer" + capítulos detallados +, para Director/Admin, orden para montar un programa). Descubrimiento de camino: `pyCeldaPublico`, repo público ya existente y sincronizado a mano por Manuel desde antes de mi rol -- no lo tenía en el radar. Descarté hacer público el repo privado entero (historial de hallazgos de seguridad en su issue tracker) y publiqué ahí en su lugar, directamente yo (trabajo de publicación cross-repo, no de desarrollo pyCelda) -- sincronización completa del catálogo RUP de camino (llevaba desde 08-18 sin tocar, 394 ficheros).

**Piloto Profesor (#318)**: 5 rondas de corrección de Manuel sobre el mismo manual -- tono infantil ("pyCelda es la aplicación donde..."), segunda persona ("tus asignaturas"), doblete de género ("director o directora", sin precedente en el proyecto), descripción de columnas obvias por su nombre. Cada corrección se documentó como regla concreta con ejemplo antes/después (ver [[project_pycelda_manuales_usuario]] y `feedback_amistoso_no_condescendiente.md` de pyCelda). **Director de Grado (#329) aplicó las 5 reglas desde el principio, sin ninguna ronda de corrección** -- confirma que la calibración transfiere bien documentada así.

Verificar el manual contra la UI real (no contra RUP ni `PROPUESTA_WIREFRAME`, desactualizado) tuvo efecto colateral de QA gratis: cazó 3 fugas de jerga interna a usuarios reales que ninguna auditoría previa había encontrado -- #320 (`SistemaEvaluacion` en un mensaje de error), y sobre todo **#331** (las pantallas Rechazar/Revocar/Editar semestre mostraban literalmente `"Fuera de alcance de esta rebanada"` en su cabecera a un director real) y #332 (columna `"AsignaturaGrado"` sin traducir). Los tres, corregidos y desplegados.

Enlaces desde la app real en `Login.tsx` (`<sub>`, pedido explícito) e `Inicio.tsx` (sin `<sub>`), URL compartida en `frontend/src/manualUsuario.ts`.

### Manual de Admin (#338) + tanda de derivados (#340-#343) -- 2026-09-13

Manuel dio el visto bueno explícito ("Adelante con el manual de admin!") tras el cierre del de Director. Diseño cerrado en #338 con las 6 reglas de calibración desde el inicio (las 5 de Profesor/Director + registro impersonal reforzado) y un aviso explícito de alcance: **Cursos académicos** (#222) y **Generar guías PDF** masivo aparecen deshabilitados en `PanelAdministracion.tsx`, no documentarlos como funcionales. PR #339 (`ab64e4b`, docs-only): 8 capítulos, calibración limpia a la primera igual que Director -- confirma que el volumen mayor (58 CU frente a 46/22) no exigió cambiar de método; se mantuvo la delegación directa al constructor, sin OpenCode, decisión ya cerrada y no reabierta.

Escribir el manual contra la UI real cazó, de nuevo, hallazgos genuinos -- esta vez seis, de los que abrí 4 issues:

- **#340** (la más seria de las cuatro fugas de jerga de toda la iniciativa): `AbrirGuia.tsx` mostraba de forma **permanente** (no tooltip, no caso límite) un párrafo con tres jergas a la vez -- "actor Profesor", "fuera de alcance de esta rebanada" y "DirectorGrado" -- a cualquier director al abrir una guía que no puede editar.
- **#341**: nombres de clase interna (`AsignaturaGrado`, `DirectorGrado`, `PonderacionEvaluacion`) literales en un botón real (`+ Crear AsignaturaGrado`) y varias frases de confirmación/bloqueo. El constructor amplió el grep que le pedí y encontró 2 casos más no reportados en su primer barrido.
- **#342** (no es jerga, es dato sucio): el campo `Carácter` de una asignatura de grado era una lista cerrada (`<select>`) al crear pero texto libre (`<input>`) al editar. Al corregirlo, el constructor detectó que la propia lista cerrada estaba incompleta -- el seed real (`asignaturas_grado.json`, GII/GIOI) usa también "Prácticas Externas" y "Trabajo Fin de Grado", ausentes del catálogo original. Corregido con una lista compartida de 5 valores + fallback para no forzar un cambio silencioso si hay algún dato aún más raro en producción.
- **#343**: enlace al manual de Admin en `AdminLogin.tsx`, mismo patrón simétrico que Profesor/Director.
- Manuel decidió además renombrar el tooltip "Fuera de alcance de esta rebanada" (8 ficheros restantes tras el fix de #340) a "Funcionalidad en construcción" -- wording de producto, no bug, bundleado en el mismo PR.

Todo en PR #344 (`a109bfe`), verificado por mí (tsc + vite build, grep de cierre de "rebanada"/"AsignaturaGrado" sin restos, contraste directo del seed JSON para #342) y desplegado por Prometeus con evidencia de bundle/health/grep del bundle servido. **Las cuatro fugas de jerga cazadas en toda la iniciativa de manuales (#320/#331/#332/#340) están cerradas y en producción.**

### Mapa de dependencias del sistema (#345/#347) + limpieza de terminología (#349) -- 2026-09-13

Con los tres manuales cerrados, Manuel pidió "reflexionemos" sobre representar la jerarquía de dependencias de los elementos principales para que el Admin sepa "qué cuelga de qué" -- una simplificación del modelo de dominio, explícitamente "que no vulgarización". Cerré el diseño antes de delegar: dos categorías de relación irreductibles (contención estricta vs. catálogos asignados en cascada, no poseídos) que un árbol único falsearía. Manuel decidió, ante la pregunta: pieza **compartida** entre los tres manuales (no solo Admin) + tabla de **responsable por bloque** + **diagrama PlantUML/SVG** (primera imagen de los manuales, hasta ahora solo texto).

El constructor cazó un error real mío en la tabla de responsables antes de tocar nada -- justo como le pedí ("para y dímelo, no ajustes en silencio"): había marcado "Asignatura de grado" como Admin puro, pero es mixta igual que Materia (Admin lo administrativo, Director el contenido académico vía un endpoint propio distinto). PR #346: 11 bloques, 6 categorías de color (el constructor añadió una 6ª, "Compartida", para Guía docente, que no encajaba en mis 5 originales), enlazado desde los tres manuales.

Manuel pidió después orientación top-down en vez de izquierda-derecha (#347/PR #348) -- verificado esta vez **renderizando el SVG real con Chrome headless**, no solo con grep de etiquetas, para confirmar visualmente que no había solapes (técnica nueva, reutilizable).

De camino, dos falsas alarmas de "no carga" durante la revisión de Manuel -- ambas resultaron ser el wifi del aeropuerto filtrando dominios "no mainstream" (primero `mmasias.cloud-ip.cc`, luego específicamente `raw.githubusercontent.com` mientras `github.com` cargaba bien), confirmado por él al llegar al avión. Detalle en [[project_pycelda_infraestructura_despliegue]] de la memoria de pySigHor -- ya van 3 veces.

Ya con el mapa publicado, Manuel notó que varios manuales decían "corresponde avisar a administración" -- término informal, confundible con una oficina real, en vez del rol "Admin" ya establecido en el propio mapa. #349/PR #350: 11 apariciones corregidas en 6 ficheros, distinguiendo con cuidado "panel de administración" (nombre real de pantalla, se queda) de "administración" como sujeto de una acción (pasa a "Admin"); una no era simple renombrado (`redactarLaGuia.md` atribuía a un "administración del grado" único cosas que reparten Admin y Director). Se me escapó un caso capitalizado que ni mi grep ni el del constructor pillaron a la primera (ambos en minúsculas) -- corregido en una segunda vuelta, lección de grepear con y sin `-i`.

Toda esta tanda (#345/#347/#349) es docs-only, sin código de aplicación -- no hizo falta desplegar.

### Navegación de capítulos (#351/#353) + discussion pyFedatario (#355) + reorden de UI (#356) -- 2026-09-13/14

Cierres rápidos de camino: tabla de navegación anterior/índice/siguiente en los 19 capítulos de los tres manuales (#351, PR #352), luego retoque de formato pedido por Manuel tras verlo publicado -- quitar `<sub>` (renderizaba mal) por `<div align=center>` (#353, PR #354).

**Discussion #355**: Manuel propuso marcar la guía docente con checksum o firma digital para que un lector externo verifique su autenticidad. Reflexioné dos caminos (checksum+servicio de consulta vs. firma digital) y los publiqué en una discussion para debatir, sin cerrar diseño. Manuel añadió un tercer camino -- personalizar el hash por alumno destinatario, para disuadir la circulación de guías entre alumnado -- que resultó estructuralmente disruptivo: pyCelda no tiene ningún concepto de "Alumno" en su dominio. Resolución de Manuel: esa funcionalidad es externa a pyCelda, un proyecto hermano futuro ("pyFedatario", nombre provisional, mismo patrón de frontera que pySesion) que consumiría pyCelda pero emitiría sus propias guías personalizadas. Sin arrancar, solo capturado en memoria.

**#356**: Manuel dio feedback guiado, actor por actor ("te voy contando hasta que termine"), sobre la página de guía del Profesor -- dos hallazgos: las secciones de solo lectura (RA/MD/AF) interrumpen el flujo de lo editable, y los botones "Gestionar" quedan enterrados después de su tabla en vez de junto al título. Verificados ambos contra el código real antes de escribir el issue. Generalicé el patrón (autorizado explícitamente: "procede donde consideres pertinente") a las pantallas equivalentes de Director (`Materia.tsx`, `AsignaturaGrado.tsx`) y Admin (`AsignaturaGradoAdmin.tsx`), reutilizando la clase `.nota` ya existente. El constructor, con el contexto recién limpiado por Manuel, verificó todo contra el código sin discrepancias y además encontró por grep amplio 3 pantallas más con el mismo defecto (`MateriaAdmin.tsx`, `Profesor.tsx`, `ResultadosAprendizaje.tsx`), aplicando el mismo criterio por analogía sin necesitar preguntar. PR #357, 7 ficheros, desplegado y verificado por Prometeus contra el bundle servido.

Corrección menor de camino (#358, PR #359): Manuel había pedido el atenuado en el título, pero aclaró después que era para el contenido -- `.nota` movido del `<h2>` al `<table>` en las mismas 9 posiciones, título normal.

### Tipografía de botones + azul institucional (#360) -- 2026-09-14

Manuel pidió reflexionar antes de tocar nada ("para poder verlos antes de cambiarlos") -- publiqué un Artifact HTML con 4 opciones de fuente de botón, renderizadas con el lienzo real de la sección Bibliografía de `AbrirGuia.tsx` y los colores/paddings reales de `index.css`. Le gustaron las tres sans-serif y me pidió elegir: **Source Sans 3** (pareja histórica de Merriweather, diseñada por Adobe para acompañar una serif de lectura). De camino pidió el azul institucional de la universidad para el botón primario -- corrigió un hex erróneo al vuelo (`#287cc0` -> `#337ab7`), lo apliqué en el propio artefacto antes de que decidiera. PR #361, diff idéntico a lo especificado, en producción sin incidencias.

### Diagnóstico -- "asignaturas hermanas" IYA025, sin bug (2026-09-14)

Manuel reportó que "Estructuras de datos y algoritmos I" de Informática e IOI no funcionaban como hermanas para importar bibliografía/planificación (#184). Diagnóstico completo sin tocar nada, con Prometeus haciendo 3 consultas de solo lectura sucesivas: `asignatura_id` ya coincidía entre GII/GIOI (backfill de #181 sano, sin bug de enlace), el backfill del resto de GII/GIOI también estaba bien (1 sola discrepancia de 21, correcta -- TFG). El código real exige además guía origen `Aprobada`; Manuel confirmó que había probado antes de que se aprobara la guía de GII (06-09). **Cero bug, cero fix** -- funciona ya con los datos actuales, confirmado en vivo por Manuel. Lección escrita en `feedback_diagnosticar_antes_de_asumir_bug.md`.

### Planificación docente: editor en tabla (#362) + botón Duplicar (#364) -- 2026-09-14

Manuel señaló la planificación docente como "la parte más pesada" del flujo del Profesor -- ingreso uno a uno -- y pidió reflexionar antes de actuar sobre tres vías (duplicar, alta en tanda, importar de Excel/txt). Verifiqué primero el código real: `crearSesion()`/`editarSesion()` ya eran peticiones triviales, el peso estaba en el ciclo de navegación (pantalla dedicada por sesión), y el repo ya tenía el motor de alta en bloque (`reemplazar_desde`/`generar_genericas`, del propio #184/#272) reutilizable. Dos `AskUserQuestion`: fuente del contenido ("depende del profesor, pero tengo ascendente para proponer un estándar de hoja de cálculo" -- deja viva una Fase 2 de importación con plantilla cerrada) y prioridad ("alta en tanda primero").

**#362/PR #363**: `PlanificacionDocente.tsx` pasa a editor en tabla in situ -- alta y edición de sesiones sin saltos de pantalla, guardado por fila (no en bloque, para no arriesgar 30-40 filas ante un fallo de red a mitad de edición), reutilizando los dos endpoints existentes sin tocar backend. `CrearSesion.tsx`/`EditarSesion.tsx` retiradas. En la revisión encontré un bug real que el propio constructor había señalado como zona delicada: el `onChange` del `<select>` de tipo guardaba en el mismo tick síncrono que la actualización de estado local, leyendo `sesiones`/`filasNuevas` por closure de React antes de que el `setState` se aplicara -- el PUT/POST mandaba el tipo anterior, no el elegido. Corregido en el mismo PR con override explícito más `sesionesRef`/`filasNuevasRef` ("latest ref") para el camino de reintento por guardados solapados, que tenía el mismo problema. Verificado línea a línea antes de mergear. Desplegado por Prometeus (`dcce9f3`), que además confirmó por su cuenta el diff de "cero cambios de backend" antes de desplegar.

Mid-turn, Manuel pidió reflexionar sobre un botón "Duplicar" junto a "Eliminar". Encajaba como complemento, no sustituto, de la tanda ya cerrada. Dos decisiones con `AskUserQuestion`: copiar tipo+descripción completos (no solo tipo) y colocar la copia justo debajo del origen -- esto último exige backend nuevo (renumerado atómico de las sesiones posteriores), porque `Sesion.numero` es hoy un correlativo simple sin mecanismo de insertar-en-medio. **#364/PR #365**: `SesionRepository.duplicar()` + endpoint nuevo, devuelve el envelope completo `AbrirPlanificacionDocenteResponse` (no solo la fila nueva) para que el frontend no tenga que re-derivar numeración a mano -- lección directa del bug de #362. El PR incluyó tests de backend cubriendo duplicar la primera, la del medio (verificando que la anterior NO se renumera) y la última -- los ejecuté yo mismo antes de mergear (5 passed), no me bastó con el reporte. Prometeus verificó el diff de esquema (sin migración) y probó el endpoint con un id inexistente antes de desplegar, sin tocar datos reales de producción. Desplegado (`d1af9d4`), verificación cruzada con `curl` al bundle servido.

### Estado del proyecto

- **pyCelda**: producción `.deployed-commit` = `main` = **`8c178d6`** (#362/PR #363 + #364/PR #365 + #368/PR #369 + #370/PR #371 + #372/PR #373 + #374/PR #375 + #376/PR #377 + #378/PR #379 + #380/PR #381 + #382/PR #383, todos cerrados). Catálogo CU sin cambio. Iniciativa de manuales+mapa, reorden de UI y tipografía de botones completas y en producción; planificación docente con editor en tabla y botón Duplicar también en producción; 34/35 pantallas del patrón `CabeceraPagina` en producción, solo `PanelAdministracion.tsx` pendiente.
- Cerrado esta sesión: #345/#347 (mapa de dependencias), #349 (terminología), #351/#353 (navegación de capítulos), #356/#358 (reorden UI + corrección), #360 (tipografía + azul institucional), #362 y #364 (planificación docente: editor en tabla + Duplicar), #366 (manual de Profesor actualizado con el nuevo flujo, sin tocar #360), #368 (tabla "Mis guías" con columnas más cortas + manual retirado de `Inicio.tsx`), #370/#372/#376 (componente `CabeceraPagina`, aplicado en 34 pantallas), #374 (info general de `AbrirGuia.tsx` en 2 columnas), #378/#380/#382 (Referencias Bibliográficas y Ponderaciones: columnas + textarea + clase `.nowrap`). Discussion #355 abierta para más debate (checksum propio de pyCelda, Caminos A/B, sin cerrar).

**Nota de camino (#366, 2026-09-14)**: Manuel pidió reflejar en el manual el cambio de #362/#364, pero explícitamente no la tipografía de botones (#360) -- criterio claro: cambio de comportamiento sí se documenta, retoque estético no. Capítulo actualizado con el mismo método/constructor/reglas que el resto de manuales, publicado en `pyCeldaPublico` = `fdc0957`.

**Nota de camino (#368, 2026-09-15)**: mismo día, Manuel notó desde `/context` (revisando su propia consola) que la tabla "Mis guías" partía "Estado guía"/"Abrir guía" en dos líneas, y aprovechó para pedir quitar el enlace al manual de `Inicio.tsx` (ya en Login). Verifiqué antes de delegar que "Estado guía" era además la única excepción de 8 tablas del proyecto -- las otras 7 ya usaban "Estado" a secas, así que el cambio corrige una inconsistencia real, no solo el wrap. `TablaMisGuias.tsx` es el componente compartido por `Inicio.tsx` y `MisAsignaturasGrado.tsx` -- un solo sitio resuelve ambas pantallas. PR #369, verificado por Prometeus con grep del bundle servido (0 apariciones de los strings viejos).

**Nuevo hilo -- patrón CabeceraPagina (#370, 2026-09-15)**: accidente de canal -- Manuel comentó a Prometeus en vez de a mí una reflexión sobre botones de salida mal posicionados (mezclados con el toolbar de acciones en `Inicio.tsx`/`AbrirGuia.tsx`/`PonderacionesEvaluacion.tsx`), Prometeus lo notó y me lo reenvió. Su análisis de código era correcto, pero la cifra de alcance que dio ("39 ficheros") no lo era -- verifiqué yo mismo antes de fijar el diseño: 13 con "Volver a X" + 4 con "Cerrar sesión", 17 en total. Descarté extender `RequireSession.tsx` (envuelve TODAS las rutas) para un "Cerrar sesión" global -- habría añadido el botón a las 13 pantallas internas donde nunca ha estado. En su lugar, `CabeceraPagina.tsx`: componente de presentación pura, título a la izquierda + botón(es) de salida apilados a la derecha (Manuel decidió explícitamente: cuando hay dos, se apilan, no se colapsan). Extraer el componente ya (no repetir 17 veces) fue criterio propio, coherente con el patrón ya establecido del proyecto. Esta tanda solo tocó `Inicio.tsx`, deliberadamente acotado. PR #371, producción `a70d05a`.

**#372, mismo día**: extendido a las 13 pantallas restantes con "Volver a X" en un solo PR de 6 commits por familia. Caso más delicado, `AbrirGuia.tsx` (dos modos + banner de éxito efímero con su propio botón "Volver al listado de guías"): condicioné el botón de la cabecera a `modoRevisor && !banner` / `!modoRevisor` para no duplicarlo, y confirmé leyendo el fichero completo que el botón dentro del banner quedó intacto. Rename "Mis asignaturas" -> "Volver a mis asignaturas" aplicado de camino. PR #373, producción `384cd84`. Detalle completo en [[project_pycelda_cabecera_pagina]]. Manuel pidió también, en medio de esta tanda: diferir el ritual de cierre de sesión a bajo demanda (ver [[feedback_ritual_cierre_bajo_demanda]]) -- por eso esta entrada se escribe sin commit/push inmediato.

**#374, mismo día**: microajuste puntual -- el bloque de información general de `AbrirGuia.tsx` (Semestre/Estado/Profesorado/3 fechas, 6 `<p>` en columna) pasa a grid de 2 columnas (Semestre/Estado/Profesores | las 3 fechas), más rename "Profesorado"->"Profesores" en esa etiqueta. PR #375, producción `f76e241`.

**#376, mismo día**: Manuel identificó un tercer nivel de jerarquía (crear/abrir/editar un elemento individual de un catálogo, ej. instrumento de evaluación, referencia bibliográfica, profesor, materia) y preguntó si "Guardar" debía moverse al aplicar el patrón. Reflexión sin ambigüedad real: tras retirar "Volver al listado" del toolbar, queda un único botón de acción sin ningún rival al lado -- "Guardar"/"Editar" no se mueven, se quedan donde ya estaban. Manuel autorizó el alcance completo de una vez ("Adelante: completo. ¡Con valor!") tras verificar yo el número real de ficheros (21 en el grep bruto, 20 tras excluir `AbrirGuia.tsx`) -- cometí dos errores de conteo propios en el proceso (dije "20" y luego "19"), que el constructor detectó verificando su implementación contra mi lista completa antes de comitear, en vez de asumir cuál de los dos números tenía razón. PR #377, producción `efb4551`. Detalle en [[project_pycelda_cabecera_pagina]].

**#378, mismo día**: dos microajustes en Referencias Bibliográficas -- reorden de columnas (Referencia/Tipo/Vinculada/botonera, antes Tipo/Referencia/Vinculada) con Tipo+Vinculada pasando a `.nota` (clase ya existente, "metadato secundario en celda") para que la columna de botones no se apriete; y el `<textarea>` de Referencia (Crear y Editar) gana `rows={4}` + ancho completo, mismo patrón que el de Contenido en `AbrirGuia.tsx`. PR #379, producción `7ce2ce6`.

**#380, mismo día**: los botones (Abrir/Eliminar/Cancelar) seguían apilándose pese a #378 -- la tabla no tiene `table-layout: fixed`, así que cualquier celda puede envolver su contenido en varias líneas. Descarté un ancho fijo en px porque esa celda cambia de tamaño según el estado (normal vs. confirmación de "Eliminar", bastante más largo) -- un ancho pensado para el caso corto recortaría el de confirmación. Solución: clase `.nowrap` (`white-space: nowrap`) en `index.css`, aplicada solo a esa celda -- el navegador le da el ancho que necesite en cada estado y cede el resto a la columna de Referencia. PR #381, producción `6dd8164` -- primer deploy con CSS cambiado desde #360, confirmado por Prometeus a mano (la Regla 5 del script de despliegue solo vigila el bundle JS). Manuel reflexionó después, sin pedir cambio, sobre si un modal de confirmación habría evitado el problema de raíz -- respondí que sí lo evitaría por diseño, pero no lo cambiaría: rompería la consistencia del patrón de doble pulsación ya extendido en decenas de pantallas, y sería la primera pieza de overlay/modal en un proyecto que hasta ahora usa solo elementos HTML planos. Manuel declaró su criterio general: "efectividad por encima de estética, sin sacrificar la estética en la medida que sea posible" -- guardado en `user-perfil.md`.

**#382, mismo día**: Manuel notó el mismo apilamiento en `PonderacionesEvaluacion.tsx` cuando la descripción del instrumento es larga -- mismo patrón exacto que #380, la clase `.nowrap` ya existía, solo hizo falta aplicarla (una línea). PR #383, producción `8c178d6` -- CSS bundle sin cambio (confirmado por hash idéntico), coherente con reutilizar la clase ya existente en vez de crear una nueva.

**#386, mismo día**: Manuel, mirando `/grados/1`: "lo que debería ir a la derecha es Mis grados, ¿no te parece?". Tenía razón -- `Grado.tsx` se escapó de #372/#376 porque su salida no dice "Volver a X" literal: vive dentro de `NavGrado.tsx`, una barra de 6 pestañas compartida por **5 pantallas** (`Grado`/`Materias`/`AsignaturasGrado`/`ResultadosAprendizaje`/`ConsultarEstadoGuias`). "Mis grados" sale de `NavGrado` a `CabeceraPagina` en las 5. PR #387, producción `a2337bb`.

**#388, mismo día**: Manuel: "¿habría que aplicarlo al admin también?" -- sí, `PanelAdministracion.tsx`, la última pieza conocida. Mismo tratamiento que `Inicio.tsx` en #370. PR #389, producción `a0ee026`. **Declaré el patrón "completo, 40/40"** -- error, ver #390.

**#390, mismo día**: Manuel encontró 2 huecos más (Universidades, `/admin/grados/1/materias`) tras el "cierre". Esta vez hice un barrido exhaustivo de las 84 páginas (`CabeceraPagina` importada vs. cualquier botón de salida presente) -- salieron **13**, no 2: 7 listados de Admin ("Volver a X") + 6 de la familia `Asociar*`/`Definir*` (gemela de `Desasociar*`/`Eliminar*`, con "Volver"/"Cancelar" a secas en vez de "Volver a X"). PR #391, producción `f4aef95`. **Lección de método, escrita en `project_pycelda_cabecera_pagina.md`**: declarar "completo" tras un grep de texto literal no basta -- cada familia nueva de pantallas usa su propio vocabulario de salida; solo el barrido exhaustivo por-página cierra el tema de verdad.

**Corte de luz en casa de Prometeus (mismo día)**: la IP pública cambió al reconectar, el DDNS del router no se autoactualizó (`mmasias.cloud-ip.cc` siguió apuntando a la IP vieja). Diagnóstico conjunto con Manuel (servidor sano confirmado por Prometeus vía `curl --resolve` contra `127.0.0.1`), corregido a mano en el panel de ClouDNS por Manuel, resuelto con la propagación normal de TTL. `f4aef95` (PR #391) se desplegó ya resuelto el incidente. Sin daño real, sin pérdida de datos.

**Nuevo hilo -- pantalla de Auditoría, `consultarHistorialCambios()` (#392, mismo día)**: Manuel, tras el incidente: "¿qué podríamos añadir al módulo de administración que no cueste mucho?" -- "el listado de las bitácoras que estamos registrando". Confirmé antes de diseñar: `HistorialCambio` existe y se escribe desde 7 puntos del código, nunca expuesto. Diseño con Manuel en vivo: dos columnas (feed crudo de 50 + índice de autores), navegación a pantalla nueva por autor (no filtro en la misma vista, "apeguémonos al KISS"). CU nuevo, catálogo 103->104. PR #393, producción `fc363a4`. Detalle completo, incluida la resolución de `autor_id` (no es un único espacio de IDs), en `project_pycelda_auditoria_historial_cambios.md`.

**Iteración rápida sobre la Auditoría, mismo día, en cadena** (cada una su propio issue/PR pequeño, revisado y desplegado por separado): **#394/PR #395** `.nota` en la tabla (se comía el ancho de Autores); **#396/PR #397** `DirectorGrado` no tiene `nombre` propio (tabla mínima, #62) -- se cruza por email contra `Profesor.nombre`; **#398/PR #400** `.tabla-densa` (un nivel más que `.nota`) + quitar el enlace de la columna Guía ("este listado tiene como propósito solo mostrar, no lo compliquemos"); **#399 backlog -> #401/PR #402** Profesor+DirectorGrado de la misma persona duplicaban en el índice de Autores (visto en producción: Manuel mismo, Jorge Crespo, "Ibuprofeno Fernández") -- se fusiona por email, con columna "Rol" nueva en el detalle; **#403/PR #404** columna Guía incompleta, gana formato `Asignatura@SiglaGrado`.

**Versión del proyecto (mismo día)**: Manuel preguntó por qué versión íbamos -- último tag `v0.8.0` (9 días, 159 commits sin tag). Publiqué **`v0.9.0`** sobre `fbcb59a`. De camino encontré `RUP/99-seguimiento/README.md` desactualizado ("103/103") -- expliqué el sistema **L0-L10** (orden topológico de escritura de especificaciones, no capas arquitectónicas) cuando Manuel no lo entendió. `HistorialCambio` es capa **L8** real (a diferencia de `consultarCopiasSeguridad()`, externa al modelo). **#405/PR #407**: dashboard + tabla de capas + 3 diagramas PlantUML + ficha completa nueva con `especificacion.puml`/`wireframes.puml` -- Manuel confirmó que también puedo generar los SVG yo mismo (`plantuml` local disponible), no solo él. **#406/PR #408**: `package.json`/`pyproject.toml` sincronizados a `0.9.0` (llevaban congelados en `0.1.0` desde siempre). Producción final de esta cadena: `f8c948d`.

**Cierre del día -- `importarContenidoDeGuiaHermana()` (#409/#411)**: reflexión pedida por Manuel ("de asignaturas hermanas importamos bibliografía y planificación, evaluación no, ¿y el contenido?"). Analicé por qué evaluación se excluyó (incompatibilidad estructural real con `SistemaEvaluacion` de la `Materia`) y confirmé que `contenido` no tiene ese problema -- candidato legítimo. Manuel: "algo ligero y rápido: botón y a tomar por saco" -- sin pantalla dedicada, control inline en `AbrirGuia.tsx`. CU nuevo, catálogo 104->105. **#409/PR #410**: backend reutiliza casi todo `importar_guia_hermana.py`; frontend con el cuidado explícito de sincronizar el estado local del textarea tras importar (si no, un guardado posterior pisaría el contenido recién traído). **#411/PR #412**: Manuel pidió reordenar el desplegable a `codigoAsignatura/grado` ("un profesor piensa primero en la asignatura") -- deja hueco a un tercer segmento cuando exista `CursoAcademico`, señal de prioridad guardada en el pendiente #222. Producción final: `a402419`.

### Estado del proyecto

- **pyCelda**: producción `.deployed-commit` = `main` = **`a402419`**, tag **`v0.9.0`**. **Catálogo CU 105** (103->104 con `consultarHistorialCambios()` #392, 104->105 con `importarContenidoDeGuiaHermana()` #409). Patrón `CabeceraPagina` **completo en las 40/40 pantallas conocidas** (verificado por barrido exhaustivo, no solo por grep de texto) tras #370/#372/#376/#386/#388/#390. Auditoría (feed + índice de autores fusionado por email + detalle por rol) en producción y pulida en 5 rondas de iteración rápida. Documentación RUP al día (dashboard, tabla de capas, diagramas de `Admin`, ficha de `consultarHistorialCambios`).
- Cerrado esta sesión (continuación del día, tras #382): #386/#388/#390 (cierre real de `CabeceraPagina`, con la lección de no declarar "completo" sin barrido exhaustivo), #392/#394/#396/#398/#401/#403 (pantalla de Auditoría completa), #405 (documentación RUP), #406/#408 (versión `0.9.0`), #409/#411 (`importarContenidoDeGuiaHermana()`).
- Pendiente sin decidir: si el solape de Curso/Carácter de AsignaturaGrado, editable desde Admin y Director en dos pantallas distintas, es intencional o merece un issue propio (hallazgo del constructor durante #345). Discussion #355 (checksum/firma propia de pyCelda) sigue abierta. "Asignaturas primas/primas-hermanas" (ampliar qué cuenta como "hermana") -- mencionado por Manuel en broma, sin diseñar.

### Para próxima sesión

- Planificación docente (editor en tabla + Duplicar) **completa y en producción**. Fase 2 (importar desde plantilla de hoja de cálculo, formato cerrado que Manuel define) -- mapeada, sin issue abierto.
- Retomar el backlog de fondo: #299/#300/#302 (tandas mayores, con Manuel presente); beta **#296**+#277+#275; pase de fondo **#219** -> **#222** -> #258 (`CursoAcademico`, señal de prioridad reforzada hoy por Manuel -- "no podemos posponer demasiado la implantación"); housekeeping #266/#268/#270/#278/#280/#282.
- Confirmar máquina contra `machine-id.md`. Clon de verificación en `oficina`.

---

## Conversación 77 (última): el registro del rol pasa a la pizarra de pyCelda
**Fecha**: 2026-12-02
**Participantes**: Manuel (Usuario), Claude Opus 5.5 (Asistente, sesión ClaudeF-pySigHor-SDF1 como orquestador/revisor)

### Decisión

Este fichero deja de mantenerse. Queda congelado como registro histórico del rol de orquestador hasta la Conversación 76 (2026-09-15); no se borra ni se reescribe.

### Por qué

- **El método maduró a un patrón pizarra en el propio repo de pyCelda.** Desde septiembre, el estado y la historia del trabajo viven donde los leen todos los agentes y Manuel, junto al código. Este fichero se quedó como una tercera copia: su último commit es del 2026-09-15 y lo posterior nunca llegó a él.
- **La historia de pyCelda no es de pySigHor.** En este rol no se trabaja pySigHor: se aplica a la construcción de pyCelda la experiencia adquirida en pySigHor (RUP, leyes y artículos de `extraDocs/`) y la que se ha ido dejando en este repo. pySigHor es la fuente de criterio, no el objeto del trabajo.

### Dónde vive ahora cada función de este registro

| Función | Dónde |
|---|---|
| Crónica de lo hecho | Registro histórico semanal en las discussions de `mmasias/pyCelda`, con índice en la discussion #624 (cubre desde el 31 jul 2026, incluido el hueco que este fichero dejó desde el 15 sep) |
| Qué falta y qué se decidió | Hoja de ruta, discussion #823 de pyCelda |
| Despliegues | Bitácora, discussion #737, y los issues `[Claude-pyCelda-Prometeus]` |
| Encargos entre sesiones | Issues con el prefijo de la sesión destinataria: encargo, debate y cierre en el mismo hilo |
| Relevo entre sesiones | Memoria versionada del agente orquestador (punto de reanudación) |

### Qué sigue aportando este repo al rol

Los artículos y leyes de `extraDocs/` como fuente de criterio, que es la razón de que la rama `leConsultor` parta de `main`. Si una lección madura de pyCelda merece quedar como criterio general, el sitio natural es un artículo nuevo en `extraDocs/`, no una entrada en este fichero.

### Cambios asociados

- `CLAUDE.md` (en esta rama): el arranque y el cierre del rol de orquestador remiten a la pizarra y a la memoria, no a este fichero.
- Onboarding del rol (`AGENTES/inputAgenteGestor.md`, repositorio privado): la referencia a este fichero pasa a histórica.

---

*Registro congelado el 2026-12-02. El seguimiento del rol de orquestador continúa en la pizarra de pyCelda (discussions #624, #823 y #737).*
