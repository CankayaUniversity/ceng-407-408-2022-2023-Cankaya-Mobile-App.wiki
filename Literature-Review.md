## Contents
* Abstract
* Introduction
* Literature of QR Technology
* Main Findings
* Challenge Areas in QR Code Technology
* Conclusion
* References
## Abstract
There is a growing literature on Mobile Application Technologies for universities to use in general and especially for student tracking. One important area of work, there is a lot of project work that will save students from wasting time by signing papers one by one in the classroom to find out who is in the classroom and who is not. But most of these studies are old, incomplete, or out of date. In this paper, we survey the QR Code Attendance Control literature to evaluate how this field has been studied from a technological perspective. We identify 28 works that have appeared in QR Technology and QR Attendance literatures. We provide an analysis of the different studies with different features about attendance taking. The survey concludes with a full bibliography including short summaries of each paper. We analyzed the projects made in this field and the technologies they used by dividing them into sections.

# 1. Introduction
Due to the development of technology day by day and the digitalization of our world, many old-fashioned works done with human power in many fields can now be done faster and more easily by computers. We have chosen the mobile application project that we aim to prepare for our school, taking this matter into consideration.

At our school, attendance is taken by signing the signature paper. After finding the idea that attendance can be taken with QR technology instead, we saw that this is possible because of our literature research. In this way, we think that the attendance process will be faster and more hygienic without causing paper waste. Another issue is about the identity check of the students while the school buses enter the school. This process is done by the security guards entering the services and having each student's identity read to the device with the device in their hands. For shuttles that arrive at school at almost the same time each morning, this process takes too long due to the lack of devices and security guards. To minimize this waste of time, we aim to provide identity control by using QR technology within the services. Finally, we aim to ensure that the course evaluation questionnaires distributed before the final exams are filled through our application. In this way, we want to prevent the waste of paper and the loss of time caused by entering these surveys into the system.

Our aim is to learn more about the technologies we need to use in realizing these project ideas. As a starting point, we have conducted a literature survey revealing the current state of academic literature surrounding QR Attendance. In the literature, there are studies conducted with many different features and technologies in this field. In doing so, we have gained insight on what aspects or technologies have already been studied or deployed.

The organization of this paper is reflective of our process of understanding and gaining insight by reviewing previous works in the field of attendance practice. Section 2 provides an overview of the topics of the articles we selected and our criteria for choosing these articles. Section 3 addresses the studies that have been done in the past and the features of these studies and the technologies used in detail. Section 4 mentiones the challenges that comes within the QR Technology. In Section 5, we summarized why we chose this topic in our project and our conclusion.

# 2. Literature of QR Technology 
This study aims to summarize the QR technology research literature that relates to mobile app technologies and QR Attendance. We considered research that directly addresses the QR Attendance in the developing world after gaining general information about QR Technology. Our criteria for including a paper require that it touch previous studies related to our project subject and the technologies we aim to use. As technology develops rapidly, we chose to review the recently shared ones while researching articles.
## 2.1 Methodology
In this section, we describe our process to define a relevant list of papers. Our approach is like strategies adopted by other literature reviews within QR Attendance. In addition to the literature that used QR technology for attendance, we also examined the literature using different technologies such as face reading, fingerprint, Bluetooth for taking attendance.
## 2.2 Topic Areas Studied
We searched for the best publications and projects among mobile applications related to attendance, including human-mobile application interaction, mobile computing, and current technologies, where people attendance and people's attendance is tracked.

As expected, many different technologies and software languages have been used in previous or ongoing projects, and there are or are being made many applications offered to the user with different interfaces. We think that the reason for this may be Covid-19 as well as the digitalizing world. Because it may not be very hygienic for a whole class to pass the same paper in their hands. On the other hand, there is no software language, technology, and direct student-teacher oriented application existing similar to what we intend to do.

# 3. Main Findings
When searching for studies with a focus on QR attendance, our overall impression is that the existing mobile app is sparse.

