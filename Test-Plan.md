## Test Plan, Test Design Specifications and Test Cases
## Mobile Library Reservation System

Burcu BİTER-201512015

Eda Gül SÜMER-201611050

Beyza YÜKSEL-201611066

Date: 16/04/2021


                                          TABLE OF CONTENTS

<!--Links-->

[1 Introduction](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#1-introduction)
* [1.1 Version Control](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#11-VersionControl)
* [1.2  Overview](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#12-Overview)
* [1.3  Scope](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#13-Scope)
* [1.4 Terminology](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#14-Terminology)

[2.FEATURES TO BE TESTED](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#2-FEATURES-TO-BE-TESTED)
* [2.1 Initial Page (IP)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#21-initial-page-ip)
* [2.2 Sign Up (SU)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#22-sign-up-su)
* [2.3 Sign In (SI) ](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#23-sign-in-si)
* [2.4 Make Reservation (MR)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#24-make-reservation-mr)
* [2.5 List Reservation (LR)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#25-list-reservation-lr)
* [2.6 Admin Main Menu (AMM) ](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#26-admin-main-menu-amm)

[3.FEATURES NOT TO BE TESTED](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#3-features-not-to-be-tested)

[4.ITEM PASS/FAIL CRITERIA](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#4-item-passfail-criteria)
* [4.1 Exit Criteria](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#41-exit-criteria)

[5.REFERENCES](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#5-references)

[6. TEST DESIGN SPECIFICATIONS](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#6-test-design-specifications)

* [6.1 Initial Page (IP)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#61-initial-page-ip)

* [6.2 Sign In (SU)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#62-sign-up-su)

* [6.3 Sign In (SI)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#63--sign-in-si)

* [6.4 Make Reservation (MR) ](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#64-make-reservation-mr)

* [6.5 List Reservation (LR) ](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#65-list-reservation-lr)

* [6.6 Admin Main Menu (AMM)](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#66-admin-main-menu-amm)

[7.DETAILED TEST CASE](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/wiki/Test-Plan#7-detailed-test-cases)



# 1 Introduction 

This test plan has been created to organize the testing processes to be applied for the Mobile Library Reservation System application. This document has been prepared in order to create a common language among the team members on the features to be tested or not, details about the test cases, workflow and methods planned to be tested.

## 1.1 Version Control

 ![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/Version.PNG)





## 1.2 Overview
In this document, we aim to test the functionality of the mobile application pages and to check whether they fulfill the promises we indicated in the SRS and SDD phase of the project. Each of the pages in the Mobile Library Reservation System application will be subjected to a test.


## 1.3 Scope
This document includes test cases for login, registration, library listing, reservation,  table selection, filtering time slot information, library addition/deletion, QR code for reservation and user information pages. Each page and its functions will be examined in detail. This document explains test requirements, test cases, pass/fail criteria and detailed test cases. The aim of the  document is explaining what will be tested  and how test cases will be performed.

## 1.4 Terminology

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/Terminology.PNG)





# 2 FEATURES TO BE TESTED
The graphical user interface(GUI) of Mobile Library Reservation System  contains 17 pages, which the users( library member, librarian and admin) will use to interact with the application. In general, we classify the pages as Sign In(SI), Sign Up(SU), Make Reservation(MR) , List Reservation(LR), Continue(C), Search Table(ST), List Libraries(LL), Add Libraries(AL), Save Changes(SC)  and the User Information(UI) pages. Brief descriptions of all the major features to be tested are listed in below. Major feature there will be a Test Design Specification added at the end of this document.

## 2.1 Initial Page (IP)
The start page contains basic buttons to interact with the application such as sign up and sign in.

## 2.2 Sign Up (SU) 
Library members enter an email and password. Then clicks the Sign Up button, and the account should be successfully created.

## 2.3 Sign In (SI) 
Users(library member, librarian or admin) enter their email and password. After clicking the Sign In button, the library member directs to the library member menu, librarian directs to librarian menu and admin directs to admin menu.


## 2.4 Make Reservation (MR)
Library Members click on the Make Reservation button from the library member main page. Then the user directs to the Make Reservation page. On this page, users choose a library and click the Continue button. Then, choose the date and time slot to filter empty seats in the library. If reservation is completed in a correct way, the system creates an QR code for the reservation.

## 2.5 List Reservation (LR)
After clicking the List Reservation button the user directs the List Reservation Page which includes all reservation information of the user made.

## 2.6 Admin Main Menu (AMM) 
Admin main menu includes functions such as adding, deleting, updating and listing libraries.

# 3 FEATURES NOT TO BE TESTED

Technical work related to the hardware of the mobile device will not be tested. Features such as reading the qr code, whether the device for reading the qr code is working or not, and whether the internet connection is working will not be tested during the test scenario.

# 4 ITEM PASS/FAIL CRITERIA
The criteria to decide when a test case passes and when it fails.

## 4.1 Exit Criteria
Under what conditions the testing of the product is considered successful is explained below. 
* 100% of the test cases are executed
* 95% of the test cases passed
* All High and Medium Priority test cases passed

# 5 REFERENCES

Group9_SRS_V1.0, March 29, 2021 

Group9_SDD_V1.0, March 29, 2021 


# 6 TEST DESIGN SPECIFICATIONS

## 6.1 Initial Page (IP)

### 6.1.1 Subfeatures to be tested

#### 6.1.1.1 Sign Up (IP.SU_BTN)
The Sign Up button directs the user to the Sign Up page.

#### 6.1.1.2 Sign In (IP.SI_BTN)
The Sign In button directs the user to the Sign In page.

###  6.1.2 Test Cases 
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.1.2.PNG)


## 6.2 Sign Up (SU)

### 6.2.1 Subfeatures to be tested

#### 6.2.1.1 Library Member (SU.LM)
Admin and  Librarian are registered in the system by the admin, but the library member must be registered in the system.

### 6.2.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.2.2.PNG)


## 6.3  Sign In (SI)

### 6.3.1 Subfeatures to be tested
#### 6.3.1.1 All Users (SI.AU)
All users are required to login to the system. Users log in with email and password.

### 6.3.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.3.2.PNG)



## 6.4 Make Reservation (MR)

### 6.4.1 Subfeatures to be tested

#### 6.4.1.1 Continue (MR.C_BTN)
In the Make Reservation page, a library list appears to users. Users should choose a library from the list then click the Continue button to choose date and time slot.

#### 6.4.1.2 Search Table (MR.ST_BTN)
After the user chooses a library from the list and clicks the Continue button. Users should select date and time slots. Then the user clicks the Search Table button to scan empty tables.

#### 6.4.1.3 Make Reservation(MR.MR_BTN)
After the user chooses an empty table for reservation, clicks the Make Reservation Button. Then,  a QR is created for the reservation by the system.

### 6.4.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.4.2.PNG)

## 6.5 List Reservation (LR)

### 6.5.1 Subfeatures to be tested

#### 6.5.1.1 Library Member (LR.LM)
After clicking the List Reservation button the user directs the List Reservation Page which includes all reservation information of the user made.

#### 6.5.1.2 Librarian(LR.LB)
After clicking the List Reservation button the librarian directs the List Reservation Page which includes all reservation information of the user made for the librarian’s library.

#### 6.5.1.3 QR Code (LR.QR)
User clicks the QR button near the reservation and accesses the QR Code page which includes the QR Code of the reservation. This QR code should include library, time and table information of the reservation.

#### 6.5.1.4 Cancel Reservation (LR.CR)
User clicks the “ X” button near the reservation and a warning appears on the page. It asks the user whether to cancel the reservation or not. If a user wants to cancel a reservation, the reservation will be canceled and the table and time slot will be empty in the database.

### 6.5.2 Test Cases
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.5.2.PNG)

## 6.6 Admin Main Menu (AMM)


### 6.6.1 Subfeatures to be tested

#### 6.6.1.1 List Libraries (AMM.LL_BTN)
After clicking the list libraries button, the admin is directed to the library list page that includes all libraries .

#### 6.6.1.2 Delete Library (AMM.DL_BTN)
It is the process of deleting a library from the system of the administrator user. In order to delete the library, click on yes or no option after selecting the library name to be deleted.	

#### 6.6.1.3 Add Library (AMM.AL_BTN)
It is the process of deleting a library from the system of the administrator user. In order to delete the library, click on yes or no option after selecting the library name to be deleted.

#### 6.6.1.4 Save Changes (AMM.SC_BTN)
It is the process of changing the status of the existing library in the admin system. A specific date and time slot must be entered to change the status of the current library in the system. Later, the user must select one of the open and closed options in the status bar. If all information is entered and clicked Save changes button, changes are saved to the system.
### 6.6.2 Test Cases

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.6.2-1.PNG)
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/6.6.2-2.PNG)

# 7 Detailed Test Cases


## 7.1  SU.LM.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/SU.LM.01.PNG)

## 7.2 SU.LM.02  
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/SU.LM.02.PNG)

## 7.3 SI.AU.01

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/SI.AU.01.PNG)

## 7.4 SI.AU.02

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/SI.AU.02.PNG)

## 7.5  MR.C_BTN.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.C_BTN.01.PNG)

## 7.6 MR.C_BTN.02

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.C_BTN.02.PNG)


## 7.7 MR.ST_BTN.01

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.ST_BTN.01.PNG)

## 7.8 MR.ST_BTN.02
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.ST_BTN.02.PNG)

## 7.9  AMM.DL_BTN.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.DL_BTN.01.PNG)

## 7.10 AMM.DL_BTN.02

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.DL_BTN.02.PNG)

## 7.11 AMM.AL_BTN.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.AL_BTN.01.PNG)

## 7.12 AMM.AL_BTN.02
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.AL_BTN.02.PNG)

## 7.13 AMM.SC_BTN.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.SC_BTN.01.PNG)

## 7.14 AMM.SC_BTN.02
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/AMM.SC_BTN.02.PNG)

## 7.15 LR.LM.01

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/LR.LM.01.PNG)
## 7.16 LR.LB.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/LR.LB.01.PNG)

## 7.17 LR.QR.01

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/LR.QR.01.PNG)
## 7.18 LR.CR.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/LR.CR.01.PNG)

## 7.19 LR.CR.02
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/LR.CR.02.PNG)

## 7.20 MR.MR_BTN.01
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.MR_BTN.01.PNG)

## 7.21 MR.MR_BTN.02
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/images408-TestCase/MR.MR_BTN.02.PNG)












































