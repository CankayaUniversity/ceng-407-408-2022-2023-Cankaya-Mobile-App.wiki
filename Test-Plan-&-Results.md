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
|LQP|Lecturer QR Page|
|SQP|Student QR Page|
|PP|Profile Page|
|LSP|Lecturer Survey Page|
|SSP|Student Survey Page|
## 2. FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.
### 2.1. Login Page (LP)
This part includes test cases and test plan of Login Page. On the login page, there are two text entries where users enter their e-mail and passwords, a login button and a link that leads to the IT department in case the student has a problem.
### 2.2. Home Page (HP)
Home Page includes all the information displayed in Cankaya University website. Therefore, page doesn't conatin anything to test.
### 2.3. Announcement Page (AP)
This page includes all the information displayed in Cankaya University website's Announcement page. Therefore, page doesn't conatin anything to test.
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

### 5.2. Lecturer QR Page (LQP)
### 5.2.1. Subfeatures to be Tested
### 5.2.1.1. Take Attendance Button (LQP.TAB)
When the button is pressed, the lecturer is directed to the lecture selection screen to start the attendance process.
### 5.2.1.2. Drop-down List (LQP.DDL)
When the Take Attendance page is opened, the courses given by the lecturer appear as a drop-down list in order to make the course selection first. The lecturer selects the relevant course from the list.
### 5.2.1.3. Create QR Button (LQP.CQB)
When Lecturer presses the "Create QR Code" button on the screen, the application creates disposable QR codes for the Attendance and displays them on the screen one by one.
### 5.2.1.4. View Attendance Button (LQP.VAB) 
When the View Attendance page is opened, the courses given by the lecturer appear as a drop-down list in order to make the course selection first. This list is the same as the one on the Take Attendance page, so we didn't open a separate thread. The lecturer selects the relevant course from the list.
### 5.2.1.5. Attendance List (LQP.AL)
Past attendance information of the selected course is displayed on the screen as a list.
### 5.2.1.6. Camera Button (LQP.CB)
This button directly opens the camera to scan a QR Code.
### 5.2.2. Test Cases

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.TAB.01 | 3.2.3 | H | When the button is pressed, it should go to the drop-down list screen where the course selection will be made. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.DDL.01 | 3.2.3 | H | All courses given by the lecturer in that term should be displayed in the list.|
| LQP.DDL.02 | 3.2.3 | H | When the course is selected, the lecturer should be directed to the QR Code Generation page.|

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.CQB.01 | 3.2.3 | H | When the button is pressed, application should start creating QR codes. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.VAB.01 | 3.3.1 | H |When the button is pressed, it should go to the drop-down list screen where the course selection will be made.|

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.AL.01 | 3.3.1 | H |Lecturer shoul see the Attendance History in this list.|

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LQP.CB.01 | 3.3.1 | M |When the button is pressed, camera should open.|

### 5.3. Student QR Page (SQP)
### 5.3.1. Subfeatures to be Tested
### 5.3.1.1. Camera Button (SQP.CB)
This button directly opens the camera to scan a QR Code.
### 5.3.2. Test Cases

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SQP.CB.01 | 3.3.1 | M |When the button is pressed, camera should open.|

### 5.4. Profile Page (PP)
### 5.4.1. Subfeatures to be tested
### 5.4.1.1. Database Connection (PP.DC)
Profile Page shows personal information about user. Therefore, it should be tested whether it has a connection with the database.
### 5.4.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| PP.DC.01 | 3.3.1 | H | Since all the pages in the Profile Page contains personal information about the user, database connection and the accuracy of the information should be checked. |

### 5.5. Lecturer Survey Page (LSP)
### 5.5.1. Subfeatures to be tested
### 5.5.1.1. Survey Results Button(LSP.SRB)
Button to access the page displaying the survey results.
### 5.5.1.2 Create Button(LSP.CB)
Button to make survey pages accessible for students to fill in.

### 5.5.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LSP.SRB.01 | 3.3.1 | H | After clicking the Result button, the instructor can access the survey results. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| LSP.CB.01 | 3.3.1 | H | After clicking the Create button, students can access the three survey pages. |

### 5.6. Student Survey Page (SSP)
### 5.6.1. Subfeatures to be tested
### 5.6.1.1. Survey Dropdown List(SSP.SDL)
A dropdown list of surveys available to choose. List has three survey options to choose. These options are: Course Survey, Lecturer Survey and University Survey.
### 5.6.1.2. Choose Survey Button(SSP.CSB)
Button to navigate user to the chosen survey page from dropdown list.
### 5.6.1.3. Submit Survey Button(SSP.SSB)
Button to submit filled survey data.

### 5.6.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SSP.SDL.01 | 3.3.1 | M | When the user reaches the survey section, surveys are displayed in the form of a dropdown list.  |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SSP.CSB.01 | 3.3.1 | M | After choosing survey from dropdown list user have to use that button to navigate to the chosen survey page. |

| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SSP.SSB.01 | 3.3.1 | H | After filling out all the questions in the survey, the survey completion process is finalized by clicking the submit button, and the data is saved. |

### 5.7. Home Page (HP)
### 5.7.1. Subfeatures to be tested
### 5.7.1.1. Home Page Button(HP.HPB)
A button that leads to the university's homepage.

### 5.7.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| HP.HPB.01 | 3.3.1 | M | A button that leads to the university's homepage.  |

### 5.8. Announcement Page (AP)
### 5.8.1. Subfeatures to be tested
### 5.8.1.1. Announcement Page Button(AP.APB)
A button that leads to the university's announcement.

### 5.8.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| AP.APB.01 | 3.3.1 | M | A button that leads to the university's announcement.  |

### 5.9. QR Bus Page (QPB)
### 5.9.1. Subfeatures to be tested
### 5.9.1.1. Camera(C.QPB)
There is no direct page, but if the camera sees a registered QR plate, it directly contacts the database and redirects it to the APPROVE or DENIED page.

### 5.9.2. Test Cases
| TC ID | Requirement | Priority | Scenario Description |
|---|---|---|---|
| SSP.SDL.01 | 3.3.1 | M | When a QR with a license plate is seen, the camera directly communicates with the database and directs it to the APPROVE or DENIED page if it is registered or not.  |


## 6. DETAILED TEST CASES
### 6.1. LP.EPI.01
![1](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/dd64fa63-1114-4da2-b42d-5df22b4faebb)
### 6.2. LP.LB.01
![2](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/11f7a668-52a8-43b9-b77e-ad2a03017a32)
### 6.3. LP.RSB.01
![3](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/48026999/c293450b-b119-427f-93d5-c066ec911309)
### 6.4. LQP.TAB.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/f4e202d0-1828-42ff-b43b-ee1ff5ecb2c3)
### 6.5. LQP.DDL.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/3bcf2dec-017d-4025-8d1a-4385f097ce4f)
### 6.6. LQP.DDL.02
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/39ef2a56-712c-4ab9-a73a-0663fdbcb249)
### 6.7. LQP.CQB.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/40024290-5b3e-45ab-8ff2-15cf503af26e)
### 6.8. LQP.VAB.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/58d040e6-a04d-4783-a9b1-c6c62e6a08d6)
### 6.9. LQP.AL.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/9a3d41f3-a749-4504-a606-8caad2997752)
### 6.10. LQP.CB.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/f0a1d6a6-2257-40ad-8ff1-9acde1c985eb)
### 6.11. SQP.CB.01
![image](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/assets/99659331/c99d5cb4-99ee-459c-8501-5e88f44b437a)
### 6.12. PP.DC.01
![image](https://user-images.githubusercontent.com/99659331/233666974-3cbf510e-0249-4c73-b16f-fa66b0feaae0.png)
### 6.13. SSP.SDL.01
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/DetailedTC_Survey1.JPG)
### 6.14. SSP.CSB.01
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/DetailedTC_Survey2.JPG)
### 6.15. SSP.SSB.01
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/DetailedTC_Survey3.JPG)
### 6.16. LSP.SRB.01
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/DetailedTC_Survey4.JPG)
### 6.17 LSP.CB.01
![](https://github.com/CankayaUniversity/ceng-407-408-2022-2023-Cankaya-Mobile-App/blob/main/Wiki_Images/DTC_CreateButton.JPG)

## 7. Test Results
### 7.1. Individual Test Results

| TC ID | Priority | Date Run| Run By | Result | Explanation |
|---|---|---|---|---|---|
| LP.EPI.01 | M |  |  |  |
| LP.LB.01 | H |  |  |  |
| LP.RSB.01 | L |  |  |  |
| LQP.TAB.01 | H |  |  |  |
| LQP.DDL.01 | H |  |  |  |
| LQP.DDL.02 | H |  |  |  |
| LQP.CQB.01 | H |  |  |  |
| LQP.VAB.01 | H |  |  |  |
| LQP.AL.01 | H |  |  |  |
| LQP.CB.01 | M |  |  |  |
| SQP.CB.01 | M |  |  |  |
| PP.DC.01 | H |  |  |  |
| SSP.SDL.01 | H |  |  |  |
| SSP.CSB.01 | M |  |  |  |
| SSP.SSB.01 | M |  |  |  |
| LSP.SRB.01 | H |  |  |  |

### 7.2. Summary of Test Results

| Priority | Number of TCs | Exectued | Passed |
|---|---|---|---|
| High | 10 |  |  |
| Medium | 5 |  |  |
| Low | 1 |  |  |

### 7.3. Known Problems
### 7.4. Conclusion