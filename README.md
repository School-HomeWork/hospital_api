# README

This README would normally document whatever steps are necessary to get the
application up and running.

Things you may want to cover:

- Ruby version

- System dependencies

- Configuration

- Database creation

- Database initialization

- How to run the test suite

- Services (job queues, cache servers, search engines, etc.)

- Deployment instructions

# Hospital Appointment Management API

Rails 8 API app (SQLite) — Hospital Appointment Management System

Endpoints (base path: /api/v1)

- Specialties

  - GET /specialties
  - POST /specialties # { specialty: { name: "..." } }
  - DELETE /specialties/:id

- Doctors (create/list under specialty)

  - GET /specialties/:specialty_id/doctors
  - POST /specialties/:specialty_id/doctors # { doctor: { name: "..." } }
  - DELETE /specialties/:specialty_id/doctors/:id
  - GET /doctors/:id/available_appointments

- Appointments

  - GET /appointments
  - POST /appointments # { appointment: { doctor_id, user_id, appointment_time } }
  - DELETE /appointments/:id

- User appointments
  - GET /users/:user_id/appointments

Setup

1. bin/bundle install
2. bin/rails db:migrate
3. bin/rails db:seed
4. bin/rails server

Notes

- DB enforces unique (doctor_id, appointment_time).
- Model validation prevents overlapping appointments for same doctor.
- Seeds create 5 specialties, 2-3 doctors each, 2 users and available 9:00/14:00 slots for next 7 days.
