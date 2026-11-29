# GP Desktop

GP Desktop is a Windows practice-management and dispensary system for general
practice clinics in Sri Lanka. I designed and built it on my own, and it is in
daily use at two GP practices: MEDI HOME and MYHEALTH CLINIC. Each practice runs
its own licensed build.

This repository is a showcase. It holds screenshots and a description of the
software. The source code is in a private repository because the system runs in
working clinics. I can give reviewers read access on request.

All patient data in the screenshots is fictional. The patient "Demo Sample
Patient" was entered for these screenshots, and the other names come from a
generated test data set.

Current version: 1.6.3 (November 2026). MYHEALTH CLINIC runs its own 1.3
branch with the older layout.

## Who uses it and how

A doctor and one or two reception or dispensary staff use it through the day.
The receptionist registers patients and gives them a token. The doctor sees the
patient, writes the note, prescribes and records any tests. The dispensary
issues the medicines from stock, and the bill is made from what was prescribed
and done. A clinic can run it on one PC. A clinic with several PCs makes one of
them the server, and the others connect to it over the clinic network.

It works offline. Patient records stay on the clinic's own computers, which
matters where the internet is unreliable. The only outside connection is the
optional SMS gateway for messages to patients.

## Tech stack

- Python 3.13, PyQt6 for the user interface
- SQLAlchemy 2 with SQLite on a single PC, or a bundled PostgreSQL server for
  several PCs
- Three.js inside Qt WebEngine for the 3D foot used in the foot examination
  (bones, muscles and vessels from BodyParts3D, © DBCLS, CC BY 4.0)
- A diabetic foot ulcer image classifier (EfficientNet-B0, trained in PyTorch,
  run in the app with ONNX Runtime)
- AES-256-GCM (Python `cryptography`) for password-locked backups
- HL7 FHIR R4 export of a patient's details and vital signs, with LOINC codes
- PyInstaller and Inno Setup for the Windows installer
- pytest: 768 tests on the single-PC setup and 774 against PostgreSQL

The code base is about 45,000 lines of Python, not counting tests.

## Main features

**Patients and visits**
- Patient registration with Sri Lankan NIC checks (date of birth and sex read
  from the number) and the Personal Health Number with its check digit
- Appointments, a token queue and a waiting-room display for a second screen
- Reminders the doctor sets during a visit, such as "bring the FBC report in
  3 days", with a list of who came and who did not

**Clinical records**
- SOAP notes with vitals, grouped investigations and allergies shown at the top
- Scores worked out from the note: BMI with South Asian cut-offs, eGFR
  (CKD-EPI 2009), NEWS2, and 10-year heart risk (WHO 2019 chart for South-East
  Asia and the ACC/AHA ASCVD score)
- Clinical tools: dengue management by the Sri Lankan 2024 adult guideline,
  WHO growth charts, pregnancy dates, CURB-65, Centor, FeverPAIN, PHQ-9 and GAD-7
- Diabetes review and recall: when each check was last done and when it is due
  next, following NICE intervals, and a list of patients who are due
- Vaccination records with batch number, site and the next dose due

**Diabetic foot care**
- Foot examination on a 3D foot: 10 g monofilament sites, pulses, ABI and toe
  pressures, deformity, skin and nails, and IWGDF risk grade
- Ulcers recorded on the foot with Wagner and University of Texas grades,
  size, tissue painted on the 3D model, and IWGDF/IDSA infection grade
- Wound care visits with dressings and offloading, a healing chart, and
  optional photo analysis by the ulcer classifier (decision support only)

**Prescribing and dispensary**
- Prescriptions with allergy checks by drug class and drug interaction warnings
- A dose calculator for syrups and part tablets
- Dispensary stock with reorder levels and expiry dates
- Supplier purchases, part payments and payment due dates

**Billing, reports and admin**
- Bills in LKR built from the visit, payments and part payments
- Daily and monthly reports, with Excel export
- Medical certificates worded to SLMC guidance
- Staff logins with roles, an audit log of who viewed or changed a record,
  screen lock, automatic backups and selective restore
- SMS reminders through local gateways and ready-made WhatsApp messages

## Screenshots

### Dashboard and patients

| Dashboard | Needs attention today |
|---|---|
| ![Dashboard](screenshots/01-dashboard.png) | ![Needs attention](screenshots/02-needs-attention.png) |

| Patient list | Registering a patient |
|---|---|
| ![Patients](screenshots/03-patients.png) | ![Register patient](screenshots/04-register-patient.png) |

### A visit

| Choices for the visit | SOAP note |
|---|---|
| ![Visit choices](screenshots/05-visit-choices.png) | ![SOAP note](screenshots/06-soap-note.png) |

| Results, eGFR and heart risk | Prescription |
|---|---|
| ![Results and risk](screenshots/07-soap-note-results-and-risk.png) | ![Prescription](screenshots/08-prescription.png) |

| Bill made from the visit | Medical records |
|---|---|
| ![Invoice](screenshots/09-invoice.png) | ![Medical records](screenshots/10-medical-records.png) |

### Diabetic foot examination

| Foot examination with an ulcer | Bones and blood vessels |
|---|---|
| ![Foot examination](screenshots/11-foot-examination.png) | ![Bones and vessels](screenshots/12-foot-bones-and-vessels.png) |

![Ulcer details](screenshots/13-foot-ulcer-details.png)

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

![Monthly report](screenshots/22-reports.png)

### The MYHEALTH CLINIC build (1.3.7)

MYHEALTH CLINIC uses its own branch of GP Desktop. It has the same records,
prescribing, dispensary and billing as the main version, but keeps the 1.3
layout with the dark sidebar. New fixes are brought across
to this branch by hand and tested on their own. The same fictional demo patient
is shown below.

| Dashboard | Medical records |
|---|---|
| ![MYHEALTH dashboard](screenshots/myhealth/m01-dashboard.png) | ![MYHEALTH medical records](screenshots/myhealth/m02-medical-records.png) |

| SOAP note | Referral letter |
|---|---|
| ![MYHEALTH SOAP note](screenshots/myhealth/m03-soap-note.png) | ![MYHEALTH referral](screenshots/myhealth/m04-referral.png) |

| Patient history | Dispensary stock |
|---|---|
| ![MYHEALTH patient history](screenshots/myhealth/m05-patient-history.png) | ![MYHEALTH inventory](screenshots/myhealth/m06-inventory.png) |

![MYHEALTH billing](screenshots/myhealth/m07-billing.png)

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
