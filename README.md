# Clinical & Diagnostic Workflow Automation (As-Is vs. To-Be)

A Business Analysis and Agile project modeling the transition from a manual radiology DICOM workflow to an automated Cloud PACS system, paired with an interactive **Excel Executive Dashboard** tracking sprint velocity, requirements, and UAT progress.

---

### Agile Project & BA Executive Dashboard
![Agile Project & BA Executive Dashboard](Executive%20Dashboard.png)

#### Key Dashboard Metrics
- **Total User Stories:** 10 | **Stories Completed:** 2
- **Release Readiness:** 20% | **UAT Pass Rate:** 40%
- **Open Critical Bugs:** 1 | **Avg Bug Resolution:** 2.67 Days
- **Total SLA Breached Bugs:** 2
- **Sprint Velocity (Planned vs. Completed):** Sprint 1 (26 vs. 13), Sprint 2 (18 vs. 0), Sprint 3 (16 vs. 0)
- **Backlog Priority Breakdown (MoSCoW):** Must Have (70%), Should Have (20%), Could Have (10%)

---

### Process Modeling: As-Is vs. To-Be Workflow
![Clinical Workflow As-Is vs To-Be](Clinical_Workflow_AsIs_ToBe.drawio.png)

#### Workflow Transformation Summary
| Step | AS-IS Process (Manual) | TO-BE Process (Automated) |
| :--- | :--- | :--- |
| **1** | Patient Scan (CT / MRI Modality) | Patient Scan (CT / MRI Modality) |
| **2** | CD/DVD Burn or Manual USB Transfer | Auto DICOM Routing to Cloud PACS (< 30s) |
| **3** | IT Support Checks Local Server Manually | Zero-Footprint Web Viewer (Radiologist) |
| **4** | Courier / Physical Delivery of Report | Digital Sign-off & Structured Report |
| **5** | Delay in Doctor Review & Treatment | Instant OTP-Secured SMS/Portal Link to Doctor & Patient |

**Key Impact:** Eliminates manual CD/USB handling, reduces report turnaround from hours/days to **< 5 minutes**, and ensures **100% HIPAA audit logging**.

---

### Tools & Methodologies
- **Process Modeling:** Draw.io (As-Is vs. To-Be Flowcharts)
- **Dashboard & Tracking:** Microsoft Excel (Slicers, PivotTables, Dynamic Charts)
- **Analysis:** Agile/Scrum (Sprint Velocity, MoSCoW Prioritization, RTM & UAT Tracking)
