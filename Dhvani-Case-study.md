# Dhvani: The Future of Music Streaming

## A New Dimension of Personalization - Blending AI Melodies with the Mood, Climate and Place

### Project Goal

Dhvani's project is all about giving your music experience a cool twist. Picture this: playlists that not only match your mood but also fit perfectly with the weather and your current location. We're mixing the ultimate personalized soundtracks for you, leveraging some neat tech to ensure every tune is just right for the moment. And here’s the kicker: 80% of the tunes are crafted by AI, introducing a fresh wave of innovation to your listening. Get ready for a blend of creativity and technology, bringing you unique sounds tailored to your life.

- **Project Date**: Jan - Apr 2024
- **Total Duration**: 3 months

### My Role

Lead Developer and Designer - Handled all aspects of the Dhvani project, from concept development to execution, including AI music creation algorithm design for personalized playlists, and integrating weather and location-based features, driving the project to completion as a solo endeavor.

### How it Started!

As someone who listens to music daily, I've often pondered the convenience of a music app that could select songs based on my mood and the weather, all without me having to lift a finger. This thought lingered in my mind until one day it struck me—why not create such an app myself? That was the moment the idea for Dhvani was born, envisioning a service that intuitively aligns with the listener's feelings and surroundings, providing a soundtrack for every moment without requiring constant interaction. I also plan to introduce a feature that plays music connected to the artists and cultural preferences associated with the specific location of the user.

### Market Research

As of 2024, the number of users using different music streaming services is on the rise. 

### User Research

I employed user surveys, a fundamental research method, with a sample size of 10 to gather quantitative data on user tastes, behaviours, and preferences. The survey aimed to identify patterns and insights regarding music listening habits, frustrations, and desires.

#### Questions Included:

- How often do you listen to music throughout the day, and what activities or moods typically prompt you to listen?
- What frustrations or challenges do you encounter when trying to find music that suits your current mood or environment?
- How important is it for you to have music adapt to factors like weather and location? Can you provide examples of situations where this would be beneficial?
- What features or functionalities would you prioritize in a personalized music streaming service like Dhvani?
- Can you describe your experience with existing music streaming platforms? What do you like/dislike about them, and what improvements would you suggest for a better user experience?

### Ideation & Goal

The primary goal of Dhvani is to redefine the personal music streaming experience by delivering dynamically curated playlists that adapt to a user's mood, the current weather, and their location. It aims to create an immersive and intuitive listening experience where the music aligns seamlessly with the listener's environment and emotions without the need for active selection or input from the user.

### User Persona: John

- **Age**: 23 years
- **Occupation**: Software Engineer
- **Location**: Courtenay, B.C., Canada
- **Education**: BE in Computer Science
- **Status**: Employed
- **Interests**: Breathes music, Gadgets and apps, Discovering new music genres, Listens to music for at least 3 hours daily, Emotional well-being, Outdoor activities
- **Personality**: Introvert, Analytical, Busy, Messy, Independent
- **Goals**: Enjoys a personalized music experience that automatically adjusts to his current environments and moods, providing the perfect backdrop to his day without any effort from his part. Collecting various music of cultural and artists from different locations.
- **Quote**: “I’m all about efficiency and smart solutions. If there’s a way to make my daily routines smoother with technology, I’m on it.” - John

### UI/UX Design

#### Branding

I selected colors like orange, white, and black to create a calming and serene atmosphere for the project. These colors were chosen to convey feelings of warmth, peace, and elegance.

- **Typography**: Poppins
- **Logo**: Provided in the document.

### MVP

For Dhvani's MVP, my primary goal was to:

- Fetch weather information using API
- Playing song from the database that suits the weather
- Fetch location information using geolocation

### Technology Stack

In my technical planning for Dhvani:

- **Technology Choices**: I opted for HTML, CSS, JavaScript, PHP, and SQL. HTML was employed for the user interface, while CSS handled styling. JavaScript served as the primary language for most app functionalities, including algorithm development. I integrated the OpenWeather
Map API for weather data and utilized geolocation services. Additionally, I incorporated the OpenAI API to access information about artists and cultural music specific to each location.
- **API Selection**: Carefully selected based on their compatibility with Dhvani's requirements and functionalities, prioritizing accuracy in weather data and location-based music recommendations.
- **Architectural Pattern**: Structured Dhvani's project using the Modal-View-Controller (MVC) architectural pattern to ensure clear separation of concerns and maintainability throughout development.

### Challenges in Production

The production journey for Dhvani was filled with both challenges and learning opportunities. Here's a brief overview:

- **Project Initiation**: Began with setting up the project structure and diving into the development phase.
- **MVP Development**: Started with the minimum viable product, focusing on weather data fetching and song selection based on weather conditions.
- **Final Product Development Challenges**: Encountered challenges in developing the algorithm for song selection based on weather, which required several iterations.
- **AI Music Creation Exploration**: Initially planned to manually generate MIDI files using ChatGPT and Google Colab, but found the process tedious and explored alternative solutions.
- **Discovery of suno.ai**: Found suno.ai, a platform that allowed for the generation of songs based on prompts, including vocals.
- **Automation Idea with Puppeteer.js**: Planned to automate music creation using Puppeteer.js but encountered roadblocks with suno.ai's login authentication.
- **Manual Creation and Conclusion**: Resorted to manually creating songs on suno.ai due to authentication challenges but successfully implemented all main features of Dhvani.

### UI/UX Design: Details

#### Sitemap

Created a detailed sitemap to prioritize the user's perspective, ensuring an intuitive and efficient navigation structure.

#### Wireframes

- Started with paper wireframes to sketch out initial design concepts.
- Transitioned to digital low-fidelity wireframes to refine layout and element positioning.

### MVP Features

- **Dynamic Weather Adaptation**: Dhvani adjusts music recommendations based on real-time weather data.
- **Location-based Music Discovery**: Utilizes location data to offer culturally or geographically relevant music playlists.
- **Mood-based Music Selection**: Allows users to select their mood for tailored playlist recommendations.

### Technology Stack Details

- **HTML/CSS**: For user interface design and styling.
- **JavaScript/PHP**: For app functionalities and server-side processing.
- **SQL**: For database management.
- **APIs**: OpenWeatherMap for weather data; geolocation services for location tracking; OpenAI for artist and cultural music information.

### Test Plan

- **Functionality Testing**: Verified across different devices and browsers.
- **Accessibility Audits**: Conducted to ensure compliance with WCAG guidelines.
- **Speed Testing**: Assessed using Google PageSpeed Insights for both mobile and desktop performance.
- **User Experience Testing**: Gathered feedback from real users to evaluate usability and intuitive design.

### Beta Testing

- **Deployment**: Deployed the beta version on an AWS server for real-world testing.
- **Feedback Collection**: Utilized surveys, interviews, and analytics tools to gather comprehensive feedback from a diverse group of beta testers.

### Deployment and Post-Deploy Activities

- **Monitoring**: Employed Microsoft Clarity for real-time analytics and user behavior analysis.
- **Optimization**: Used insights from analytics to make data-driven decisions for enhancing user experience.

Dhvani represents a significant step forward in personalized music streaming, blending advanced technology with user-centric design to create a unique and immersive listening experience.
