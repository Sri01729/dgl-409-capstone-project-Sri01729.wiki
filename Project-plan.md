
# Dhvani Project Plan

## Project Title
Dhvani - Tunes for the Forecast

## Project Objective
To develop a music streaming service that delivers personalized playlists tailored to the user's mood and the current weather.

## Tech Stack and Usage
### Front-end
The front-end of Dhvani is developed using **HTML**, **CSS**, **Bootstrap**, and **JavaScript**. This combination allows for the creation of a responsive and visually appealing user interface. HTML provides the structure, CSS adds styling, Bootstrap ensures responsiveness across devices, and JavaScript adds interactivity to web pages.

### Back-end
For server-side operations and database management, **PHP** and **SQL** are used. PHP is a server scripting language that enables dynamic content generation, while SQL is used for managing the data stored in databases. Together, they handle data processing, user authentication, and server communication.

### APIs
Dhvani integrates with external APIs to enhance its service:
- **open-meteo.com** is used for accessing weather forecasts. By fetching current weather data, Dhvani can tailor music playlists to match the weather, enhancing the user's mood.
- **Google Places API** is utilized for location data, allowing Dhvani to offer location-based music recommendations, providing an immersive experience based on the user's surroundings.

### AI and Machine Learning
**ChatGPT** will generate Python code to create a MIDI music file tailored to the user's description of the music type, such as producing a fast tempo for energetic songs or a slow tempo for soothing tracks and **Google Colab** is employed for generating MIDI files based on the provided python code.

### Music Production
**Garage Band**, a music creation and editing software, is part of the tech stack for producing high-quality music tracks. It allows for the editing of MIDI files and the creation of new music pieces, ensuring a diverse and rich music library for users.

## Milestones

 ### 1. MVP (2 weeks):

   #### Set up Project Infrastructure (Servers, Databases)
   - ***Server Configuration:*** Selection and setup of a cloud service provider (e.g., AWS) to host the application.
   - ***Database Setup:*** Implementation of a relational database system (e.g., MySQL, PhpMyAdmin) for user data, playlists, music metadata, 
     and API responses storage.

   #### Develop Basic User Interface
   - ***Design:*** Creation of wireframes and mockups for the UI design using tools like Figma or Adobe XD.
   - ***Implementation:*** Development of the front-end with HTML, CSS, JavaScript, and Bootstrap for responsive design.

   #### Implement Integration with Weather and Location APIs
   - ***API Selection:*** Choosing reliable APIs for weather forecasts (e.g., OpenWeatherMap) and location data (e.g., Google Places API).
   - ***Integration:*** Developing back-end logic to query these APIs based on user location, including API request handling and error 
     management.

   #### Basic Playlist Curation Based on Weather Data
   - ***Algorithm Design:*** Designing algorithms to analyze weather data and select music matching the weather's mood.
   - ***Playlist Generation:*** Implementing logic to dynamically generate playlists based on weather data and user preferences, integrating 
     with a music library for song selection.

 ### 2.Features and Testing (3 Weeks)

   #### Develop Mood Analysis Feature
   - ***Objective:*** Analyze user's current mood through user feedback by asking how are they feeling today.
   - ***Implementation:*** Use algorithms to classify mood based on user data and adjust music recommendations accordingly.
   - ***Tools:*** Javascript for algorithm development.

   #### Enhance Playlist Customization Using algorithm
   - ***Objective:*** Provide highly personalized playlists that adapt not just to weather and location but also to nuanced user feedback.
   - ***Implementation:*** Implement advanced algorithm that updates the playlist recommendation.
   - ***Tools:*** Inbuilt music data and javascript for the algorithm.

  #### Integrate User Feedback Mechanisms
  - ***Objective:*** Incorporate user feedback to continuously improve the music recommendation engine.
  - ***Implementation:*** Develop a feedback loop allowing users to rate songs, playlists, and overall satisfaction, feeding this data back into the recommendation engine for refinement.
  - ***Tools:*** JavaScript for frontend feedback mechanisms, PHP and SQL for backend data processing.

  ### Testing Plan

  #### Unit Testing for Individual Components
- ***Objective:*** Ensure that each component of the application functions correctly in isolation.

#### Integration Testing for API Integrations
- ***Objective:*** Verify that the application components work together as expected and external API integrations (weather, location, music APIs) function seamlessly.

#### User Acceptance Testing with a Small Group of Target Users
- ***Objective:*** Confirm that the application meets the requirements and expectations of end-users.
- ***Implementation:*** Select a diverse group of users to use the application in real-world conditions. Gather feedback on usability, functionality, and overall experience.

## 3. Delivery of First Revision (3 Weeks)

### Tasks

