# 1. Overview
This document contains the software design  descriptions for  Human Interface Device using 3D pointer project. This document provides the details of how the wHere software should be built. The details are represented by using graphical notations such as viewpoints, use case models, sequence diagrams, class diagrams, object behavior models and other supporting design information.

## 1.1 Scope
Our project HID is an 3D positioning project. HID is a system built on determining the locations of objects. System provides users to determine the location of the object to a specific location. There are many projects using positioning, especially gps systems, techniques that are used in many fields, but our project provides a data by analyzing the positions by means of the trilateration method. 

It’s an 3D positioning application which means that users need some sensors for this purpose. Users can easily use the system because the system positions itself and gives a 3D output to the screen. All the user has to do is to place the object in his or her hand at any point within the system frame where the sensors are located.

## 1.2 Purpose
This document aims to describe and visualize the design and architecture of wHere by using different viewpoints and describe the software system which is structured to meet the needs specified in SRS document. This document will be the primary reference for the implementation phase.
Topics covered include the following:

* Class hierarchies and interactions
* Data flow and design
* Design constraints and restrictions
* Design Concerns
* Design Elements
* Example Languages

In short, this document is meant to equip the reader with a solid understanding of the inner workings of Human Interface Device system.

## 1.3 Intended Audience
The Software Description document is intended for:

* Developers: by using the SDD, developers can easily understand the software and it helps developers to improve the current project features or add new features to existing system.
* Testers: by using the SDD, testers can find some bugs for their testing strategy. Instead of searching whole software program, testers can examine SDD.
* Users: by using the SDD, users can easily understand how to use the software. 

In this project our users can be anyone who uses HID application.

# 2. Definition

| Term | Definition |
| :--- | :--- |
| User | Person who can use the system. |
| Microcontroller | Control device which incorporates a microprocessor. |
| Technician | Person employed to look after technical equipment or do practical work. |
| GPS | Global Positioning System |
| UML Diagram | Unified Modeling Language (UML) is a standardized general- purpose modeling language in the field of object-oriented software engineering. The standard is managed, and was created, by the Object Management Group. UML 2.2 has 14 types of diagrams divided into two categories. Seven diagram types represent structural information, and the other seven represent general types of behavior, including four that represent different
aspects of interactions. |
| Software Requirements Specification (SRS) | A complete description of the behavior of a system to be developed and may include a set of use cases that describe interactions the users will have with the software. |
| SDD | Software Design Description which is the complete description of the design of system.  |
| Ultrasonic Sensor | Instrument that measures the distance to an object using ultrasonic sound waves. |

In this section, conceptual model for the SDD will be presented. This conceptual model mainly explains the context in which SDD is prepared.

## 3.1 Software Design In Context

In HID project, imperative approach will be used as a design method. Hence, it will be easier to implement the project and add possible future features. Method will help modularity, security and adaptability of the software. With imperative programming paradigm provides us: 

* Bugs-Free Code.
* Efficient Parallel Programming.
* Better Performance.
* Better Encaspulation.
* Increase Reusability.
* Better Modularity.
* Easy Lazy Evaluation.

## 3.2 Software Design Descriptions Within The Life Cycle

### 3.2.1 Incfluences On SDD Preparation

The key software life cycle product that drives this software design is the SRS we have prepared. All the details and requirements are taken from there in order to prepare this document.


### 3.2.2 Influences On Software Life Cycle Products

This SDD influences the content of  SRS  of  this project. It also has influences on the whole implementation phase of wHere application. More than that, the test documentation and test plans of the system are also influenced by the SDD. In addition, the contents of SDD is taken into consideration by the developers in order to develop test cases and test procedures.

## 3.2.3 Design Verification And Design Role In Validation

Test cases will be prepared after document phase. Verification of the software will be tested with these test cases and all parts will be evaluated. Success of the software system will be determined with test cases. After the results, validation of the software will be checked if requirements of the system are fulfilled or not.

#4 Design Description Information Content
