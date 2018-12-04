1. Introduction
   1. Purpose
   1. Scope of Project
   1. Glossary
   1. Overview of the Document
1. Requirements Specification 
   1. Required Technologies
      1. Trilateration Methodology
      1. Sensors
   1. Nonfunctional Requirements 
      1. Performance 
      1. Accuracy 
      1. Availability 
   1. Functional Requirements 
      1. User Use Case
      1. Developer or Technician User Case
      1. Sensor and Microcontroller Use Case


# 1. Introduction 
## 1.1 Purpose 
This document describes the 3D Human Interface Device (HID). HID finds the 3D position on the computer by using the trilateration methodology used in GPS using Arduino.

## 1.2 Scope of Project 
Nowadays, with the advancement of technology, positioning techniques are used for many fields and many purposes. Today, it is used in scientific and technical studies. Continuously developing technology helps us to use these techniques in many areas. In the classification of sound waves, sound signals in the range of 20KHz-1 GHz are defined as ultrasonic sound. Our sensor and ultrasonic sensors produce ultrasonic sound at 40Khz frequency. It will be analyzed using the trilateration method by measuring how far away it is from the center by using signals that multiply the object surface without having the angle and distance information.

## 1.3 Glossary
| Term | Definition |
| :--- | :--- |
| Trilateration | Process of determining absolute or relative locations of points by measurement of distances, using the geometry of circles, spheres or triangles.  |
| Ultrasonic Sensor | Instrument that measures the distance to an object using ultrasonic sound waves. |
| Arduino | Open-source electronics platform based on easy-to-use hardware and software. |
| Microcontroller | Control device which incorporates a microprocessor. |
| Technician | Person employed to look after technical equipment or do practical work. |
| User | Person who can use the system. |

## 1.4 Overview of the Document
In this documentation, we mentioned and explained why we need ultrasonic sensors and trilateration method. We pointed out what is the problem and what are the solutions for this problem. The requirement part of this documentation provides what are the functions of our system and shows use cases of each function which will be in web interface.

# 2. Requirements Specification 
## 2.1 Required Technologies
### 2.1.1 Trilateration Methodology
Trilateration is a process that's used to determine absolute or relative locations of a point by the measurement of distances. 

### 2.1.2 Sensors
Ultrasonic sensors measure distances that we require to determine the locations of a point by using ultrasonic waves. The sensors determines the distance to the target by measuring the time between the emission and reception.

### 2.1.3 Arduino
Arduino is an open-source stage utilized for building hardware ventures. Arduino comprises of both a physical programmable circuit board (frequently alluded to as a microcontroller) and a piece programming, or IDE that runs on your PC, used to compose and transfer PC code to the physical board.


## 2.2 Nonfunctional Requirements 
### 2.2.1 Performance 
Performance is the most important aspect of the project. The response to the minimal movements of the object must be as quick as possible with a high accuracy.

### 2.2.2 Accuracy 
Another important aspect for this project. The measurement must be very accurate to give a proper response.

## 2.3 Functional Requirements 
### 2.3.1 

Diagram:
![Figure 1: User Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/ActorUML.PNG)

Brief Description:

As shown in Figure 1, there are only one user. The user can create an object position by moving the object at hand.

### 2.3.2  

Diagram:  
![Figure 2: Developer or Technician User Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/DeveloperUML.PNG)

Brief Description:

As shown in Figure 2, there are 4 functions that can be usable only by developer or technician. Developer or technician can deploy sensors, visualize of received data, maintenance and repair system.

### 2.3.3  

Diagram:  
![Figure 3: Sensor and Microcontroller Use Case](https://github.com/CankayaUniversity/ceng-407-408-Human-Interface-Device-3D-pointer/blob/master/src/DeveloperUML.PNG)

Brief Description:

As shown in Figure 3, there are 2 functions that can be usable only by sensor and 5 functions that can be usable only by microcontroller. 