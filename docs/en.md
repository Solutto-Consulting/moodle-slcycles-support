# Solutto Compliance Cycles for Moodle™

**Training recertification · Installation and user guide · 2.0.1 · `local_slcycles`** · [Español](es.md)

**Interface languages.** Install the corresponding Moodle language pack and choose English, Spanish, French, Portuguese or Brazilian Portuguese in your profile. The guides are available in English and Spanish.

A learner completed Equipment on 1 October 2026. If training is valid for twelve months, is the learner still covered in September 2027? Which course should they open to renew? Who needs to help if an enrolment is missing? Compliance Cycles answers these questions using Moodle course completion dates and the rules published by your training team.

| What you need | Where to start |
| --- | --- |
| Renew training for a cohort using Moodle courses | [Standalone programme](#standalone-programme) |
| Add validity rules to Solutto Learning Plans | [Linked programme](#linked-programme) |
| Check your own deadlines and open a course | [My renewals](#my-renewals) |
| Save today’s results and compare them with another date | [Coverage history](#coverage-history) |
| Check what people completed within a half-year or year | [Period reports from 1.0.0](#period-reports-from-100) |

**Scope.** Coverage describes the training requirements supported by available course completions. Your organisation defines the rules. The plugin does not issue certificates or verify identity, skills or legal compliance. It never resets courses, invents completion dates or accepts a plan’s progress percentage as evidence.

## Install the plugin

You need a Moodle administrator and a host that allows local plugins. The same ZIP covers two Moodle LMS series. The table identifies the versions used in the lab, with Boost, PHP 8.3.35 and separate installations on MySQL 8.4.13 and PostgreSQL 17.12. Check your own environment before installing. Other Moodle series are outside this release’s coverage.

| Series and Moodle instructions | Lab version | Location of the installed file from the source root |
| --- | --- | --- |
| [Moodle 4.5 LTS](https://docs.moodle.org/405/en/Installing_plugins) | 4.5.17 | `local/slcycles/version.php` |
| [Moodle 5.3](https://docs.moodle.org/503/en/Installing_plugins) | 5.3.2 | `public/local/slcycles/version.php` |

1. Start on an isolated site. Check **Site administration → Server → Environment** and confirm cron is running. Take a [full site backup](https://docs.moodle.org/503/en/Site_backup) of code, configuration, database and `moodledata` from the same point in time. Verify that you can restore it.
2. Check the download against the release manifest and SHA-256 when provided. The installer contains `slcycles/version.php`, source, licence and guides under `slcycles/docs/`. Install only this ZIP. You do not need a block, Learning Plans, Time Tracking, a remote activation key or an external service.
3. As administrator, open **Site administration → Plugins → Install plugins**, upload the ZIP and review the component, version and validation result. Stop if the target is wrong or validation fails. If web installation is disabled, have your host deploy the `slcycles` folder to the location above. Avoid nesting it inside another `slcycles` folder.
4. Complete **Site administration → Notifications**. Verify `local_slcycles`, release 2.0.1, build `2026122100` and stable status. In Boost, open **Solutto Compliance Cycles → Renewal desk**. You can also go directly to `/local/slcycles/renewals.php` relative to your Moodle site on both series.
5. Check [retention](#operations-privacy-and-retention), scheduled tasks and the site time zone. Manual enrolment from the renewal desk is off by default. Isolate outgoing messages and external integrations when testing.

## Prepare Moodle and delegate access

Enable completion tracking in **Site administration → Advanced features** and in each course. In **More → Course completion**, set at least one [course completion criterion](https://docs.moodle.org/503/en/Course_completion_settings). Verify a learner’s course completion date after cron runs. A grade, an enrolment or an activity check mark alone does not establish course completion.

Create a cohort with at least one participant. Enrol learners in the correct course editions through Moodle. For a repeat course, prepare a separate course with a new Moodle ID. Reassigning the same course can leave the previous completion date in place.

**Staff access has two steps.** Under **Site administration → Users → Permissions**, define a role assignable at system level and assign it to the staff account. Grant only the capabilities needed below. Then, as site administrator, open **Cohort access**, select an active, confirmed **Staff member** and a **Cohort**, and choose **Assign cohort**. Site administrators already have access to all cohorts.

| Task | Minimum system capabilities | Additional condition |
| --- | --- | --- |
| Read personal requirements | `local/slcycles:my` | Included for authenticated users by default. Requires a place on the confirmed roster. |
| View and compare reports | `local/slcycles:view` | Assigned cohort |
| Prepare and confirm a cycle | `local/slcycles:view` and `local/slcycles:manage` | Assigned cohort |
| Close a cycle | `local/slcycles:view` and `local/slcycles:close` | Assigned cohort |
| Download a closed report | `local/slcycles:view` and `local/slcycles:export` | Assigned cohort |
| Link or review a Solutto Learning Plans programme | `view`, `manage` and `link` | Assigned cohort and access to the underlying plan’s reports |
| Approve other people’s changes | `view` and `approve` | Assigned cohort and a different account from the requester and the person affected |
| Configure and send notices | `view`, `manage` and `notify` | Assigned cohort and an available manager |
| Create manual enrolments | `view`, `manage` and `enrol` | Assigned cohort, site settings and course permissions |

The shortened capabilities use the prefix `local/slcycles:`. **Manage** allows staff to prepare programmes, publish revisions and propose changes. The **close** and **export** capabilities also apply to coverage checkpoints. Test with two accounts that each manager can open only their assigned cohorts, including via direct links and CSV downloads. To revoke access choose **Remove access** and try the link again.

## Standalone programme

1. Open **Renewal desk → New programme** and choose **Standalone with Moodle courses**. Select one cohort and a stable code such as `NORTE`. Choose a manager and, if needed, a different backup with the required permissions.
2. Choose an IANA time zone, for example `America/Bogota`, and an effective date that has arrived. For suspended accounts choose whether to pause or keep the assignment active. Suspended accounts receive no reminders.
3. Add one requirement for each mandatory training item. Keep codes stable, such as `SS` for Safety and `EC` for Equipment. Choose editions under **Courses for initial evidence** and, for recurring rules, **Renewal courses**. Multiple editions in one list are alternatives. If both courses are mandatory, create two requirements.
4. Set the [validity rule](#validity-rules), initial deadline and renewal window. Decide whether to accept earlier completions. An expired prior completion can explain an overdue renewal. If a new completion is needed, identify an edition capable of recording it.
5. Configure reminders and checkpoints. Start with automatic delivery disabled. **Save draft** keeps the configuration private and unpublished. Individual adjustments from the simulation stay out of the draft.
6. Choose **Simulate and review changes**. Check learners, requirements, dates, blocked access and intended recipients. Under **Adjust assignment dates, pauses and withdrawals**, select people and use **New assignment date** when needed. The date must be on or after the programme’s effective date. A blank date restores the programme date. Repeat for other groups and choose **Recalculate coverage and reminders**.
7. Check the counts, acknowledge the selection and choose **Confirm and publish this revision**. Simulation leaves enrolments, messages and published coverage untouched. If the roster, courses, evidence or permissions change, review a fresh simulation before confirming.

If the next edition is unknown, leave the renewal list empty. Prepare the course in Moodle and publish a revision before expiry. Another enrolment in the same course ID can leave its completion date unchanged. Where the course is already complete, choose an authorised alternative. The plugin never deletes records to force a fresh date.

## Linked programme

**Solutto Learning Plans** (`local_sc_learningplans`) is optional. This integration accepts builds `2026120900` on Moodle 4.5 and `2026120300` or `2026121801` on Moodle 5.3. Solutto Learning Plans is a separate product from the competency plans in Moodle core. The manager and backup need delegated access to the plan and the programme.

**Moving from Moodle 4.5 to 5.3 or upgrading the manager on 5.3**

1. Rehearse on an isolated copy. Resolve pending requests and back up the code, database and `moodledata` together. Enable maintenance mode and pause cron. To roll back, restore all three from the same backup.
2. Install Compliance Cycles 2.0.1 first or in the same upgrade. For Moodle 5.3, place Learning Plans manager 1.3.1 in `public/local/sc_learningplans` and, if installed, block 1.3.1 in `public/blocks/sc_learningplans`. Both use build `2026121801`. Replace the entire plugin directories without uninstalling the plugins. Run the Moodle upgrade. If you already have Learning Plans 1.3.1 with Compliance Cycles 2.0.0, upgrade Compliance Cycles alone.
3. When the manager build changes, open **Review programme** for each linked programme. Select **Suggest mandatory plan requirements**, then **Simulate and review changes**. Check the cohort, learners, requirement codes, editions and notices. If correct, acknowledge the selection and choose **Confirm and publish this revision**. Updating the connector alone preserves the link when the source is unchanged.
4. Check that the source differences have cleared. Verify an earlier checkpoint, learner progress and queued notices before restarting cron and reopening the site.

**Creating a linked programme**

1. Under **New programme** choose a cohort and an active plan. Select **Suggest mandatory plan requirements**. If the plan is unavailable, check the installed build, reporting permissions, plan visibility and copy operations still in progress.
2. Compare the rosters. Only students on the plan who also belong to the cohort are included. Review teachers, unresolved roles, removed accounts and people appearing on just one list. The suspension policy still applies.
3. Map each current mandatory course to a different requirement. Check stable codes and previously authorised editions. Electives, credits and course relationships confer no equivalence. When replacing a course retain the existing requirement code and remove duplicate suggestions.
4. Define rules, simulate and publish as in the standalone workflow. Learning Plans controls enrolment, sequencing and period approval. Resolve pending prerequisites there. For a new edition, the plan manager can duplicate the plan with new courses, wait for the copy to finish and link the destination under **Review programme**.
5. If the source changes or the manager loses permission, review the link and simulate again. To change modes, publish a revision with the intended source. The integration reads Learning Plans without changing its records.

**Two pathways.** If a person can renew A online or in person, prepare one Learning Plans pathway per format. Assign the learner to only one route. Use distinct cohorts, the same programme code and a single mandatory A course in each pathway. Keep the requirement code when linking the destination edition. If a plan requires both courses, the integration respects that requirement.

## Validity rules

Initial coverage starts at the actual qualifying completion time. The initial deadline runs from assignment or the introduction of a new requirement, whichever is later. A learner still within that initial period can be pending. Pending learners are outside the current count.

| Rule | How it works |
| --- | --- |
| Once, without expiry | The first accepted completion remains current. An approved assignment change can require new evidence. |
| From each learner’s completion | Add calendar days or months. Twelve months after a completion on 29 February 2024, the exclusive end is midnight at the start of 28 February 2025. |
| Shared calendar | Choose a local reference date and a 3, 6 or 12-month term. With boundaries on 1 January and 1 July, a first completion on 30 June expires as 1 July begins. A qualifying 30 June renewal of existing coverage reaches the next 1 January. |

The screens show the last covered day. The CSV gives the first instant outside the term. Calculations use the revision’s time zone. Short months clamp to their last day. If local midnight is skipped, the first valid instant applies. If it repeats, the first occurrence applies.

**Early renewal window.** Set a number of days shorter than the shortest possible term. Zero opens renewal at expiry. Twelve months from 1 October 2026 covers Equipment through 30 September 2027 inclusive. The 30-day window opens on 1 September. Completing the next edition on 12 September preserves the remaining days and extends coverage through 30 September 2028. A 31 August completion would be too early. Renewing on 3 October starts a new term at that time and leaves a recorded gap.

## My renewals

Open **My renewals** and select a programme. Check the assignment, validity and next action. Expand the details to compare the effective completion date, when it was observed and the coverage periods. Choose **Open course** when available. If the edition is missing or access is blocked, ask training staff to investigate before repeating any work.

A linked programme can show your most recent calculated Learning Plans percentage and its date when available and authorised. **100% progress can coexist with an expired requirement.** The percentage describes progress through the plan. Coverage depends on the completion date and rule for each requirement.

## Daily review and changes

In **Renewal desk** open the programme. Filter by participant, requirement, state or need for intervention. The forecast groups original deadlines into 1–7, 8–30, 31–60 and 61–90 day ranges. A person is current when every applicable active requirement is current. **Expiring soon** still counts. **Cannot verify** stays in the denominator. Paused, withdrawn, future and exempt assignments are outside the calculation while those conditions apply.

| Situation | What to check |
| --- | --- |
| First completion pending or overdue | Check assignment date, initial edition and Moodle’s course completion report. |
| Cannot verify | Check outstanding recalculation, future dates and missing courses or criteria. Existing verified coverage can remain valid until expiry. New coverage needs verifiable evidence. |
| New edition needed | Check whether this ID already has a completion, whether it was too early or whether an authorised edition is missing. |
| Check enrolment, access or course sequence | Check account, active enrolment, role, visibility, availability and any required Learning Plans approval. |
| Review assignment | Compare the roster and source. Leaving the cohort blocks participant reminders and hides current evidence from the former team. Review the assignment. |

**Assignment changes.** Select one or more people, a requirement or the full set, effective dates and a short reason. The last day of an interval is inclusive. Choose **Review impact → Request approval**. Another authorised person reviews and approves or rejects the request. Keep sensitive information out of the reason. Pausing, reactivating, withdrawing or exempting changes the assignment scope. Extending a submission deadline postpones the reminder and leaves the original expiry visible. **Preferred edition** requires an eligible alternative with no prior completion. **Require new evidence** needs a requirement and start date, with no end date. Moodle records are preserved.

**Review programme.** Simulate again after changing people, courses, rules or source. Revisions take effect from the confirmed simulation. Previously granted coverage and continuing members’ assignment dates are retained. A newly introduced requirement has its own initial deadline. Review pending requests because publishing can supersede them. Across multiple cohorts, use the same programme code and compatible rules for shared obligations. **Across cohorts** counts each person and requirement once within your permitted scope and highlights discrepancies.

**Programme revisions** compares the rules, editions and retained rosters with the preceding revision. Older assignments can be missing after purging. Check the saved checkpoint for historical coverage.

## Notices and enrolments

- Under **Notices and enrolments → Current notices** check recipient, edition, deadline and reason. For `30,14,7,0` only the latest applicable milestone is used. The earliest reminder must fit every recurring window. Zero means the due date. Reminders for the first deadline have a separate control. The initial escalation threshold is 15 days overdue.
- Learners who can act receive a course link through Moodle messaging. Access or evidence issues go to the manager, backup or administration as available. Equivalent learner actions can be grouped. To send manually select rows on the page and choose **Review selection → Confirm and send**. This works even when scheduled sending is disabled.
- In **Attempt history**, acceptance by Moodle confirms internal processing. Delivery depends on Moodle’s processors and user preferences. For an uncertain result, check Moodle’s records first. Use **Verify acceptance** or **Verify failure** only with evidence. If unsure, avoid sending again. For confirmed errors choose **Review retry**.
- In standalone mode an administrator can enable **Allow manual enrolments from the renewals desk**. The course requires `enrol/manual:enrol`, `moodle/role:assign`, an enabled manual method and an assignable student role. Under **Enrol students**, verify the person, course ID, role and duration. **Confirm enrolments** creates the selected enrolments immediately. Only missing enrolments are offered. Existing ones are never reactivated or extended. Learning Plans routes and unresolved conflicts block this action.

## Coverage history

Choose **Coverage history → Save checkpoint now** to keep the result observed at confirmation. You can also configure monthly, quarterly, half-yearly or annual checkpoints. Select a checkpoint and, optionally, an earlier one for the same programme. Use **Show changes only** to investigate movements, new evidence, policy changes, access or gaps. Check delay warnings and rows with a corrected or replaced completion.

**Save a correction for** links a new checkpoint to the selected one. After reconciliation, check current coverage and choose a reason for the correction, covering a completion, policy, assignment or recovery after interruption. On confirmation the new result reflects today’s observations. The original stays intact. See `corrects_checkpoint`, `correction_reason` and `revised_source_count` in the CSV.

With **Download CSV with participant codes**, import as UTF-8 with commas. Compare `side`, `checkpoint`, `revision`, `participant` and `requirement`. Distinguish `completion` from `source_read`, and `target` from `observed`. Inspect `end_exclusive`, `deadline_exclusive`, `extension_exclusive`, `has_gap` and `detail_incomplete`. Participant codes are programme-specific pseudonyms. Protect the CSV as personal data. A comparison includes both available sides.

### Acceptance example with fictional data

At Norte, in `America/Bogota`, Safety lasts 24 months and Equipment 12. The programme is effective from 1 January 2026 and reviewed on 1 September 2027. Of eight people, one is on leave and one has left the group. Of the six in scope, five have current Safety training, three have current Equipment training and **three meet both requirements**. Two of the three are approaching expiry. A newcomer assigned on 25 August with a 30-day deadline can complete the first courses through 23 September inclusive.

With initial reminders disabled, one approaching renewal and one expired renewal have access. Another upcoming renewal is blocked and a completion is still being recalculated. Expect two learner notices and two staff incidents. On 5 September, the missing completion is recovered with an effective date of 1 April. After access is restored and outstanding work completed, **6 of 6** are current on 1 October. The original checkpoint retains **3 of 6** and the unverified case.

## Operations, privacy and retention

In **Site administration → Server → Scheduled tasks**, check the last run, next run and error log.

- `\local_slcycles\task\reconcile` is scheduled every 15 minutes. Course completion events can record evidence sooner for monitored participants and courses. The task checks Moodle again, processes enabled notices and saves scheduled checkpoints. If cron is late, check the actual read time. Only the most recent applicable boundary is processed. Earlier missed checkpoints are not reconstructed.
- `\local_slcycles\task\expire` runs daily during the 03:00 hour by default. Before shortening retention, identify affected records, secure authorised exports and check unresolved incidents. Purging is permanent.
- **Retention period in months** defaults to 24. It applies from the checkpoint read time or the end of a legacy reporting period. The task also removes expired memberships from superseded revisions and changes past their retention period. Evidence for monitored courses is retained while needed. Active coverage can run longer than 24 months.
- **Days to retain delivery details** defaults to 90. It applies to inactive drafts and resolved attempt details. Duplicate protection keys remain until the general retention deadline. Review errors and uncertain outcomes separately.

Use Moodle’s privacy tools for access and erasure requests. Aggregate totals can remain after individual detail is removed. A missing row after erasure is insufficient evidence of withdrawal. Check separately any messages stored by Moodle, backups and organisational downloads.

## Period reports from 1.0.0

Under **Completions by period → Cohort reports** or **My requirements** at `/local/slcycles/index.php`, you can still check which completions occurred within a calendar year or half-year. The roster and results for that period remain separate from current coverage. When a manager opens a report, **Create renewal programme** suggests its codes and courses. Check the new population and validity rules. The old closed report stays intact.

### Set up a cycle

1. Choose **New cycle**. Enter a **Plan code** such as `SAFETY`, a **Plan name** such as *Safety Review*, and **Version** `1`. Select Dock A, the calendar year and the period. The choices are January to June, July to December or the full calendar year. A current or future period cannot overlap another period for the same plan and cohort.
2. Match each **Requirement code** to a **Course edition**. For example, pair `SB` with Site Basics (`SB-1`) and `IR` with Incident Reporting (`IR-1`). Each code and course can appear once. Codes accept 1–50 characters, beginning with a letter or digit. Use A–Z, digits, dots, underscores and hyphens. Add rows if needed.
3. Choose **Preview roster**. Check dates, site time zone, version, participants and editions. Check any course changes against the previous version. Resolve warnings about missing enrolments and suspended accounts. Use **Change selection** to fix a course, or correct the source cohort in Moodle and review again.
4. Select **Confirm cycle** only when the list is correct. This fixes the roster and course requirements. Later changes to cohort membership do not update the roster. If anything changed during review, check a fresh preview before confirming.
5. For the next period, open **Cohort reports → View cycle → Use as a starting point**. Keep the plan code, select the new period and enter the new version. Keep the codes of equivalent requirements and change their course IDs. Add new requirements separately.

### Check your own progress

Choose **My requirements → Check requirements**. The total counts courses. Staff reports count people who met every requirement. Open **Course details** and compare each date with the displayed period. When you meet every requirement, the last qualifying date shows when you completed the full set. In an open cycle, use the course link when available. If access is missing, ask your training manager to check your enrolment and course edition.

A completion counts from midnight on the first day until just before midnight after the last day, in the stored site time zone. An earlier date within the same period can count even if the roster was confirmed later. **Before the start date** means the recorded completion predates this period. Ask which course edition to take before repeating any work.

### Review, close and compare

Open **Cohort reports → View cycle**. Once the status is **Awaiting closure**, check the roster, dates and reasons against Moodle. Keep all source courses available until the review is complete.

| What you see | Action |
| --- | --- |
| No completion recorded | Check the course completion report. If the source is available and no completion exists, the requirement remains outstanding. |
| Recalculation pending | Let cron finish and reopen the report. The recorded completion date determines the period. |
| Source unavailable | Check the course, tracking and completion criteria. Restore access to the original source before closing. |
| Check future date or After the deadline | Check the site clock, time zone and recorded date. The completion is excluded. |

Choose **Review and close**, review the totals, then **Confirm closure**. Verify **Closed on** and the scheduled deletion date. After an interruption, reopen the report before retrying. A closed cycle keeps the facts available at closure. It cannot reconstruct prior records that Moodle had already replaced. Document subsequent corrections separately with the cycle ID and date.

When there are two closed periods for the same plan and cohort, choose **Compare closed periods** and select **Compare with**. Review the two denominators, changed editions, added or removed requirements and roster changes. A person leaving the roster is a membership change.

**Download CSV** exports a single closed period. Import as UTF-8 with commas and treat codes as text. Expect one detail row for each participant and requirement still retained. Check `cycle_id`, `revision`, `timezone`, `start_inclusive`, `end_exclusive` and `closed_at`. For each `participant_code`, count the rows with `reason` equal to `in_window`. A blank `completed_at` means there was no completion date. The file excludes participant names, email addresses, grades and active time. Keep it in approved storage.

#### Worked example with fictional data

North Quay uses the America/Bogota time zone. In version 2, two new editions replace `SB-1` and `IR-1`, and Equipment Check (`EC`) becomes mandatory.

| Dock A, 2026 | Participant | Site Basics | Incident Reporting | Equipment Check | Count |
| --- | --- | --- | --- | --- | --- |
| Jan–Jun · v1 | Alex · NQ01 | 4 Feb | 30 Jun 23:59:59 | Not required | 2/2 |
| Jan–Jun · v1 | Jamie · NQ02 | 10 Feb | 3 Mar | Not required | 2/2 |
| Jul–Dec · v2 | Alex · NQ01 | 1 Jul 00:00 | 12 Aug | 15 Jun | 2/3 |
| Jul–Dec · v2 | Jamie · NQ02 | 2 Jul | 10 Sep | 18 Nov | 3/3 |

June’s report shows **2 of 2 people** and four CSV rows. December’s shows **1 of 2 people** and six rows. Alex’s June 15 completion is marked `before_window` in the second report. Reopen June to check the earlier result. To try this workflow today, choose a current period and test accounts. Expired periods cannot be created retrospectively.

### Retention and privacy

The confirmed roster size stays fixed. If an individual record is erased before closure, the summary counts only verified completions against the original roster. The erased result is unknown. Treat the report as incomplete, including any CSV that now contains fewer rows. Erasure after closure does not change the stored totals. Without a complete previous roster, the preview omits membership changes. If the cohort is deleted, only site administrators can open the historical report. Individual access through Moodle’s privacy tools remains available.

The default is **24 calendar months** from the end of the period. The site setting accepts 1–999 months and applies to existing cycles too. For a period ending on 30 June 2026, the default deadline is 1 July 2028 at midnight in the saved time zone. The daily task permanently removes expired cycles, including unclosed ones, with their rosters, requirements and observations. It leaves Moodle courses, enrolments, completions and delegated staff scopes in place.

The plugin stores user IDs, reference codes, staff actions, cohort and course details, and completion dates and reasons. Authorised views resolve names from Moodle. A participant code can identify a person. Use suitable Moodle ID numbers and avoid personal information in titles. Handle individual exports and erasure through Moodle’s privacy tools. Erasure removes personal details and staff links. Closed totals can therefore exceed the remaining detail. Keep exported copies and backups subject to your organisation’s own retention rules.

## Update, recover or uninstall

- **From 1.0.0.** Rehearse with an isolated, restorable copy. Pause writes and scheduled jobs, replace the component and complete **Notifications**. Keep the plugin installed throughout the upgrade. Check a closed report, an open roster, cohort permissions, CSV output and retention dates. Review new capabilities, create a test programme, verify its simulation and restart cron under supervision. The upgrade alone keeps older reports and new renewal programmes separate.
- **Recovery.** If installation or upgrade fails, stop writes and note the time and error. [Restore the site](https://docs.moodle.org/503/en/Site_restore) in isolation with matching code, configuration, database and `moodledata`. Disable outgoing email and external integrations on the copy. Check totals, permissions and any erasures since the backup before a controlled return to service. A course backup or CSV cannot restore site-wide cycles.
- **Uninstall.** Removal deletes the plugin’s tables, history and access assignments. Verify a restorable backup and obtain approval first. In **Plugins overview**, uninstall `local_slcycles` and remove its code as instructed. Never uninstall as an update step.

## Support and licence

Report reproducible issues to [Solutto Consulting](mailto:info@soluttoconsulting.com). Include Moodle, PHP, database and plugin versions, the role, steps with fictional data, and the expected and observed results. Omit credentials, real participant records and unredacted logs.

Moodle™ is a trademark of Moodle Pty Ltd. Development, documentation and review by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>. [GNU GPL v3 or later](../LICENSE).
