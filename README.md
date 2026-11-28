# Journey360
## Employee Lifecycle Workflows and HR Insights
### Team Synova · GenAI Hackathon Project

Journey360 connects employee lifecycle workflows and brings their findings together for HR review. The project covers Recruitment, Onboarding, Learning and Development, Performance Appraisal, Employee Engagement, Growth and Exit–Thrive.

The prototype uses synthetic employee records, n8n workflows and consolidated reporting. The project website was created using **Google Stitch and Google AI Studio**. A separate **Lovable dashboard connected to Supabase** presents combined workflow results.

**AI recommends. HR and managers decide.**

## The business problem

Employee information and follow-up activities are often spread across separate records. Candidate details must reach onboarding, training records need follow-up, performance findings should inform development discussions, and exit activities require coordination across departments.

When those handoffs are unclear, HR and managers spend time checking multiple records to understand what needs attention.

Journey360 brings workflow-wise findings together so reviewers can see employee information and pending actions in a consolidated view.

## How the project can help

| Audience | Intended benefit |
|---|---|
| HR teams | Review findings across employee lifecycle stages and identify pending activities |
| Managers | See training, performance and growth follow-up relevant to their employees |
| Employees | Receive more consistent joining, development and exit support through clearer follow-up |
| Organisation | Improve visibility into process status, responsibilities and cross-team handoffs |

These describe the prototype's intended value, not measured production outcomes.

## Team responsibilities

The following responsibilities follow the team's delivered KRA presentation.

| Team member | Delivered responsibility |
|---|---|
| **Anitha Karanth** | Recruitment workflow |
| **Anjali Yadavalli** | Onboarding workflow and project website |
| **Mohini Tandel** | Learning and Development workflow and learning module report |
| **Aishwarya Sivan** | Team Captain and Performance Appraisal workflow |
| **Dr. Mrudul Wader** | Employee Engagement workflow |
| **Chetana Singh** | Growth, Exit–Thrive, combined hero workflow, email and Output-sheet reporting, Supabase storage and Lovable dashboard interface |

## Workflows and individual contributions

### Recruitment — Anitha Karanth

**Responsibility:** Support the candidate-to-employee handover.

Anitha built a recruitment workflow that organises candidate information and prepares selected-candidate notifications. Her work included mapping candidate fields, connecting records and configuring handover conditions and messages.

**Output and value:** Structured recruitment information helps the onboarding team prepare for a new joiner.

### Onboarding and project website — Anjali Yadavalli

**Responsibility:** Identify pending onboarding checklist and probation activities.

Anjali built the onboarding workflow and created the project website using **Google Stitch and Google AI Studio**. She connected employee, recruitment and onboarding records, defined follow-up conditions and structured employee-level findings.

**Output and value:** HR can review pending joining activities. The project website presents Journey360 and its work.

### Learning and Development — Mohini Tandel

**Responsibility:** Track learning progress and identify training follow-up needs.

Mohini built the learning workflow and learning module report. She matched employee and training records, checked learning status and flagged delayed or not-started training.

**Output and value:** A structured report shows learning progress and employees who need follow-up.

### Performance Appraisal — Aishwarya Sivan

**Responsibility:** Support performance reviews with HR rules, finance checks and AI-assisted summaries, while serving as Team Captain.

Aishwarya built the Performance workflow. Her implementation included data validation, review rules, AI prompt design and employee-report formatting.

**Output and value:** Structured findings and AI-assisted summaries support HR review. Her Team Captain role supported the shared project effort.

### Employee Engagement — Dr. Mrudul Wader

**Responsibility:** Capture engagement information and support action follow-up.

Dr. Mrudul built an engagement workflow with employee lookup, record updates and response handling. The work included mapping engagement fields, checking employee records and configuring sheet updates with success and error responses.

**Output and value:** Structured engagement records provide inputs for follow-up reporting.

### Growth — Chetana Singh

**Responsibility:** Identify growth-related activities that need attention.

The Growth workflow checks mentor needs, career discussions and succession-planning follow-up.

**Output and value:** Findings help HR and managers identify development conversations and actions that require follow-up.

### Exit–Thrive — Chetana Singh

**Responsibility:** Track pending offboarding activities.

The Exit–Thrive workflow checks knowledge transfer, asset return, access revocation and settlement tasks. In the demonstrated follow-up flow, Open and On Hold cases are reviewed, and missing task statuses are flagged for verification.

**Output and value:** HR receives a clearer view of pending exit activities. Date-based reporting separates cases past their last working day from today or upcoming exits.

### Combined hero workflow and reporting — Chetana Singh

**Responsibility:** Connect module outputs and make the combined findings available for review.

Chetana connected six modules, passed a common run ID and report date, and collected workflow-wise findings. She prepared email and Output-sheet results, added Supabase storage and developed the Lovable dashboard interface.

**Output and value:** Reviewers can access consolidated findings through email, the output master sheet and the dashboard.

