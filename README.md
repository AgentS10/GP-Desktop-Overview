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

Current version: 2.1.1 (December 2026). MYHEALTH CLINIC has a version of its
own (1.4) with the older layout.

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
  (bones, muscles and vessels from BodyParts3D, © DBCLS, CC BY 4.0), the 3D body
  diagrams (from the Blender Studio Human Base Meshes, CC0) and the teeth
- A diabetic foot ulcer image classifier (EfficientNet-B0, trained in PyTorch,
  run in the app with ONNX Runtime)
- AES-256-GCM (Python `cryptography`) for password-locked backups, Ed25519 for
  licences that work offline, and X25519 for a doctor's request for help with a
  forgotten password
- HL7 FHIR R4 export of a patient's record, with LOINC codes for vital signs
- PyInstaller and Inno Setup for the Windows installer
- pytest: about 1,450 tests, run on the single-PC setup and again against
  PostgreSQL

The code base is about 69,000 lines of Python, not counting tests.

## Main features

**Patients and visits**
- Patient registration with Sri Lankan NIC checks (date of birth and sex read
  from the number), the Personal Health Number with its check digit, a record
  number and a patient card with a QR code
- The patient at a glance when a visit is opened: allergies, conditions, the
  medicines they take now, last readings, results nobody has looked at, checks
  due and what is owed, each login only the lines of its own pages
- Somebody who may be registered already is pointed out, and two records of one
  person can be joined
- Find anyone from any page with Ctrl+K: a name, phone number, NIC or PHN
- Appointments with each patient's appointment history, closed days (Poya,
  holidays) and a warning when somebody is booked twice on a day or a time is
  taken; a token queue with the urgent ones first, and a waiting-room screen
  that shows who is in now and who is next, by first name and initial or by
  number only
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
- Findings marked on 17 pictures of the body in 3D (chest, abdomen, eyes, ears,
  throat, teeth, lymph nodes, joints, bones, hands and more), with the arms
  raised so that nothing is hidden, a pain assessment with the warning signs to
  ask about, and joint movement against the usual values by age and sex; saved,
  printed and compared with the last visit
- All the teeth in 3D and on a chart by their FDI numbers, milk teeth too: open
  one tooth large, mark the side that is decayed, broken or filled, and it shows
  on the whole mouth and in the referral to the dentist
- Every reading and laboratory test over time: one line for each test, the usual
  range beside it, and a curve of the one you click
- Results to look at: a result waits until the doctor says what was done about
  it; a blood count is typed value by value, each against its own range
- Letters filled in from the record, consents and refusals signed on the screen,
  and the notification form for diseases that have to be reported
- A note being written is kept as a draft, so a power cut loses nothing
- Scores worked out from the note: BMI with South Asian cut-offs, eGFR
  (CKD-EPI 2009), NEWS2, and 10-year heart risk (WHO 2019 chart for South-East
  Asia and the ACC/AHA ASCVD score)
- Clinical tools: dengue management by the Sri Lankan 2024 adult guideline,
  WHO growth charts, pregnancy dates, CURB-65, Centor, FeverPAIN, PHQ-9 and GAD-7
- Diabetes review and recall: when each check was last done and when it is due
  next, following NICE intervals, the last HbA1c and blood pressure against
  NICE targets, and a list of patients who are due
- Trend charts of blood pressure, HbA1c, fasting sugar, weight and eGFR with
  their target lines, and the whole history printed in the parts one chooses
- Vaccination records with batch number, site and the next dose due

**Diabetic foot and wounds**
- A page of its own that opens with every open wound of the clinic: how large,
  whether it gets smaller, and who is late for a dressing
- Foot examination on a 3D foot: 10 g monofilament sites, pulses, ABI and toe
  pressures, deformity, skin and nails, and IWGDF risk grade
- Ulcers recorded on the foot with Wagner and University of Texas grades,
  SINBAD and WIfI, size, tissue painted on the 3D model and measured, and
  IWGDF/IDSA infection grade with what is infected where
- Wound care in the clinic when a patient declines hospital, one window for a
  wound visit (photo, size, dressings from stock onto the bill, when to come
  again), a healing chart, and optional photo analysis by the ulcer classifier
  (decision support only)
- The doctor's own word stands beside the classifier's and is what counts;
  GP Desktop shows how often the classifier was right. It never changes by itself:
  photos of patients who agreed can be saved without names to train a better
  version, which is tested first on people it hasn't seen
- Wound sites chosen on a real body to turn (man, woman or child) with 103 named
  places, in the patient's own left and right

