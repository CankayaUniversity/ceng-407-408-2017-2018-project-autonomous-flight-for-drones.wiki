### ÇANKAYA UNIVERSITY  


 # Software Design Document  

## Autonomous Flight For Drones


 Yağmur ATICI 201311005   Selin TANKAYA 201311055  

               
  31/12/2017     


Table of Contents
1. INTRODUCTION    
1.1 Purpose  
1.2 Scope   
1.3 Glossary  
1.4 Overview of Document  
1.5 Motivation   
2. ARCHITECTURE DESIGN  
2.1 Simulation Design Approach  
2.1.1 Class Diagram  
2.2 Architecture Design of Simulation  
2.2.1 Profile Management  
3. USE CASE REALIZATIONS.  
 3.1 Brief Description of Figure 1  
3.1.1 User Design   
3.1.2 Drone Design      
4. REFERENCES

    


# 1. INTRODUCTION

### 1.1 Purpose  


 The aim of this Software Design Document is providing the details of project titled as "Autonomous Flight For Drones".
The purpose of this project is to autonomously fly the drone according to the coordinates entered by the user. During the flight, the drone will calculate the shortest route to the destination and will determine a new route to overcome the obstacle if there is any obstruction. Besides these, the user can specify some coordinates and  the drone does not enter the forbidden zones. The intention is, in fact, to ensure that the drone does not enter military territory or that it does not exceed the stated height when near the airport. Finally, when an emergency is encountered during the flight, the drone will notice the danger and return home. We will do all this in a simulation program.
 The target audience are users of drones. Simulation will do that according to coordinates entered by user, drone will autonomous flight from the starting point to destination point and during this flight when the drone encounter the obstacle, it will aim to determine itself a new path and reach the destination point. 

### 1.2  Scope  


The main purpose of this project is to enable the drone to go in the automatically determined coordinates, not by a user.  The user specifies the starting and ending point, and determines the height, speed, and route until it reaches the destination from the drone's location. One of the purposes of doing autonomous drone is to avoid  the difficulties that arise from the inability of the user to control the drone after a certain place and to prevent accidents from happening. For example, if the drone meets an unexpected obstacle after a certain distance, the user will have difficulty controlling the drone or will not be able to show the desired reflex in time, but the autonomous drone will quickly overcome obstacles in a timely manner with its own decision-making mechanism when compared to the obstruction.  However, due to the bad weather conditions of the Drone, there may be some bad situations that can occur during the flight, for example in the foggy and windy weather it can be difficult to determine the direction by drone or  it can not to notice objects  and it can get into collision. But we will not deal with the weather-related difficulties in this project  and we will ensure that the drone reaches the destination point without hitting the obstacles and the drone will continue on its way without entering the area in some given coordinates (military zones, banned zones and airports, etc.).  We will do all of these situations in the simulation environment, not the actual drone.

### 1.3 Glossary    

    Term                                 Definition
***

    
    Own Decision-Making Mechanism       Artificial Intelligence.    

    SDD	                            Software  Design Document.

	                         



### 1.4 Overview of Document   
 
The remaining chapters and their contents are listed below.
Section 2 is the Architectural Design which describes the project development phase.Also it contains class diagram of the system and architecture design of the simulation which describes actor, exception, basic sequence, priority, pre-condition and post condition. Additionally, this section includes activity diagram of scenario generator.[1]



### 1.5  MOTIVATION  


In this section we will briefly explain what the system does. Drone may encounter many obstacles when moving from one point to another and drone must reach the target point without hitting the obstacles and we are automating this system. Our project goal is to make the drone autonomous flight. Drone will flight to the user-specified destination and drone will notice the obstacles with the camera system and the it will change its way to avoid hitting the obstacles.  

# 2. ARCHITECTURE DESIGN  
   
## 2.1 Simulation Design Approach  
  
For developing the project, we have planned to use Scrum which is an agile software development methodology. On scrum projects, every member of the project team (which includes the scrum team and stakeholders) has the opportunity to know how the project is going at any given time. A Scrum process is distinguished from other agile processes by specific concepts and practices, divided into the three categories of Roles, Artifacts, and Time Boxes. Scrum is most often used to manage complex software and product development, using iterative and incremental practices. Scrum significantly increases productivity and reduces time to benefits relative to classic “waterfall” processes. Scrum processes enable organizations to adjust smoothly to rapidly-changing requirements, and produce a product that meets evolving business goals. [2] Taking these facts into consideration, Scrum is the most appropriate methodology for the project.


## 2.2 Architecture Design of Simulation     
  
### 2.2.1 Profile Management  

**Summary:** This system is used by drone's user.  The user will specify the starting and ending points.  The user should clicks the start button to run the system.  The system and the drone will be turn off when the user clicks on the exit button.  

**Actor:** Drone , user.  

**Precondition:**  User must run the program.  

## Basic Sequence:

1.  The user must specify the starting and destination point.
2.  The user must click the start button to start the flight.
3. The system will shut down when the user clicks the exit button.  

**Exception:** It will give an error message if the battery charge is insufficient according to flight status.

**Post Conditions:**  None

**Priority:**  Medium  

# 3. USE CASE REALIZATIONS

![](https://github.com/CankayaUniversity/ceng-407-408-project-autonomous-flight-for-drones/blob/master/drone.png)

Figure 1. Autonomous Flight For Drone Block Diagram    

**3. 1 Brief Description of Figure 1**  
Components of the  Autonomous Flight For Drone Project are shown in the Figure 1. All designed systems of the simulation are displayed in the block diagram in the figure. There are two main components of the system which have their own sub-systems.    

**3. 1. 1 User Design**  
There are three sub-systems in this design that are Specify Coordinate, Start and Exit. The user enter the system the coordinates of the drone.  When the user click to start button, the drone will begin to flight and to turn off the system, user should click to exit button.  

**3. 1. 2 Drone Design**  
There are four sub-systems in this design that are set the speed, set the altitude , determine the way and return the home. The drone determines its own speed according to its position. Drone determines the height of it according to its speed and position. Drone determines the height of the itself according to its speed and position. Drone returns to home in case of emergency.  


## 4. References
[1] " Software Design Document"[Online] Available: http://cengproject.cankaya.edu.tr/wpcontent/uploads/sites/10/2017/10/SDD_Simulacrum.pdf  
[2 ]" What is agile? What is scrum?" [Online] Available: https://www.cprime.com/resources/what-is-agile-what-is-scrum/[Accessed: 12- Dec- 2017].

