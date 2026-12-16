# GP Desktop

GP Desktop is a Windows practice-management and dispensary system for general
practice clinics in Sri Lanka. I designed and built it on my own, and it is in
daily use at two GP practices: MEDI HOME and MYHEALTH CLINIC. Each practice runs
its own licensed build.

This repository is a showcase. It holds screenshots and a description of the
software. The source code is in a private repository because the system runs in
working clinics. I can give reviewers read access on request.

All patient data in the screenshots is fictional: "Demo Medical Centre" and its
patients are made up for these pictures.

Current version: 1.6.17 (December 2026). MYHEALTH CLINIC runs its own 1.3
branch (1.3.21) with the older layout.

## Who uses it and how

A doctor and one or two reception or dispensary staff use it through the day.
The receptionist registers patients and gives them a token. The doctor sees the
patient, writes the note, prescribes and records any tests. The dispensary
issues the medicines from stock, and the bill is made from what was prescribed
and done. A clinic can run it on one PC. A clinic with several PCs makes one of
them the server, and the others connect to it over the clinic network; a change
made on one computer shows on the others by itself.

It works offline. Patient records stay on the clinic's own computers, which
matters where the internet is unreliable. The only outside connection is the
optional SMS gateway for messages to patients.

## Tech stack

- Python 3.13, PyQt6 for the user interface
- SQLAlchemy 2 with SQLite on a single PC, or a bundled PostgreSQL server for
  several PCs (encrypted connections, live updates with LISTEN/NOTIFY, and
  protection against two computers overwriting each other's changes)
- Three.js inside Qt WebEngine for the 3D foot used in the foot examination
  (bones, muscles and vessels from BodyParts3D, © DBCLS, CC BY 4.0)
- A diabetic foot ulcer image classifier (EfficientNet-B0, trained in PyTorch,
  run in the app with ONNX Runtime)
- AES-256-GCM (Python `cryptography`) for password-locked backups
- HL7 FHIR R4 export of a patient's record, with LOINC codes for vital signs
- PyInstaller and Inno Setup for the Windows installer
- pytest: about 940 tests, run on the single-PC setup and again against
  PostgreSQL

The code base is about 53,000 lines of Python, not counting tests.

## Main features

**Patients and visits**
- Patient registration with Sri Lankan NIC checks (date of birth and sex read
  from the number), the Personal Health Number with its check digit, a record
  number and a patient card with a QR code
- Find anyone from any page with Ctrl+K: a name, phone number, NIC or PHN
- Appointments with each patient's appointment history, a token queue and a
  waiting-room display for a second screen
- Reminders the doctor sets during a visit, such as "bring the FBC report in
  3 days", with a list of who came and who did not
- Medicine monitoring: the blood tests a patient's medicines need (kidney function
  and potassium, cholesterol, TSH, INR, lithium levels) and when each is due, and
  every patient with one due.
- Patient lists: everyone with a condition or on a medicine ("hypertension",
  "metformin, gliclazide"), by age, sex and last visit, with why each is on the
  list; print it, save it for Excel, or give everyone the same reminder.
- Tasks for the team: "phone the lab about Nimal's report by Friday", for one
  login or anyone, with a patient, a date and an urgent flag, counted in the
  menu and shown at sign-in

**Clinical records**
- SOAP notes with vitals, grouped investigations, known-condition ticks, note
  templates, and allergies, medical history and outside medicines at the top
- Scores worked out from the note: BMI with South Asian cut-offs, eGFR
  (CKD-EPI 2009), NEWS2, and 10-year heart risk (WHO 2019 chart for South-East
  Asia and the ACC/AHA ASCVD score)
- Clinical tools: dengue management by the Sri Lankan 2024 adult guideline,
  WHO growth charts, pregnancy dates, CURB-65, Centor, FeverPAIN, PHQ-9 and GAD-7