**Prescribing and dispensary**
- Prescriptions with allergy checks by drug class and Sri Lankan brand names
  (also for an allergy the patient can't name; anaphylaxis shown first),
  drug interaction warnings, and checks against the patient's conditions, age,
  kidney function and recent dengue
- The usual maximum dose for 46 common medicines (BNF, MHRA), by weight for a
  child, checked on every prescription and bill
- How to take each medicine printed in Sinhala or Tamil
- A dose calculator for syrups and part tablets
- Checks against what the patient takes now, for as long as each supply lasts;
  a medicine or a dose that can't be checked says so
- Dispensary stock with reorder levels and expiry dates, and a stock card: every
  change of a count with why, who and what was left
- Supplier purchases, part payments and payment due dates

**Billing, reports and admin**
- Bills in LKR built from the visit, payments and part payments
- The money of the day: every payment by how it was paid, expenses, and the
  count of the drawer
- Daily and monthly reports with charts, and Excel export
- Medical certificates worded to SLMC guidance
- Staff logins where the doctor ticks every page and action each person may
  use, with ready-made sets (Receptionist, Nurse, Dispenser, Lab assistant,
  Cashier)
- A security page for the doctor: sign-ins, wrong passwords, records opened,
  prints, exports and deletions per login, with what looks unusual first
- A doctor who forgets the password gets back in with a recovery code kept on
  paper, or with an answer from support: the request made at the clinic's own
  computer can only be read by the supplier's tool, and is answered after a call
  back
- An audit log of who viewed or changed a record and what it said before,
  screen lock, automatic backups locked with a password, and selective restore
- SMS reminders through local gateways and ready-made WhatsApp messages
- Look and feel per computer: 25 bundled fonts (with Sinhala and Tamil),
  sizes, colours, contrast, date format, a narrow menu and a dark mode
- Lists you can arrange: drag columns wider or into another order, hide or
  reset them, remembered on each computer
- A user guide of more than 90 pages with numbered pictures, contents, index and
  bookmarks, made by a script from the same screenshots as this page

## How it works

![A visit, from the front desk to the bill and after](diagrams/a-visit.svg)

More diagrams: [what is checked when prescribing](diagrams/prescribing-checks.svg),
[a lab result until somebody acted on it](diagrams/lab-result.svg),
[a wound from its first visit to its discharge](diagrams/wound-care.svg),
[the money of a day](diagrams/money.svg), [the stock card](diagrams/stock-card.svg),
[one computer or several](diagrams/computers.svg), [backups](diagrams/backups.svg),
[requests about data](diagrams/data-requests.svg) and
[how it all fits together](diagrams/how-gp-desktop-fits.svg).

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

| The same patient twice on one day, or a time that is taken: the form says so first |
|---|
| ![Booked twice](screenshots/50-booked-twice.png) |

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

### Opening a visit, and the body in 3D

![The patient at a glance](screenshots/40-visit-at-a-glance.png)

| Findings on the chest | Where it hurts, how much, where it goes to |
|---|---|
| ![Chest](screenshots/41-chest-findings.png) | ![Pain](screenshots/42-pain-on-the-body.png) |

| Seventeen pictures and the tools that fit the patient | Joint movement |
|---|---|
| ![Body diagrams](screenshots/43-body-diagrams.png) | ![Joint movement](screenshots/44-joint-movement.png) |

| A letter that filled itself in | Consent signed on the screen |
|---|---|
| ![Letter](screenshots/45-letter.png) | ![Consent](screenshots/46-consent.png) |

| Teeth: all of them in 3D | One tooth, large, with its sides |
|---|---|
| ![Teeth](screenshots/51-teeth.png) | ![One tooth](screenshots/52-one-tooth.png) |

### Diabetic foot and wounds

![Every open wound, and who is late](screenshots/53-open-wounds.png)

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

| Results to look at | The money of the day |
|---|---|
| ![Results to look at](screenshots/47-results-to-look-at.png) | ![Money of the day](screenshots/48-money-of-the-day.png) |

| The stock card | Reports |
|---|---|
| ![Stock card](screenshots/49-stock-card.png) | ![Reports](screenshots/22-reports.png) |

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

### Results over time, and the body map for wounds

| Every test over time | Body map |
|---|---|
| ![Every test over time](screenshots/54-results-over-time.png) | ![Body map](screenshots/36-body-map.png) |

![Trends](screenshots/35-trends.png)

### If the doctor forgets the password

| The recovery code, shown once and kept on paper | Forgot your password? |
|---|---|
| ![Recovery code](screenshots/55-recovery-code.png) | ![Forgot your password?](screenshots/56-forgot-password.png) |

### How it fits together

![How GP Desktop fits together](diagrams/how-gp-desktop-fits.svg)

### The MYHEALTH CLINIC build (1.4)

MYHEALTH CLINIC uses its own branch of GP Desktop. It has the same records,
prescribing, dispensary and billing as the main version, but keeps the older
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
  notice, a register of requests about data, a copy the patient can read, data
  export and erasure on request
- NICE, IWGDF and RCP guidance for the clinical scores and checks, with the
  risks of each one recorded in a clinical hazard log

## Author

M.S.M. Sajidh, BSc (Hons) Software Engineering
GitHub: [AgentS10](https://github.com/AgentS10)
