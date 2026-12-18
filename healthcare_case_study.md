[← Back to Portfolio](./README.md)

# Healthcare Performance & Analytics Dashboard (2019–2024)

**Tools:** Power BI • DAX • Power Query • Data Modeling & Storytelling

---

## Walkthrough Video

> Watch the narrated walkthrough of the three-page interactive dashboard below:

<p align="center">
  <video src="https://raw.githubusercontent.com/Nchedochukwuanastaia22/Nchedochukwuanastaia22/main/HealthcareWalkthrough.mp4" controls width="90%"></video>
</p>

*(If the inline video player does not load in your browser, [click here to open or download HealthcareWalkthrough.mp4]([./HealthcareWalkthrough.mp4](https://drive.google.com/file/d/1DuuLDdClxhVOuPbQnF7Wy3_aLcHXeVt5/view?usp=sharing)).)*

---

## 1. Problem Statement — The Story Behind the Records

It's Monday morning, and the waiting area is already full. A nurse is trying to find a bed for a newly admitted patient. A doctor is waiting on test results. At the billing desk, a family wants to understand their charges. Upstairs, the hospital administrator is asking, *"Why are we so stretched, and where is the pressure coming from?"*

The answers are there, buried in admission records, consultation notes, diagnostic tests, treatment logs and bills. Every entry captures a moment in a patient's journey, but scattered and unexamined, they don't tell management the full story.

Without a clear view, it is hard to know when admissions peak, which conditions are most common, whether resources are well used, how treatment patterns differ, or where billing needs closer attention. Decisions risk being made on instinct, often after the strain is already being felt by staff and patients.

This project brings those records together to examine admission trends, operational performance, clinical patterns and financial activity. The goal is to give hospital management practical insights to allocate resources wisely, run more efficiently, strengthen clinical oversight and manage finances better, so that the next busy Monday finds the hospital better prepared.

---

## 2. What I Built

I built a three-page, interactive Power BI dashboard on **55,500 hospital admission records from 2019 to 2024**. It pulls admissions, clinical activity and billing into one view for hospital management:

* **Patient Profile & Admission Insights:** Who is being treated and why. It covers admissions, patients, repeat admissions, demographics, conditions, blood groups and medications.
* **Hospital Operations & Clinical Performance:** How the hospital copes with demand. It covers length of stay, emergency admissions, doctor workload, top hospitals and test results.
* **Financial Performance & Billing Insights:** Revenue, cost and insurer exposure. It covers total billing, average bill, cost per day, negative billings and revenue by condition, insurer and medication.

Every page uses the same layout: KPI cards with year-on-year comparison, slicers, a page navigator and a **Clear all slicers** button that resets every filter in one click. Each page ends with a short written summary stating the finding and the recommended action.

<p align="center">
  <img src="./Pat.png" alt="Patient Profile and Admission Insights" width="90%" />
  <br />
  <em>Page 1: Patient Profile &amp; Admission Insights</em>
</p>

<p align="center">
  <img src="./Hos.png" alt="Hospital Operations and Clinical Performance" width="90%" />
  <br />
  <em>Page 2: Hospital Operations &amp; Clinical Performance</em>
</p>

<p align="center">
  <img src="./Fin.png" alt="Financial Performance and Billing Insights" width="90%" />
  <br />
  <em>Page 3: Financial Performance &amp; Billing Insights</em>
</p>

---

## 3. What the Data Showed

| Area | Key Finding |
| :--- | :--- |
| **Admissions & Repeat Visits** | Admissions rose **7.5%** to **55,500**; repeat admissions rose faster by **8.7%** to **9,740** |
| **Seasonality** | Admissions dip in **February (4,255)** and peak in **August (4,832)**; emergencies peak in **July (1,589)** (~1/3 of all admissions) |
| **Condition Mix** | No single condition dominates — arthritis, diabetes, hypertension, obesity, cancer and asthma each sit around **9,200–9,300 cases** |
| **Doctor Workload** | Among the top ten doctors, the busiest carries **27 cases** vs. **17** for the tenth (**~60% more**) |
| **Diagnostic Quality** | **33.07%** of test results are inconclusive (1 in 3), risking delays in diagnosis and treatment |
| **Revenue & Billing** | Total billing is **$1.417 billion (+7.4%)**; average bill (**$25,539**) and cost per day (**$1,647**) are flat |
| **Negative Billings** | **$53,930 (+14.9%)** — growing roughly twice as fast as revenue; **Aetna** accounts for ~1/3 (**$18,001**) despite the fewest admissions |

* **Demand is growing, and so are returning patients.** Admissions rose 7.5% to 55,500, while repeat admissions rose faster at 8.7% (9,740), pointing to a gap in follow-up care.
* **Pressure is seasonal.** Admissions bottom out in February (4,255) and peak in August (4,832). Emergency admissions peak in July (1,589) and represent roughly a third of all admissions.
* **Workload is uneven.** Among the top ten doctors, the busiest handles 27 cases compared to 17 for the tenth—about 60% more.
* **Negative billing needs investigation.** The dataset contains $53,930 in negative billings (+14.9%), with Aetna accounting for $18,001 (~1/3) despite having the fewest admissions. The data does not specify why, so refunds, insurer overpayments and corrections are all possible.

---

## 4. What Changed

Before this project, the records existed but told management nothing. Now the administrator's Monday question has answers:

* **Seasonal staffing & bed capacity:** Staffing and beds can follow the seasonal curve, with an emergency buffer for **July and August**, instead of a flat monthly plan.
* **Targeted follow-up care:** Follow-up and chronic care programmes have a clear target—bringing repeat admissions down.
* **Balanced caseloads:** Doctor caseloads can be rebalanced using the workload view.
* **Diagnostic review:** Inconclusive tests (33.07%) can be reviewed at the source.
* **Billing governance:** Negative billing can be classified by cause, starting with **Aetna**, and tracked as a share of total billing.

---

[← Back to Portfolio](./README.md)
