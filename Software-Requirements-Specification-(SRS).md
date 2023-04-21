# 1. INTRODUCTION
***
## 1.1 Purpose 
The purpose of this document is describing the mobile application whis is called Cankaya Mobile App: An application developed for Çankaya University which has several functions such as QR Attendance, QR Id Check for school buses and Online Course Evaluation Questionnaires. This application aims to digitizing the attendance process, preventing paper waste, reducing the possibility of forgery in documents for QR Attendance; minimizing the queue that occurs during identity checks at school entrances for QR ID Check; minimize the use of paper and the loss of time in the process of entering the questionnaires into the system for Online Course Evaluation Questionnaires. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how participants interact with the application. This document explains how concerns of the stakeholders are met.
## 1.2 Scope of Project
QR code started to play a big role in our daily life. With the Cankaya University Mobile Application, we aim to take advantage of the fast and easy process opportunities provided by the QR code. Quick Response, QR code in short, is a special code encoded with black dots in a white square background. The location and shape of these black dots in the white square background allows encoding of different information.

The main purpose of creating the Cankaya University Mobile application is to overcome the difficulty of taking attendance in lessons, which we frequently encounter, and to eliminate problems such as long shuttle queues at school entrances. When we addressed all these problems, we realized that the solution could be solved with QR codes, which are used frequently today. Another feature of our application is the questionnaires used for complaints and suggestions about lessons and school.

The only thing required to use the ID Check, QR Attendance, which are solved with the QR code, and the Course Evaluation Questionnaire features will be for the users to have a smartphone with a camera.

## 1.3 Glossary

| TERM    | DEFINITION |
| ------------- | ------------- |
| QR | It is a type of barcode that can be read easily by a digital device and which stores information as a series of pixels in a square-shaped grid.  |
| iOS  | It is an operating system used for mobile devices manufactured by Apple Inc.  |
| Android  | It is a mobile operating system based on a modified version of the Linux kernel and other open-source software, designed primarily for touchscreen mobile devices such as smartphones and tablets.  |



# 2. OVERALL DESCRIPTION
***
## 2.1 Product Perspective
Cankaya Mobile App is a mobile application which is intended to operate on iOS and Android operating systems, containing QR Attendance, QR Id Check for school buses and Online Course Evaluation Questionnaires.

The application has two different interfaces prepared for lecturers and students. When the lecturers open the application, the courses they are giving that semester will be displayed on the screen, and the course content will have options to create a QR code for taking attendance, view past attendance information and export the attendance. When lecturers want to take attendance; they will have two options: before or during the class, they can choose the course they will take and create a QR code, then print the code and take it to the class, or by clicking on the e-mail option, sending the QR code to their e-mail address and project the code on the projection screen in the classroom, they can take attendance. Leturers can view their attendance history on the screen. They can also export the selected attendance record to a Word file. 
Another feature that lecturers will display will be QR Id check, which is for identity checks when boarding school buses.The interface of the QR Bus feature will be the same for students and lecturers. When this option is clicked, the camera will open and the QR code at the entrance of the services will be scanned while boarding the service, and the driver will control the screen. If the person is verified to be from the school, a green message will appear on the screen, and if not verified, a red warning will appear. The driver will control it. 

The last feature is for the lecturers is to create and activate the course evaluation questionnaires. They can prepare course evaluation questionnaires via app and activate them whenever they want.

 When students open the application, they will see QR Attendance and Id Check options for school buses. When the selection is made for both features, the camera will open. The QR Bus interface was explained in the previous paragraph. For QR Attendance, students will scan the QR Code  and close the application. Students will be able to see the course evaluation survey only when the instructors activate it. They will not be able to perform any other action on the application without completing these surveys.

### 2.1.1. Development Methodology
We aim to develop our project with the agile project management method. This method is basically based on "iteration" and its main purpose is to increase efficiency in projects. Agile project management models are used in projects whose details are not clear at the initial stage. The desired project is completed by bringing together small and working parts. Each iteration goes through the stages of analysis, design, coding, testing, user feedback and evaluation. In this way, sudden changes can be organized quickly. At the same time, after each completed iteration, the product is given feedback by the customer and the process continues.[1] We thought that this method would be the most suitable for us, since there is a possibility that there will be changes in our project over time, and our project consultant, whom we can see as a customer, evaluates the point we have reached in the meetings we hold every week and gives feedback.
## 2.2 User Characteristic
### 2.2.1. Participants

* Participant must be an active student or employee (janitor etc.) of Cankaya University.
* Participant must have a Smartphone.
* Participant must have an Internet.

### 2.2.2. Admin

* Admin must be a lecturer of Cankaya University.
* Admin must have a Smartphone.
* Admin must have an Internet.

# 3. REQUIREMENTS SPECIFICATION
***
## 3.1 External Interface Requirements
### 3.1.1. User interfaces

The user interface will be worked on iOS and Android smartphones.

### 3.1.2. Hardware interfaces

For using CankayaMobileApp, requires smartphone which have camera for using QR Technology.

### 3.1.3. Software interfaces

Survey templates will be used for the surveys to be created.

### 3.1.4. Communications interfaces

There are no external communications interface requirements

## 3.2 Functional Requirements
### 3.2.1. Home Page Use Case
Use Case: 
* Access to the Cankaya University Web Site


Diagram:
***
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/HomePage.JPG)

Brief Description:

Users can easily access the Cankaya University's Website while using the application.

Initial Step-By-Step Description:

1.	Users start the application.
2.	Users access to the Cankaya University web site.

