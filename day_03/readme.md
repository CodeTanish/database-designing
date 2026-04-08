# Clinic Management System

## Overview

This repository contains the database design for a clinic management system, defined using DBML in `clinic.dbml`.

For demo of the ERD you can visit to https://dbdiagram.io/d/69d4d0fb0f7c9ef2c09736ae

The schema models the clinic workflow for patients, doctors, hospitals, appointments, diagnostics, prescriptions, medical records, payments, and history tracking.

The ER diagram can be generated from `clinic.dbml` using any DBML-compatible tool. The diagram represents the following major entities and relationships:

- `users`
- `patient`
- `docker`
- `hospital`
- `appointment`
- `medical_record`
- `diagnostics` / `diagnostics_history`
- `prescription` / `prescription_history`
- `payment` / `payment_history`

### Diagram notes

The ER diagram shows a central `users` table for authentication and role management. Patients and doctors are connected to `users` by foreign keys. Appointment, diagnostics, prescription, and payment tables reference patient and doctor records to maintain the clinical workflow.

---

## Table-by-Table Explanation

### `users`

The `users` table stores authentication and profile data for both patients and doctors.

Columns:

- `users_id serial [pk]` — Primary key for every user record.
- `username varchar` — Username used for login or display.
- `email varchar` — User email address.
- `phone varchar` — Contact number.
- `role user_role [default: `patient`]` — Role assigned to the user. Uses the `user_role` enum.
- `password varchar` — Password hash or password text for authentication.
- `token varchar` — Token for session, reset, or authentication purposes.
- `create_at timestamp [default: `now()`]` — Creation timestamp.
- `update_at timestamp [default: `now()`]` — Last update timestamp.

Relationships:

- `patient.user_id` references `users.users_id`.
- `docker.user_id` references `users.users_id`.

This table is the root of the access control model. Every patient or doctor is also a user.

### `user_role` enum

Defines valid user roles:

- `patient`
- `docter`

> Note: The role value is spelled `docter` in the current schema. If this is unintended, it should be corrected to `doctor`.

---

### `patient`

The `patient` table stores patient-specific profile data.

Columns:

- `patient_id serial [pk]` — Primary key for the patient.
- `user_id int [ref: <> users.users_id]` — Foreign key to the base user record.
- `name varchar` — Full patient name.
- `address varchar` — Patient address.
- `blood_group varchar` — Patient blood group.
- `phone varchar` — Patient phone number.
- `create_at timestamp [default: `now()`]` — Record creation timestamp.
- `update_at timestamp [default: `now()`]` — Last update timestamp.

Relationship:

- Each `patient` record is linked to exactly one `users` record.

This table separates patient profile data from authentication data stored in `users`.

---

### `docker`

The `docker` table stores doctor-related profile data.

Columns:

- `docker_id serial [pk]` — Primary key for the doctor profile.
- `user_id int [ref: <> users.users_id]` — Foreign key to the user account.
- `name varchar` — Doctor name.
- `address varchar` — Clinic or home address.
- `phone varchar` — Contact number.
- `isSpecialist bool [default: `false`]` — Indicator if the doctor is a specialist.
- `speciality varchar [default: `null`]` — Doctor speciality when `isSpecialist` is true.
- `create_at timestamp [default: `now()`]` — Creation timestamp.
- `update_at timestamp [default: `now()`]` — Last update timestamp.

Checks:

- `isSpecialist = true` with name `speciality = value` — ensures specialist doctors include a speciality value.

Relationship:

- Each `docker` record is linked to exactly one `users` record.

This table stores doctor details separately from generic user credential data.

---

### `hospital`

The `hospital` table stores hospital details and links a hospital to a specific doctor.

Columns:

- `hospital_id serial [pk]` — Primary key for the hospital.
- `docker_id int [ref: <> docker.docker_id]` — Foreign key to the doctor who owns or is associated with this hospital.
- `name varchar` — Hospital name.
- `address varchar` — Hospital address.
- `phone varchar` — Hospital contact number.
- `department_list varchar` — Comma-separated list of departments or services.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Relationship:

- Each hospital is associated with a doctor via `docker_id`.

