## 1. INTRODUCTION
### 1.1. Version Control
| Version No | Description of Changes | Date |
|--------|----------|----------|
|1.0|First Version|April 3, 2023|
### 1.2. Overview
The use case of Cankaya Mobile App has Student, Lecturer/Instructor and System which had been specified in the SRS document will be tested. The interfaces that will be created according to two different user types and the three main features promised for the application will be tested. 
### 1.3. Scope
This document encapsulates the test plan of the use cases, test design specifications and the test cases correspond to test plan. 
### 1.4. Terminology
|Acronym|Definition|
|------|------|
|LP|Login Page|
|HP|Home Page|
|AP|Announcement Page|
|QP|QR Page|
|PP|Profile Page|
|SP|Survey Page|
## 2. FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
### 2.1. Login Page (LP)
This part includes test cases and test plan of Login Page. On the login page, there are two text entries where users enter their e-mail and passwords, a login button and a link that leads to the IT department in case the student has a problem.
### 2.2. Home Page (HP)
This part includes test cases and test plan of Home Page. Home Page includes all the information displayed in Cankaya University website.
### 2.3. Announcement Page (AP)
This part includes test cases and test plan of Announcement Page. This page includes all the information displayed in Cankaya University website's Announcement page.
### 2.4. QR Page (QP)
This page has different scenarios for two users. When Lecturer logs in, he will see 3 buttons on this page. TakeAttedance button, ViewAttendance button and camera. When the student logs in, he can only open the camera and scan the QR.
### 2.5. Profile Page (PP)
This part includes test cases and test plan of Profile Page. This page includes user's personal information, which is almost the same as the information displayed in SQL.
### 2.6. Survey Page (SP)
This part includes test cases and test plan of Survey Page. This page includes three different survey options; similar to the SQL surveys and end-of-exam surveys.
## 3. ITEM PASS/FAIL CRITERIA
### 3.1. Exit Criteria
* 100% of the test cases are executed
* 99.9% of the test cases passed
* All High and Medium Priority test cases passed
## 4. REFERENCES
[1] [CENG408_Group13_SRS](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/wiki/Software-Requirements-Specification-(SRS))

[2] [CENG408_Group13_SDD](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/wiki/Software-Design-Document-(SDD))
## 5. TEST DESIGN SPECIFICATIONS
### 5.1. Login Page (LP)
### 5.1.1. Subfeatures to be tested
### 5.1.1.1 E-mail and Password Inputs (LP.EPI)
There are 2 text inputs where only the people written to the school's database are approved. One of them e-mail, another is password.

### 5.1.1.2 Login Button (LP.LB)
When user enters her/his mail and password and presses the login button, the application is directed to the admin or student pages according to the entered mail.

### 5.1.1.3 Request Support Button (LP.RSB)
Clicking this button takes the user to the required support page.
### 5.1.2. Test Cases

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LP.EPI.01 | 3.3.1 | M | There are 2 text inputs where only the people written to the school's database are approved. One of them e-mail, another is password. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LP.LB.01 | 3.3.1 | H | If the user presses the login button after entering the mail and password, they will be directed to the student or lecturer screen according to the entered email. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LP.RSB.01 | 3.3.1 | L | Clicking this button takes the user to the requested support page. |

### 5.2. Home Page (HP)
### 5.2.1. Subfeatures to be tested
### 5.2.2. Test Cases
### 5.3. Announcement Page (AP)
### 5.3.1. Subfeatures to be tested
### 5.3.2. Test Cases
### 5.4. QR Page (QP)
### 5.4.1. QR Page TakeA Button ( QRT Button)
    That button need for lecturer.Can create a new QR for students.Then the students scanned the QR and Participates in attendance.
## 5.4.1.2 QR Page ViewA Button ( QRV Button) 
    That Button need for lecturer.If the want to see attendance results ıt can be click that button and sees the all results.
### 5.4.2.
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| QP.QRT.01 | 3.2.3 | H | If the lecturer click that button,create an unique QR codes. |
### 5.4.2.1
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| QP.QRV | 3.3.1 | H |If the Lecturer click that button,It can see the attendance results.|