- Diabetes review and recall: when each check was last done and when it is due
  next, following NICE intervals, the last HbA1c and blood pressure against
  NICE targets, and a list of patients who are due
- Trend charts of blood pressure, HbA1c, fasting sugar, weight and eGFR with
  their target lines
- Vaccination records with batch number, site and the next dose due

**Diabetic foot care**
- Foot examination on a 3D foot: 10 g monofilament sites, pulses, ABI and toe
  pressures, deformity, skin and nails, and IWGDF risk grade
- Ulcers recorded on the foot with Wagner and University of Texas grades,
  SINBAD and WIfI, size, tissue painted on the 3D model and measured, and
  IWGDF/IDSA infection grade with what is infected where
- Wound care in the clinic when a patient declines hospital, dressing visits
  that take dressings from stock onto the bill, a healing chart, and optional
  photo analysis by the ulcer classifier (decision support only)
- Wound sites chosen on a front and back body map, in the patient's own left
  and right

**Prescribing and dispensary**
- Prescriptions with allergy checks by drug class and Sri Lankan brand names
  (also for an allergy the patient can't name; anaphylaxis shown first),
  drug interaction warnings, and checks against the patient's conditions, age,
  kidney function and recent dengue
- The usual maximum dose for 46 common medicines (BNF, MHRA), by weight for a
  child, checked on every prescription and bill
- How to take each medicine printed in Sinhala or Tamil
- A dose calculator for syrups and part tablets
- Dispensary stock with reorder levels and expiry dates
- Supplier purchases, part payments and payment due dates

**Billing, reports and admin**
- Bills in LKR built from the visit, payments and part payments
- Daily and monthly reports, with Excel export
- Medical certificates worded to SLMC guidance
- Staff logins where the doctor ticks every page and action each person may
  use, with ready-made sets (Receptionist, Nurse, Dispenser, Lab assistant,
  Cashier)
- A security page for the doctor: sign-ins, wrong passwords, records opened,
  prints, exports and deletions per login, with what looks unusual first
- An audit log of who viewed or changed a record and what it said before,
  screen lock, automatic backups and selective restore
- SMS reminders through local gateways and ready-made WhatsApp messages
- Look and feel per computer: 25 bundled fonts (with Sinhala and Tamil),
  sizes, colours, contrast, date format, a narrow menu and a dark mode
- Lists you can arrange: drag columns wider or into another order, hide or
  reset them, remembered on each computer

## Screenshots

### Dashboard and patients

| Dashboard | Needs attention today |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) | ![Needs attention](screenshots/02-needs-attention.png) |

| Patient list | Registering a patient |
|---|---|
| ![Patients](screenshots/03-patients.png) | ![Register patient](screenshots/04-register-patient.png) |

| Find anyone (Ctrl+K) | Appointment history |
|---|---|
| ![Find](screenshots/05-visit-choices.png) | ![Appointment history](screenshots/26-appointment-history.png) |

### A visit

| SOAP note | Prescribing checks |
|---|---|
| ![SOAP note](screenshots/06-soap-note.png) | ![Prescribing checks](screenshots/07-soap-note-results-and-risk.png) |

| New prescription with the dose calculator | Bill made from the visit |
|---|---|
| ![Prescription](screenshots/08-prescription.png) | ![Invoice](screenshots/09-invoice.png) |

| Medical records | Prescription in Sinhala |
|---|---|
| ![Medical records](screenshots/10-medical-records.png) | ![Prescription in Sinhala](screenshots/31-print-prescription-sinhala.png) |

### Diabetic foot examination

| Foot examination with an ulcer | Bones, muscles and blood vessels |
|---|---|
| ![Foot examination](screenshots/11-foot-examination.png) | ![Bones and vessels](screenshots/12-foot-bones-and-vessels.png) |

| A wound painted on the skin | Wound care and healing |
|---|---|
| ![Painted wound](screenshots/27-foot-painted-wound.png) | ![Wound care](screenshots/13-foot-ulcer-details.png) |

