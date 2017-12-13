                                           ÇANKAYA UNIVERSITY 



	


	                                  Software Requirements 				
                                             Specification
                                 ________________________________________
			               Autonomous Flight For Drones
				                

		             Selin TANKAYA - 201311055, Yağmur ATICI- 201311005
				         Asena Aslı ŞAHİN-201311054
				                   12/12/17


 



Table of Contents
  1.INTRODUCTION
   1.1Purpose
  1.2ScopeofProject
   1.3Glossary
1.4 References
  1.5 Overview of the Document
 2.OVERALL DESCRIPTION
  2.1 Product Perspective
  2.1.1. Development Methodology 
  2.2  User Characteristic 
  2.2.1 Participants
 3. REQUIREMENTS SPECIFICATION
 3.1 External Interface Requirements
  3.1.1. User interfaces
 3.1.2. Hardware interfaces
 3.1.3. Software interfaces 
3.1.4. Communications interfaces
 3.2. Functional Requirements
 3.2.1. Profile Management Use Case
 3.2.2. Setting menu Use Case
 3.3 Software System Attributes
 3.3.1.Performance
4. REFERENCES



1. INTRODUCTION
1.1 Purpose
	The purpose of this document is describing the autonomous flight for drones. This project aims at developing navigation algorithms for autonomous drones. This document includes detailed information about requirements of the project. It reflects the identified constraints and proposed software functionalities. Moreover, the SRS document explains how to develop navigation algorithms for autonomous drones. This document explains how concerns of the system requirements are met. 

1.2 Scope of Project
	Unmanned aerial vehicles (UAVs), commonly known as drones, have actually been around for about a century. In this days, using of UAVs is improving rapidly as costs are falling with developing technology. Apart from drones controlled by remote control, with the improving technology autonomous drones were manufactured. These autonomous drones must be programmed with many alternative responses to the different challenges to fulfill their tasks. Some of these problems are UAV's collision avoidance technology, the optimization of UAV's battery life time and UAV's GPS tracking system for its navigation technology.
	The first problem is limited battery lifetime. Typical drones are electric vehicles, running on-board batteries. Therefore, the performance of drones are severely forces by limited battery lifetime. Many drones are appropriate for short range trips, which significantly limits their feasibility. To optimize the battery performance of drones, an intelligent management system is required to follow up the real-time charging status and optimize operations accordingly. Second problem is available GPS / INS systems. It does not supply requests of drones because of a few reasons.  First, GPS signals alone are extremely low and unusable in specific environments like deep canyons; second, GPS signals are susceptible to jamming and interference. The topic we are working on this project is UAV's collision avoidance technology. In order to perform autonomous collision avoidance, as already anticipated an UAV has to be endowed with different capabilities: the capability to develop situational awareness and identify potential threats for flight safety (“sense”) and the capability to perform evasive maneuvers and then recover its nominal trajectory (“avoid”).In addition to this capabilities autonomous drones must have camera system or laser system. Because it must change its direction, speed or height to see objects around it. The autonomous collision avoidance module is dependent to the flight control system: in case of predicted collision, it has to ask for trajectory modification and then nominal mission recovery[1]. Obviously, although the sense and the avoid function are conceptually independent, they effect each other deeply. We will focus on collision in this project. We will use the camera system in this project. we develop appropriate logic and algorithms for real-time sensors and we will test it in a simulation program after that we will implement it in embedded systems to provide technology flight demonstration.
1.3 GLOSSARY
Term	Definition
Sense	A situational awareness capability.
Avoid	A decision making capability.
Embedded system	An embedded system can be thought of as a computer hardware system having software embedded in it
Autonomous	not subject to control from outside; independent

1.4 REFERENCES
[1]. " Multisensor based Fully Autonomous NonCooperative Collision Avoidance System for UAVs " (PDF). Retrieved 06 October 2008. Retrieved from http://www.fedoa-old.unina.it/1836/1/Fasano_Ingegneria_Aerospaziale_Navale_e_della_Qualita.pdf



1.5 Overview of the Document
     The second part of the document describes functionalities of the autonomous flight for drones. Informal requirements are described and it is a context for technical requirement specification in the Requirement Specification chapter. Requirement Specification chapter is written for software developers and details of the collision avoidance technology of the drones are described in technical terms.

2. Overall Description
2.1 Product Perspective
Autonomous system has artificial intelligence, it means that it can learn new things and even develop new action plans on their own in the face of new problems. Autonomous drones are advanced drones programmed with numerous action plan algorithms determined by people against emerging problems. They are equipped with a large number of reaction options, taking into account the various problems they may encounter during their tasks.
2.1.1 Development Methodology
        For developing the project, we have planned to use Scrum which is an agile software development methodology. On scrum projects, every member of the project team (which includes the scrum team and stakeholders) has the opportunity to know how the project is going at any given time. A Scrum process is distinguished from other agile processes by specific concepts and practices, divided into the three categories of Roles, Artifacts, and Time Boxes.  Scrum is most often used to manage complex software and product development, using iterative and incremental practices. Scrum significantly increases productivity and reduces time to benefits relative to classic “waterfall” processes. Scrum processes enable organizations to adjust smoothly to rapidly-changing requirements, and produce a product that meets evolving business goals.[2] 

2.2 User Characteristic
2.2.1 Participants
      2.2.1.1. Participant can be all people.

3. REQUIREMENTS SPECIFICATION 
3.1 External Interface Requirements
 3.1.1. User interfaces The user interface will be worked on Windows.


3.1.2. Hardware interfaces
Required for drone  the body of a drone comprises of a fuselage, plane wings, tail rotor and canopy, multi-rotor frame and arms. Also, it requires power supply with corresponding platform, sensors, actuators.
3.1.3. Software interfaces 
There are no external software interface requirements.
3.1.4. Communications interfaces 
There are no external communications interface requirements.

3.2 Functional Requirements
Use Case: Profile Management Use Case
 • Login 
• Start Flight
 • Stop Flight
• Update Location

 

Brief Description:  First use case diagram explains the basic operations which is related to entering system of user  .Also user  can use Start Flight and Stop Flight .Apart from these,  drone can use the Update  Location function.

Initial Step by Step Description:
 1. Only users can login the system.
 2. Users can make it start to flight whenever he/she want. They do this by giving the coordinates to the system
3. users can make it stop to flight whenever he/she wants.
 4. Drone can update its location.

Use Case: Setting menu Use Case
 • Change Speed
• Change Altitude
 • Change Way
• Return Home
 
Brief Description:  Second use case diagram explains reaction to any obstacles is related to drones and users. They  can use Change Speed function, Change Altitude function, Change Way function. And finally only drone can use Return Home function.

Initial Step by Step Description:
 1. When the drone encounter the obstacle or near the arrival point, both user and drone can change drone's speed.
 2. When the drone encounter object or obstacle, both user and drone can change drone's altitude.
3. When the drone encounter object or obstacle, both user and drone can change drone's way.
 4. When the drone encounter damage or emergency, it should be back its home.

3.3 Software System attributes
3.4.1.PERFORMANCE
•	The position entered by the user in the system, drone should arrive at the right time.


4. References
 [2 ]" What is agile? What is scrum?" [Online] Available: https://www.cprime.com/resources/what-is-agile-what-is-scrum/[Accessed: 12- Dec- 2017].

