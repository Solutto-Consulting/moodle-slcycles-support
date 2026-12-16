# Solutto Compliance Cycles for Moodle™

**Installation and user guide · 1.0.0 · `local_slcycles`** · [Español](es.md)

A training team wants to explain why two people met all the requirements in June and only one did in December. Compliance Cycles records the roster and course editions for each period. When you close the period, it saves the completion dates available in Moodle and the reason each result counted or was excluded.

Use this report to review training records. It does not certify a person’s identity, skills or regulatory compliance. It does not issue certificates, enrol participants, reset courses or automatically renew training.

## Install the plugin

You need a Moodle administrator and a host that allows local plugins. The same ZIP covers two Moodle LMS series. The table identifies the versions used in the lab, with Boost, PHP 8.3.35 and separate installations on MySQL 8.4.13 and PostgreSQL 17.12. Check your own environment before installing. Other Moodle series are outside this release’s coverage.

| Series and Moodle instructions | Lab version | Location of the installed file from the source root |
| --- | --- | --- |
| [Moodle 4.5 LTS](https://docs.moodle.org/405/en/Installing_plugins) | 4.5.17 | `local/slcycles/version.php` |
| [Moodle 5.3 LTS](https://docs.moodle.org/503/en/Installing_plugins) | 5.3.2 | `public/local/slcycles/version.php` |

1. Start on an isolated site. Check **Site administration → Server → Environment** and confirm cron is running. Take a [full site backup](https://docs.moodle.org/503/en/Site_backup) of code, configuration, database and `moodledata` from the same point in time. Verify that you can restore it.
2. Check the download against the release manifest and SHA-256 when provided. The installer contains `slcycles/version.php`, source, licence and guides under `slcycles/docs/`. Install only this ZIP. You do not need a block, Learning Plans, Time Tracking, a remote activation key or an external service.
3. As administrator, open **Site administration → Plugins → Install plugins**, upload the ZIP and review the component, version and validation result. Stop if the target is wrong or validation fails. If web installation is disabled, have your host deploy the `slcycles` folder to the location above. Avoid nesting it inside another `slcycles` folder.
4. Complete **Site administration → Notifications**. Find `local_slcycles` under **Plugins overview**. Search site administration for **Solutto Compliance Cycles** and select **Open Compliance Cycles**. The direct path on both series is `/local/slcycles/index.php`, relative to your Moodle site URL.
5. Check the **Retention period in months** before you load records. Confirm the site time zone and the scheduled task **Delete training cycles past the retention deadline**. Read [Retention and privacy](#retention-and-privacy) before shortening the period.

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

In Boost, open **Solutto Compliance Cycles** from the main menu. Test with a separate account. A Dock A reviewer should see Dock A and be denied the Dock B report and CSV. A course teacher has no cohort access by default. To revoke delegation, choose **Remove access** beside the correct person and cohort, then retry the direct report link. Review other role assignments if access persists.

## Set up a cycle

1. Choose **New cycle**. Enter a **Plan code** such as `SAFETY`, a **Plan name** such as *Safety Review*, and **Version** `1`. Select Dock A, the calendar year and the period. The choices are January to June, July to December or the full calendar year. A current or future period cannot overlap another period for the same plan and cohort.
2. Match each **Requirement code** to a **Course edition**. For example, pair `SB` with Site Basics (`SB-1`) and `IR` with Incident Reporting (`IR-1`). Each code and course can appear once. Codes accept 1–50 characters, beginning with a letter or digit. Use A–Z, digits, dots, underscores and hyphens. Add rows if needed.
3. Choose **Preview roster**. Check dates, site time zone, version, participants and editions. Check any course changes against the previous version. Resolve warnings about missing enrolments and suspended accounts. Use **Change selection** to fix a course, or correct the source cohort in Moodle and review again.
4. Select **Confirm cycle** only when the list is correct. This fixes the roster and course requirements. Later changes to cohort membership do not update the roster. If anything changed during review, check a fresh preview before confirming.
5. For the next period, open **Cohort reports → View cycle → Use as a starting point**. Keep the plan code, select the new period and enter the new version. Keep the codes of equivalent requirements and change their course IDs. Add new requirements separately.

## Check your own progress

Choose **My requirements → Check requirements**. The total counts courses. Staff reports count people who met every requirement. Open **Course details** and compare each date with the displayed period. When you meet every requirement, the last qualifying date shows when you completed the full set. In an open cycle, use the course link when available. If access is missing, ask your training manager to check your enrolment and course edition.

A completion counts from midnight on the first day until just before midnight after the last day, in the stored site time zone. An earlier date within the same period can count even if the roster was confirmed later. **Before the start date** means the recorded completion predates this period. Ask which course edition to take before repeating any work.

## Review, close and compare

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

### Worked example with fictional data

North Quay uses the America/Bogota time zone. In version 2, two new editions replace `SB-1` and `IR-1`, and Equipment Check (`EC`) becomes mandatory.

| Dock A, 2026 | Participant | Site Basics | Incident Reporting | Equipment Check | Count |
| --- | --- | --- | --- | --- | --- |
| Jan–Jun · v1 | Alex · NQ01 | 4 Feb | 30 Jun 23:59:59 | Not required | 2/2 |
| Jan–Jun · v1 | Jamie · NQ02 | 10 Feb | 3 Mar | Not required | 2/2 |
| Jul–Dec · v2 | Alex · NQ01 | 1 Jul 00:00 | 12 Aug | 15 Jun | 2/3 |
| Jul–Dec · v2 | Jamie · NQ02 | 2 Jul | 10 Sep | 18 Nov | 3/3 |

June’s report shows **2 of 2 people** and four CSV rows. December’s shows **1 of 2 people** and six rows. Alex’s June 15 completion is marked `before_window` in the second report. Reopen June to check the earlier result. To try this workflow today, choose a current period and test accounts. Expired periods cannot be created retrospectively.

## Retention and privacy

The confirmed roster size stays fixed. If an individual record is erased before closure, the summary counts only verified completions against the original roster. The erased result is unknown. Treat the report as incomplete, including any CSV that now contains fewer rows. Erasure after closure does not change the stored totals. Without a complete previous roster, the preview omits membership changes. If the cohort is deleted, only site administrators can open the historical report. Individual access through Moodle’s privacy tools remains available.

The default is **24 calendar months** from the end of the period. The site setting accepts 1–999 months and applies to existing cycles too. For a period ending on 30 June 2026, the default deadline is 1 July 2028 at midnight in the saved time zone. The daily task permanently removes expired cycles, including unclosed ones, with their rosters, requirements and observations. It leaves Moodle courses, enrolments, completions and delegated staff scopes in place.

The plugin stores user IDs, reference codes, staff actions, cohort and course details, and completion dates and reasons. Authorised views resolve names from Moodle. A participant code can identify a person. Use suitable Moodle ID numbers and avoid personal information in titles. Handle individual exports and erasure through Moodle’s privacy tools. Erasure removes personal details and staff links. Closed totals can therefore exceed the remaining detail. Keep exported copies and backups subject to your organisation’s own retention rules.

## Update, recover or uninstall

- **Update.** This is the first release. There is no earlier production version to upgrade from. For a future update, check its supported starting versions and instructions. Test on an isolated copy. Back up the whole site, pause writes, deploy the replacement component and complete **Notifications**. Check the installed version, staff scopes, a closed result, an open roster, CSV output, cron and retention settings before reopening access.
- **Recovery.** If installation or upgrade fails, stop writes and note the time and error. [Restore the site](https://docs.moodle.org/503/en/Site_restore) in isolation with matching code, configuration, database and `moodledata`. Disable outgoing email and external integrations on the copy. Check totals, permissions and any erasures since the backup before a controlled return to service. A course backup or CSV cannot restore site-wide cycles.
- **Uninstall.** Removal deletes the plugin’s tables, history and access assignments. Verify a restorable backup and obtain approval first. In **Plugins overview**, uninstall `local_slcycles` and remove its code as instructed. Never uninstall as an update step.

## Support and licence

Annual coverage for one production site includes published updates for the covered series during the paid period, self-service guides and defect reporting. Installation, migration and customisation are separate services. There is no guaranteed response time. Your installed copy remains under GNU GPL version 3 or later when coverage ends.

Report a reproducible issue through the support tracker linked from the product listing or email [Solutto Consulting](mailto:info@soluttoconsulting.com). Include Moodle, PHP, database and plugin versions, role, steps, expected result and a redacted error. Send sensitive issues privately by email. Omit passwords, real learner records and unredacted files.

Moodle™ is a trademark of Moodle Pty Ltd. Development, documentation and review by Solutto Consulting LLC and Gilson Rincón <gilson.rincon@soluttoconsulting.com>. GNU GPL version 3 or later.