When we examine many projects and articles, we see that many technologies (Fingerprint, voice recognition, face recognition, QR reading, etc.) and many software languages and software frameworks (JavaScript, Java, Python, etc.) have been used from the old to the new. However, these remained as a rather incomplete, unsustainable, or useless project. Universiti Teknologi Petronas (UTP) [9] and Multimedia University [10] in Malaysia, used the absentee tracking technology with this QR code. It is not difficult to foresee that over time, most universities will have their own application and that online attendance will be tracked through that application. Over time, not only universities but also businesses will want to use it for the entry-exit tracking of their employees. Let's look at the projects we found in general:

One of the projects developed a project on the Android system, not for iOS [1]. After the application saves the barcode or QR code it reads to the database and stores it, it gives it to the user as XLS and CSV document output if requested. SQLite Database is used as database. In another project, which is like this project, differently, GPS was added [3]. Different databases are used in some projects, like MySQL [4].

In another project, an application was developed that works on both android and iOS [2]. There is MongoDB with NoSQL in the technology stack, which performs high-performance data logging and flexible data modeling for the database. It has a modular structure with Single Page Application (SPA) in Angular, which divides the application into parts and enables it to be reusable, and it is easy and fast to develop projects with third-party frameworks. It also uses Node.js, which is compatible with JavaScript and enables new updates. Mobile applications use a cross-platform language named React Native that enables fast testability, a high user experience, and compatibility with the JavaScript back-end. MongoDB, Angular for the web interface, and a Node.js server for Create, Read, Update, Delete, operations on cloud databases are implemented. It runs on "localhost" and includes Angular, which provides the interface for the participant, there is also a Node.js server that enables network operations, attendance listing, or sending data. App is executed by the local IP address of the attendance network (For example, 192.168.1.2), and it contains the Node.js server that receives the incoming attendance requests. And if the participant’s device does not support biometric recognition, an alternative React Native application with face recognition is also available.

There are only applications written for iOS on the internet [5]. PHP was used as the software language and MySQL DBMS was used as the database. 
To compile all the technologies used in this Attendance in general:
### 3.1. Fingerprint Recognition Based
Most of the research has demonstrated that fingerprint or hand gesture recognition is a highly suitable method for an attendance management system. The method of digitally comparing one or more unknown fingerprints to a collection of known and unknown fingerprints in the database is known as automated fingerprint recognition. A particular finger assumption device that is used as a component of a special finger impression attendance framework was described by Mohamed and Raghu [6]. The students may check their essence by placing their fingertips on the device's sensor. But because fingerprint scanners can't always identify something the first time, this framework lacks viability. Soewito et al. [8] presented an attendance system employing smartphone GPS and fingerprint technologies. The method takes a lot of time since it makes use of fingerprint recognition.
### 3.2. GPS-based Attendance System
Global Positioning System, or GPS, enables us to determine a person's location and direction at any time, any place on Earth. In terms of knowing where humans are and how to go to other areas, people still Bawar Ali Abdalkarim and Devrim Akgün, A Literature Review on Smart Attendance Systems, ICAENS 2022, Konya, Turkey 1570 need objects in the sky, but now satellites utilize them. In their work, Kumar and Kumar [11] presented a creative location-based time and attendance monitoring system that was deployed on an Android mobile app. The use of smartphones helps to reduce the need for additional biometric scanning equipment. Components of the organization include a specific location, which may be located using GPS. The GPS on mobile phones determines each student's place, and these locations are crucial for some time and attendance tracking.
### 3.3. Barcode / QR code Based
An associated barcode is a graphical way to represent data that machines regarding the item can read. A quick Response Code, sometimes known as a QR code, is comparable to a barcode. However, it holds data in both two perpendicular directions because of its two-dimensionality. As a result, a QR code may store several times more data than a barcode. Discussing a system for automating student attendance was introduced by Noor et al. [12]. Everyone in this system has a unique ID that is assigned a barcode that the mobile app can scan. Each user in this system has an individual ID with a barcode that the mobile app may scan. One of the drawbacks of this approach was that a single student may trick it by using the IDs of the other students in the arrangement. 

