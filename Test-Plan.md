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



# 1 Introduction 

This test plan has been created to organize the testing processes to be applied for the Mobile Library Reservation System application. This document has been prepared in order to create a common language among the team members on the features to be tested or not, details about the test cases, workflow and methods planned to be tested.

## 1.1 Version Control






## 1.2 Overview
In this document, we aim to test the functionality of the mobile application pages and to check whether they fulfill the promises we indicated in the SRS and SDD phase of the project. Each of the pages in the Mobile Library Reservation System application will be subjected to a test.


## 1.3 Scope
This document includes test cases for login, registration, library listing, reservation,  table selection, filtering time slot information, library addition/deletion, QR code for reservation and user information pages. Each page and its functions will be examined in detail. This document explains test requirements, test cases, pass/fail criteria and detailed test cases. The aim of the  document is explaining what will be tested  and how test cases will be performed.

## 1.4 Terminology




# 2 FEATURES TO BE TESTED
The graphical user interface(GUI) of Mobile Library Reservation System  contains 17 pages, which the users( library member, librarian and admin) will use to interact with the application. In general, we classify the pages as Sign In(SI), Sign Up(SU), Make Reservation(MR) , List Reservation(LR), Continue(C), Search Table(ST), List Libraries(LL), Add Libraries(AL), Save Changes(SC)  and the User Information(UI) pages. Brief descriptions of all the major features to be tested are listed in below. Major feature there will be a Test Design Specification added at the end of this document.

## 2.1 Initial Page (IP)

## 2.2 Sign Up (SU) 
Library members enter an email and password. Then clicks the Sign Up button, and the account should be successfully created.

## 2.3 Sign In (SI) 
Users(library member, librarian or admin) enter their email and password. After clicking the Sign In button, the library member directs to the library member menu, librarian directs to librarian menu and admin directs to admin menu.


## 2.4 Make Reservation (MR)
Library Members click on the Make Reservation button from the library member main page. Then the user directs to the Make Reservation page. On this page, users choose a library and click the Continue button. Then, choose the date and time slot to filter empty seats in the library. If reservation is completed in a correct way, the system creates an QR code for the reservation.

## 2.5 List Reservation (LR)
After clicking the List Reservation button the user directs the List Reservation Page which includes all reservation information of the user made.

## 2.6 Admin Main Menu (AMM) 

# 3 FEATURES NOT TO BE TESTED
List all the features not to be tested and explain why?

# 4 ITEM PASS/FAIL CRITERIA
The criteria to decide when a test case passes and when it fails.

## 4.1 Exit Criteria
Under what conditions the testing of the product is considered successful is explained below. 
* 100% of the test cases are executed
* 95% of the test cases passed
* All High and Medium Priority test cases passed

# 5 REFERENCES

# 6 TEST DESIGN SPECIFICATIONS

## 6.1Initial Page (IP)
### 6.1.1 Subfeatures to be tested




























