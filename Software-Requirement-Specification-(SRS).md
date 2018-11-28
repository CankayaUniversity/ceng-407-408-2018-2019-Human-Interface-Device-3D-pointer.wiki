1. Introduction 
   1.1 Purpose 
   1.2 Scope of Project 
   1.3 Glossary 
   1.4 Overview of the Document
2. Requirements Specification 
   2.1 Required Technologies
      2.1.1 Trilateration Methodology
      2.1.2 Sensors
   2.2 Nonfunctional Requirements 
      2.2.1 Performance 
      2.2.2 Accuracy 
      2.2.3 Availability 
   2.3 Functional Requirements 
      2.3.1 
      2.3.2 


1. # 1. Introduction 
1. ## 1.1 Purpose 
1. This document describes the 3D Human Interface Device (HID). HID finds the 3D position on the computer by using the trilateration methodology used in GPS using Arduino.
1. ## 1.2 Scope of Project 
1. ## 1.3 Glossary

1. | Term | Definition |
1. | :--- | :--- |
1. | SRS | Software Requirement Speficication |
1. | HID | Human Interface Device |
1. | IDE | Integrated Development Environment |
1. | | |

1. ## 1.4 Overview of the Document
1. ----
1. # 2. Requirements Specification 
1. ## 2.1 Required Technologies
1. ### 2.1.1 Trilateration Methodology
1. Trilateration is a process that's used to determine absolute or relative locations of a point by the measurement of distances. 

1. ### 2.1.2 Sensors
1. Ultrasonic sensors measure distances that we require to determine the locations of a point by using ultrasonic waves. The sensors determines the distance to the target by measuring the time between the emission and reception.

1. ### 2.1.3 Arduino
1. Arduino is an open-source stage utilized for building hardware ventures. Arduino comprises of both a physical programmable circuit board (frequently alluded to as a microcontroller) and a piece programming, or IDE that runs on your PC, used to compose and transfer PC code to the physical board.


1. ## 2.2 Nonfunctional Requirements 
1. ### 2.2.1 Performance 
1. Performance is the most important aspect of the project. The response to the minimal movements of the object must be as quick as possible with a high accuracy.

1. ### 2.2.2 Accuracy 
1. Another important aspect for this project. The measurement must be very accurate to give a proper response.

1. ## 2.3 Functional Requirements 
1. ### 2.3.1 
1. ### 2.3.2     