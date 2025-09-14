# Clinic Booking System Database Schema

This project provides a **MySQL relational database schema** for a **Clinic Booking System**. The schema models patients, doctors, appointments, services, payments, and related entities.

---

## 📌 How to Use

### 1. Requirements
- MySQL Server (8.0+ recommended)
- MySQL Workbench, phpMyAdmin, or MySQL CLI

### 2. Importing the Schema
1. Save the provided file as `clinic_db_schema.sql`.
2. Open your MySQL client.
3. Run the script with:
   ```bash
   mysql -u your_username -p < clinic_db_schema.sql

## 3. USE clinic_db;
SHOW TABLES;

## 4. INSERT INTO users (email, password_hash, first_name, last_name, role)
VALUES ('john.doe@example.com', 'hashedpassword123', 'John', 'Doe', 'patient');

INSERT INTO patients (patient_id, date_of_birth, gender)
VALUES (1, '1990-05-10', 'male');

## 5. SELECT * FROM vw_upcoming_appointments;

SELECT d.doctor_id, u.first_name, u.last_name, s.name AS specialty
FROM doctors d
JOIN users u ON d.doctor_id = u.user_id
JOIN doctor_specialties ds ON d.doctor_id = ds.doctor_id
JOIN specialties s ON ds.specialty_id = s.specialty_id;

