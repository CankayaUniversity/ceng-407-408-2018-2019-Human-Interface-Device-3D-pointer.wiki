# 1. Overview
This document contains the software design  descriptions for  Human Interface Device using 3D pointer project. This document provides the details of how the wHere software should be built. The details are represented by using graphical notations such as viewpoints, use case models, sequence diagrams, class diagrams, object behavior models and other supporting design information.

## 1.1. Scope
Our project HID is an 3D positioning project. HID is a system built on determining the locations of objects. System provides users to determine the location of the object to a specific location. There are many projects using positioning, especially gps systems, techniques that are used in many fields, but our project provides a data by analyzing the positions by means of the trilateration method. 

It’s an 3D positioning application which means that users need some sensors for this purpose. Users can easily use the system because the system positions itself and gives a 3D output to the screen. All the user has to do is to place the object in his or her hand at any point within the system frame where the sensors are located.

## 1.2. Purpose
This document aims to describe and visualize the design and architecture of wHere by using different viewpoints and describe the software system which is structured to meet the needs specified in SRS document. This document will be the primary reference for the implementation phase.
Topics covered include the following:

* Class hierarchies and interactions
* Data flow and design
* Design constraints and restrictions
* Design Concerns
* Design Elements
* Example Languages

In short, this document is meant to equip the reader with a solid understanding of the inner workings of Human Interface Device system.

## 1.3. Intended Audience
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
| UML Diagram | Unified Modeling Language (UML) is a standardized general- purpose modeling language in the field of object-oriented software engineering. The standard is managed, and was created, by the Object Management Group. UML 2.2 has 14 types of diagrams divided into two categories. Seven diagram types represent structural information, and the other seven represent general types of behavior, including four that represent different aspects of interactions. |
| Software Requirements Specification (SRS) | A complete description of the behavior of a system to be developed and may include a set of use cases that describe interactions the users will have with the software. |
| SDD | Software Design Description which is the complete description of the design of system.  |

In this section, conceptual model for the SDD will be presented. This conceptual model mainly explains the context in which SDD is prepared.

## 3.1. Software Design In Context

In HID project, imperative approach will be used as a design method. Hence, it will be easier to implement the project and add possible future features. Method will help modularity, security and adaptability of the software. With imperative programming paradigm provides us: 

* Bugs-Free Code.
* Efficient Parallel Programming.
* Better Performance.
* Better Encaspulation.
* Increase Reusability.
* Better Modularity.
* Easy Lazy Evaluation.

## 3.2. Software Design Descriptions Within The Life Cycle

### 3.2.1. Incfluences On SDD Preparation

The key software life cycle product that drives this software design is the SRS we have prepared. All the details and requirements are taken from there in order to prepare this document.


### 3.2.2. Influences On Software Life Cycle Products

This SDD influences the content of  SRS  of  this project. It also has influences on the whole implementation phase of wHere application. More than that, the test documentation and test plans of the system are also influenced by the SDD. In addition, the contents of SDD is taken into consideration by the developers in order to develop test cases and test procedures.

### 3.2.3. Design Verification And Design Role In Validation

Test cases will be prepared after document phase. Verification of the software will be tested with these test cases and all parts will be evaluated. Success of the software system will be determined with test cases. After the results, validation of the software will be checked if requirements of the system are fulfilled or not.

# 4. Design Description Information Content

## 4.1. Introduction

Software Design Description of the HID gives information about how HID will be designed and implemented. SDD identification, design viewers, design elements, design rationale, design languages are topics which will be described.

## 4.2. SDD Indentification

This document is a first version of System Design Description for this project. Draw.io is used for drawing diagrams. Organization of the project team and date of the report are given in cover page of SDD. In the first section an overview of SDD is given. Scope of the SDD report refers to the section 1.1, Purpose of the SDD report refers to section 1.2 and Intended Audience of this document refers to section 1.3. For design conceptual model for software design descriptions refer to the section 3. Lastly, for the design viewpoints including context, composition, logical, information, patterns use, interface, interaction, state dynamics and resource viewpoints refer to the section 5.

## 4.3. Design Stakeholders And Their Concerns

In HID, design stakeholders are the developer team of HID and their advisors. Our design stakeholders are the people who know and understand software development and our stakeholders are the part of the development. Our stakeholders’ concerns are listed below:

* The implementation should be safe, secure, maintainability and open to future changes.
* The codes for system operation shall be easy to read and use.
* The desired results should be obtained from the developed system.
* System usage should be simple and efficient.
* New features should be applicable and developable into HID, so software must be proper for it.

## 4.4 Design Views

Representing the diagrams of view, UML is used. Design views of this SDD are design rational, contextual, composition, interface, logical and interaction views. These design views are governed by design viewpoints that are explained in section 5.

## 4.5. Design Elements

The main design elements are entities, attributes and some other member associated with communication and relations between modules and user of our project. These main design elements are defined inside the related viewpoints in detail in section 5.

### 4.5.1. I/O Handling Component

Users make their connections all of components of wHere through I/O handling component.

### 4.5.2. Programming Language

Arduino language is merely a set of C/C++ functions that can be called from your code. Your sketch undergoes minor changes (e.g. automatic generation of function prototypes) and then is passed directly to a C/C++ compiler (avr-g++). The application will be implemented in C/C++ and it will use Ardunio.