### 5.5. Profile Page (PP)
### 5.5.1. Subfeatures to be tested
### 5.5.1.1. Database Connection (PP.DC)
Every page in Profile Page shows personal information about user. Therefore, it shoul be tested whether it has a connection with the database.
### 5.5.1.2. Drop-down list (PP.DDL)
User can see the options and choose the option to view related information from the drop-down list. 
### 5.5.1.3. Home Page Button (PP.HPB)
This page is displayed by default when the Profile Button is selected. Home Page can also be selected from the drop-down list. User can see their personal information in this page.
### 5.5.1.4. HES Code Page Button (PP.HCB)
User's HES Code information is displayed when this button is clicked from the drop-down list by the user. 
### 5.5.1.5. Transcript Button (PP.TB)
Only students can view this page. Students can see their transcripts by tapping the Transcript Button from the drop-down list.
### 5.5.1.6. Taken Courses Button (PP.TCB)
The courses taken by the student at that time semester will be displayed when this button is clicked from the drop-down list.
### 5.5.1.7. Fee Information Button (PP.FIB)
Student's fee information and history will be displayed when this button is clicked from the drop-down list.
### 5.5.1.8. Course Schedule Button (PP.CSB)
User's weekly course schedule will be displayed when this button is clicked from the drop-down list.
### 5.5.1.9. Official Records Button (PP.ORB)
A record of the user's official developments regarding the school (registration time, scholarship update information) will be displayed when this button is clicked from the drop-down list.
### 5.5.1.10. Proficiency Results Button (PP.PRB)
Student's proficiency results will be displayed when this button is clicked from the drop-down list.
### 5.5.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.DC.01 | 3.3.1 | H | Since all the pages in the Profile Page contains personal information about the user, database connection and the accuracy of the information should be checked. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.DDL.01 | 3.2.3 | M | Select the drop-down list icon in the upper left corner of the profile page. |
| PP.DDL.02 | 3.2.3 | L | Select the drop-down list icon again to close it. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.HPB.01 | 3.2.3 | M | After selecting the Profile Page, Home Page is opened by default. User's personal information is displayed. |
| PP.HPB.02 | 3.2.3 | M | Select the Home Page Button from the drop-down list. User's personal information is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.HCB.01 | 3.2.3 | M | Select the HES Code Button from the drop-down list. User's HES Code information is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.TB.01 | 3.2.3 | M | Select the Transcript Button from the drop-down list. Student's Transcript is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.TCB.01 | 3.2.3 | M | Select the Taken Courses Button from the drop-down list. Courses taken by the student is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.FIB.01 | 3.2.3 | M | Select the Fee Information Button from the drop-down list. Student's Fee information is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.CSB.01 | 3.2.3 | M | Select the Course Schedule Button from the drop-down list. Student's weekly schedule is displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.ORB.01 | 3.2.3 | M | Select the Official Records Button from the drop-down list. User's official records are displayed. |


| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.PRB.01 | 3.2.3 | M | Select the Proficiency Results Button from the drop-down list. Student's proficiency results are displayed. |

### 5.6. Survey Page (SP) 
### 5.6.1. Subfeatures to be tested
### 5.6.1.1. Survey Dropdown List(SP.SDL)
A dropdown list of surveys available to choose. List has three survey options to choose. These options are: Course Survey, Lecturer Survey and University Survey.
### 5.6.1.1. Choose Survey Button(SP.CSB)
Button to navigate user to the chosen survey page from dropdown list.
### 5.6.1.2. Submit Survey Button(SP.SSB)
Button to submit filled survey data.
### 5.6.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SP.SDL.01 | 3.3.1 | M | When the user reaches the survey section, surveys are displayed in the form of a dropdown list.  |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SP.CSB.01 | 3.3.1 | M | After choosing survey from dropdown list user have to use that button to navigate to the chosen survey page. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SP.SSB.01 | 3.3.1 | H | After filling out all the questions in the survey, the survey completion process is finalized by clicking the submit button, and the data is saved. |

## 6. DETAILED TEST CASES
### 6.1. LP.EPI.01
![1](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/dd64fa63-1114-4da2-b42d-5df22b4faebb)
### 6.2. LP.LB.01
![2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/11f7a668-52a8-43b9-b77e-ad2a03017a32)
### 6.3. LP.RSB.01
![3](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/c293450b-b119-427f-93d5-c066ec911309)

-----------x-----------

### 6.4. PP.DC.01
![image](https://user-images.githubusercontent.com/99659331/233666974-3cbf510e-0249-4c73-b16f-fa66b0feaae0.png)
### 6.5. PP.DDL.01
![image](https://user-images.githubusercontent.com/99659331/233674379-82ccfde1-0f8c-46a0-a892-3effc14124b5.png)
### 6.6. PP.DDL.02
![image](https://user-images.githubusercontent.com/99659331/233675746-54e2f71a-1d53-4717-9076-34f909bf44e7.png)
### 6.7. PP.HPB.01
![image](https://user-images.githubusercontent.com/99659331/233677795-7000bf2b-37db-49e2-bc9f-d8546c607a8e.png)
### 6.8. PP.HPB.02
![image](https://user-images.githubusercontent.com/99659331/233677234-6a3f27e6-f78a-457e-8a0e-cf5eec7a56bd.png)
### 6.9. PP.HCB.01
![image](https://user-images.githubusercontent.com/99659331/233681674-92796f75-57fe-41c9-a539-596b51f5d36d.png)
### 6.10. PP.TB.01
![image](https://user-images.githubusercontent.com/99659331/233681973-f40de5e3-91c9-429a-b551-50b4782efc8e.png)
### 6.11. PP.TCB.01
![image](https://user-images.githubusercontent.com/99659331/233684922-293b68cc-be3c-44ef-abff-77582f901e8d.png)
### 6.12. PP.FIB.01
![image](https://user-images.githubusercontent.com/99659331/233684637-c823beb8-46f0-4db8-8271-6629e830e4c5.png)
### 6.13. PP.CSB.01
![image](https://user-images.githubusercontent.com/99659331/233683893-91785c2a-201c-474c-952a-87d0a0640779.png)
### 6.14. PP.ORB.01
![image](https://user-images.githubusercontent.com/99659331/233683530-745966c6-76ff-4f5d-884b-77f74ad6bd19.png)
### 6.15. PP.PRB.01
![image](https://user-images.githubusercontent.com/99659331/233683229-e56f6226-af98-4101-a36e-bf2050784613.png)