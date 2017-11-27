# A Review of Autonomous Flight for Drones  Literature

Yağmur Atıcı, Aslıhan Asena Şahin, Selin Tankaya 

(c1311005, c1311054, c1311055)@student.cankaya.edu.tr

Department of Computer Engineering, Çankaya University, Turkey 

November 27, 2017


### Abstract

In today's world, the use of autonomous vehicles with various applications has been increasing day by day. Unmanned Aerial Vehicles (UAV) are desired to enable new civilian applications. They will generate a really important part of both civil and military applications in future technology operations. They play important roles in so many different areas. They are suited for dangerous missions than manned aircrafts. Whatever their missions are, UAVs are a part of our daily lives now; and they will continue to be.

## 1. Introduction

UAVs commonly known as drones are being used in so many areas such as inspection, surveying, mapping, agriculture, mining, public safety, construction, security, unmanned cargo, science and research. For example, UAVs can be used for mapping the areas like civilian areas to observe people or crop fields to explore them. Also, there are so many usage areas of UAVs in daily life. For example, nowadays, in so many movie set, UAVs are using as flying cameras. Despite the fact that UAVs are used in so many areas, the way that UAVs are used is quite a bit restricted. If the UAV is controlled manually by a human, visual surveillance is required all the time to use the UAV. Also, there are some restrictions for autonomous flight of UAVs.

## 2. What is the UAV?

An unmanned aerial vehicle (UAV) is an aircraft that can be controlled remotely by a human or fly autonomously by onboard computers. The most extensive definition of UAV is that: "A powered, aerial vehicle that does not carry a human operator, uses aerodynamic forces to provide vehicle lift, can fly autonomously or be piloted remotely, can be expendable or recoverable, and can carry a lethal or nonlethal payload." [1]. Unmanned aerial vehicles are a part of an unmanned aircraft system (UAS). UAS contains a UAV, a ground-based controller, and a system of communications to connect the UAV and the controller [2]. If we want to categorize UAVs, this categorization should be based on control and autonomy; because the most important question about UAVs is that what are the UAVs autonomous control levels.

The US DoD Unmanned Aircraft Systems Roadmap 2005-2030 predicts future levels of autonomy with reference to ten Autonomous Control Levels:
1. Remotely guided
2. Real-time health/diagnosis
3. Adapt to failures & flight conditions
4. Onboard route re-plan
5. Group co-ordination
6. Group tactical re-plan
7. Group tactical goals
8. Distributed control
9. Group strategic goals
10. Fully autonomous [3]

## 3. Properties of UAVs

Recently, autonomous UAVs take place as so many manned operations in remote control and they are so popular for different kinds of lightweight deliveries. The computing systems for UAVs are becoming a new research field in cyber-physical systems. Autonomous UAVs require integrated intelligent decision making systems to control and manage their flight missions when no human operators exist. There are some crucial characteristic properties of UAVs for their mission control and management systems [4]. First property is collision avoidance technology. Second one is GPS coordinates for UAVs navigation method. Third one is optimization of battery lifetime. Fourth and the last property is UAV's own features such is its velocity, position and attitude.

### 3.1 UAV’s Collision Avoidance Technology

Collision avoidance is very significant requirement for autonomous UAVs. The UAV system should have the capacity to plan and re-plan, if it is necessary, its own flight. This results in the requirement for a high level computing environment where flight algorithms can be run. The flight planning operation requires knowledge of the UAV's environment; including airspace, land, weather, restricted areas, obstacles and other UAV traffics. The UAV must plan the optimal route for its mission path according to local environment, flight time and fuel usage. If anything happens, the UAV must have the capacity to do the essential configurations and re-plan its mission path [5].

Zhihai He states that once we have the right information about the vehicle motion and its navigation environment, control and guidence laws can be designed to navigate the UAV’s mission path and avoid obstacles. We use the following approaches to deal with the natural instability and image noise motion analysis, and develop a low complexity, accurate and reliable scheme to estimate the motion fields from UAV navigation videos. We use the motion field knowledge to estimate motion parameters of the UAV correctly and refine the motion measurements from other sensors. With the existing knowledge that we have, we can generate the range map for objects in the field [6]. 

### 3.2 UAV’s GPS Tracking System for Its Navigation Technology

The UAV should be design with a GPS tracking system and programmed to be able to fly autonomously from one location to another with the use of GPS tracking system coordinates. Also, safety and toughness due to the possibility of collision with different kind of objects should be considered [7]. Environmental conditions are also very important to use UAVs. UAVs are expected to travel in high altitudes according to the way they invented. They are highly sensitive vehicles to wind and other weather conditions. These kind of extremely dynamic conditions should be considered in a real time manner. For example, if we consider the effect of the wind, this is a real concern for the flight of UAVs [4].

