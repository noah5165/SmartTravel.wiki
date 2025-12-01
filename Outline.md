1. Project Description
1.1 Purpose
A report done by the American College Health Association reported that 76.4% of college student respondents reported experiencing moderate to high levels of stress within the last 30 days (American College Health Association, 2024). One common problem that students often face today is being distracted. Whether the stress is from current events or personal struggles, students will now be able to escape from these distractions with my application, SmartTravel. The Android App Outline document describes the infrastructure and system design for SmartTravel, a mobile application that encourages productivity through flight-themed activities. This document will delve into the application's features, how its components interact, and how the user experience will be presented.

1.2 Scope
SmartTravel is a productivity-centered Android application that simulates travel-style activities that aim to boost the user’s motivation to accomplish their tasks. Users create tasks (“destinations”), start pomodoro cycles (“flights”), and take breaks (“layovers/snack-breaks”) to avoid burnout. This application supports creating tasks, time-blocking, break cycles, and study logs, and includes a travel-themed UI.

1.3 Overview
This document covers the system's architecture, the design of the application, front-end and back-end components, platform and technology stack, wireframes and user interface layouts, and a functional breakdown of features.

1.4 Definitions
Pomodoro: 25-minute focus period
Layover: a break; the period between inbound and outbound flights.
Destination: A user task; the goal destination
Azure Cosmos DB: Cloud database service
UI: User Interface
UX: User Experience

2. Problem Addressing and Platform Overview
2.1 System Perspective
SmartTravel is an Android application with cloud-syncing capabilities for users’ accounts and progress. The application also uses local storage for study logs and “flight” data. The system will incorporate Android OS APIs, Local SQLite, and Azure cloud services.
2.2 System Functions
The system will be able to carry out many tasks, including creating, pausing, and modifying study tasks, running pomodoro sessions, optionally timing how long the task took, tracking breaks, displaying travel-themed UI, collecting historical study data, and optionally ranking with contacts.
2.3 Potential Consumers
Users of this application include anyone with a task that requires determination and motivational support. The audience would likely be college students, high school students, corporate employees, and entrepreneurs. A common goal that may be shared amongst these groups is a need for time management and increased productivity.
2.4 Constraints
With SmartTravel, improvement and support are at the core of our ethos, therefore, it would be just to acknowledge possible implications. One implication would be that the market is limited to owners of Android products. Another implication is that the development of this application would only be with Java and Android Studio, which might cause more time in building certain components.
2.5 End-Goals and Dependencies
SmartTravel hopes to enable users to achieve their own goals. This may be in the form of helping the user implement a structured study schedule, complete tasks, and help the consumer use their time efficiently. Future versions may require internet connectivity for Azure sync.
2.6 Platform
SmartTravel will be developed and tested using the Android platform, which will be targeted to users with Android OS API Level 24 or higher. The application will be built using Android Studio Iguana with the Java Development Kit (JDK 8). The application will be tested using Android simulation and a personal Android device. The project will use Gradle 8.x as the build automation tool to handle dependencies and compile the application.


3. Front-End & Back-End Support
3.1 System Architecture
The system aligns with an MVC-style Android architecture. The model would use SQLite/Room database storing task data and session logs. The applications view would include XML-based layouts, activity screens, and animations. Java classes will be used to control timers, navigation, and logic.
3.2 Subsystem Decomposition
The subsystems would include a session timer engine, task management module, break cycle manager, history and analytics module, and notification manager.
3.3 Hardware Architecture
The hardware that would be compatible with this application would include a smartphone with Android-compatible software, which includes Android smartphones. The recommended memory allocation is 3GB for simulations.
3.4 Software Architecture
The software stack would comprise Java, Android Studio, XML layouts, and Room Database.
4. Functionality & System Components
4.1 Module Descriptions
4.1.1 Task Module
The capabilities include creating and editing tasks, assigning “flights”, and storing destinations in DB.
4.1.2 Pomodoro Module
The Pomodoro study method will be implemented as a series of continuous timers that indicate a 25-minute work session, then a short five-minute break. After 4 loops, the next break will be 15 minutes. This will be implemented with a time that will automatically be triggered, and the UI will be updated to reflect these changes.
4.1.3 Break Module
During the break, a message will appear to the user indicating that a break has started. To ensure the user does not miss this notification, a short sound effect will be played. To enhance the UI, a travel-themed interface will display, and no two consecutive breaks will showcase the same interface.
4.2 Class Diagrams
The classes that are included are Task.java, SessionTimer.java, DatabaseHelper.java, and History.java.
4.3 Interface Specifications
Specifications for the application components include a display with a timer, buttons that allow the user to start, pause, and modify, and end the time during flight. The display will include stock images of the destination of the trip. The app will include a tab layout for navigation.
5. Design (Wireframes & UI Flow)
5.1 UI Flow
The flow of the app will start with the Home Screen, which will also act as the departure board. The next screen will allow users to create tasks, and the next screen will allow the user to start a session or go back to the previous page (this will act as the In-Flight screen). The next screen will be a break screen (layover/snack), which will be looped with the In-Flight screen. Once the destination is reached or a button is pressed, the next screen will display the past flights with a history screen.
5.2 Wireframes
Figure 1: Home Screen Wireframe
Figure 2: Timer Screen Wireframe




Figure 3: Create Flight Screen Wireframe

5.3 Navigation Map
The options that the user can select from while navigating throughout the application include a button navigation, a start flight button, and a menu drawer.
6. GitHub Documentation
6.3 GitHub Repository URL
(https://github.com/noah5165/SmartTravel)
6.2 README File
(https://github.com/noah5165/SmartTravel/blob/main/README.md)
6.3 GitHub Wiki URL
(https://github.com/noah5165/SmartTravel/wiki)




References

American College Health Association. (2024). Survey results: Academic year 2023-2024. https://www.acha.org/ncha/data-results/survey-results/academic-year-2023-2024/
Google Developers. (2023). Android developer documentation. https://developer.android.com
Nielsen, J. (2024). 10 usability heuristics for user interface design. (Original work published 1994). Nielsen Norman Group. https://www.nngroup.com/articles/ten-usability-heuristics/
