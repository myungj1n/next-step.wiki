# Internship Tracker – Use Case Diagram

## Overview
Our Internship Tracker is a web application that helps students keep track of all their internship applications in one place[cite: 5]. Students can add applications, update their statuses, take notes, and see how their internship search is going[cite: 5]. We also plan to include features like deadline reminders, application statistics, and an AI assistant to make the internship search process easier[cite: 5].

This use case diagram shows how different users will use our Internship Tracker system. We will have 3 main actors:
* **Students**: Students can manage their internship applications, update application statuses, add notes, and view their progress.
* **Career advisors**: They can review student progress.
* **Admin**: Admins can manage all the user accounts.

---

## Feature List
Our Internship Tracker (Next Step) will include the following features:
* **Application View and Management (#1 Priority)**: Students can add, view, edit, and delete internship applications, update their statuses, and add notes.
* **Calendar and Reminders (#2 Priority)**: Students can track important dates and receive deadline reminders.
* **Application Statistics (#3 Priority)**: Students can view their application statistics and track their progress.
* **AI Assistant (#4 Priority)**: Students can get help with internship applications and interview preparation through an AI chatbot.

---

## Use Case Diagram

![Revised Use Case Diagram Sprint 1](Revised%20Use%20Case%20Diagram%20Sprint%201.png)

---

## Actors
* **Student**: Manages internship applications and tracks application progress[cite: 7].
* **Career Advisor**: Reviews student progress and provides guidance[cite: 7].
* **Admin**: Manages user accounts[cite: 7].
* **Notification Service**: Sends deadline reminders to students[cite: 7].

---

## Use Case Descriptions

1. **Log In**
   * **Actor**: User
   * **Description**: The user enters their login information including email and password to access their account[cite: 8].

2. **View Applications**
   * **Actor**: Student
   * **Description**: The student can view their saved internship applications and check their current statuses and any upcoming deadlines[cite: 8].

3. **Add Applications**
   * **Actor**: Student
   * **Description**: The student can add a new internship application entry by providing the company name, position, status, and target deadline.

4. **Update/edit Applications**
   * **Actor**: Student
   * **Description**: The student can modify existing application details, correct entry errors, or change core fields.

5. **Delete Applications**
   * **Actor**: Student
   * **Description**: The student can remove outdated or unwanted internship applications from their tracking list.

6. **Add Application Notes**
   * **Actor**: Student
   * **Description**: The student can add custom notes to an application, such as recruiter contact information, interview schedules, or preparation tips[cite: 8].

7. **Update Application Status**
   * **Actor**: Student
   * **Description**: The student can update an application's status as they progress through the hiring pipeline (e.g., moving from *Applied* to *Interviewing* or *Offer*)[cite: 8].

8. **Set Deadline Reminder**
   * **Actors**: Student, Notification Service
   * **Description**: The student sets a reminder for an application deadline[cite: 8]. The notification service triggers and sends the reminder when it is due, provided notifications are active[cite: 8].

9. **View Student Progress**
   * **Actor**: Career Advisor
   * **Description**: The career advisor reviews a student's progress summary to help them evaluate their application metrics and identify areas for improvement[cite: 9].

10. **Manage Accounts**
    * **Actor**: Admin
    * **Description**: The administrator manages system user accounts, handling creation, modification, and access resets[cite: 9].

---

## Relationships
* **Generalization**: Student, Career Advisor, and Admin are all specialized types of a general User.
* **Include**: "Update/edit Applications" and related actions branch logically out of the central **View Applications** hub structure.