The KRA describes six connected modules; Growth and Exit–Thrive are described separately above to explain their different functions. The final n8n export determines the exact module boundaries and execution order.

## Project website

**Owner: Anjali Yadavalli**

The project website was created using **Google Stitch and Google AI Studio**. It introduces Journey360, explains the employee lifecycle workflows and presents the project.

The separate **Lovable dashboard**, connected to **Supabase**, displays combined workflow details and reports.

## Connected architecture

The following is a logical overview of the project's components rather than an exact execution diagram.

```mermaid
flowchart TD
    A["Employee and lifecycle records"] --> B["Individual n8n workflows"]
    B --> C["Combined hero workflow"]
    C --> D["Email results"]
    C --> E["Output master sheet"]
    C --> F["Supabase storage"]
    F --> G["Lovable dashboard"]
    D --> H["HR and manager review"]
    E --> H
    G --> H
```

- **Employee ID** links employee master details with lifecycle records.
- **Common run ID and report date** associate findings with the combined workflow run.
- **Workflow-wise findings** preserve the source module when results are consolidated.
- **Project website:** Anjali used Google Stitch and Google AI Studio to present the project.
- **Lovable dashboard interface:** Chetana's contribution presents combined information through the Supabase connection.

## Tools and implementation

| Component | Project use |
|---|---|
| n8n | Individual workflow processing and combined orchestration |
| Google Sheets | Employee records, sheet updates and Output-sheet reporting |
| JavaScript | Explicit data checks, status processing and summary preparation |
| Email integration | Present workflow findings for review; the demonstrated offboarding flow creates a Gmail draft |
| Supabase | Store combined reporting data |
| Lovable | Provide the dashboard interface |
| Google Stitch | Project website design |
| Google AI Studio | Project website creation alongside Google Stitch |
| GenAI | AI-assisted summaries in Performance Appraisal, with human review |

The team KRA also lists ChatGPT, Claude, Gemini, Groq, Google Stitch, Google AI Studio, Vercel and Gamma in its AI toolkit. This list does not imply that every tool runs in every module; consult module configuration for specific model and service dependencies.

## GenAI and rules-based automation

Journey360 combines different approaches for different tasks:

- **Explicit rules** check statuses and follow-up conditions.
- **Record matching** connects employee and workflow data.
- **GenAI** supports interpretation and summaries where configured, including the Performance workflow.
- **Human review** remains responsible for people-related recommendations and decisions.

A training completion record does not automatically prove skill proficiency. A settlement approval does not confirm payment. Missing data must remain visible rather than being assumed complete.

## Sample data

The project uses synthetic employee information for demonstration. Employee master fields include Employee ID, name, department, role, manager and joining details. Lifecycle records add the fields required by each workflow.

When preparing or replacing sample data:

1. Keep employee identifiers consistent across sheets and tables.
2. Preserve the column names referenced in workflow expressions.
3. Confirm date formats and the reporting timezone.
4. Distinguish pending, completed, unknown and not-applicable values.
5. Use fictional contact details and test email recipients.
6. Avoid real employee, financial-account or medical information.

## Running the prototype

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

## Validation examples

| Area | Example check |
|---|---|
| Recruitment | Selected-candidate conditions produce the intended handover information |
| Onboarding | Pending checklist or probation activities appear in employee findings |
| Learning | Delayed and not-started training are flagged using the agreed rules |
| Performance | Input validation and review rules are applied; AI summaries remain grounded in supplied information |
| Engagement | Employee lookup, record updates and success/error responses behave as expected |
| Growth | Mentor, career-discussion and succession follow-up appear when their conditions apply |
| Exit–Thrive | Closed cases are excluded from the follow-up list; pending tasks and missing statuses remain visible |
| Combined reporting | Run ID and report date remain consistent; findings retain their originating workflow |

These are practical checks for demonstrating the modules, not a claim that every edge case has passed formal production testing.

## Repository contents and publication

Supporting files may include the PRD, final KRA, workflow exports, synthetic datasets, schema, application code, screenshots, test examples and a demonstration recording.

Only upload files approved for team publication. Remove credentials, tokens, service-role keys, private URLs and personal account information from exported files and screenshots. Confirm the repository's actual contents before presenting it as a complete runnable package.

## Limitations

Journey360 is a hackathon prototype built with synthetic data. It does not establish production accuracy, realised savings or employee outcomes.

Production adoption would require further privacy, access-control, integration, reliability and operational testing. Payroll and IT actions remain subject to their authorised processes; a generated finding or message does not execute those actions.

## Credits

**Built together by Team Synova:** Anitha Karanth, Anjali Yadavalli, Mohini Tandel, Aishwarya Sivan, Dr. Mrudul Wader and Chetana Singh.

Responsibility mapping is based on the team's **Journey360 KRA — Team Responsibilities and Project Contributions** presentation.

