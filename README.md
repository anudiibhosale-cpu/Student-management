#Project Name: Hospital Management System

##Introduction:

The Hospital Management System is a web-based application used to manage hospital activities. Patients can register, book appointments, view prescriptions and check bills. Doctors can manage patient records and give prescriptions. Admin can manage doctors and hospital details.

##Stakeholders

 Patient
 
 Admin
 
 Doctor
 
 Receptionist
 
 Development Team
 
 System Tester

##User Story Creation

|ID|	User Story|
|US-1|	As a patient, I want to register so that I can create my account.|

|US-2|	As a patient, I want to book an appointment so that I can meet a doctor.|

|US-3|	As a patient, I want to view doctors so that I can choose a doctor.|

|US-4|	As a doctor, I want to view patient records so that I can treat patients.|

|US-5|	As an admin, I want to add, edit and delete doctor details so that I can manage doctors.|

|US-6|	As a doctor, I want to add prescriptions so that patients can view medicines.|

|US-7|	As a receptionist, I want to generate bills so that patients can pay fees.|

|US-8|	As a patient, I want to cancel appointments so that I can manage my visits.|

##Acceptance Criteria 

US-1: Patient Registration

Given: Patient is on the registration page.

When: Patient enters valid details.

Then: The system creates a patient account.

US-2: Appointment Booking

 Given: Patient is logged in.
 
 When: Patient selects a doctor.
 
 Then: The system books the appointment.

US-3: View Doctors

Given: Patient is on the booking page.

When: Patient selects a department.

Then: The system displays doctors.

US-4: View Patient Records

Given: Doctor is logged in.

When: Doctor selects a patient.

Then: The system displays patient records.

US-5: Manage Doctor Details

Given: Admin is logged in.

When: Admin adds or edits doctor details.

Then: The system saves doctor details.

US-6: Add Prescription

Given: Doctor selects a patient.

When: Doctor adds medicine details.

Then: The system saves the prescription.

US-7: Generate Bill

Given: Receptionist is logged in.

When: Receptionist enters charges.

Then: The system generates the bill.

US-8: Cancel Appointment

Given: Patient has booked an appointment.

When: Patient clicks the cancel button.

Then: The system cancels the appointment.

##Definition of Ready

Description is clear.

acceptance criteria are ready.

Story is estimated.

Dependencies are identified.

Story is prioritized.

##Definition of Done 

Coding is completed.

Code is reviewed.

Unit testing is completed.

Quality testing is passed.

Documentation is updated.

Feature is deployed to staging.
