# 1. INTRODUCTION
***
## 1.1 Purpose 

The purpose of this document is describing the mobile application whis is called Cankaya Mobile App: An application developed for Çankaya University which has several functions such as QR Attendance, QR Id Check for school buses and Online Course Evaluation Questionnaires.

The target audience is students at Çankaya University. The mobile application will make it easier for students to track attendance and id check for school buses with QR technology, and will provide an opportunity for teachers to receive feedback by presenting surveys to students. We aim to make the work of students and teachers easier.

This application aims to digitizing the attendance process, preventing paper waste, reducing the possibility of forgery in documents for QR Attendance; minimizing the queue that occurs during identity checks at school entrances for QR ID Check; minimize the use of paper and the loss of time in the process of entering the questionnaires into the system for Online Course Evaluation Questionnaires. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. In order to provide a better comprehension, this SDD includes various diagrams such as UML diagram of the project, activity diagram and block diagram

## 1.2 Scope

This document contains a complete description of the design of Cankaya Mobile App.

React Native is a JavaScript framework for writing real, natively rendering mobile applications for iOS and Android. It’s based on React, Facebook’s JavaScript library for building user interfaces, but instead of targeting the browser, it targets mobile platforms. The vast majority of the code we write will be cross-platform [1]. There is another similar and selectable framework, that is Flutter. Flutter is an open-source UI software development kit created by Google. It is used to develop cross-platform applications for Android, iOS, Linux, macOS, Windows from a single codebase [2]. We choose React Native, because Since Flutter uses Dart, only used by 6.54% of people, according to Statista[3], which states fewer developers can learn Dart. Moreover, since it is not widely used, it is restricted by several IDEs, providing no support for the language. Because of these facts, we have chosen React Native as our development environment.

Scripting part of the project is occurred using JavaScripts. JavaScript is a dynamic computer programming language. It is lightweight and most commonly used as a part of web pages, whose implementations allow client-side script to interact with the user and make dynamic pages. It is an interpreted programming language with object-oriented capabilities. The reasons why we have chosen JavaScript as our programming language are all the members of the group have knowledge of JavaScript programming language and JavaScript is necessary for React Native.

## 1.3 Glossary

| TERM    | DEFINITION |
| ------------- | ------------- |
| React Native | React Native is an exciting framework that enables web developers to create robust mobile applications using their existing JavaScript knowledge. It offers faster mobile development, and more efficient code sharing across iOS, Android, and the Web, without sacrificing the end user's experience or application quality.  |
| JavaScript | JavaScript is a dynamic computer programming language. It is lightweight and most commonly used as a part of web pages, whose implementations allow client-side script to interact with the user and make dynamic pages. It is an interpreted programming language with object-oriented capabilities.  |
| Flutter | Flutter is an open source framework by Google for building beautiful, natively compiled, multi-platform applications from a single codebase. |
| Dart | Dart is an open-source, general-purpose, object-oriented programming language with C-style syntax developed by Google in 2011. |
| QR | It is a type of barcode that can be read easily by a digital device and which stores information as a series of pixels in a square-shaped grid.  |
| iOS  | It is an operating system used for mobile devices manufactured by Apple Inc.  |
| Android  | It is a mobile operating system based on a modified version of the Linux kernel and other open-source software, designed primarily for touchscreen mobile devices such as smartphones and tablets.  |
| Udemy | Udemy is an online learning and teaching marketplace with over 213000 courses and 57 million students.  |

## 1.4 Overview of the Document

The remaining chapters and their contents are listed below.

Section 2 is the System Design which describes the project development phase. Also it contains class diagram of the system and architecture design of the simulation which describes actors, exceptions, basic sequences, priorities, pre-conditions and post conditions. Additionally, this section includes activity diagram of scenario generator.

Section 3 is Use Case Realization. In this section, a block diagram of the system, which is designed according to use cases in SRS document, is displayed and explained.

Section 4 is related to References.

## 1.5 Motivation

We are a group of senior students in computer engineering department who are interested in mobile app technologies and web development. As a group, we have taken the course of innovative mobile app for a better understanding in mobile app field. We aimed to digitizing the attendance process, preventing paper waste, reducing the possibility of forgery in documents for QR Attendance; minimizing the queue that occurs during identity checks at school entrances for QR ID Check; minimize the use of paper and the loss of time in the process of entering the questionnaires into the system for Online Course Evaluation Questionnaires in this project. We have chosen the framework React Native which all of the members of the group are already familiar to develop our project. So in order to increase our knowledge in this field, we have take course from Udemy.