Another approach depends on gathering attendance and updating data in one area. The suggested method, which was built utilizing QR code technology and is based on research by Sutar et al. [13], is a smart attendance system that would speed the attendance process by creating and scanning QR codes. The system runs as an application on mobile devices and is built on QR Technology. Moreover, to assure student attendance in the course, Sunaryono et al. suggest "an Android-based course attendance system using face recognition." [14]. The course information is encoded into a QR code and presented from the front of the class. The student is just required to use their phone to take a photo of their face and display a QR code. The picture will subsequently be transmitted to the server to manage the attendance.
### 3.4. Face Recognition Based
The idea of finding human faces in referenced photographs or videos is known as face detection. A face recognition system is a type of tech that can compare face images from a video or photograph to a database of known and unknown faces. The Face, Recognition-based Attendance Management System, was developed by Smitha to develop an organized classroom attendance system using face recognition methods [18]. Through facial ID, the system can record involvement. Through a camera, it finds faces and then recognizes them. The system is split into two parts: facial recognition and detection. Using the Local Binary Pattern Histogram (LBPH), the system will identify faces of students in the livestreamed video from the class and, if the recognized face is found in the database, will mark their attendance. 

Face recognition technology was also discussed by Varadharajan et al. in their paper. They placed a camera inside the class, using this technique to take pictures. The attendance is registered as a present after faces are found and identified in the database. Parents are informed of a student’s disappearance if their attendance is noted as absent [21]. 

The research by Chandramouli et al. [17], wherein they utilized NVIDIA's Jetson Nano, is one of many that tries to modernize how attendance is managed in a certain method and even the parameters for time management. The device is set in the class, where the names and photos of the students are held. Open CV is used to obtain the photos. The processor board would be NVIDIA Jetson Nano's Developer kit. A Haar classifier is used to identify faces once the extraction has been processed. They subsequently identified with the aid of the LBPH Algorithm. An Excel spreadsheet is generated and refreshed hourly with data from the appropriate class teacher. 

Ofualagba et al. [25] suggested a system named Automated Student Attendance Management System Using Face Recognition that highlights the use of Cloud Computing (CC) technological concepts to boost the performance of face identification methods. The FACECUBE system, which is suggested here, uses facial recognition to take attendance. The system provides students, instructors, and administrators with online features. However, putting this system together involves several steps, including purchasing new hardware and software. 

Susanto et al. [15] were attempted to perform a slightly different type of research concerning the detection of face recognition of lecturers who are present in the application system via an Android device. They make a connection with face recognition detection and, after that, save it to the database that was used as information about the presence of lecturers who are teaching. The local binary pattern histogram (LBPH) classifier approach, which may be used as a strategy in the attendance system of lecturers to be more efficient and productive, is used to evaluate the facial recognition system. 

An open-source, generic application for assessing daily attendance using face recognition and making use of the Android system was proposed in the Hava et al. [22] study. Almost every institution may readily get it at no cost. With this suggested solution, Google Sheets are automatically created and available to the institution with no effort. The system involves facial identification and recognition algorithms to identify individual students and record their participation. 

Prangchumpol mentions in his research, "Face Recognition for Attendance Management System Using Multiple Sensors," [16] that his performance still falls short when it comes to accurately identify students' faces and that he is still unable to confirm or rectify the data when a mistake occurs in class. Therefore, he seeks to improve the efficiency of the face recognition-based attendant system and make the system's principles simple for students to understand. This sort of validation aims to discover how to detect faces utilizing the Android Face Recognition with Deep Learning approach. The database is linked to the web server using cloud storage. 

Alburaiki et al. [19] developed a methodology that solved three key elements: First, using mobile phone cameras and automatically recognizing and analyzing faces. The second is a machine-learning-based facial recognition API. Lastly, maps API. The outcome demonstrates that face recognition has attained high accuracy in identifying students' faces even in unfavorable conditions. The system displayed practical examples of responses by marking the student's attendance after identifying the student's face and location, as well as the lecturer has the option to access a report of submitted attendance.