### 3.2.2. Announcement Page Use Case
Use Case: 
* Access to the Cankaya University Web Site – Announcement Page


Diagram:
***
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/AnnouncementPage.JPG)

Brief Description:

Users can easily stay informed about announcements by accessing the Cankaya University Web Site- Announcement Page.

Initial Step-By-Step Description:

1.	Users start the application.
2.	Users access to the Cankaya University web site – Announcement Page.

### 3.2.3. Profile Page Use Case
Use Case: 
* Access to the Personal data
* Access to the HES Code
* Access to the Transcript
* Access to the Taken Courses
* Access to Fee information
* Access to Course schedule
* Access to official records
* Access to the Proficiency results


Diagram:
***
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/ProfilePage.JPG)

Brief Description:

In the Profile Page section, users can access personal information, the courses they are registered for, and data related to these courses. It functions like Cankaya University Student Information System.

Initial Step-By-Step Description:

1.	Users access the Profile Page.
2.	Users can view their personal information.
3.	Users can view HES Code information, Fee information, Taken Courses, Course Schedule, Transcript, Official Records, Proficiency Results.

### 3.2.4. Profile Management Use Case
Use Case: 
* Sign in as Lecturer
* Sign in as Student


Diagram:
***
![image](https://user-images.githubusercontent.com/99659331/210880600-93128b0f-94ff-442c-8ed5-2343cf96bb37.png)

Brief Description:
It is required to sign in with the e-mail addresses used in the Çankaya University system. The application cannot be used without signing in. There are two options for user sign in: Lecturer and Student.

Initial Step-By-Step Description:
1.	Users must sign in to start the application.
2.	If password or e-mail address is invalid, users should try again.

### 3.2.5. Options Menu Use Case
Use Case: 
* QR Attendance
* QR ID Check
* Course Evaluation Questionnaire
* Exit


Diagram:
***
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Options.JPG)

Brief Description:
After successful login to the application user can display the menu and choose one of the functions such as QR Attendance, QR ID Check, Course Evaluation Questionnaire or Exit. 

Initial Step-By-Step Description:
1. If user selects QR Attendance button, according to the user type course name and QR code scan button for course attendance is displayed.
2. If user selects QR ID Check button, according to the user type QR code scan button for ID check is displayed.
3. If user selects Course Questionnaire button, course names later on course’s questionnaire is displayed.
4. If user selects Exit button, main menu is displayed.

### 3.2.6. QR Attendance Use Case
Use Case: 
* Add course to the system
* Login to the course
* Create QR code for course
* Scan QR code for attendance
* Collect attendance data
* Access the attendance data

Diagram:
***

![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Attendance.JPG)

Brief Description:
In this use case diagram, instructor add course to the system later on system create specific QR code for the course. Student scan this QR code for attendance, system collect student's data and instructor can receive the data via system's commune.

Initial Step-By-Step Description:
1.	Instructor adds course to the system for attendance tracking.
2.	System creates QR code for course.
3.	System uploads this QR code to the course page.
4.	Student scans QR code with camera access.
5.	System collects every single student data for attendance tracking.
6.	Course instructor receives this data and attendance will be taken.

### 3.2.7. QR ID Check Use Case
Use Case: 
* Create QR code for ID check
* Scan QR code for ID check
* Access ID data from system
* Collect data of passengers’ ID

Diagram:
***

![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Id.JPG)

Brief Description:
In this use case diagram application provides an improvement to prevent the shuttle waiting queue at school entrances. Passengers get into shuttle by scanning the QR code created by system. System collect the data and security will check it on the school entrance.

Initial Step-By-Step Description:
1.	System creates QR code for each shuttle.
2.	All passengers will scan QR code while get into shuttle.
3.	System will store data for ID check.
4.	Security will check data.

### 3.2.8. Course Evaluation Questionnaire Use Case
Use Case: 
* Add questionnaire
* Fill in questionnaire
* Add opinions/suggestions
* Process questionnaire data
* Show evaluation result
* Access the results

Diagram:
***

![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Questionnaire.JPG)

Brief Description:
In the survey section, while making the surveys about the courses more accessible through the application, it also allows to receive the suggestions and opinions of the students. Creation of questionnaire and evaluation part is arranged by instructor and the system.

Initial Step-By-Step Description:
1.	Course instructor creates questionnaire.
2.	Student fills in questionnaire.
3.	Student adds opinions/suggestions about the course and Çankaya University.
4.	System processes the data.
5.	System shows evaluation results to instructors.
6.	Instructor of the course accesses the evaluation results and student’s opinions/suggestions.

## 3.3 Performance Requirements

App must run smoothly without any latency to keep the level of user experience high. Minimum requirements for running CankayaMobileApp are:

* Operating system: iOS (iOS 11 or higher), Android (Android 9 Pie or higher)

### 3.3.1. Database Requirement
* In this project, we will create all the required data ourselves with Firebase. We will add the information of our project team as students and a few of our lecturers to the database we have created.

## 3.4 Software System attributes
### 3.4.1. Portability

* The application can be used with all smartphones and can be easily used with the phones we carry in our daily life.

### 3.4.2. Usability

* It will be very easy, user-friendly and familiar to everyone, just like the apps we use almost every day.


## 3.5 Safety Requirement

* The application was designed to be used by a student, on a phone only. It is not safe for the user if it is not entered from another phone or if it is entered by two different users from the same phone. The application can be blocked, and you can request a reset request from student affairs.

# 4. REFERENCES
***
[1] https://medium.com/atdijital/agile-%C3%A7evik-proje-y%C3%B6netimi-nedir-f07eaf0b172c

