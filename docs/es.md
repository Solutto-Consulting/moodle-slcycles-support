# Solutto Compliance Cycles para Moodle™

**Recertificación de formación · Guía de instalación y uso · 2.0.1 · `local_slcycles`** · [English](en.md)

**Idiomas de la interfaz.** Instala el paquete de idioma correspondiente en Moodle y elige inglés, español, francés, portugués de Portugal o portugués de Brasil en tu perfil. Las guías están disponibles en inglés y español.

Una persona terminó Equipos el 1 de octubre de 2026. Si la formación dura doce meses, ¿sigue al día en septiembre de 2027? ¿Qué edición puede abrir para renovar? ¿Quién debe intervenir si todavía falta una matrícula? Compliance Cycles usa la fecha de finalización que registra Moodle y las reglas que publica Formación para responder estas preguntas.

| Necesidad | Dónde empezar |
| --- | --- |
| Renovar formación de una cohorte con cursos de Moodle | [Programa autónomo](#programa-autónomo) |
| Añadir reglas de vigencia a Solutto Learning Plans | [Programa vinculado](#programa-vinculado) |
| Consultar tus propios plazos y abrir el curso | [Mis renovaciones](#mis-renovaciones) |
| Conservar la situación de hoy y compararla con otro día | [Historial de vigencia](#historial-de-vigencia) |
| Comprobar lo que se completó dentro de un semestre o año | [Informes por período de 1.0.0](#informes-por-período-de-100) |

**Alcance.** La vigencia expresa qué requisitos de formación cubren las finalizaciones disponibles. La organización decide sus reglas. El plugin no emite certificados ni verifica identidad, competencias o cumplimiento legal. Tampoco reinicia cursos, fabrica fechas de finalización ni acepta como evidencia el avance porcentual de un plan.

## Instalar el plugin

Necesitas permisos de administración de Moodle y un alojamiento que permita instalar plugins locales. El mismo ZIP cubre dos series de Moodle LMS. La tabla recoge las versiones utilizadas en el laboratorio con Boost, PHP 8.3.35 e instalaciones separadas en MySQL 8.4.13 y PostgreSQL 17.12. Comprueba tu entorno antes de instalar. Las demás series de Moodle quedan fuera de la cobertura de esta versión.

| Serie y guía de Moodle | Versión de laboratorio | Ubicación del archivo instalado desde la raíz del código |
| --- | --- | --- |
| [Moodle 4.5 LTS](https://docs.moodle.org/405/en/Installing_plugins) | 4.5.17 | `local/slcycles/version.php` |
| [Moodle 5.3](https://docs.moodle.org/503/en/Installing_plugins) | 5.3.2 | `public/local/slcycles/version.php` |

1. Empieza en un sitio aislado. Revisa **Administración del sitio → Servidor → Entorno** y comprueba que el cron funciona. Haz una [copia completa del sitio](https://docs.moodle.org/503/en/Site_backup) con el código, la configuración, la base de datos y `moodledata` del mismo instante. Verifica que puedes restaurarla.
2. Coteja el archivo descargado con el manifiesto y la huella SHA-256 de la versión cuando estén disponibles. El instalador contiene `slcycles/version.php`, código fuente, licencia y guías en `slcycles/docs/`. Instala solo ese ZIP. Puedes usarlo sin bloques adicionales, Learning Plans, Time Tracking, claves de activación ni servicios externos.
3. En **Administración del sitio → Plugins → Instalar plugins**, sube el ZIP y revisa el componente, la versión y el resultado de la validación. Detente si la ruta es incorrecta o falla la validación. Si la instalación web está deshabilitada, pide al responsable del alojamiento que coloque `slcycles` en la ruta de la tabla. Evita anidar dos carpetas `slcycles`.
4. Completa **Administración del sitio → Notificaciones**. Verifica `local_slcycles`, versión 2.0.1, compilación `2026122100` y estado estable. En Boost abre **Solutto Compliance Cycles → Gestión de renovaciones**. También puedes entrar por `/local/slcycles/renewals.php`, relativo a tu Moodle en ambas series.
5. En los ajustes del plugin revisa la [conservación](#operación-privacidad-y-purga), las tareas programadas y la zona del sitio. La matrícula manual desde recertificación viene desactivada. En un ensayo aísla los mensajes salientes y las integraciones externas.

## Preparar Moodle y delegar accesos

Activa el seguimiento de finalización en **Administración del sitio → Características avanzadas** y en los ajustes de cada curso. En **Más → Finalización del curso**, configura al menos un [criterio de finalización](https://docs.moodle.org/503/en/Course_completion_settings). Comprueba la fecha de finalización de un participante después de ejecutar el cron. Una nota, una matrícula o la marca de una actividad por sí solas no acreditan la finalización del curso.

Crea una cohorte con al menos un participante. Matricula a las personas en las ediciones correctas desde Moodle. Para repetir un curso, prepara una edición con un ID de Moodle distinto. Si reasignas el mismo curso, puede conservarse la fecha de finalización anterior.

**El acceso del personal se configura en dos pasos.** Desde **Administración del sitio → Usuarios → Permisos**, define un rol asignable a nivel de sistema y asígnalo a la cuenta del equipo. Concede solo las capacidades necesarias de la tabla. Después, como administrador del sitio, abre **Acceso por cohorte**, elige un **Miembro del equipo** con cuenta activa y confirmada, selecciona la **Cohorte** y pulsa **Asignar cohorte**. Los administradores del sitio ya tienen acceso a todas las cohortes.

| Tarea | Capacidades mínimas de sistema | Condición adicional |
| --- | --- | --- |
| Ver requisitos propios | `local/slcycles:my` | Se concede por defecto a usuarios autenticados. Requiere estar en la lista confirmada. |
| Consultar y comparar informes | `local/slcycles:view` | Cohorte asignada |
| Preparar y confirmar un ciclo | `local/slcycles:view` y `local/slcycles:manage` | Cohorte asignada |
| Cerrar un ciclo | `local/slcycles:view` y `local/slcycles:close` | Cohorte asignada |
| Descargar un informe cerrado | `local/slcycles:view` y `local/slcycles:export` | Cohorte asignada |
| Vincular o revisar un programa de Solutto Learning Plans | `view`, `manage` y `link` | Cohorte delegada y consulta del plan autorizado en Learning Plans |
| Aprobar cambios ajenos | `view` y `approve` | Cohorte delegada, con una cuenta distinta del solicitante y del afectado |
| Configurar y enviar avisos | `view`, `manage` y `notify` | Cohorte delegada y responsable disponible |
| Crear matrículas manuales | `view`, `manage` y `enrol` | Cohorte delegada, ajustes de sitio y permisos de curso |

Las capacidades abreviadas usan el prefijo `local/slcycles:`. **Gestionar** permite preparar programas, publicar revisiones y proponer cambios. **Cerrar** y **exportar** también rigen los cortes de vigencia. Comprueba con dos cuentas que cada gestor solo pueda abrir sus cohortes, incluso mediante enlaces directos y CSV. Para revocar una delegación usa **Retirar acceso** y vuelve a probar el enlace.

## Programa autónomo

1. En **Gestión de renovaciones → Nuevo programa** elige **Autónomo con cursos Moodle**. Selecciona una cohorte y escribe un código estable como `NORTE`. Elige responsable y, si procede, un sustituto distinto con los mismos permisos necesarios.
2. Elige una zona IANA, por ejemplo `America/Bogota`, y una fecha de efecto que ya haya llegado. Para cuentas suspendidas decide entre pausar o mantener la obligación. Las cuentas suspendidas quedan fuera de los envíos.
3. Añade un requisito por formación obligatoria. Usa códigos estables como `SS` para Seguridad y `EC` para Equipos. Selecciona una o varias ediciones en **Cursos para la primera evidencia** y, para reglas periódicas, en **Cursos para renovar**. Varias ediciones en la misma lista son alternativas. Separa en dos requisitos los cursos que deban completarse ambos.
4. Define la [regla de vigencia](#reglas-de-vigencia), el primer plazo y la ventana. Decide si admites finalizaciones anteriores al alta. Un antecedente vencido puede explicar un atraso. Si necesitas una fecha nueva, identifica una edición que pueda registrarla.
5. Configura avisos y cortes. Empieza con envíos automáticos desactivados. **Guardar borrador** mantiene en privado la configuración sin publicar. Los ajustes personales de la simulación se omiten del borrador.
6. Pulsa **Simular y revisar cambios**. Revisa población, requisitos, fechas, bloqueos y destinatarios. En **Ajustar fechas de alta, pausas y bajas iniciales** selecciona las personas y usa **Nueva fecha de alta** cuando corresponda. Debe coincidir con la fecha de efecto o ser posterior. En blanco recupera la fecha del programa. Repite por grupos y pulsa **Recalcular la vigencia y los avisos**.
7. Comprueba los totales, acepta la selección y pulsa **Confirmar y publicar esta revisión**. La simulación deja intactas matrículas, mensajes y vigencias publicadas. Si cambian la lista, los cursos, las evidencias o los permisos, revisa otra vez antes de confirmar.

Si desconoces la próxima edición, puedes dejar la lista de renovación vacía. Prepara el curso en Moodle y publica una revisión antes del vencimiento. Una matrícula adicional en el mismo ID puede dejar intacta la finalización anterior. Cuando el curso sigue completado, elige otra edición autorizada. El plugin no borra registros para permitir una nueva fecha.

## Programa vinculado

**Solutto Learning Plans** (`local_sc_learningplans`) es un complemento opcional. La integración de esta versión admite las compilaciones `2026120900` en Moodle 4.5 y `2026120300` o `2026121801` en Moodle 5.3. Corresponden a Solutto Learning Plans, producto distinto de los planes de competencias del núcleo de Moodle. El responsable y su sustituto necesitan acceso delegado al plan y al programa.

**Migrar de Moodle 4.5 a 5.3 o actualizar el gestor en 5.3**

1. Ensaya en una copia aislada. Resuelve las solicitudes pendientes y respalda juntos el código, la base de datos y `moodledata`. Activa el mantenimiento y pausa el cron. Si algo falla, restaura los tres elementos de la misma copia.
2. Instala Compliance Cycles 2.0.1 antes del cambio o en la misma actualización. Para pasar a Moodle 5.3, prepara el gestor de Learning Plans 1.3.1 en `public/local/sc_learningplans` y, si ya usas el bloque, el bloque 1.3.1 en `public/blocks/sc_learningplans`. Ambos llevan la compilación `2026121801`. Sustituye las carpetas anteriores completas sin desinstalar los plugins. Ejecuta la actualización de Moodle. Si ya tienes Learning Plans 1.3.1 y Compliance Cycles 2.0.0, basta con actualizar Compliance Cycles.
3. Al cambiar la compilación del gestor, abre **Revisar programa de recertificación** en cada programa vinculado. Pulsa **Proponer requisitos obligatorios del plan** y **Simular y revisar cambios**. Comprueba la cohorte, los participantes, los códigos de requisito, las ediciones y los avisos. Si todo coincide, acepta y pulsa **Confirmar y publicar esta revisión**. Actualizar solo el conector conserva el vínculo si el origen sigue igual.
4. Comprueba que ya no aparezcan diferencias de origen. Revisa un corte anterior, el avance del alumno y los avisos en cola antes de reanudar el cron y abrir el sitio.

**Para crear un programa vinculado**

1. En **Nuevo programa** elige cohorte y plan activo. Pulsa **Proponer requisitos obligatorios del plan**. Si no aparece, revisa la versión instalada, los permisos de informes, la visibilidad del plan y las copias en curso.
2. Contrasta las listas. Se incluyen únicamente alumnos de ese plan que también pertenecen a la cohorte. Revisa docentes, roles sin resolver, cuentas retiradas y personas presentes en una sola lista. La política de suspensión sigue vigente.
3. Asocia cada curso obligatorio actual a un requisito diferente. Revisa códigos y ediciones heredadas. Las optativas, los créditos y las relaciones entre cursos no conceden equivalencia. Al sustituir un curso conserva el código del requisito anterior y elimina sugerencias duplicadas.
4. Define reglas, simula y publica como en la ruta autónoma. Learning Plans controla matrículas, secuencia y aprobación de períodos. Ante un bloqueo, revisa allí los pasos previos. Para otra edición, el gestor puede duplicar el plan con cursos nuevos, esperar a que termine la copia y vincular el destino en **Revisar programa**.
5. Si cambia la fuente o pierde permisos el responsable, revisa el vínculo y vuelve a simular. Para cambiar de modalidad, publica otra revisión con el origen deseado. La integración consulta Learning Plans sin modificarlo.

**Dos itinerarios.** Si se permite renovar A en modalidad virtual o presencial, prepara un itinerario de Learning Plans por modalidad. Asigna a cada persona a una sola ruta. Usa cohortes distintas, el mismo código de programa y un único curso A obligatorio en cada itinerario. Conserva el código del requisito al vincular la edición de destino. Si un plan exige ambos cursos, la integración respeta esa exigencia.

## Reglas de vigencia

La primera cobertura comienza en el instante efectivo de la finalización admitida. El plazo inicial se cuenta desde el alta o desde la introducción de un requisito nuevo, si es posterior. Durante ese plazo la persona puede estar pendiente. El estado pendiente no cuenta como vigente.

| Regla | Qué ocurre |
| --- | --- |
| Una vez, sin vencimiento | La primera finalización admitida mantiene la vigencia. Se puede exigir nueva evidencia mediante un cambio aprobado. |
| Desde la finalización de cada persona | Suma días o meses naturales. Una finalización del 29 feb de 2024 más doce meses tiene como fin exclusivo el 28 feb de 2025 a medianoche. |
| Calendario común | Elige una referencia local y períodos de 3, 6 o 12 meses. Con fronteras el 1 ene y el 1 jul, una primera finalización el 30 jun vence al comenzar el 1 jul. Una renovación admisible el 30 jun de una cobertura previa alcanza el 1 ene siguiente. |

Las pantallas muestran el último día cubierto. El CSV guarda el primer instante fuera del plazo. Se usa la zona de la revisión. Los meses cortos ajustan la fecha al último día disponible. Ante una medianoche inexistente se toma el primer instante válido y, ante una repetida, la primera aparición.

**Ventana anticipada.** Se mide en días y debe ser inferior al período más corto. Cero abre la renovación al vencer. Para Equipos, doce meses desde el 1 oct de 2026 cubren hasta el 30 sep de 2027 inclusive. La ventana de 30 días abre el 1 sep. Completar la edición siguiente el 12 sep conserva lo ya ganado y extiende la vigencia hasta el 30 sep de 2028. Una fecha del 31 ago sería demasiado temprana. Si la renovación llega el 3 oct, empieza entonces y queda registrada la interrupción.

## Mis renovaciones

Abre **Mis renovaciones** y selecciona el programa. Comprueba la obligación, la vigencia y la siguiente acción. En **Detalle** puedes contrastar la finalización, cuándo se observó y los tramos de cobertura. Usa **Abrir curso** cuando esté disponible. Si falta una edición o el acceso está bloqueado, pide a Formación que revise el caso antes de repetir actividades.

En un programa vinculado puede aparecer tu último porcentaje calculado por Learning Plans y su fecha cuando estén disponibles y autorizados. **Un avance del 100 % puede coexistir con una vigencia vencida.** El porcentaje describe el avance en el plan. La vigencia depende de la fecha y la regla de cada requisito.

## Gestión diaria y cambios

En **Gestión de renovaciones** abre el programa y filtra por participante, requisito, estado o intervención. La previsión agrupa los plazos originales en rangos de 1–7, 8–30, 31–60 y 61–90 días. Para que una persona esté al día, todos sus requisitos activos deben estar vigentes. **Próxima a vencer** sigue contando. **Sin verificar** permanece en el denominador. Las pausas, bajas, obligaciones futuras y exenciones quedan fuera mientras apliquen.

| Situación | Cómo resolverla |
| --- | --- |
| Pendiente inicial o primera entrega atrasada | Revisa la fecha de alta y la primera edición. Comprueba el informe de finalización de Moodle. |
| Sin verificar | Revisa recálculos pendientes, fechas futuras y cursos o criterios ausentes. Una vigencia ya acreditada puede conservarse hasta su fin. Una nueva cobertura necesita evidencia verificable. |
| Se necesita otra edición | Comprueba si el ID ya tiene una finalización, si fue demasiado temprana o si falta una edición admitida. |
| Revisar matrícula, acceso o secuencia | Verifica cuenta, matrícula activa, rol, visibilidad, disponibilidad y, si aplica, aprobación en Learning Plans. |
| Revisar asignación | Contrasta la lista y el origen. Una salida de la cohorte bloquea los avisos al participante y oculta la evidencia actual al equipo anterior. Revisa la asignación. |

**Cambios de asignación.** Selecciona una o varias personas, requisito o conjunto, fechas y motivo breve. El último día de un intervalo está incluido. Pulsa **Revisar impacto → Solicitar aprobación**. Otra persona autorizada revisa y aprueba o rechaza. Evita datos sensibles en el motivo. La pausa, reactivación, baja o exención modifica el ámbito. Una prórroga aplaza la reclamación y deja visible el vencimiento original. **Edición preferida** exige una alternativa admisible sin finalización previa. **Exigir nueva evidencia** requiere un requisito y una fecha de inicio, sin fecha final. Conserva los registros de Moodle.

**Revisar programa.** Vuelve a simular tras cambiar integrantes, cursos, reglas u origen. Los cambios de revisión rigen desde la simulación confirmada. Se conservan las coberturas concedidas y las altas de quienes continúan. Un requisito nuevo inicia su propio plazo. Revisa solicitudes pendientes porque la nueva revisión puede sustituirlas. Para varias cohortes usa el mismo código de programa y reglas compatibles en las obligaciones compartidas. **Consolidado de cohortes** cuenta cada combinación de persona y requisito una vez dentro de tus permisos y señala discrepancias.

**Revisiones del programa** compara las reglas, las ediciones y las listas conservadas con la revisión anterior. Tras una purga pueden faltar asignaciones antiguas. Verifica el resultado histórico en el corte guardado.

## Avisos y matrículas

- En **Avisos y matrículas → Avisos actuales** revisa destinatario, curso, plazo y motivo. Con `30,14,7,0` se toma el último hito alcanzado. El primer aviso debe caber en todas las ventanas periódicas. Cero corresponde al vencimiento. Los avisos de primera entrega se activan aparte. El umbral de escalamiento inicial es de 15 días de atraso.
- Cuando la persona puede actuar, recibe un enlace al curso por la mensajería de Moodle. Cuando falta acceso o evidencia verificable, el caso se dirige al responsable, sustituto o administración según disponibilidad. Las acciones personales equivalentes pueden agruparse. Para un envío manual, selecciona filas de la página y pulsa **Revisar selección → Confirmar y enviar**. Esto funciona incluso con el envío automático desactivado.
- En **Historial de intentos**, «Aceptado por Moodle» confirma la aceptación interna. El canal final depende de las preferencias y los procesadores de Moodle. Para un resultado incierto contrasta primero el registro de Moodle. Usa **Verificar aceptación** o **Verificar fallo** solo con evidencia. Ante dudas evita reenviar. Para errores confirmados usa **Revisar reintento**.
- En modo autónomo, administración puede activar **Permitir matrículas manuales desde recertificación**. En el curso se necesitan `enrol/manual:enrol`, `moodle/role:assign`, un método manual habilitado y un rol de estudiante asignable. En **Matricular estudiantes**, revisa persona, ID, rol y duración. **Confirmar matrículas** crea las seleccionadas de inmediato. Se ofrecen solo matrículas ausentes, sin reactivar ni prolongar las existentes. Las rutas de Learning Plans o un conflicto que no pueda descartarse bloquean esta acción.

## Historial de vigencia

Pulsa **Historial de vigencia → Guardar corte ahora** para conservar el resultado observado. También puedes configurar cortes mensuales, trimestrales, semestrales o anuales. Elige un corte y, opcionalmente, otro anterior del mismo programa. Usa **Mostrar solo cambios** para investigar movimientos, nuevas evidencias, cambios de regla, acceso o interrupciones. Comprueba los avisos de retraso y las filas con fecha corregida o sustituida.

**Guardar rectificación del corte** vincula un nuevo corte al seleccionado. Tras conciliar, revisa el estado actual y elige el motivo de la rectificación entre finalización, regla, asignación o recuperación tras una interrupción. Al confirmar, el nuevo resultado refleja lo observado hoy. Se conserva íntegro el original. En el CSV consulta `corrects_checkpoint`, `correction_reason` y `revised_source_count`.

Con **Descargar CSV con códigos de participante**, importa en UTF-8 con separador de coma. Compara `side`, `checkpoint`, `revision`, `participant` y `requirement`. Distingue `completion` de `source_read`, y `target` de `observed`. Revisa `end_exclusive`, `deadline_exclusive`, `extension_exclusive`, `has_gap` y `detail_incomplete`. Los códigos son seudónimos del programa. Protege el CSV como dato personal. La comparación incluye ambos lados disponibles.

### Ejemplo de aceptación con datos ficticios

En Norte, zona `America/Bogota`, Seguridad dura 24 meses y Equipos 12. El programa tiene efecto desde el 1 ene de 2026 y se revisa el 1 sep de 2027. Entre ocho personas hay una en pausa y otra de baja. De seis obligadas, cinco tienen Seguridad vigente, tres Equipos y **tres cumplen ambas**. Dos de esas tres deben renovar pronto. Una persona nueva, con alta del 25 ago y plazo de 30 días, puede completar la primera entrega hasta el 23 sep inclusive.

Con los avisos iniciales desactivados, una renovación próxima y una vencida tienen acceso. Otra próxima está bloqueada y una finalización sigue en recálculo. Se esperan dos avisos a participantes y dos incidencias de gestión. El 5 sep se recupera la fecha del 1 abr de la persona en recálculo. Tras habilitar el acceso y completar lo pendiente, el 1 oct hay **6 de 6**. El corte original conserva **3 de 6** y el caso que estaba sin verificar.

## Operación, privacidad y purga

En **Administración del sitio → Servidor → Tareas programadas** comprueba la última ejecución, el siguiente inicio y el registro de errores.

- `\local_slcycles\task\reconcile` se programa cada 15 minutos. El evento de finalización permite registrar antes la evidencia de personas y cursos bajo seguimiento. La tarea vuelve a consultar Moodle, procesa avisos habilitados y guarda cortes cuando corresponda. Si cron se atrasa, revisa la hora real de lectura. Se procesa la última frontera aplicable, sin reconstruir todos los cortes perdidos.
- `\local_slcycles\task\expire` se programa a diario durante la hora de las 03. Antes de reducir los plazos, identifica los registros afectados, protege exportaciones autorizadas y revisa incidencias sin resolver. La purga es definitiva.
- **Conservación en meses**, por defecto 24, se aplica a los cortes desde su lectura y a los informes por período desde su fin. La tarea elimina también asignaciones de revisiones sustituidas y cambios finalizados que hayan agotado su plazo. La evidencia de cursos bajo seguimiento se conserva mientras siga siendo necesaria. Una vigencia activa puede superar 24 meses.
- **Días de conservación de detalles de envío**, por defecto 90, rige los borradores inactivos y el detalle de intentos resueltos. Las claves para evitar duplicados duran hasta el plazo general. Revisa aparte errores y resultados inciertos.

Tramita las solicitudes de exportación y eliminación mediante las herramientas de privacidad de Moodle. Se pueden conservar totales con detalle incompleto. Una fila ausente por eliminación no demuestra una baja. Verifica por separado mensajes almacenados por Moodle, copias de seguridad y descargas de la organización.

## Informes por período de 1.0.0

En **Finalizaciones por período → Informes por cohorte** o **Mis requisitos**, ruta `/local/slcycles/index.php`, puedes seguir comprobando qué finalizaciones ocurrieron dentro de un año o semestre. La lista y el resultado de ese período se conservan aparte de la vigencia actual. Al abrir un informe como gestor, **Crear programa de recertificación** propone los códigos y cursos de origen. Revisa población y reglas nuevas. El cierre histórico queda intacto.

### Preparar un ciclo

1. Pulsa **Nuevo ciclo**. Escribe un **Código del plan** como `SAFETY`, un **Nombre del plan** como *Safety Review* y la **Versión** `1`. Elige Dock A, el año y el período. Puedes elegir enero a junio, julio a diciembre o el año natural completo. El período debe ser actual o futuro y no puede solaparse con otro del mismo plan y cohorte.
2. Vincula cada **Código de requisito** con una **Edición del curso**. Por ejemplo, vincula `SB` con Site Basics (`SB-1`) e `IR` con Incident Reporting (`IR-1`). Usa cada código y cada curso una sola vez. Los códigos admiten entre 1 y 50 caracteres y empiezan por letra o número. Usa A–Z, dígitos, puntos, guiones y guiones bajos. Añade filas si necesitas más.
3. Pulsa **Revisar lista**. Comprueba las fechas, la zona horaria del sitio, la versión, los participantes y las ediciones. Contrasta cualquier cambio de curso con la versión anterior. Revisa los avisos de matrículas faltantes y cuentas suspendidas. Pulsa **Modificar selección** para corregir un curso o ajusta la cohorte en Moodle y vuelve a revisar.
4. Elige **Confirmar ciclo** cuando la lista sea correcta. La confirmación fija la lista de participantes y los cursos obligatorios. Los cambios posteriores en la cohorte no actualizan esa lista. Si algo cambia durante la revisión, comprueba la nueva vista previa antes de confirmar.
5. Para preparar el período siguiente, abre **Informes por cohorte → Ver ciclo → Usar como punto de partida**. Conserva el código del plan, selecciona el nuevo período y escribe la nueva versión. Mantén los códigos de los requisitos equivalentes y cambia los ID de los cursos. Añade por separado los requisitos nuevos.

### Consultar tu progreso

Abre **Mis requisitos → Consultar requisitos**. Tu total cuenta cursos. El informe de la cohorte cuenta personas que han cumplido todos los requisitos. Consulta **Detalle por curso** y compara las fechas con el período. Si cumples todos los requisitos, la fecha de la última finalización válida indica cuándo completaste el conjunto. En un ciclo abierto usa el enlace al curso si aparece. Si no tienes acceso, pide al responsable de formación que revise tu matrícula y la edición del curso.

Una finalización cuenta desde la medianoche del primer día hasta justo antes de la medianoche siguiente al último día, en la zona horaria guardada. Una fecha del mismo período puede contar aunque se haya confirmado la lista más tarde. **Anterior al inicio** indica que la fecha registrada precede al ciclo. Consulta qué edición debes cursar antes de repetir actividades.

### Revisar, cerrar y comparar

Abre **Informes por cohorte → Ver ciclo**. Cuando el estado sea **Pendiente de cierre**, contrasta la lista, las fechas y los motivos con Moodle. Conserva los cursos de origen hasta terminar la revisión.

| Estado | Acción |
| --- | --- |
| Sin finalización registrada | Comprueba el informe de finalización del curso. Con una fuente disponible y sin registro, el requisito sigue pendiente. |
| Recálculo pendiente | Deja terminar el cron y vuelve a abrir el informe. La fecha registrada determina el período. |
| Fuente no disponible | Revisa el curso, el seguimiento y los criterios. Recupera el acceso a la fuente original antes de cerrar. |
| Revisar fecha futura o Posterior al plazo | Comprueba el reloj, la zona horaria y la fecha registrada. Esa finalización queda excluida. |

Pulsa **Revisar y cerrar**, revisa los totales y selecciona **Confirmar cierre**. Comprueba **Cierre registrado el** y la fecha prevista de eliminación. Ante una interrupción, vuelve a abrir el informe antes de reintentar. El ciclo cerrado conserva lo observado en ese momento. No permite reconstruir datos ya sustituidos en Moodle. Documenta aparte las correcciones posteriores con el ID del ciclo y la fecha.

Cuando existan dos períodos cerrados del mismo plan y cohorte, pulsa **Comparar períodos cerrados** y selecciona **Comparar con**. Revisa el total de participantes de cada período, las ediciones que cambiaron, los requisitos nuevos o retirados y los cambios de lista. Una baja de la lista indica un cambio de población.

**Descargar CSV** exporta un solo período cerrado. Importa el archivo como UTF-8 con separador de coma y lee los códigos como texto. Hay una fila de detalle por persona y requisito conservados. Verifica `cycle_id`, `revision`, `timezone`, `start_inclusive`, `end_exclusive` y `closed_at`. Para cada `participant_code`, cuenta las filas cuyo campo `reason` sea `in_window`. Si `completed_at` está vacío, no constaba una fecha de finalización. El archivo excluye nombres de participantes, correos, notas y tiempo activo. Guárdalo en un lugar autorizado.

#### Ejemplo con datos ficticios

North Quay utiliza la zona America/Bogota. En la versión 2, dos ediciones nuevas sustituyen a `SB-1` e `IR-1`, y Equipment Check (`EC`) pasa a ser obligatorio.

| Dock A, 2026 | Participante | Site Basics | Incident Reporting | Equipment Check | Resultado |
| --- | --- | --- | --- | --- | --- |
| Ene–jun · v1 | Alex · NQ01 | 4 feb | 30 jun 23:59:59 | No exigido | 2/2 |
| Ene–jun · v1 | Jamie · NQ02 | 10 feb | 3 mar | No exigido | 2/2 |
| Jul–dic · v2 | Alex · NQ01 | 1 jul 00:00 | 12 ago | 15 jun | 2/3 |
| Jul–dic · v2 | Jamie · NQ02 | 2 jul | 10 sep | 18 nov | 3/3 |

El informe de junio muestra **2 de 2 personas** y cuatro filas de CSV. El de diciembre muestra **1 de 2 personas** y seis filas. El segundo informe indica `before_window` para la finalización de Alex del 15 de junio. Abre otra vez junio para comprobar el resultado anterior. Para ensayar hoy, elige un período actual y cuentas de prueba. No puedes crear un ciclo que ya haya terminado.

### Conservación y privacidad

El tamaño de la lista confirmada se mantiene. Si se elimina un registro individual antes del cierre, el resumen cuenta los cumplimientos comprobables sobre la lista original. El resultado eliminado es desconocido. Interpreta como incompletos el informe y cualquier CSV con menos filas. Tras el cierre, borrar el detalle conserva los totales guardados. Si faltan datos de la lista anterior, la vista previa omite los cambios de participantes. Si se elimina la cohorte, solo los administradores del sitio pueden abrir el informe histórico. Las herramientas de privacidad de Moodle siguen disponibles.

El valor predeterminado es **24 meses naturales** desde el final del período. El ajuste del sitio admite entre 1 y 999 meses y afecta también a los ciclos existentes. Si el período termina el 30 de junio de 2026, el plazo predeterminado vence el 1 de julio de 2028 a medianoche en la zona guardada. La tarea diaria elimina definitivamente los ciclos vencidos, incluso los que siguen sin cerrar, junto con sus listas, requisitos y observaciones. Conserva los cursos, matrículas y finalizaciones de Moodle y las delegaciones de acceso del personal.

El plugin guarda ID de usuario, códigos de referencia, acciones del personal, datos de cohortes y cursos, fechas de finalización y motivos. Las vistas autorizadas consultan los nombres en Moodle. Un código puede identificar a una persona. Utiliza números de identificación adecuados y evita datos personales en los títulos. Gestiona las exportaciones y eliminaciones individuales desde las herramientas de privacidad de Moodle. Al eliminar los detalles personales y los vínculos del personal, los totales de los cierres pueden superar el detalle disponible. Aplica la política de conservación de tu organización también a las descargas y copias de seguridad.

## Actualizar, recuperar o desinstalar

- **Desde 1.0.0.** Ensaya en una copia aislada y recuperable. Pausa escrituras y tareas, sustituye el componente y completa **Notificaciones**. Conserva el plugin instalado durante la actualización. Comprueba un informe cerrado, una lista abierta, permisos por cohorte, CSV y fechas de purga. Revisa las nuevas capacidades, crea un programa de prueba, verifica la simulación y reactiva cron bajo control. La actualización por sí sola deja separados los informes anteriores y las nuevas renovaciones.
- **Recuperación.** Ante un fallo de instalación o actualización, detén las escrituras y anota la hora y el error. [Restaura el sitio](https://docs.moodle.org/503/en/Site_restore) en aislamiento con el código, la configuración, la base de datos y `moodledata` del mismo instante. Desactiva el correo saliente y las integraciones externas en la copia. Revisa los totales, los permisos y las solicitudes de eliminación posteriores a la copia antes de volver al servicio. Una copia de curso o un CSV no restauran los ciclos de todo el sitio.
- **Desinstalación.** La desinstalación elimina las tablas, el historial y los accesos asignados por el plugin. Verifica una copia recuperable y solicita la autorización correspondiente. En la vista general de plugins, desinstala `local_slcycles` y retira su código siguiendo las indicaciones. Nunca desinstales como parte de una actualización.

## Soporte y licencia

Comunica fallos reproducibles a [Solutto Consulting](mailto:info@soluttoconsulting.com). Incluye versiones de Moodle, PHP, base de datos y plugin, el rol, los pasos con datos ficticios y el resultado esperado y observado. Omite contraseñas, datos reales y registros sin depurar.

Moodle™ es una marca de Moodle Pty Ltd. Desarrollo, documentación y revisión de Solutto Consulting LLC y Gilson Rincón <gilson.rincon@soluttoconsulting.com>. [GNU GPL v3 o posterior](../LICENSE).
