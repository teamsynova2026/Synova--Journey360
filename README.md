
# Journey360
## Employee Lifecycle Workflows and HR Insights
### Team Synova · GenAI Hackathon Project

Journey360 connects employee lifecycle workflows and brings their findings together for HR review. The project covers Recruitment, Onboarding, Learning and Development, Performance Appraisal, Employee Engagement, Growth and Exit–Thrive.

The prototype uses synthetic employee records, n8n workflows and consolidated reporting. The project website was created using **Google Stitch and Google AI Studio**. A separate **Lovable dashboard connected to Supabase** presents combined workflow results.

**AI recommends. HR and managers decide.**

---

## The Business Problem

Employee information and follow-up activities are often spread across separate records. Candidate details must reach onboarding, training records need follow-up, performance findings should inform development discussions, and exit activities require coordination across departments.

When those handoffs are unclear, HR and managers spend time checking multiple records to understand what needs attention.

Journey360 brings workflow-wise findings together so reviewers can see employee information and pending actions in a consolidated view.

## How the Project Can Help

| Audience | Intended Benefit |
|---|---|
| HR Teams | Review findings across employee lifecycle stages and identify pending activities |
| Managers | See training, performance and growth follow-up relevant to their employees |
| Employees | Receive more consistent joining, development and exit support through clearer follow-up |
| Organisation | Improve visibility into process status, responsibilities and cross-team handoffs |

These describe the prototype's intended value, not measured production outcomes.

---

## Team Responsibilities

The following responsibilities follow the team's delivered KRA presentation.

| Team Member | Delivered Responsibility |
|---|---|
| **Anitha Karanth** | Recruitment workflow |
| **Anjali Yadavalli** | Onboarding workflow and project website |
| **Mohini Tandel** | Learning and Development workflow and learning module report |
| **Aishwarya Sivan** | Team Captain and Performance Appraisal workflow |
| **Dr. Mrudul Wader** | Employee Engagement workflow |
| **Chetana Singh** | Growth, Exit–Thrive, combined hero workflow, email and Output-sheet reporting, Supabase storage and Lovable dashboard interface |

---

## Workflows and Individual Contributions

### 1. Recruitment — Anitha Karanth

**Responsibility:** Support the candidate-to-employee handover.

Anitha built a recruitment workflow that organises candidate information and prepares selected-candidate notifications. Her work included mapping candidate fields, connecting records and configuring handover conditions and messages.

**Output and Value:** Structured recruitment information helps the onboarding team prepare for a new joiner.

### 2. Onboarding and Project Website — Anjali Yadavalli

**Responsibility:** Identify pending onboarding checklist and probation activities.

Anjali built the onboarding workflow and created the project website using **Google Stitch and Google AI Studio**. She connected employee, recruitment and onboarding records, defined follow-up conditions and structured employee-level findings.

**Output and Value:** HR can review pending joining activities. The project website presents Journey360 and its work.

### 3. Learning and Development — Mohini Tandel

**Responsibility:** Track learning progress and identify training follow-up needs.

Mohini built the learning workflow and learning module report. She matched employee and training records, checked learning status and flagged delayed or not-started training.

**Output and Value:** A structured report shows learning progress and employees who need follow-up.

### 4. Performance Appraisal — Aishwarya Sivan

**Responsibility:** Support performance reviews with HR rules, finance checks and AI-assisted summaries, while serving as Team Captain.

Aishwarya built the Performance workflow. Her implementation included data validation, review rules, AI prompt design and employee-report formatting.

**Output and Value:** Structured findings and AI-assisted summaries support HR review. Her Team Captain role supported the shared project effort.

### 5. Employee Engagement — Dr. Mrudul Wader

**Responsibility:** Capture engagement information and support action follow-up.

Dr. Mrudul built an engagement workflow with employee lookup, record updates and response handling. The work included mapping engagement fields, checking employee records and configuring sheet updates with success and error responses.

**Output and Value:** Structured engagement records provide inputs for follow-up reporting.

### 6. Growth — Chetana Singh

**Responsibility:** Identify growth-related activities that need attention.

The Growth workflow checks mentor needs, career discussions and succession-planning follow-up.

**Output and Value:** Findings help HR and managers identify development conversations and actions that require follow-up.

### 7. Exit–Thrive — Chetana Singh

**Responsibility:** Track pending offboarding activities.

The Exit–Thrive workflow checks knowledge transfer, asset return, access revocation and settlement tasks. In the demonstrated follow-up flow, Open and On Hold cases are reviewed, and missing task statuses are flagged for verification.

**Output and Value:** HR receives a clearer view of pending exit activities. Date-based reporting separates cases past their last working day from today or upcoming exits.

### 8. Combined Hero Workflow and Reporting — Chetana Singh

