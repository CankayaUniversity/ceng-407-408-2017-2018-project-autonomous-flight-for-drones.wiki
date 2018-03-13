
 ## ÇANKAYA UNIVERSITY 
 ## FACULTY OF ENGINEERING
 ## COMPUTER ENGINEERING DEPARTMENT


Test Plan, Test Design Specifications and Test Cases  
Version 1


CENG 408
Innovative System Design and Development II

SUMMER TRAINING
INFORMATION SYSTEM


Selin TANKAYA  
201311055  
Yağmur ATICI  
201311005

Advisor: Reza Zare Hassanpour
 
Table of Contents

1.	INTRODUCTION	1  
1.1	Version Control	1  
1.2	Overview	1  
1.3	Scope	1  
1.4	Terminology	1  
2.	FEATURES TO BE TESTED	1  
2.1	Graphical User Interface (GUI)	1  
3.	ITEM PASS FAIL CRITERIA	2  
3.1     EXIT CRITERIA  
4.	REFERENCES	2    	
5.	TEST DESIGN SPECIFICATIONS	3  
5.1	GRAFICAL USER INTERFACE (GUI)	3  
5.1.1   Subfeatures to be tested	3  
5.1.1.1 SET COORDINATE                   3  
5.1.1.2 START FLIGHT  3  
5.1.1.3 EXIT  3  
5.1.2   Test Cases	3  
5.2	FLIGHT MODE	4  
5.2.1   Subfeatures to be tested	4  
5.2.1.1 SET COORDINATES	4
5.2.1.2 EXIT  
6.	Detailed Test Cases	5  
6.1	GUI.SET_CRD_BTN	5  
6.2	GUI.STRT_FLY_BTN	5    
6.3     GUI.EXIT_BTN    

      
### 1.Introduction    
 **1.1Version Control**
  
	
| Version No       | Description of Changes           | Date  |
| ------------- |:-------------:| -----:|
|    1.0  | First Version| March 13, 2018 |
	
		

**1.2 	Overview  **
The use case of Autonomous Drone System users namely participant and system administrator which has been determined in SRS document will be tested.  
**1.3 	Scope  **
This document contains the test plan of the use cases, test design specifications and the test cases correspond to test plan.

**1.4 	Terminology  **

| Acronym       | Definition          | 
| ------------- |:-------------:| 
| GUI     | Graphical User Interface| 
    
  	


### 2.	FEATURES TO BE TESTED
This section lists and gives a brief description of all the major features to be tested.  For each major feature there will be a Test Design Specification added at the end of this document.  
**2.1 	GRAPHICAL USER INTERFACE (GUI)**
In project, graphical user interface components are used. The GUI part is divided into three parts which are Set Coordinates, Start Flight and Exit . Every part of the GUI also includes smaller parts. GUI part includes testing of the functions of GUI components which are used in the project such as button, panel, text, etc  



### 3.	ITEM PASS/FAIL CRITERIA  

**3.1 Exit Criteria **
•	100% of the test cases are executed 
•	96% of the test cases passed 
•	All High and Medium Priority test cases passed   



### 4.	REFERENCES

	[1] P2018_SRS_V1.1, 13 March, 2018

	[2] P2018_SDD_V1.1, 13 March, 2018
 
### 5.	TEST DESIGN SPECIFICATIONS
**5.1 	Graphical User Interface (GUI)**

**5.1.1 Subfeatures to be tested**

**5.1.1.1	Set Coordinates (GUI.SET_CRD_BTN)**
User can select a simulation mode with selecting “Start Flight” button. After start-flight button selected, a panel is displayed which includes two different simulation mode texts.  
**5.1.1.2	Start Flight (GUI.STRT_FLY_BTN) **
When the user select "Start Flight"  button the drone determine own location for the initial point, and then the user write destination point.  
**5.1.1.3	Exit (GUI.EXIT_BTN)**
The user can leave this system with Exit button.  

**5.1.2 Test Cases**
Here list all the related test cases for this feature  

| TC ID       | Requirements          | Priority  | Scenario Description|
| ------------- |:-------------:| -----:|---------:|
| GUI.SET_CRD_BTN     | 3.1 | H |Select "Set Coordinates Button". After selecting, coordinates selection panel will be displayed.|


| TC ID        | Requirements          | Priority |Scenario Description|
| ------------- |:-------------:| -----:|-------:|
| GUI.STRT_FLY_BTN     | 3.1| H |Select "Start Flight". After selecting, the drone will fly towards the given destination.|


| TC ID        | Requirements          | Priority |Scenario Description|
| ------------- |:-------------:| -----:|-------:|
| GUI.EXIT_BTN    | 3.1| H |Select "Exit". After selecting, user will leave this system.|			
			

		




**5.2 Flight Mode (FM)**

**5.2.1  Subfeatures to be tested**

**5.2.1.1 Set Coordinates (FM.SC)**
User has to enter destination coordinate.

**5.2.1.2 Exit (FM.EXT)**
The admin can change, remove, add and list added datasets.




### 6.	Detailed Test Cases  
**6.1 GUI.SET_CRD_BTN** 

|               |               |
| ------------- |:-------------:|
| TC_ID     | GUI.SET_CRD_BTN | 
| Purpose   | Enter a destination coordinate.      |   
| Requirements | 3.1      |    
|Priority |High. |
|Estimated Time Needed|2 Minutes|
|Dependency|The simulation is executed. |
|Setup|The simulation should install on the computer. |
|Procedure|[A01] Select "Set Coordinates" button from main menu.          [V01] The panel where the coordinate point is entered comes to the screen.  
|
	
    

**6.2 GUI.STRT_FLY_BTN**

|       |           | 
| ------------- |:-------------:|
| TC_ID     | GUI.STRT_FLY_BTN | 
| Purpose   | Start flying mode       |   
| Requirements | 3.1      |    
|Priority |High. |
|Estimated Time Needed|1 Minutes|
|Dependency|Selecting “Set Coordinates” button which occurs in main menu. |
|Setup|The flight panel is prepared.  |
|Procedure|[A01] Select "Start Flight" button from panel.[V01]  Observe that the simulation begins.
|


**6.3 GUI.EXIT_BTN **  


|       |           | 
| ------------- |:-------------:|
| TC_ID     | GUI.EXIT_BTN | 
| Purpose   | Exit from the simulation.       |   
| Requirements | 3.1      |    
|Priority |High. |
|Estimated Time Needed|1 Minutes|
|Dependency|Flight should be started. |
|Setup|Exit button is scripted.   |
|Procedure|[A01] Select "Set Coordinate" button from main menu. [A02] Enter a coordinate. [A03] Select "Start Flight" button from panel. [A04] Select “Exit” button. [V01] Verify that program is closed. 
|