A portable attendance system that could be accessed from any location at any time inspired Salac's study [23]. Without carrying paper and PCs, the lecturer may simply verify attendance using an Android smartphone. The students' Android phones make it simple for them to check their attendance information. Additionally, SMS technology is employed to ensure the safety of the students and to notify families about their child's attendance. Face recognition is also used to establish a proper attendance record. A particular student's face is detected and recorded as present in the database using the Android device's camera. When necessary, attendance reports could also be formed.
### 3.5. Android-Based Authorized ID and Password
Android OS was developed mainly for touch mobile devices. It is based on a slightly different version of the Linux kernel and other open-source applications. You can be prompted to sign up or sign in each time you use an android-based smartphone and visit an application or website. Typically, a login/password creation request can be made for you. Now that this procedure is so popular, some users may register their accounts without giving attention to their password because it has practically become part of the routine. Unfortunately, if a user picks poor credentials, there is much risk. Hameed [20] developed and put into use an intelligent Android-based attendance system. The technology creates attendance data automatically and offers a quicker, more economical, and accessible solution for tracking online student attendance. The three characteristics of the attendance system are the admin account, which can log in and change the database; the instructor account, which can mark students as the present; and the reporter which can verify attendance records and report all duties.

The course instructor will be ready to obtain attendance with ease using phones with Android OS which has been developed to save attendance both on the device and servers, as well as to Verify statistics and print a paper version according to Islam et al. [24] paper. Their system can record attendance, mark invaders' admission, calculate attendance percentages, and send emails and Text Messages to the parents to keep them informed about their child's enrolment at the Institution using the stored data. The proposed system allows internet access at any time and from any location, which might greatly help course instructors take care of their student's attendance.

An attendance management system was developed by Kumbhar et al. [26] to address issues with class attendance using Android devices. Both students and teachers must install APKs on their phones to access the system. They also received a unique ID and password. Students must fill out the application with their information and their parents. The student may register their attendance with only one click after the program is started by the lecturer and is ready for use during attendance checking. Both weekly and monthly attendance records are available for lecturers. Parents are informed about their student’s attendance through SMS each month.
### 3.6. Android-Based RFID
Some researchers refer to RFID as a more straightforward form of the NFC (Near field communication) technology that many Android devices utilize for digital payments. Souza et al. [27] explores numerous frameworks put up for board involvement using different improvements. The board is advised to use another form of participation specifically for ordinary level institutions in consideration of this discussion. The proposed model includes components for mobile applications and RFID. The RFID component is suggested for documenting student engagement in the database at the back end. The application portion is intended to give their families attendance information. When there is no electricity or not many resources to send by the RFID component, the application part is used as a backup to track the attendance.
# 4. Challenge Areas in QR Code Technology
* Open Research Challenges: Since QR codes are not human-readable, users must first decode them in order to determine whether the content may be trusted. Users still struggle to determine how trustworthy a URL is once it has been decoded.
* Security Awareness Challenges: The most popular QR code readers for Android have been examined, and it was discovered that the majority of them do not effectively recognize phishing attempts.
1. Phishing: In a barcode phishing attack, the attacker tries to obtain private information from a user, such as their login information and credit card number, by encoding a malicious Web address inside the barcode that directs them to a fake Web page, typically a login Web page, that strongly resembles the real one.
2. Malware propagation: This is usually accomplished via an exploit kit, which analyzes the device's fingerprints to choose the optimal exploit and malware.
3. Barcode tampering and counterfeiting: Since 2D barcodes are frequently used in advertising and e-commerce to identify specific product information or to carry out the purchasing procedure, an attacker can profit from the company's good name by pasting phony 2D barcodes on the genuine posters.
4. Reader applications attacks: Many 2D barcode scanner programs ask users for full access to their smartphone's location, contact list, and photo gallery during the installation process. An attacker may be able to get sensitive user information if a reader application has a bug that can be used by a specifically created barcode.

In addition to all these mentioned problems, as a security vulnerability a student in the classroom can share the QR code used for attendance with an absent student, causing problems in QR attendance system.
# 5. Conclusion
As we mentioned in Section 3, many different projects can be done with many different technologies and many software languages. It is a bit difficult to see a project that has just come into effect, there are not many examples apart from a few examples. There may be more than one reason for this; The financial situation in the project, the opportunities provided, the companies-institutions-people that support the project, etc. But we know that the more technology is used in this project, the more money, the more time, and the more problems there will be. It has always been a better choice to provide a solution to the user with the simplest and most effective way, such as a QR code.
## References
[1] Xiong Wei, Anupam Manori, Nandgopal Devnath, Nitin Pasi, Vivek Kumar. (2017, July). QR Code Based Smart Attendance System. Researchgate. https://www.researchgate.net/publication/318779349_QR_Code_Based_Smart_Attendance_System