This table models hospitals or clinics where doctor services are delivered.

---

### `prescription`

The `prescription` table stores active prescription records.

Columns:

- `prescription_id serial [pk]` — Primary key.
- `patient_id int [ref: - patient.patient_id]` — Foreign key to the patient.
- `docker_id int` — Doctor who issued the prescription.
- `prescription_detail text` — Prescription text or instructions.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Relationship:

- Links a prescription to a patient.

This table is used for current prescriptions issued to patients.

---

### `prescription_history`

The `prescription_history` table tracks historical prescription records.

Columns:

- `prescription_history_id serial [pk]` — Primary key.
- `prescription_id int [ref: > patient.patient_id]` — Intended reference to the original prescription, but the current schema uses an incorrect reference target.
- `patient_id int` — Patient identifier.
- `docker_id int` — Doctor identifier.
- `prescription_detail text` — Recorded historical prescription details.

Notes:

- The current foreign key reference is incorrect: it references `patient.patient_id` instead of `prescription.prescription_id`. This should be fixed to make the history table properly reference its parent prescription.

This table is intended to preserve a history of prescription changes or completed prescriptions.

---

### `diagnostics`

The `diagnostics` table stores diagnostic reports and results.

Columns:

- `diagnostics_id serial [pk]` — Primary key.
- `patient_id int [ref: - patient.patient_id]` — Foreign key to the patient.
- `docker_id int` — Doctor who performed or ordered the diagnostic.
- `report_id int` — Report identifier.
- `diagnostics_detail text` — Diagnostic result details.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Relationship:

- Each diagnostic report is linked to a patient.

This table stores diagnostic reports for patients.

---

### `diagnostics_history`

The `diagnostics_history` table stores historical versions of diagnostic reports.

Columns:

- `diagnostics_history_id serial [pk]` — Primary key.
- `diagnostics_id int [ref: > patient.patient_id]` — Intended foreign key to the original diagnostics record, but currently misreferenced.
- `patient_id int` — Patient identifier.
- `docker_id int` — Doctor identifier.
- `diagnostics_detail text` — Historical diagnostic details.
- `report_id int` — Report identifier.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Notes:

- Like `prescription_history`, this table should reference `diagnostics.diagnostics_id` instead of `patient.patient_id`.

This table is meant to preserve past diagnostic entries.

---

### `appointment`

The `appointment` table stores appointment bookings and visit metadata.

Columns:

- `appointment_id serial [pk]` — Primary key.
- `patient_id int [ref: - patient.patient_id]` — Patient booking the appointment.
- `docker_id int` — Doctor assigned to the appointment.
- `appointment_mode appointment_mode [default: `offline`]` — Mode of appointment: online or offline.
- `number_of_patient_visit int [default: `0`]` — Count of patient visits.
- `appointment_detail text` — Appointment notes or details.
- `appointment_date date` — Appointment date.
- `appointment_time time` — Appointment time.
- `medical_record_id int` — Link to a medical record.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Checks:

- `if (appointment_mode = offine)` with name `number_of_patient_visit += 1` — intended rule to increase visit count when the appointment is offline, but the enum value is misspelled as `offine`.

Relationship:

- Each appointment refers to a patient and a doctor.

This table models appointment scheduling and visit tracking.

---

### `appointment_mode` enum

Defines appointment delivery modes:

- `offline`
- `online`

> Note: A reference to `offine` appears in the appointment check, which is a typo and should be corrected to `offline`.

---

### `appointment_history`

The `appointment_history` table stores appointment state history.

Columns:

- `appointment_history_id serial [pk]` — Primary key.
- `appointment_id serial [pk, ref: > patient.patient_id]` — Incorrectly defined as a second primary key and references `patient.patient_id` instead of `appointment.appointment_id`.
- `patient_id int`
- `docker_id int`
- `appointment_mode appointment_mode [default: `offline`]`
- `number_of_patient_visit int [default: `0`]`
- `appointment_detail text`
- `appointment_date date`
- `appointment_time time`
- `medical_record_id int`
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Checks:

- `if (appointment_mode = offine)` [name: 'number_of_patient_visit += 1'] — repeated typo in the history table.

