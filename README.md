# Solutto Compliance Cycles for Moodle™

[English guide](docs/en.md) · [Guía en español](docs/es.md) · [Terms of sale / Condiciones de venta](marketplace-terms.md)

## English

A team met every training requirement in June. In December, one person’s earlier completion fell outside the new period. Open **Compare closed periods** to check which requirements, course editions and people were included each time. Use **My requirements** to see a learner’s own dates and results.

### Installation and first checks

- Install the single `local_slcycles` ZIP supplied through Moodle Marketplace. This repository contains the guides and the public support tracker. The installer includes source code, the licence and both language editions of the guide.
- Version 1.0.0 covers Moodle LMS 4.5 and 5.3. The lab used 4.5.17 and 5.3.2, PHP 8.3.35, Boost, MySQL 8.4.13 and PostgreSQL 17.12. The plugin runs independently of Learning Plans and Time Tracking.
- Before confirming a roster, check the site time zone, cohort, enrolments and course completion criteria. Verify that cron is running. Give staff the appropriate system capabilities and assign each cohort through **Cohort access**.
- Close each period manually after its deadline, before retiring the source courses. The plugin preserves the dates available at closure. It cannot recover overwritten records. It does not enrol learners, reset courses, issue certificates or certify regulatory compliance.
- Check the retention setting. The default is 24 months from the end of each period. The scheduled task permanently removes expired cycles, including unclosed ones. Protect exported CSV files separately.

The [English guide](docs/en.md) covers installation paths, roles, an example with two semesters, privacy requests, updates, backup and recovery.

### Help and issue reports

Open an issue in this repository for a reproducible defect using fictional data. Include the plugin, Moodle, PHP and database versions, the affected role, steps to reproduce, expected and actual results, and a redacted error message.

For confidential issues, security concerns, download problems and billing questions, email [Solutto Consulting](mailto:info@soluttoconsulting.com) privately. Never post credentials, order details, learner records, full logs or unredacted screenshots. [Privacy notice](https://soluttoconsulting.com/en/privacy-notice/) · [Refund policy](https://soluttoconsulting.com/en/plugin-refund-policy/)

## Español

En junio todo el equipo cumplió los requisitos. En diciembre una persona tenía una fecha de finalización anterior al segundo semestre. Abre **Comparar períodos cerrados** para ver qué requisitos, ediciones de cursos y participantes se incluyeron en cada cierre. En **Mis requisitos**, cada participante puede consultar sus propias fechas y resultados.

### Instalación y primeras comprobaciones

- Instala el único ZIP de `local_slcycles` que se entrega mediante Moodle Marketplace. Este repositorio contiene las guías y el registro público de incidencias. El instalador incluye el código fuente, la licencia y las dos versiones de la guía.
- La versión 1.0.0 cubre Moodle LMS 4.5 y 5.3. El laboratorio utilizó 4.5.17 y 5.3.2, PHP 8.3.35, Boost, MySQL 8.4.13 y PostgreSQL 17.12. El plugin funciona sin Learning Plans ni Time Tracking.
- Antes de confirmar la lista, comprueba la zona horaria del sitio, la cohorte, las matrículas y los criterios de finalización de los cursos. Verifica que el cron esté activo. Concede al personal las capacidades de sistema que necesite y asigna sus cohortes en **Acceso por cohorte**.
- Cierra cada período manualmente cuando termine y antes de retirar los cursos de origen. El complemento conserva las fechas disponibles al cerrar. No recupera datos sustituidos ni acredita el cumplimiento normativo. Tu equipo gestiona por separado las matrículas, la repetición de cursos y los certificados.
- Revisa la conservación. El valor predeterminado es de 24 meses desde el final de cada período. La tarea programada elimina de forma permanente los ciclos vencidos, incluso los que siguen sin cerrar. Protege por separado los CSV descargados.

La [guía en español](docs/es.md) explica las rutas de instalación, los roles, un ejemplo de dos semestres, las solicitudes de privacidad, las actualizaciones, las copias de seguridad y la recuperación.

### Ayuda y comunicación de fallos

Para comunicar un defecto reproducible, abre una incidencia en este repositorio con datos ficticios. Indica las versiones del plugin, Moodle, PHP y base de datos, el rol afectado, los pasos, el resultado esperado, el resultado obtenido y el mensaje de error depurado.

Para incidencias confidenciales, avisos de seguridad y consultas de descarga o facturación, escribe en privado a [Solutto Consulting](mailto:info@soluttoconsulting.com). Evita publicar credenciales, datos de pedidos o participantes, registros completos y capturas sin depurar. [Aviso de privacidad](https://soluttoconsulting.com/privacy-policy/) · [Política de devoluciones](https://soluttoconsulting.com/politica-de-devoluciones-plugins/)

Moodle™ is a trademark of Moodle Pty Ltd. Development, documentation and review by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>.
