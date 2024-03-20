#  Current State and Intended Goals

## 1. Project Overview

**Dhvani** is an innovative music streaming service crafted to offer a personalized listening experience by adjusting playlists not only to the user's mood but also incorporating environmental factors such as weather and location. By developing sophisticated algorithms, Dhvani aims to revolutionize user interaction with music, ensuring every listening session is uniquely tailored to the individual's immediate context and emotional state.

### Purpose
Dhvani's primary goal is to provide a deeply personalized music streaming experience that dynamically responds in real-time, delivering soundtracks that perfectly align with the listener's environment and mood. This innovative approach aims to elevate user engagement with music and introduce a new layer of personalization within the music streaming industry.

### Target Users
Dhvani targets a broad spectrum of music lovers who desire an enriched and dynamic listening experience. This includes users who are:
- Active individuals or those frequently outdoors, needing music that resonates with their changing surroundings.
- In search of music that mirrors their current mood, whether for relaxation, concentration, or socializing.
- Eager to explore music that suits their tastes and situational context without the hassle of manually selecting songs.

### Key Functionalities
- **Mood Detection**: Employs user input and contextual analysis to determine mood, tailoring the music selection accordingly.
- **Environmental Adaptation**: Leverages weather and location APIs to adapt playlists that complement the prevailing environmental conditions.
- **Location-Based Music**: Curates playlists featuring music that reflects the culture or artists from the user’s current location, offering an immersive experience that connects listeners with local sounds and rhythms.

## Intended Goals

By this juncture in the semester, my objectives for Dhvani included:

1. **Core Algorithm Development**: Finalizing the initial version of the algorithm that integrates mood detection with environmental factors for personalized music selection.
2. **User Interface (UI) Design**: Introducing a user-friendly and intuitive interface for effortless navigation and music control.
3. **Mood Detection Integration**: Implementing functionality for mood detection based on user input, by selecting the mood with the button.
4. **Weather and Location Adaptation**: Achieving successful integration with weather and location APIs to tailor playlists according to current environmental conditions.
5. **Location-Based Music**: Developing the capability to offer playlists that resonate with the listener's current location, featuring local cultural music or artists.

### Achieved vs. Intended Goals
I have effectively developed the core algorithm and crafted an intuitive UI. The mood detection feature is operational but requires further refinement for enhanced accuracy. Weather and location adaptation is functional but continues to be fine-tuned for more precise playlist personalization. The location-based music feature has been partially implemented, with ongoing efforts to expand the music database to cover a wider range of locations and cultural sounds.

### Learnings
The gap between the intended goals and what I have achieved thus far has highlighted the challenges in accurately capturing and integrating mood, environmental factors, and location-specific cultural music into the personalization algorithm. These experiences have emphasized the value of iterative development and the necessity for continuous improvement based on user interactions and feedback.


## 2. Implemented Features and Discrepancies

### Implemented Features

Throughout the development phase of Dhvani, several key features have been successfully implemented, contributing significantly towards achieving my vision of a highly personalized music streaming service. These features include:

- **Core Algorithm Development**: I have finalized the initial version of the sophisticated algorithm designed to personalize music selection by integrating user mood detection with environmental factors such as weather and location.
- **User Interface (UI) Design**: A user-friendly and intuitive interface has been introduced, facilitating effortless navigation and control over the music experience, making it accessible to a wide range of users.
- **Environmental Adaptation**: Through successful integration with weather and location APIs, Dhvani can now adapt playlists to complement the prevailing environmental conditions, offering users a seamless and contextually relevant listening experience.
- **Location-Based Music**: I've initiated the development of the location-based music feature, which curates playlists featuring music that reflects the culture or artists from the user’s current location, enhancing the immersive experience Dhvani aims to provide.

### Discrepancies

While significant progress has been made, there are discrepancies between some of my intended goals and the outcomes achieved so far. These discrepancies, along with the lessons learned, are detailed below:

- **Environmental Adaption**: Making the music playlist mapping with the weather condition of the location is kind of tough. The type of weather defined by the API has limited weather descriptions which affects the curation of the personalized music playlist.
    - **Lesson Learned**: This challenge underscored the importance of API and also the music playlist that rely heavily on API JSON data.

- **Complete Location-Based Music Implementation**: Although partially implemented, the location-based music feature has not been fully realized to the extent I envisioned at the start of the semester. Expanding the music database to cover a wider range of locations and cultural sounds has proven to be more resource-intensive than initially estimated.
    - **Lesson Learned**: The development highlighted the need for more in-depth market and music industry research before setting implementation timelines, especially for features that require extensive content curation and partnership with music rights holders.

These discrepancies have been instrumental in refining my approach to feature development and implementation. They have emphasized the need for continuous iteration, user feedback, and adaptability in the development process, ensuring that Dhvani evolves to meet its goals effectively.