Notes:

- The history table should use `appointment_id int [ref: <> appointment.appointment_id]` and not declare `appointment_id` as `serial [pk]` a second time.

This table is intended to preserve appointment snapshots over time.

---

### `medical_record`

The `medical_record` table stores the patient medical record summary.

Columns:

- `medical_record_id serial [pk]` — Primary key.
- `patient_id int [ref: <> patient.patient_id]` — Patient identifier.
- `docker_id int` — Doctor identifier.
- `prescription_id int` — Prescription identifier.
- `diagnostics_id int` — Diagnostics identifier.
- `report_id int` — Report identifier.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Relationship:

- This table is linked to patients and stores pointers to prescription, diagnostics, and report records.

This is a summary or aggregation table for a patient medical history record.

---

### `payment`

The `payment` table stores payments made by patients.

Columns:

- `payment_id serial [pk]` — Primary key.
- `patient_id int [ref: - patient.patient_id]` — Patient making the payment.
- `appointment_id int` — Appointment associated with payment.
- `amount int` — Payment amount.
- `payment_mode payment_mode [default: `cash`]` — Payment method.
- `payment_status payment_status [default: `failed`]` — Status of the payment.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

This table models billing status and payment tracking for appointments.

---

### `payment_mode` enum

Defines allowed payment methods:

- `cash`
- `online`
- `bank_transfer`

---

### `payment_status` enum

Defines payment outcome status:

- `success`
- `failed`

---

### `payment_history`

The `payment_history` table stores historical payment snapshots.

Columns:

- `payment_history_id serial [pk]` — Primary key.
- `payment_id int [ref: > patient.patient_id]` — Mistaken foreign key. It should reference `payment.payment_id`.
- `amount int` — Recorded payment amount.
- `payment_mode payment_mode` — Payment method used.
- `payment_status payment_status [default: `success`]` — Status of the past payment.
- `create_at timestamp [default: `now()`]`
- `update_at timestamp [default: `now()`]`

Notes:

- The history table should be corrected to link to `payment.payment_id`.

This table keeps completed payment records for auditing and reconciliation.

---

## Relationships Summary

- `users` is the root table for authentication and role information.
- `patient.user_id -> users.users_id`
- `docker.user_id -> users.users_id`
- `hospital.docker_id -> docker.docker_id`
- `prescription.patient_id -> patient.patient_id`
- `diagnostics.patient_id -> patient.patient_id`
- `appointment.patient_id -> patient.patient_id`
- `medical_record.patient_id -> patient.patient_id`
- `payment.patient_id -> patient.patient_id`

History tables are designed to retain past versions of data but currently contain incorrect foreign key references that should be updated.

## Schema Notes and Improvements

This DBML design includes the following issues that may need correction:

- `user_role` enum uses `docter` instead of `doctor`.
- `appointment` and `appointment_history` use `offine` in the check condition instead of `offline`.
- Several history tables reference `patient.patient_id` incorrectly instead of their parent table's primary key.
- `appointment_history.appointment_id` is declared with `serial [pk]` and also a foreign key, which is inconsistent.

Correcting these issues will improve referential integrity and make the ER diagram reflect the model accurately.

## How to view the ER diagram

1. Open `day_03/clinic.dbml` in a DBML editor or use an online DBML renderer.
2. Generate the diagram from the DBML file.
3. Verify the relationships shown between `users`, `patient`, `docker`, `hospital`, `appointment`, `medical_record`, `diagnostics`, `prescription`, and `payment`.

## Purpose and Usage

This schema is suitable for a clinic management system where:

- Patients and doctors are both users.
- Doctors can be flagged as specialists with a speciality.
- Hospitals are associated to doctors.
- Appointments connect patients and doctors with mode, date, and details.
- Diagnostics and prescriptions are recorded for patients.
- Medical records aggregate patient treatment data.
- Payments are tracked and payment history is stored for auditing.

---

## File contents

- `clinic.dbml` — Database schema definition.
- `readme.md` — This detailed documentation.

If you want, I can also update `clinic.dbml` to fix the schema issues and make the ER diagram consistent.