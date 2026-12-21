# Solutto Compliance Cycles for Moodle™

[English guide](docs/en.md) · [Guía en español](docs/es.md) · [Terms of sale / Condiciones de venta](marketplace-terms.md)

## English

Which course should a learner take when training expires? Open **Renewal desk** to check dates, course editions and missing enrolments by cohort. Learners can open **My renewals** to see their deadlines and available courses.

### Installation and first checks

- Select the **Compliance Cycles 2.0.1** ZIP (`local_slcycles`, build `2026122100`). The same installer covers Moodle LMS 4.5 and 5.3 and includes the source code, licence and both guides.
- Start with a cohort and Moodle courses. Check the site time zone, cron, course completion criteria and cohort access. Use a new course ID for each repeat of a completed course so that Moodle can record a new completion date.
- **Learning Plans is optional.** Compliance Cycles 2.0.1 supports manager 1.2.3 on Moodle 4.5 and 1.2.2 or 1.3.1 on Moodle 5.3. When moving from Moodle 4.5 to 5.3, use Learning Plans 1.3.1. Update Compliance Cycles first or in the same upgrade.
- **Already using Learning Plans 1.3.1 with Compliance Cycles 2.0.0?** The 2.0.0 connector cannot read that manager. Update only Compliance Cycles to 2.0.1. If the manager version changed since you last confirmed a programme, [review its requirements and roster](docs/en.md#linked-programme), run the simulation and confirm the revision before restarting cron.
- Review retention and privacy settings before saving a checkpoint. Existing period reports remain separate from renewal records. The plugin does not issue certificates or establish legal compliance.

The [English guide](docs/en.md) covers installation, roles, renewal rules, notices, reporting, updates, backup and recovery.

### Help and issue reports

Open an issue in this repository for a reproducible defect using fictional data. Include the plugin, Moodle, PHP and database versions, the affected role, steps to reproduce, expected and actual results, and a redacted error message.

For confidential issues, security concerns, download problems and billing questions, email [Solutto Consulting](mailto:info@soluttoconsulting.com) privately. Never post credentials, order details, learner records, full logs or unredacted screenshots. [Privacy notice](https://soluttoconsulting.com/en/privacy-notice/) · [Refund policy](https://soluttoconsulting.com/en/plugin-refund-policy/)

## Español

¿Qué curso debe hacer una persona cuando vence su formación? Abre **Gestión de renovaciones** para comprobar por cohorte las fechas, las ediciones de los cursos y las matrículas pendientes. Cada participante puede consultar sus plazos y cursos disponibles en **Mis renovaciones**.

### Instalación y primeras comprobaciones

- Selecciona el ZIP de **Compliance Cycles 2.0.1** (`local_slcycles`, compilación `2026122100`). El mismo instalador sirve para Moodle LMS 4.5 y 5.3 e incluye el código fuente, la licencia y ambas guías.
- Empieza con una cohorte y cursos de Moodle. Comprueba la zona horaria del sitio, el cron, los criterios de finalización de los cursos y los permisos por cohorte. Para repetir un curso ya terminado, usa otra edición con un ID distinto para que Moodle pueda registrar la nueva fecha de finalización.
- **Learning Plans es opcional.** Compliance Cycles 2.0.1 admite el gestor 1.2.3 en Moodle 4.5 y 1.2.2 o 1.3.1 en Moodle 5.3. Para migrar de Moodle 4.5 a 5.3, usa Learning Plans 1.3.1. Actualiza Compliance Cycles antes o en la misma operación.
- **¿Ya usas Learning Plans 1.3.1 con Compliance Cycles 2.0.0?** El conector de 2.0.0 no reconoce ese gestor. Actualiza solo Compliance Cycles a 2.0.1. Si cambió la versión del gestor desde que confirmaste un programa, [revisa sus requisitos y participantes](docs/es.md#programa-vinculado), simula los cambios y confirma la revisión antes de reanudar el cron.
- Revisa los ajustes de conservación y privacidad antes de guardar un corte. Los informes por período se conservan separados de las renovaciones. El complemento no emite certificados ni acredita el cumplimiento normativo.

La [guía en español](docs/es.md) explica la instalación, los roles, las reglas de vigencia, los avisos, los informes, las actualizaciones, las copias de seguridad y la recuperación.

### Ayuda y comunicación de fallos

Para comunicar un defecto reproducible, abre una incidencia en este repositorio con datos ficticios. Indica las versiones del plugin, Moodle, PHP y base de datos, el rol afectado, los pasos, el resultado esperado, el resultado obtenido y el mensaje de error depurado.

Para incidencias confidenciales, avisos de seguridad y consultas de descarga o facturación, escribe en privado a [Solutto Consulting](mailto:info@soluttoconsulting.com). Evita publicar credenciales, datos de pedidos o participantes, registros completos y capturas sin depurar. [Aviso de privacidad](https://soluttoconsulting.com/privacy-policy/) · [Política de devoluciones](https://soluttoconsulting.com/politica-de-devoluciones-plugins/)

Moodle™ is a trademark of Moodle Pty Ltd. Development, documentation and review by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>.
