# 🏥 Max Healthcare Analytics — Power BI

An interactive hospital analytics project built on a **synthetic dataset modelled on the Max Healthcare network in India**. A MySQL database holds and cleans the data, and a two-page Power BI dashboard lets you explore any **patient** or **doctor** in a few clicks, including a **doctor commission calculator** and a **pop-up filter panel**.

---

## 📑 Table of contents

1. [Project overview](#-project-overview)
2. [Dashboard preview](#-dashboard-preview)
3. [Key features](#-key-features)
4. [Dashboard pages in detail](#-dashboard-pages-in-detail)
5. [Doctor commission calculator](#-doctor-commission-calculator)
6. [Data model](#-data-model)
7. [SQL layer](#-sql-layer)
8. [Key findings](#-key-findings)
9. [Tech stack](#-tech-stack)
10. [Repository structure](#-repository-structure)
11. [How to run the project](#-how-to-run-the-project)
12. [Data quality notes](#-data-quality-notes)
13. [Limitations](#-limitations)
14. [Future improvements](#-future-improvements)
15. [What I learned](#-what-i-learned)
16. [About me](#-about-me)

---

## 🎯 Project overview

Hospital management teams usually need answers to questions like:

- Who is this patient? Which doctor, room and bed are they assigned to, what was the diagnosis, and how much have they been billed?
- How is a particular doctor performing? What are their fees, experience, availability, ratings and appointments?
- If a doctor earns a commission on patient billing, what would they earn at a different rate or patient volume?
- Which hospitals, departments and medicines drive revenue and cost?

The 12 hospitals cover **Delhi-NCR, Uttar Pradesh, Haryana, Punjab, Uttarakhand and Mumbai** (for example Saket, Patparganj, Shalimar Bagh, Vaishali, Noida, Gurugram, Mohali, Bathinda, Dehradun, Lucknow and Nanavati Max Mumbai).

---

## ✨ Key features

### 1. Pop-up filter panel
Slicers normally take up a lot of space and clutter a report. Here the filters are hidden until needed. Clicking the filter icon opens the slicer panel, and clicking again hides it.
- Built with **Power BI bookmarks**: `Patient_filter_on`, `Patient_filter_off`, `Doctor_filter_on`, `Doctor_filter_off`.
- Clickable images act as buttons that trigger the bookmarks.
- Result: a clean report area with full filtering power on demand.

### 2. Doctor commission calculator
Two what-if style inputs let you change the **commission rate** and the **expected patient amount**. The dashboard recalculates the estimated commission instantly and shows it on a gauge. 

### 3. Filter for any doctor or patient
Tile slicers for patient name and doctor name filter the whole page. You get a complete profile, billing, medicine and feedback view for one person at a time.

### 4. AI-generated photos
Every doctor and patient has an AI-generated portrait displayed next to their name. This makes the dashboard look like a real hospital information system while keeping the project free of real personal data.

---

## 📊 Dashboard pages in detail

### Patients page
Select a patient with the name slicer and the whole page updates to show a **360° patient view**:

| Section | What you see |
|---|---|
| **Identity** | AI-generated photo, patient ID, name, age, gender, blood group, weight |
| **Contact** | Address, city, email |
| **Care details** | Department, treating doctor, diagnosis, surgery reason |
| **Stay** | Room ID, bed ID, admission status, admission date, discharge date, appointment date |
| **Billing** | Total bill amount |
| **Medicines** | Total medicine quantity, a medicine sales (quantity) bar chart, and a day/month pivot of medicines dispensed |
| **Lab tests** | A table of medical test categories for the patient |
| **Feedback** | Star rating and written feedback |

### Doctors page
Select a doctor with the name slicer and see:

| Section | What you see |
|---|---|
| **Profile** | AI-generated photo, doctor ID, specialization, years of experience, availability |
| **Earnings** | Doctor fees, total billing, commission figures |
| **Patients** | A table of that doctor's patients with photo, name, fees, total amount and admission status |
| **Appointments** | A slicer of appointment dates and times with status icons |
| **Feedback** | A slicer of patient feedback for the selected doctor |
| **Commission calculator** | Commission rate and patient amount inputs, with a gauge for the estimate |

---

## 🗂 Data model

The Power BI model has **21 tables**: the source tables, two what-if parameter tables, a calendar table and a measures table.

| Group | Tables |
|---|---|
| **Hospital & people** | `hospital`, `Department`, `doctor`, `staff`, `patients`, `patient_doctors` |
| **Clinical activity** | `appointment`, `patient_test`, `medical_test`, `surgery` |
| **Capacity** | `rooms`, `beds` |
| **Finance** | `Hospital_bill` |
| **Pharmacy & supply** | `medical_stock`, `medicine_patients`, `supplier` |
| **Quality** | `satisfaction_score` |
| **Modelling helpers** | `Calendar` (date table), `Estimate_commission_rate`, `Estimate_patient_amt` (what-if parameters), `_Measures` (all DAX measures) |

Design choices:
- A combined `patients` view brings patient, doctor, department, room/bed, billing and feedback fields together, so one patient or doctor selection filters every card.
- A dedicated `_Measures` table keeps all measures in one place.
- A `Calendar` table supports date-based analysis (for example day and month of medicines dispensed).

---

## 🔎 Key findings

> The dataset is small (30 patients, 30 bills), so these findings show the *method*, not real Max performance.

- **Concentration:** Delhi hospitals generate about **58%** of net revenue, and Saket alone about **25%**.
- **Revenue mix:** Surgery is about **60%** of gross billing, while medicine is under **1%**.
- **Payment mix:** Insurance covers only about **37%** of bills but about **57%** of revenue, so the high-value cases are insured.
- **Service quality:** The lowest satisfaction score (Gurugram, 3.0) rests on just two responses, so it needs more data before drawing conclusions.
- **Operational risk:** Both scheduled follow-ups for one Patparganj orthopaedic doctor fall while he is on leave.
- **Staffing gaps:** Lucknow and Mumbai have no staff records, and several hospitals have no night-shift coverage.
- **Supply chain:** Two of five suppliers supply no medicines in stock, and several medicines expire within 12 months.

---

## 🧰 Tech stack

| Area | Tools |

| BI | Power BI Desktop (bookmarks, what-if parameters, tile slicers, new card visual, gauge) |
| Language | SQL, DAX |
| Images | AI-generated portraits |

---

## 📁 Repository structure

```
Max-Healthcare-Analytics/
├── README.md
├── max_project.pbix            # Power BI dashboard
├── prepare_csv.py              # Cleans the Excel files into typed CSVs
├── data/                       # Cleaned CSV files
├── powerbi/
│   ├── measures.dax            # Reference DAX measures
│   └── max_theme.json          # Report theme
```

---

## ⚠️ Limitations

- The dataset is **small and synthetic**, so statistical conclusions are limited.
- Each hospital has only a handful of doctors, patients and bills.
- All bills are marked "Paid", so there is no receivables analysis.
- Bed status is a snapshot, with no occupancy timeline.
- Medicine charges in bills do not reconcile with pharmacy dispensing records, so they are treated as separate sources.
- Dates are from 2023, and "as of" logic uses the last date in the data, not today's date.

---

## 🚀 Future improvements

- Scale the dataset up with more doctors, patients and transactions per hospital.
- Add a **Hospital** overview page with a map and a network scorecard.
- Add row-level security so each hospital manager sees only their own data.
- Add a forecast of monthly revenue and bed occupancy.
- Build a readmission and length-of-stay analysis.
- Publish to Power BI Service with a scheduled refresh.