**Responsibility:** Connect module outputs and make the combined findings available for review.

Chetana connected six modules, passed a common run ID and report date, and collected workflow-wise findings. She prepared email and Output-sheet results, added Supabase storage and developed the Lovable dashboard interface.

**Output and Value:** Reviewers can access consolidated findings through email, the Output master sheet and the dashboard.

The KRA describes six connected modules; Growth and Exit–Thrive are described separately above to explain their different functions. The final n8n export determines the exact module boundaries and execution order.

---

## Project Screenshots

The following screenshots demonstrate the project's input data, workflow orchestration and dashboard interface.

### 1. Employee Lifecycle Dataset — Google Sheets

The synthetic employee dataset provides input records for the individual employee lifecycle workflows.

![Journey360 Employee Lifecycle Dataset](assets/employee-lifecycle-dataset.png)

[View Original Employee Lifecycle Dataset](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=2135831869#gid=2135831869)

### 2. Combined Hero Workflow — n8n

The combined workflow orchestrates six connected employee lifecycle modules, collects their findings and prepares consolidated reporting outputs through email, Google Sheets and Supabase.

![Journey360 Combined Hero Workflow](assets/combined-hero-workflow.png)

[View Combined Hero Workflow Files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0)

### 3. Journey360 HR Dashboard — Lovable and Supabase

The dashboard presents consolidated employee lifecycle information across seven stages: Recruitment, Onboarding, Learning and Development, Performance, Engagement, Growth and Thrive.

It provides an overview of employee information, engagement, high-risk cases and milestone progress.

![Journey360 Lovable HR Dashboard](assets/journey360-dashboard.png)

[Open Journey360 Dashboard Preview](https://lovable.dev/preview/5TqpUmPABhtbcsymdXymkf9v157dIQiG)

---

## Project Resources

### 1. Employee and Lifecycle Records

The [Original Synthetic Employee Lifecycle Dataset](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=2135831869#gid=2135831869) provides input records for the workflows.

### 2. Individual n8n Workflows

Each workflow checks its relevant records and prepares findings for review.

| Workflow | Owner | Workflow Files |
|---|---|---|
| Recruitment | Anitha Karanth | [View Folder](https://drive.google.com/file/d/1VEvDV3UqIHznNU34le0lYsx5sX9quaOs/view?usp=sharing) |
| Onboarding | Anjali Yadavalli | [View Folder](https://drive.google.com/drive/folders/1dtQDOkLhiDARMzseikoEusLy3wkuMADf) |
| Learning & Development | Mohini Tandel | [View Folder](https://drive.google.com/drive/folders/1isOckWPaMucLkrpDBKw-iOb9PBw0AXP9) |
| Performance Appraisal | Aishwarya Sivan | [View Folder](https://drive.google.com/drive/folders/1KdBnWT_sObQVkJ12uMFDVKyWw_6UUFsr) |
| Employee Engagement | Dr. Mrudul Wader | [View Folder](https://drive.google.com/drive/folders/1_Aj1ZBEV7pvJl-PSAFbYls0GECvqIcFa) |
| Growth and Exit–Thrive | Chetana Singh | [View Folder](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0) |

### 3. Combined Hero Workflow

**Owner: Chetana Singh**

The combined workflow brings module findings together for consolidated reporting.

[View Chetana's Workflow and Integration Files](https://drive.google.com/drive/folders/1GxORLPGFlKiVnKq8GZnkY5HmB0ycd3Z0)

The combined workflow uses:

- **Common Run ID:** Identifies results belonging to the same execution.
- **Report Date:** Identifies the reporting period or date.
- **Workflow-wise Findings:** Preserve the originating module.
- **Employee ID:** Connects employee-level findings where applicable.

### 4. Reporting Outputs

| Output | Purpose | Access |
|---|---|---|
| Email Results | Present consolidated findings and pending activities for review | Demonstrated through the combined workflow |
| Output Master Sheet | Maintain combined findings in a tabular format | [View Output Master Sheet](https://docs.google.com/spreadsheets/d/1L6Q-QWCFhgtn_BgKGSOecCiXQlM1ZEe7oc40Z4fBKTg/edit?gid=1178429376#gid=1178429376) |
| Supabase | Store reporting data used by the connected application | Restricted to authorised project members |
| Lovable Dashboard | Display combined workflow details and findings | [Open Dashboard Preview](https://lovable.dev/preview/5TqpUmPABhtbcsymdXymkf9v157dIQiG) |

### 5. Project Website

**Owner: Anjali Yadavalli**

The project website was created using **Google Stitch and Google AI Studio**. It introduces Journey360, explains the employee lifecycle workflows and presents the project.

**Project Website Link:** To be added.

The Lovable dashboard, connected to Supabase, separately presents combined workflow details and reports.

### 6. HR and Manager Review

HR and managers review findings, confirm the required follow-up and coordinate actions with the relevant owners.

Workflow findings and AI-assisted summaries support this review. They do not independently approve employee-related decisions.

---

## Tools and Implementation

| Component | Project Use |
|---|---|
| n8n | Individual workflow processing and combined orchestration |
| Google Sheets | Employee records, sheet updates and Output-sheet reporting |
| JavaScript | Explicit data checks, status processing and summary preparation |
| Email Integration | Present workflow findings for review; the demonstrated offboarding flow creates a Gmail draft |
| Supabase | Store combined reporting data |
| Lovable | Provide the dashboard interface |
| Google Stitch | Project website design |
| Google AI Studio | Project website creation alongside Google Stitch |
| GenAI | AI-assisted summaries in Performance Appraisal, with human review |

The team KRA also lists ChatGPT, Claude, Gemini, Groq, Google Stitch, Google AI Studio, Vercel and Gamma in its AI toolkit. This list does not imply that every tool runs in every module; consult module configuration for specific model and service dependencies.

---

## GenAI and Rules-Based Automation

Journey360 combines different approaches for different tasks:

- **Explicit Rules:** Check statuses and follow-up conditions.
- **Record Matching:** Connect employee and workflow data.
- **GenAI:** Supports interpretation and summaries where configured, including the Performance workflow.
- **Human Review:** Remains responsible for people-related recommendations and decisions.

A training completion record does not automatically prove skill proficiency. A settlement approval does not confirm payment. Missing data must remain visible rather than being assumed complete.

---

## Sample Data

The project uses synthetic employee information for demonstration. Employee master fields include Employee ID, name, department, role, manager and joining details. Lifecycle records add the fields required by each workflow.

When preparing or replacing sample data:

1. Keep employee identifiers consistent across sheets and tables.
2. Preserve the column names referenced in workflow expressions.
3. Confirm date formats and the reporting timezone.
4. Distinguish pending, completed, unknown and not-applicable values.
5. Use fictional contact details and test email recipients.
6. Avoid real employee, financial-account or medical information.

---

## Running the Prototype

Use the final module exports, application files and database schema supplied with the repository.

1. Load the synthetic data into the required Google Sheets tabs.
2. Import individual and combined workflow JSON files into n8n.
3. Configure your own credentials, sheet references and module connections.
4. Create the required Supabase tables and access policies.
5. Configure the Lovable application's connection to the intended Supabase project.
6. Test each module independently before running the combined workflow.
7. Verify the common run ID, report date and workflow-wise findings.
8. Compare the email, Output sheet and dashboard results.
9. Review draft emails before enabling any sending operation.

Complete reproduction requires the matching workflow exports, field mappings, application source or project access, database schema and configuration instructions. A README or workflow JSON alone does not include those dependencies.

---

## Validation Examples

| Area | Example Check |
|---|---|
| Recruitment | Selected-candidate conditions produce the intended handover information |
| Onboarding | Pending checklist or probation activities appear in employee findings |
| Learning | Delayed and not-started training are flagged using the agreed rules |
| Performance | Input validation and review rules are applied; AI summaries remain grounded in supplied information |
| Engagement | Employee lookup, record updates and success/error responses behave as expected |
| Growth | Mentor, career-discussion and succession follow-up appear when their conditions apply |
| Exit–Thrive | Closed cases are excluded from the follow-up list; pending tasks and missing statuses remain visible |
| Combined Reporting | Run ID and report date remain consistent; findings retain their originating workflow |

These are practical checks for demonstrating the modules, not a claim that every edge case has passed formal production testing.

---

## Repository Contents and Publication

Supporting files may include:

- Project Requirements Document (PRD)
- Final KRA presentation
- Individual and combined n8n workflow exports
- Synthetic employee datasets
- Database schema
- Application code
- Project screenshots
- Test examples
- Demonstration recording

Only upload files approved for team publication. Remove credentials, tokens, service-role keys, private URLs and personal account information from exported files and screenshots. Confirm the repository's actual contents before presenting it as a complete runnable package.

---

## Limitations

Journey360 is a hackathon prototype built with synthetic data. It does not establish production accuracy, realised savings or employee outcomes.

Production adoption would require further privacy, access-control, integration, reliability and operational testing. Payroll and IT actions remain subject to their authorised processes; a generated finding or message does not execute those actions.

---

## Credits

**Built together by Team Synova:**

Anitha Karanth, Anjali Yadavalli, Mohini Tandel, Aishwarya Sivan, Dr. Mrudul Wader and Chetana Singh.

Responsibility mapping is based on the team's **Journey360 KRA — Team Responsibilities and Project Contributions** presentation.

---

*Linked resources may require permission from the project team.*