[2] Alparslan Çay, Doğan Kasas, Müge Erel-Özçevik. (2021, November 26). Attendance as a Service:
A Multi-Layered System Design in Attendance Applications for Covid-19. Dergipark. 
https://dergipark.org.tr/en/download/article-file/2099062

[3] Zakiah Ayop, Chan Yee Lin, Syarulnaziah Anawar, Erman Hamid, Muhammad Syahrul Azhar. (2018, January). Location-aware Event Attendance System using QR
Code and GPS Technology. Researchgate. 
https://www.researchgate.net/profile/Zakiah-Ayop/publication/327985848_Location-aware_Event_Attendance_System_using_QR_Code_and_GPS_Technology/links/5bd80eac4585150b2b90e8c8/Location-aware-Event-Attendance-System-using-QR-Code-and-GPS-Technology.pdf

[4] Arpankumar Patel, Ansel Joseph, Shubham Survase, Rohini Nair. (2019, April 24). Smart Student Attendance System Using QR Code. SSRN. 
https://deliverypdf.ssrn.com/delivery.php?ID=300072021025000065098084105117112113025005005004070018073118113117026088108021104109117103025024123046008106067102002006011127017060093009000093102093006007107009022017093095120093020087101090029003020127076095100004084098106069112113004107089119082101&EXT=pdf&INDEX=TRUE

[5] M.V. Stupina, K.V. Anistratenko, L.O. Pazina. (2021). Using the QR code as a means of automating the process of accounting for attendance at educational classes. Iopscience. 

https://iopscience.iop.org/article/10.1088/1742-6596/2131/2/022077/pdf
[6] B. K. P. Mohamed and C. V. Raghu, “Fingerprint Attendance System for Classroom Needs,” in 2012 Annual IEEE India Conference, INDICON 2012, 2012, doi: 10.1109/INDCON.2012.6420657

[7] Kabir Singh Lamba, Kunwarpreet Singh, Mankirat Singh, Mandeep Singh, Dr.Amandeep Kaur. (2022, Aug 3). Online Attendance Face Recognition and QR Code Monitoring. SSRN. 
https://deliverypdf.ssrn.com/delivery.php?ID=532027087112028095069095127097072064125038025041033038028113125066101127030086109120054039021017001031114109124079029010122090046013057000041106029091065117097030089049012085003010085019108068101102087069006119028116123103109031072019092112000127070119&EXT=pdf&INDEX=TRUE

[8] B. Soewito, F. L. Gaol, E. Simanjuntak, and F. E. Gunawan, “Attendance System on Android Smartphone,” in ICCEREC 2015 - International Conference on Control, Electronics, Renewable Energy and Communications, 2015, pp. 208–211. doi: 10.1109/ICCEREC.2015.7337046.

[9] Study International Staff. (2018, Feb 13). Now there’s no skipping class: Unis in Malaysia use QR codes to mark attendance. Studyinternational. 
https://www.studyinternational.com/news/unis-use-qr-codes-mark-attendance-now-theres-no-skipping-class/

[10] Awareness. (2022, June 21). Class Attendance Using QR Code is Now Available in MMU Mobile App. Nice.mmu.edu.my. 
https://nice.mmu.edu.my/2022/06/class-attendance-using-qr-code-is-now-available-in-mmu-mobile-app/

[11] Y. N. S, A. Kumar, and N. R. Kumar, “Location Based Smart Attendance System Using GPS,” Ann. Rom. Soc. Cell Biol., vol. 25, no. 2, pp. 4510–4516, 2021, [Online]. Available: http://annalsofrscb.ro

[12] S. A. M. Noor, N. Zaini, M. F. A. Latip, and N. Hamzah, “Android-Based Attendance Management System,” in 2015 IEEE Conference on Systems, Process and Control (ICSPC), 2015, pp. 118–122.

