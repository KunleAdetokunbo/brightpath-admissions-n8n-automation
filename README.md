# brightpath-admissions-n8n-automation
A workflow built to address the challenges of the manual admissions process.
Live demo: https://drive.google.com/file/d/1P-8CA4ZyLpheVIG2iDUxv3XTOl9GNnwv/view?usp=sharing

# BrightPath Academy - Student Admissions & Application Automation (n8n)

An end-to-end, zero-external-API business process automation built in **n8n** using native **Forms**, **Data Tables**, **Switch/IF routing**, and **Schedule Triggers**.

## Business Problem & Solution
BrightPath Academy previously processed student applications manually across disconnected channels, leading to duplicate entries, inconsistent eligibility checks, missed SLA follow-ups, and cohort over-enrolment risks.

This solution automates the admissions lifecycle across **three modular workflows**:
1. **Application Intake & Preliminary Assessment (`1_application_intake.json`):** Validates applicant inputs, normalizes email addresses, generates unique `APP-ID`s, flags incomplete or duplicate active applications (`email + programme`) without deleting audit records, and applies programme-specific eligibility rules (`Eligible` vs. `Needs Human Review`).
2. **Human-in-the-Loop Officer Review & Placement (`2_staff_review_placement.json`):** Provides an admissions review portal (`Approved`, `Rejected`, `More Information Required`). Approved candidates undergo a live cohort seat check—decrementing `available_seats` upon enrollment or routing to `Waitlisted` when seats equal zero.
3. **Scheduled SLA Follow-Up (`3_sla_follow_up.json`):** Runs daily to detect pending cases (`Under Review` or `More Information Required`) exceeding the 3-day SLA window and logs them into `FollowUp_Queue`.

## System Architecture

```mermaid
flowchart TD
    subgraph WF1 [Workflow 1: Application Intake & Assessment]
        F1[Form Trigger] --> N1[Normalize Email & Generate APP-ID]
        N1 --> IF1{Valid Fields?}
        IF1 -- No --> DB_INC[(Status: Incomplete)]
        IF1 -- Yes --> DB_DUP[(Check Active Duplicate)]
        DB_DUP --> IF2{Duplicate Exists?}
        IF2 -- Yes --> DB_FLAG[(Status: Duplicate Flagged)]
        IF2 -- No --> SW1{Route by Programme}
        SW1 --> R1{Entry Rules Met?}
        R1 -- Yes --> SET_EL[Preliminary: Eligible]
        R1 -- No --> SET_HR[Preliminary: Needs Human Review]
        SET_EL & SET_HR --> DB_SAVE[(Save: Under Review)]
    end

    subgraph WF2 [Workflow 2: Officer Review & Placement]
        F2[Officer Review Form] --> DB_FIND[(Lookup APP-ID)]
        DB_FIND --> IF3{Approved?}
        IF3 -- No --> DB_UPD1[(Record Rejected / More Info)]
        IF3 -- Yes --> DB_COH[(Check Cohort Seats)]
        DB_COH --> IF4{Seats > 0?}
        IF4 -- Yes --> DB_DEC[(Decrement Seats - 1)] --> DB_ENR[(Status: Enrolled)]
        IF4 -- No --> DB_WAIT[(Status: Waitlisted)]
    end

    subgraph WF3 [Workflow 3: Scheduled SLA Follow-Up]
        SCH[Schedule Trigger] --> DB_ALL[(Fetch Applications)]
        DB_ALL --> FIL[Filter: Pending Statuses]
        FIL --> IF5{Past 3-Day SLA?}
        IF5 -- Yes --> DB_FQ[(Log to FollowUp_Queue)]
    end
```

## How to Run Locally in n8n
1. Create three n8n Data Tables (`Applications`, `Cohorts`, `FollowUp_Queue`) using the schemas in `/data`.
2. Import the three `.json` files from `/workflows` into your n8n workspace.
3. Seed the `Cohorts` table using `/data/cohorts_seed_data.csv` and test via the Workflow 1 Form Trigger URL.