1. ***Address Issues Identified During Testing:***
   - Collect and analyze data from user acceptance testing, bug reports, and performance metrics.
   - Prioritize issues based on their impact on user experience and system performance.
   - Allocate resources for bug fixes, performance improvements, and security enhancements.

2. ***Refine UI/UX Based on User Feedback:***
   - Conduct user surveys and interviews to gather feedback on the interface and overall user experience.
   - Implement design changes to improve navigation, accessibility, and visual appeal.
   - Test UI/UX improvements with a focus group to ensure they meet user expectations.


## 4. Delivery of Second Revision/Final Product (1 Week)

The second revision aims to finalize the project for launch, ensuring all features are polished and perform optimally.

### Tasks

1. ***Finalize All Pending Features:***
   - Complete the development and integration of any remaining features.
   - Ensure all components are fully functional and meet project requirements.

2. ***Conduct Comprehensive Testing Including Security and Performance:***
   - Perform extensive testing covering all aspects of the application, including load testing, security vulnerability assessments, and user experience evaluations.
   - Address any issues found during this phase to ensure the platform is robust and secure.


## 5. Deployment and Archiving

The final phase involves deploying the project for public access and establishing protocols for future maintenance and archiving.

### Tasks

1. ***Determine Deployment Platform:***
   - Evaluate cloud services for hosting, considering scalability, reliability, and cost.
   - Set up the production environment, ensuring it is configured for optimal performance.

2. ***Develop Archiving Strategy for Project Documentation and Codebase:***
   - Organize all project documentation, including design documents, development notes, and testing reports.
   - Establish a version control system for the codebase, ensuring it is well-documented and accessible for future development.

3. ***Plan for Future Access and Potential Project Expansion:***
   - Develop a roadmap for future features and improvements based on user feedback.
   - Establish a support and maintenance plan to ensure the platform remains functional and relevant.

## Future Goals
- Enriching Dhvani's music library through collaborations.
- Transitioning to direct monetary compensation models.
- Establishing a financially sustainable ecosystem.

## Risk Management
- Regular technology audits.
- Market analysis and continuous user feedback.
- Stringent data privacy protocols.

## Evaluation and Monitoring
- User engagement rates, customer feedback scores, and revenue growth as success metrics.
- Monthly performance reviews and market trend analysis.


## Project Overview

| **Project Title**           | Dhvani - Tunes for the Forecast                                                                                   |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Project Objective**       | Develop a music streaming service that delivers personalized playlists tailored to the user's mood and the weather. |

## Tech Stack

| **Component**           | **Technologies**                                                                                   |
|-------------------------|----------------------------------------------------------------------------------------------------|
| **Front-end**           | HTML, CSS, Bootstrap, JavaScript - For creating a responsive and visually appealing user interface |
| **Back-end**            | PHP, SQL - For server-side operations and database management                                      |
| **APIs**                | open-meteo.com (Weather forecasts), Google Places API (Location data)                              |
| **AI and Machine Learning** | ChatGPT (Generate Python code for MIDI music file creation), Google Colab (MIDI file generation)  |
| **Music Production**    | Garage Band - For music creation and editing                                                       |


## Milestones and Schedule

| **Weeks** | **Milestone**                       | **Start Date** | **End Date**   | **Tasks**                                                                                                         |
|-----------|------------------------------------|----------------|----------------|-------------------------------------------------------------------------------------------------------------------|
| 1-2       | MVP                                | Jan 29, 2024   | Feb 11, 2024   | - Set up Project Infrastructure (Servers, Databases)<br>- Develop Basic User Interface<br>- Implement Integration with Weather and Location APIs<br>- Basic Playlist Curation Based on Weather Data |
| 3-5       | Features and Testing               | Feb 12, 2024   | Mar 04, 2024   | - Develop Mood Analysis Feature<br>- Enhance Playlist Customization Using Algorithm<br>- Integrate User Feedback Mechanisms<br>- Testing Plan: Unit, Integration, User Acceptance |
| 6-8       | Delivery of First Revision         | Mar 05, 2024   | Mar 25, 2024   | - Address Issues Identified During Testing<br>- Refine UI/UX Based on User Feedback                                |
| 9         | Delivery of Second Revision/Final Product | Mar 26, 2024   | Apr 01, 2024   | - Finalize All Pending Features<br>- Conduct Comprehensive Testing Including Security and Performance              |
| 10        | Deployment and Archiving           | Apr 02, 2024   | Apr 08, 2024   | - Determine Deployment Platform<br>- Develop Archiving Strategy for Project Documentation and Codebase<br>- Plan for Future Access and Potential Project Expansion          |

*Project start date: January 29, 2024*

