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
* Survey building: Jotform

### 2.1.3. Activity Diagram
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/ActivityDiagram.PNG)
### 2.1.4. Class Diagram
![image](https://user-images.githubusercontent.com/99659331/210042290-8b75615d-0a40-499b-b4b9-4e773eefb555.png)

_Figure 1 Class Diagram of CankayaMobileApp_
### 2.1.5. Sequence Diagram
## 2.2. Database Design
### 2.2.1. Student Information

| Attribute Name | Type | Description |
| ------------- | ------------- | ------------- |
| student_ID | int  | ID of Student |
| first_name | string | First Name of Student |
| last_name | string | Last Name of Student |
| email | string | Email address for Student |
| class | int | Class of Student |
| faculty | string | Faulty of Student |
| department | string | Department of Student |
| advisor | string | Advisor of Student |

### 2.2.2. Lecturer Information
| Attribute Name | Type | Description |
| ------------- | ------------- | ------------- |
| email | string | Email address for Lecturer |
| first_name | string | First Name of Lecturer |
| last_name | string | Last Name of Lecturer |
| password | int | Password of Lecturer |
| courses | string | Courses given by the Lecturer |

## 2.3 User Interface Design
### 2.3.1. Profile Management  
### 2.3.2. Home Page
### 2.3.3. 
### 2.3.4. 

# 3. USE CASE REALIZATIONS
***
**CankayaMobileApp Project**

![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/3.ProjectComponents.png)

_Figure 2 Project Components of CankayaMobileApp_

## 3.1 Brief Description of Figure 2
### 3.1.1. GUI Design
### 3.1.2. QR Design
### 3.1.3. Environment Editing
### 3.1.4. Survey Design


# 4. REFERENCES
***
[1] https://www.oreilly.com/library/view/learning-react-native/9781491929049/ch01.html

[2] https://en.wikipedia.org/wiki/Flutter_(software)

[3] https://www.statista.com/statistics/793628/worldwide-developer-survey-most-used-languages/