![Dressing visit](screenshots/28-dressing-visit.png)

### Long-term care

| Vaccinations | Diabetes review |
|---|---|
| ![Vaccinations](screenshots/14-vaccinations.png) | ![Diabetes review](screenshots/15-diabetes-review.png) |

| Dengue tool | Patient history |
|---|---|
| ![Dengue tool](screenshots/16-clinical-tools-dengue.png) | ![Patient history](screenshots/17-patient-history.png) |

### Laboratory, reminders and dispensary

| Laboratory | Reminders |
|---|---|
| ![Laboratory](screenshots/18-laboratory.png) | ![Reminders](screenshots/19-reminders.png) |

| Dispensary stock | Supplier purchases |
|---|---|
| ![Inventory](screenshots/20-inventory.png) | ![Supplier purchases](screenshots/21-supplier-purchases.png) |

![Reports](screenshots/22-reports.png)

### Staff, security and look

| What each staff login can do | The doctor's security page |
|---|---|
| ![Staff permissions](screenshots/23-staff-permissions.png) | ![Security page](screenshots/24-security-page.png) |

| Dark mode | Look and feel per computer |
|---|---|
| ![Dark mode](screenshots/25-dark-mode.png) | ![Look and feel](screenshots/30-look-and-feel.png) |

![Patient card with a QR code](screenshots/29-patient-card.png)

### Tasks for the team

![Tasks](screenshots/32-tasks.png)

### Patient lists by condition or medicine

![Patient lists](screenshots/33-patient-lists.png)

### Medicine monitoring

![Medicine monitoring](screenshots/34-medicine-monitoring.png)

### Safer prescribing

| Dose check | Allergy by group, with anaphylaxis |
|---|---|
| ![Dose check](screenshots/38-dose-check.png) | ![Allergy groups](screenshots/37-allergy-groups.png) |

### Trends and the body map

| Trends | Body map |
|---|---|
| ![Trends](screenshots/35-trends.png) | ![Body map](screenshots/36-body-map.png) |

### How it fits together

![How GP Desktop fits together](screenshots/39-how-it-fits.svg)

### The MYHEALTH CLINIC build (1.3.21)

MYHEALTH CLINIC uses its own branch of GP Desktop. It has the same records,
prescribing, dispensary and billing as the main version, but keeps the 1.3
layout with the dark sidebar. New fixes are brought across to this branch by
hand and tested on their own. The same fictional practice is shown below.

| Dashboard | Medical records |
|---|---|
| ![MYHEALTH dashboard](screenshots/myhealth/m01-dashboard.png) | ![MYHEALTH medical records](screenshots/myhealth/m02-medical-records.png) |

| SOAP note | Referral |
|---|---|
| ![MYHEALTH SOAP note](screenshots/myhealth/m03-soap-note.png) | ![MYHEALTH referral](screenshots/myhealth/m04-referral.png) |

| Patient history | Dispensary stock |
|---|---|
| ![MYHEALTH patient history](screenshots/myhealth/m05-patient-history.png) | ![MYHEALTH inventory](screenshots/myhealth/m06-inventory.png) |

| Billing | Staff permissions |
|---|---|
| ![MYHEALTH billing](screenshots/myhealth/m07-billing.png) | ![MYHEALTH staff permissions](screenshots/myhealth/m08-staff-permissions.png) |

## Standards followed

- Sri Lanka Medical Council guidance for medical certificates
- Ministry of Health National Digital Health Guidelines and Standards (NDHGS 2.0)
  for the audit log
- Personal Data Protection Act No. 9 of 2022 (as amended in 2025): privacy
  notice, patient data export and erasure on request
- NICE, IWGDF and RCP guidance for the clinical scores and checks, with the
  risks of each one recorded in a clinical hazard log

## Author

M.S.M. Sajidh, BSc (Hons) Software Engineering
GitHub: [AgentS10](https://github.com/AgentS10)
