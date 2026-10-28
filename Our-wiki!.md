Welcome to our wiki!
# Internship Tracker – Use Case Diagram

## Overview

This use case diagram shows how different users will use our Internship Tracker system. We will have 4 main actors: 
- Students: students can manage their internship applications, update application statuses, add notes, and view their progress. 
- Career advisors: they can review student progress
- Admin: Admins can manage all the user accounts. 
- Notification service: supports deadline reminders.

## Feature List

Our Internship Tracker (Next Step) will include the following features:

- Application View and Management (#1 Priority): Students can add, view, edit, and delete internship applications, update their statuses, and add notes.

- Calendar and Reminders (#2 Priority): Students can track important dates and receive deadline reminders.

- Application Statistics (#3 Priority): Students can view their application statistics and track their progress.

- AI Assistant (#4 Priority): Students can get help with internship applications and interview preparation through an AI chatbot.

## Use Case Diagram
<img width="749" height="706" alt="wiki" src="https://github.com/user-attachments/assets/24b3fc82-c878-43f7-96db-943bd38b7809" />


## Actors

* **Student:** Manages internship applications and tracks application progress.
* **Career Advisor:** Reviews student progress and provides guidance.
* **Admin:** Manages user accounts.
* **Notification Service:** Sends deadline reminders to students.

## Use Case Descriptions

### 1. Log In

**Actor:** User

The user enters their login information including email and password to access their account.

### 2. Add Application

**Actor:** Student

The student can add an internship application by entering details such as company name, position, application date, and deadline about that application

### 3. View Applications

**Actor:** Student

The student can view their saved internship applications and checks their current statuses and any upcoming deadlines.

### 4. Update Application Status

**Actor:** Student

The student can update an application's status as they go through the hiring process, such as moving from Applied to Interviewing or Offer.

### 5. Add Notes

**Actor:** Student

The student can add their own notes to an application, such as recruiter information, interview details, or other important information.

### 6. Set Deadline Reminder

**Actors:** Student, Notification Service

The student sets a reminder for an application deadline. The notification service sends the reminder when it is due, if notifications are configured.

### 7. View Progress Summary

**Actor:** Student

The student can view a summary of their internship search, including the number of applications submitted and their current statuses.

### 8. Review Student Progress

**Actor:** Career Advisor

The career advisor can review a student's progress summary to help them understand their application progress and identify areas for improvement.

### 9. Manage User Accounts

**Actor:** Admin

The administrator manages all user accounts, including creating, deactivating, or resetting accounts. (like god)

## Relationships

**Generalization**: Student, Career Advisor, and Admin are all specialized types of a general User. Every User can Log In, so I will use the same login format once instead of three times.

**Include**: "Review Student Progress" includes "View Progress Summary." The advisor's review always reuses the same summary the student sees.

**Extend**: "Set Deadline Reminder" extends "Add Application." Setting a reminder is optional and only happens sometimes while adding an application.