# 2. SYSTEM DESIGN
***
## 2.1. Architectural Design
### 2.1.1. Problem Description
* One of the purposes of creating the Cankaya University Mobile application is to overcome the difficulty of taking attendance in lessons, which we frequently encounter. Sometimes there are people who cannot sign because the signature paper is circulated incorrectly. Sometimes the lecturer forgets to give the signature paper and even though the lecture is over, lecturer and students has to wait in the classroom for a long time to sign it. In addition to such problems, it is a time-consuming process in general, and the paper and common pens that touch everyone's hand can pose a threat in terms of hygiene.
 * There may be very long waiting times for the identity checks of the passengers when school buses enter the school. These checks are carried out by the security guards entering the shuttles in order, and by reading the passenger ID cards to the devices in their hands. This process can cause students and lecturers to be late for classes in the morning hours. 
* The last problem is the course evaluation surveys used for complaints and suggestions about lessons and school. These questionnaires are distributed by the lecturers to the students just before the final exams. This may cause students who experience exam stress to be distracted, be more stressed and not be able to fill out the questionnaire correctly. In addition, the lecturers' processing of the questionnaires into the system causes a waste of time for them and causes a lot of paper wastage.
### 2.1.2. Technologies Used

* Our IDE: Jetbrains Webstorm version 2022.2.3.
* Programming Language: JavaScript
* Framework: React Native (Facebook)
* Database: Firebase (Google)

### 2.1.3. Activity Diagram
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/ActivityDiagram.PNG)
### 2.1.4. Class Diagram
![image](https://user-images.githubusercontent.com/99659331/210042290-8b75615d-0a40-499b-b4b9-4e773eefb555.png)

_Figure 1 Class Diagram of CankayaMobileApp_
### 2.1.5. Sequence Diagram
#### 2.1.5.1. Login Sequence Diagram
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Login_Sequence.JPG)
#### 2.1.5.2. Questionnaire Sequence Diagram
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/Questionnaire_Sequence.JPG)
#### 2.1.5.3. QR Attendance and ID Check Sequence Diagram
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/QR_Sequence.JPG)
### 2.1.6. Entity-Relationship (ER) Diagram

![image](https://user-images.githubusercontent.com/99659331/210978316-5d0d44af-5dd1-4aab-b030-39bdeb9704e2.png)
## 2.2 User Interface Design
### 2.2.1. Login Page 
![LoginPage](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/f615790c-9387-487c-9e72-0a41112aece5)

When the mobile application is opened for the first time, this screen will be opened to both the student and the instructor. If the user is logging in from the device for the first time, an activation e-mail will be sent to this e-mail address after typing the previously created e-mail account and passwords registered in the database and clicking the Login button. When they enter the link in this e-mail, the e-mail becomes active and then the identity of the device is mapped to the e-mail. Thus, the user will only log in with the device they first logged into. If an error is detected in the mail address or code, a warning message is sent.
### 2.2.2. Activation Page 
We write the information while logging into the application. If the user is in the database and has never logged in before, the activation link is on that mail. 

![Simulator Screenshot - iPhone 14 Pro Max - 2023-06-06 at 18 26 53](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/ed36fc18-bafb-481b-88ec-8d5b128efa04)

![Simulator Screenshot - iPhone 14 Pro Max - 2023-06-06 at 18 23 18](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/239e59d5-cf07-4bac-b5db-d74aa79d926e)

We click on the link in the mail, and we see the confirmation message.

<img width="582" alt="Ekran Resmi 2023-06-06 18 24 01" src="https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/61eaeec2-6c27-45e0-acdd-ec3218e8e929">

<img width="376" alt="Ekran Resmi 2023-06-06 18 24 25" src="https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/8aa0aad8-59d7-4da0-9bf3-be594b110d44">

Then it redirects us to the home page so that the user can now enter the application.

### 2.2.3. Home Page
![HomePage](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/6fc2e457-e74f-4a55-bee7-e7471daf0bf9)

This screen will open to both the student and the lecturer each time the application is opened.
### 2.2.4. Announcement Page
![AnnouncementPage](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/a88b30d2-041c-4367-b196-1c80e4b3cbb0)

On this page, announcements about the school can be viewed. It will be the same for students and lecturers.

### 2.2.5. QR Page for Lecturers
![qrpageforleccturer](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/7df6e58f-00a0-40d8-91af-86daa2facab2)

When the QR button is pressed, three options will be presented to the lecturer. 

### 2.2.6. Take Attendance Page (Available for only lecturer)
![takea](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/0237b8c3-d066-47f4-98a6-ea99b7a71dac)

Lecturer will see this page if he chooses "Attendance" from the options that appear when he/she clicks on the QR Button. After selecting the course he/she wants to take action from the drop down list, he/she will click on one of the "Create" or "View Attendance" buttons at the bottom. If the Lecturer clicks "Create", the application will generate a QR code and the lecturer will be presented with sharing options. When the "View Attendance" option is clicked, the attendance history of the selected course will be displayed and sharing options will be presented again.

### 2.2.7. View Attendance Page (Available for only lecturer)
![viewa](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/8638c0bd-85e9-482f-85f7-63c5d5026e0f)

### 2.2.8. Camera Page
![QRCamera2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/0046c18e-3f5a-4bcd-8ce9-7f0adf0209ea)
### 2.2.9. Profile Page
![ProfilePageStudent](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/097ca376-1841-4178-9b61-2d9c8fb00261)

This page will contain the user's personal information.
### 2.2.10. Survey Page (For Students)

### 2.2.10.1 Course Survey(First Survey Option)

![1](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/5668c540-05d3-48b6-891b-27cbe5068393)

![2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/daf37bd2-8b60-470a-9b01-68647f7286eb)

### 2.2.10.2 Lecturer Survey(Second Survey Option)

![11](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/fae852ec-d528-440c-b4ed-2063fe0e2343)

![22](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/08399abb-9883-4536-bcc3-c8d14e15a840)

![33](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/71377349-ec35-4001-a215-6a4aebf21fc2)

### 2.2.10.3 University Survey(Third Survey Option)

![333](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/34d3a8a3-ec66-46bf-abee-40fb79d164b0)

The Survey options will only be available for students when the lecturer activates it. When they can view it, they will need to fill out the questionnaires provided.

### 2.2.11 Survey Page (Available for only lecturer)
![lecturercreate](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/f16eac89-564e-4ee7-9a22-64c4b4a107cd)

![LecturerSurvey](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/5cab96c2-3ca1-4c25-a9c1-fa19fe5d88e3)


Clicking the Survey option for Lecturer will open two options. If the "Result" option is clicked, the results of the surveys will be displayed and there will be an option to share.
### 2.2.12. Create Survey Page
![SurveySelectionOptions](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/f64e1cb8-2684-4fbd-9bec-77197ee4669e)
![SurveySelection](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/a121c2d0-ffa3-4314-8b03-1c441d4625f6)


If the "Create" option is clicked from the two options that appear when the Survey button is pressed, this page will open. After the lecturer selects the survey he/she wants to create, prepares the survey on the template that will appear, and clicks on the create button, the survey will be created and shared.
### 2.2.13. Result Survey Page
![Survey_result](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/6cd6fd2a-a10a-43da-9092-3dee7f00a4a7)
![Survey_result2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/e2fe7480-4f26-4619-a13d-6f8871c044c2)


# 3. USE CASE REALIZATIONS
***
**CankayaMobileApp Project**

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/3.ProjectComponents.png)