### 4.5.3. Design Constraints 

* Software must be implemented imperative and it must be reusable.
* System must be formed of accessible and they should be implemented separate and understandable.
* Application codes are developed in arduino.
* Method should help modularity, security and adaptability of the software.

## 4.6. Design Overlays

In HID, simplicity, maintainability and intelligibility are main factors to determine design choices. Considering new features which are probably added the software in the future, wHere is designed with this vision. Therefore developers of HID document all development process and we put their comments into their code, so a person who do not have any idea about HID can understand the system and they can add new features or modify old features easily in the future.

## 4.7. Design Languages

In this project, Unified Modeling Language (UML) is selected as a part of design viewpoint and it will be used for clarifying design viewpoints.

# 5. Design Viewpoints

## 5.1. Introduction

In this part, the viewpoints of theHID  is explained in detail. During this section, UML diagrams will be used to increase understandability. This section will explain thirteen main design viewpoint in detail.

Context viewpoint
Composition viewpoint
Logical viewpoint
Dependency viewpoint
Information viewpoint
Patterns use viewpoint
Interface viewpoint
Structure viewpoint
Interaction viewpoint
State dynamics viewpoint
Algorithm viewpoint
Resource viewpoint

## 5.2. Context Viewpoint

### 5.2.1. Design Concerns

There are one main service category concerning to our system which is User. Users are people who will use the system. They are going to interact with different clients of the final product.

### 5.2.2. Design Elements

Design entities: Design entities are user and actions of the application. Below diagram, use- case diagram with all functions can be seen.

#### 5.2.2.1 Moving Object

![Figure 1: Moving Object Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/SDD1.png)

Figure 1: Moving Object Use Case Diagram

| Term | Definition |
| :--- | :--- |
| Use Case Number | 1 |
| Use Case | Moving Object |
| Summary | User can create an object position by moving the object at hand. |
| Actor | User |
| Trigger | Object |
| Primary Scenario | The user should receive an object of her/his choice and have that object at any point in the area of the system. |
| Exceptional Scenario | * No object found. * 2. Object size insufficient.|
| Pre-Condition | The user must recognize the system and learn to use it. |
| Post-Condition | User will use the system and he/she can see output. |
| Assumptions | System installation and connections must be completed. |

#### 5.2.2.2. Maintanence

![Figure 2: Maintanence Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/SDD2.png)

Figure 2: Maintanence Use Case Diagram

| Term | Definition |
| :--- | :--- |
| Use Case Number | 2 |
| Use Case | Maintanence |
| Summary | If there is a problem, the system is repaired. |
| Actor | Technician/Developer |
| Trigger | HID Device |
| Primary Scenario | Developer or technician, by examining and controlling device and system, on the system can perform  replenishing, uprageds or diagnostic operations. |
| Exceptional Scenario | * No fault found. * There is no development available. |
| Pre-Condition | Technician or developer, identify problems or decide what needs to be improved. |
| Post-Condition | The problems should be resolved and the system should be running smoothly. |
| Assumptions | Solutions must eliminate all problems. |

#### 5.2.2.3. Repair

![Figure 3: Repair Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/SDD3.png)

Figure 3: Repair Use Case Diagram

| Term | Definition |
| :--- | :--- |
| Use Case Number | 3 |
| Use Case | Repair |
| Summary | Correction of system problems. |
| Actor | Technician/Developer |
| Trigger | HID Device |
| Primary Scenario | If there is a systematic problem, the technician will repair it. |
| Exceptional Scenario | * No fault found. |
| Pre-Condition | The technician or developer identifies and examines system problems. |
| Post-Condition | System problems are solved and run smoothly. |
| Assumptions | Solutions must eliminate all problems. |

#### 5.2.2.4. Visualization

![Figure 4: Visualization Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/SDD4.png)

Figure 4: Repair Use Case Diagram

| Term | Definition |
| :--- | :--- |
| Use Case Number | 4 |
| Use Case | Visualization |
| Summary | The system data is processed to give an output. |
| Actor | Technician/Developer |
| Trigger | HID Device |
| Primary Scenario | An object to run the system, giving an output to the screen. |
| Exceptional Scenario | * Output did not display. |
| Pre-Condition | The system must be run using an object. |
| Post-Condition | The output should appear on the screen. |
| Assumptions | Output is displayed on the screen as fluent. |

#### 5.2.2.5. Deploying Sensor

![Figure 5: Deploying Sensor Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/SDD4.png)

Figure 5: Deploying Sensor Use Case Diagram

| Term | Definition |
| :--- | :--- |
| Use Case Number | 5 |
| Use Case | Deploying Sensor |
| Summary | Locating sensors in a location where the system will run smoothly. |
| Actor | Technician/Developer |
| Trigger | HID Device |
| Primary Scenario | Developer or technician, by examining and controlling device and system, on the system can perform  replenishing, uprageds or diagnostic operations. |
| Exceptional Scenario | * Sensor failure * Misplace |
| Pre-Condition | Technician must have sufficient knowledge about working principles of systems and sensors. |
| Post-Condition | System should be running smoothly. |
| Assumptions | Correct positioning of the sensors and smooth operation of the system. |