### 3.3  The Optimization of UAV’s Battery Lifetime

Ordinary UAVs are powered by onboard batteries with limited capacity but UAVs are expected to carry out long missions. A fully autonomous UAV management system that can optimize the operations of battery lifetime to extend their operation time is highly desirable for today's technology. Many UAVs are only convenient for short distance uses, that's why their applicability is restricted. To optimize the battery performance of UAVs, it is important to know their state of charge and optimize the operations accordingly [4].

### 3.4 Self Features of UAV

Position, velocity, and attitude are also known as the navigation states of UAV. The sensors used to measure these quantities are called navigation sensors: an inertial measurement unit (IMU) and global positioning system (GPS) receiver [8]. Operational requirements for these kinds of UAVs typically include flying close to the ground and in relatively narrow spaces with a lot of obstacles. This introduces problems for a simple application of technologies used in larger UAVs. In particular, the rotary wing UAV platforms used in those scenarios provide vertical take-off and landing and hovering capability, but they are originally unstable systems requiring high-rate and accurate attitude and position data to be automatically controlled [9].

## 4. Conclusion

In summary, unmanned aerial vehicles commonly known as drones have some characteristic properties such as collision avoidance, GPS coordinates for UAVs navigation method and optimization of battery lifetime. Our project aims at developing navigation algorithms for autonomous drones. The project will be based on using visual maps describing indoor and outdoor environments. In addition, the evaluation measurements, and obstacle avoidance will be based on information from virtual sensors. The implementation will be in a simulation environment [10].

## 5. References 
    1. Dictionary of Military and Associated Terms. US Department of Defense 2005. 
    2. "ICAO's circular 328 AN/190 : Unmanned Aircraft Systems" (PDF). ICAO. Retrieved 8 November 2017. Retrieved from https://www.icao.int/Meetings/UAS/Documents/Circular%20328_en.pdf 
    3. Elizabeth Quintana, ―The Ethics and Legal Implications of Military Unmanned Vehicles‖, Head of Military Technology & Information Studies Royal United Services Institute for Defence and Security Studies. Retrieved from https://pdfs.semanticscholar.org/f00a/2983cb1ddc66c43b41c043afd027dc5c4101.pdf 
    4. "Autonomous Recharging and Flight Mission Planning for Battery-Operated Autonomous Drones" (PDF). Retrieved 9 November 2017. Retrieved from https://arxiv.org/pdf/1703.10049.pdf 
    5. Gupta S. G., Ghonge M. M., Jawandhiya P. M. (2013). Review of Unmanned Aircraft System (UAS). International Journal of Advanced Research in Computer Engineering & Technology (IJARCET). Volume 2, Issue 4, April 2013. Retrieved from http://www.uxvuniversity.com/wp-content/uploads/2014/04/Review-of-Unmanned-Aircraft-System-UAS.pdf 
    6. "Vision-Based UAV Flight Control and Obstacle Avoidance" (2006) Retrieved 9 November 2017. Retrieved from http://scholar.google.com.tr/scholar_url?url=http://www.dtic.mil/get-tr-doc/pdf%3FAD%3DADA446852&hl=tr&sa=X&scisig=AAGBfm0qdae_FB_cT9liTEXh_wdtzYMjnQ&nossl=1&oi=scholarr&ved=0ahUKEwjwnrK4x9_XAhUHZlAKHe5uAqMQgAMIJigAMAA
    7. GPS Guided Autonomous Drone by Camoron Roberts. (April 25, 2016) Retrieved from https://www.evansville.edu/majors/eecs/downloads/projects2016/CameronRobertsReport.pdf 
    8. "Principles of Guidance, Navigation and Control of UAVs" (PDF). Retrieved 19 November 2017. Retrieved from https://users.soe.ucsc.edu/~elkaim/Documents/UAV_GNC_chapter.pdf
    9. "Prototyping an Accurate Position and Attitude Estimator for Small UAVs" (PDF). Retrieved 19 November 2017. Retrieved from http://www.insidegnss.com/auto/mayjune15-FALCO.pdf
    10. CENG 407 – 408 Project Proposal Form of Autonomous Flight for Drones by Reza Hassanpour. Retrieved from https://drive.google.com/file/d/0B70ANAfrMUCUcDNhY1pkRjJ4b28/view