_Figure 2 Project Components of CankayaMobileApp_

## 3.1 Brief Description of Figure 2
Components of the CankayaMobileApp Project are shown in the Figure 2. All designed systems of the mobile app are displayed in the block diagram in the figure. There are four main components of the system which have their own sub-systems.
### 3.1.1. GUI Design
GUI design is responsible for interaction between the users and the system. There are five sub-systems in this design which are Home Page, Announcements, QR Button, Profile, and Survey. There is one main-system in this design which is Log in. Log in is a start page, participant should login the system. After logging in, it will be determined that the user is a lecturer or student according to the e-mail extension logged in, and a suitable interface and set of settings will appear.
#### 3.1.1.1. Student Interface
There are five tabs in this interface which are Home Page, Announcements, QR Button, Profile, and Survey. Students can enter each tab, read and follow the updated university articles. In the QR tab, student can press the button and read the code directly from the camera and record own attendance.
#### 3.1.1.2. Lecturer Interface
It has the same design as the students. There are two differences, the first difference is that when the qr button is clicked, 2 more tabs are opened, one of them is camera and the other one is attendance. The second difference is that when the survey button is clicked, 2 tabs are opened, one is create and the other is result.
### 3.1.2. QR Design
There will be a QR Button in the middle of the bottom of the app. Clicking this button will open the phone's own camera for QR reading.
### 3.1.3. Environment Design
There will be some environments for QR reading, and conditions that must be met in these environments.
#### 3.1.3.1. Bus
On buses, there will be a QR sign with the information of the bus, and this QR code will be scanned by the user while getting on the bus.
#### 3.1.3.2. Class
In the classrooms, there will be a projector reflecting the code created by the instructor or a QR Code ready for distribution after printing. The student will read this code from our application and record his/her name for attendance tracking.
### 3.1.4. Survey Design
The survey filling part will not appear in the application, instead, when the instructor is asked to fill in any survey, the instructor will create the survey and send it to the required student community. Students, on the other hand, will receive a notification when survey filling is active and will be required to fill in.

# 4. REFERENCES
***
[1] https://www.oreilly.com/library/view/learning-react-native/9781491929049/ch01.html

[2] https://en.wikipedia.org/wiki/Flutter_(software)

[3] https://www.statista.com/statistics/793628/worldwide-developer-survey-most-used-languages/
