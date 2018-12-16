# 1. Overview
This document contains the software design  descriptions for  Human Interface Device using 3D pointer project. This document provides the details of how the wHere software should be built. The details are represented by using graphical notations such as viewpoints, use case models, sequence diagrams, class diagrams, object behavior models and other supporting design information.

## 1.1 Scope
Our project HID is an 3D positioning project. HID is a system built on determining the locations of objects. System provides users to determine the location of the object to a specific location. There are many projects using positioning, especially gps systems, techniques that are used in many fields, but our project provides a data by analyzing the positions by means of the trilateration method. 

It’s an 3D positioning application which means that users need some sensors for this purpose. Users can easily use the system because the system positions itself and gives a 3D output to the screen. All the user has to do is to place the object in his or her hand at any point within the system frame where the sensors are located.

## 1.2 Purpose
This document aims to describe and visualize the design and architecture of wHere by using different viewpoints and describe the software system which is structured to meet the needs specified in SRS document. This document will be the primary reference for the implementation phase.
Topics covered include the following:

•	Class hierarchies and interactions
•	Data flow and design
•	Algorithmic models
•	Design constraints and restrictions
•	User interface design
•	Design Concerns
•	Design Elements
•	Example Languages

In short, this document is meant to equip the reader with a solid understanding of the inner workings of Human Interface Device system.

## 1.3 Intended Audience
The Software Description document is intended for:
•Developers: by using the SDD, developers can easily understand the software and it helps developers to improve the current project features or add new features to existing system.
•Testers: by using the SDD, testers can find some bugs for their testing strategy. Instead of searching whole software program, testers can examine SDD.
•Users: by using the SDD, users can easily understand how to use the software. 

In this project our users can be anyone who uses HID application.