[13] H. Sutar, S. Chaudhari, P. Bhopi, and D. Sonavale, “Automated Attendance System,” Int. Res. J. Mod. Eng. Technol. Sci., vol. 04, no. 04, 2022
[14] D. Prangchumpol, “Face Recognition for Attendance Management System Using Multiple Sensors,” in Journal of Physics: Conference Series, 2019, vol. 1335, no. 1, doi: 10.1088/1742-6596/1335/1/012011.

[15] F. Susanto, F. Fauziah, and A. Andrianingsih, “Lecturer Attendance System using Face Recognition Application an Android-Based,” J. Comput. Networks, Archit. High Perform. Comput., vol. 3, no. 2, pp. 167–173, 2021, doi: 10.47709/cnahpc.v3i2.981.

[16] D. Prangchumpol, “Face Recognition for Attendance Management System Using Multiple Sensors,” in Journal of Physics: Conference Series, 2019, vol. 1335, no. 1, doi: 10.1088/1742-6596/1335/1/012011.

[17] B. Chandramouli, S. A. Kumar, C. V. Lakshmi, G. B. Harish, and P. A. Khan, “Face Recognition Based Attendance System Using Jetson Nano,” Int. Res. J. Mod. Eng. Technol. Sci., vol. 3, no. 8, 2021.

[18] P. S. H. Smitha, “Face Recognition based Attendance Management System.,” Int. J. Eng. Res. & Technol., vol. 9, no. 05, 2020.

[19] V. Somasundaram, M. Kannan, and V. Sriram, “Mobile Based Attendance Management System,” Indian J. Sci. Technol., vol. 9, no. 35, pp. 1–4, 2016, doi: 10.17485/ijst/2016/v9i35/101807.

[20] M. A. J. Hameed, “Android-based Smart Student Attendance System,” Int. Res. J. Eng. Technol., vol. 12, pp. 2356–2395, 2017.

[21] E. Varadharajan, R. Dharani, S. Jeevitha, B. Kavinmathi, and S. Hemalatha, “Automatic Attendance Management System using Face Detection,” in 2016 Online international conference on green engineering and technologies, 2016.

[22] V. Hava, S. Kale, A. Bairagi, C. Prasad, S. Chatterjee, and A. Varghese, “Free & Generic Facial Attendance System using Android,” Int. Res. J. Eng. Technol., vol. 06, no. 09, p. 6, 2019.

[23] D. M. V. Salac, “PRESENT: An Android-Based Class Attendance Monitoring System Using Face Recognition Technology,” Int. J. Comput. Sci. Res., vol. 2, no. 3, pp. 102–115, 2018, doi: 10.25147/ijcsr.2017.001.1.28.

[24] M. M. Islam, M. K. Hasan, M. M. Billah, and M. M. Uddin, “Development of Smartphone-Based Student Attendance System,” in 5th IEEE Region 10 Humanitarian Technology Conference 2017, 2018, vol. 2018, doi: 10.1109/R10-HTC.2017.8288945.

[25] O. Godswill, O. Osas, O. Anderson, I. Oseikhuemen, and O. Etse, “Automated Student Attendance Management System using Face Recognition,” Int. J. Educ. Res. Inf. Sci., vol. 5, no. 4, pp. 31–37, 2018.

[26] A. A. Kumbhar, K. S. Wanjara, D. H. Trivedi, A. U. Khairatkar, and D. Sharma, “Automated Attendance Monitoring System using Android Platform,” Int. J. Curr. Eng. Technol., vol. 4, no. 2, pp. 1096–1099, 2014, [Online]. Available: International Journal of Current Engineering and Technology

[27] J. D. W. S. Souza, S. Jothi, and A. Chandrasekar, “Automated Attendance Marking and Management System by Facial Recognition Using Histogram,” in 2019 5th International Conference on Advanced Computing and Communication Systems, ICACCS 2019, 2019, doi: 10.1109/ICACCS.2019.8728399.

[28] Awareness. (2022, June 21). Class Attendance Using QR Code is Now Available in MMU Mobile App. Nice.mmu.edu.my. 
http://dspace.unive.it/bitstream/handle/10579/15022/956262-1208160.pdf?sequence=2


