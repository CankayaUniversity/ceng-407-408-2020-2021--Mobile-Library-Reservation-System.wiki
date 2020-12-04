#[Abstract]
![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/Content1_SRS.png)

![](https://github.com/CankayaUniversity/ceng-407-408-2020-2021--Mobile-Library-Reservation-System/blob/main/Content2_SRS.png)

# Abstract

This document contains the software requirements specification of the Mobile Library Reservation System project, which has the mission of users to create membership through the mobile application and to keep and change the reservation information on the firebase.

This document is prepared according to IEEE STD 830-1998, IEEE Recommended Practice for Software Requirements Specifications. This document includes the product perspective, user interfaces, product functions, user characteristics, system assumption and constraints, system requirements and more.

Keywords: Mobile Library Reservation, Software Requirements Specification, Library Member, Librarian, System Requirements Specifications

# 1 Introduction 

The following subsections are an overview of the entire Software Requirements Specification (SRS) document.
1.1 Purpose 
This document provides a technical description of all software requirements of the Mobile Library Reservation System. The document will not only define the product functions, user interfaces, product functions, user characteristics, system constraints, and specific system requirements, but also serve as a basis for the Software Design Document that will be prepared according to IEEE 830 [1]. This SRS is prepared to establish communication between the acquirers, users (Admin, Librarian, Library Members), and the software development team.
1.2 Scope
The mission of the project is to enable users who are members of the library to make reservations online through the mobile application and to check the availability of the library selected from the listed libraries and make it easier for them to make reservations. In order to make a reservation, users must complete their membership process and log into the system. When the users enter the mobile application, they select one of the libraries in their city. Then, they check the occupancy rate and make a reservation for their desired study desk in case of any space in the desired date and time slot. When the reservation is made, a special QR code is assigned to the users by the system. Users can enter the library by having the QR code read into the system at the library entrance. MLRS will be accessible only to registered users. Thanks to this application, users will be able to access the libraries of their city online. The objectives of the project are:
- To create an effective communication channel between the library and its members.
- To make reservations quickly and easily.
- To facilitate reservation tracking via QR code.
- To create a healthy working environment by ending the look for an empty study desk
- To avoid wasting time by reducing queuing in libraries.
- To encourage compliance with reservations by creating a punishment system
- Ensuring data privacy and security
While developing this project in line with our purposes, we prefer React Native language to be used on both IOS and Android devices. We will keep the information on Google Firebase.
1.3 Definitions, Abbreviations, Acronyms
SRS: Software Requirements Specification
SDD: Software Design Document
MLRS: Mobile Library Reservation System
ORS: Online Reservation System
QR: Quick Response
IOS: IPhone/iPad OS
OC: Online Chat
OS: Operating System
IDE: Integrated Development Environment 

## 1.4 Reference

[1] IEEE Std 1016-1998, Recommended Practice for Software Design Description.

## 1.5 Overview 

In the first part of this document we explained why SRS is necessary and gave a brief description about the project. The remaining chapters and their contents are listed below.
In section 2, we explained product perspective, product functions, user characteristics, system constraints, assumptions and dependencies.
In section 3, we explain specific requirements for the project. External requirements, functional requirements, performance requirements, security requirements and design constraints will be explained. Also, we mention software system attributes in this section.

# 2 Overall Description  

This section describes the general factors affecting MLRS and their requirements. This part of the SRS provides a background for the requirements to be easily understandable.  Detailed definitions can be found in Chapter 3 of the SRS.

## 2.1 Product Perspective 

### 2.1.1 System Interfaces

