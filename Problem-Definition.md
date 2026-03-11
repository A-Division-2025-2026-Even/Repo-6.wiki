## Need Statement :
Symphony Bot

### 3.1 Questions and Answers

**Table 1: Questions and Answers**

| Sl.No | Questions | Answers | Objective | Function | Constraint |
|------|-----------|---------|-----------|----------|------------|
| 1 | What is your budget? | Budget limit should be around Rs 8,000 – Rs 15,000 | - | - | yes |
| 2 | What will be your dimensions for bot? | It can have maximum height of 1.5 ft | - | - | yes |
| 3 | What type of robot do you want? | The robot should automatically play drums and xylophone in synchronization | yes | - | - |
| 4 | Should the robot visually entertain the audience? | It should visually entertain the audience | yes | - | - |
| 5 | What level of musical sound quality is expected? | It should produce clear, accurate musical notes | yes | - | - |
| 6 | What feature do you want? | Plays drums and xylophone together | - | yes | - |
| 7 | Do you need adjustable tempo control? | Adjustable tempo | - | yes | - |
| 8 | Should the robot have beat detection capability? | Beat detection capability | - | yes | - |
| 9 | Should the robot include moving robotic arms? | Moving robotic arms | - | yes | - |
| 10 | How many hour battery backup should be there? | Minimum 2-hour battery backup | - | - | yes |
| 11 | What will be time period to build model? | Prototype ready within 30–45 days | - | - | yes |
| 12 | Can we add RGB light for attractive look or not? | Yes, you can | yes | - | - |
| 13 | How many arms do you want? | 3–4 arms | - | - | yes |
| 14 | Can it play at least 5 full songs smoothly? | Yes it can | - | - | yes |
| 15 | How about its portability? | It is lightweight and easy to carry | - | yes | - |
| 16 | What is the power supply? | 10,000 mAh battery usable while charging | - | - | yes |
| 17 | What type of control system will be used? | Microcontroller-based system (Arduino / ESP32) with motor drivers and sound module | - | yes | - |
| 18 | What materials will be used for body/frame? | Lightweight aluminum frame with acrylic or 3D-printed casing | - | - | yes |
| 19 | Will it support pre-programmed songs or live input? | Supports pre-programmed songs and optional Bluetooth/MIDI input | - | yes | - |
| 20 | What safety features are required? | Overcurrent protection, secure wiring, insulated circuits, and stable base | yes | - | - |

### 3.2 BASIC SURVEY AND REQUIREMENTS

**Table 2: Observation from a literature survey**

| Sl.No | Observation from Surveys | Requirements |
|------|--------------------------|--------------|
| 1 | Weight of the Robot | The robot should be lightweight so it is easy to carry and transport |
| 2 | Number of musical operations | The robot should be able to perform multiple musical actions like drum hits and xylophone strikes continuously |
| 3 | Cost | The robot should be built with a reasonable budget using affordable components |
| 4 | Instrument playing speed | The robot should play instruments in rhythm and maintain consistent timing |
| 5 | Materials to be used | Materials used for the robot should be lightweight, durable, and safe |

### 3.3 Identifying Client's Objectives

Step 1: Prepare a list of design objectives

**Table 3: Objectives identified**

| Sl.No | Objective |
|------|-----------|
| 1 | Plays musical notes correctly |
| 2 | Maintains rhythm and tempo |
| 3 | Responds to user commands |
| 4 | Produces consistent sound quality |
| 5 | Portable and compact |

Problem Definition Version 1.1

Design a semi-automatic symphony bot capable of playing musical instruments such as drums and a xylophone in synchronization. The robot should produce clear musical notes, visually entertain the audience, and be portable and user-friendly so that it can be easily operated during demonstrations or performances.

### 3.4 4 Identify constraints

Step 1: Prepare a list of design constraints

**Table 4: Identified Constraints**

| Sl.No | Constraint |
|------|------------|
| 1 | Total system cost should not exceed ₹10,000 |
| 2 | Total weight of the robot should be less than 3 kg |
| 3 | Power consumption should be below 50 W |
| 4 | Maximum height of the robot should not exceed 1.5 ft |
| 5 | Battery backup should be at least 2 hours |

Problem Definition Version 1.2

Design a semi-automatic symphony bot capable of playing musical instruments such as drums and a xylophone in synchronization. The robot should produce clear musical notes, visually entertain the audience, and be portable and user-friendly. The robot must not exceed a height of 1.5 feet, should be able to play at least two musical patterns per minute, and the total cost of the system should not exceed ₹10,000. The robot should be able to operate for at least 2 hours continuously using a battery or power supply.

### 3.5 Establish Functions

Step 1: Prepare a list of design functions

**Table 5: Identified Functions**

| Sl.No | Function |
|------|----------|
| 1 | Detects musical beats or tempo from the input track |
| 2 | Controls servo or motor movements to strike instruments |
| 3 | Synchronizes drum and xylophone playing with the music track |
| 4 | Processes user input through buttons or control interface |
| 5 | Generates coordinated arm movements to play instruments in sequence |

Problem Definition Version 1.3

The Symphony Bot project aims to design and develop an automated robotic system capable of producing musical sounds by striking instruments in a controlled and rhythmic manner. The system integrates mechanical components, electronic circuits, and programming to play musical patterns while allowing users to control or program music through simple interfaces. The design must operate within constraints such as limited budget, component availability, power supply, compact size, durability, and safe operation while maintaining accurate rhythm and timing. To achieve this, the Symphony Bot performs functions such as generating sound by striking instruments using actuators, controlling rhythm through a microcontroller, accepting music input, providing a user interface for control, supporting components with a stable structure, and managing power efficiently for reliable performance. 