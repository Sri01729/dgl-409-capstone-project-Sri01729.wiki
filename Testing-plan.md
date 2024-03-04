# Dhvani Test Plan

## Quality Assurance (QA) Testing

| Test Type     | Description                                                                           | Tools/Methods         | Expected Outcome                                  | Actual Outcomes |
|---------------|---------------------------------------------------------------------------------------|-----------------------|----------------------------------------------------|-----------------|
| Navigation    | Verify that all links and buttons navigate correctly.                                 | Manual Testing        | All navigational elements work as intended.        |                 |
| Functionality | Test forms submission, modals operation, and hover states.                            | Manual Testing | Functional elements perform correctly without errors. |                 |
| Content       | Check for spelling, image placement, and brand consistency.                           | Manual Review, Spell Check Tools | Content is error-free, images are correctly aligned, and brand style is consistent. |                 |
| Brand Consistency | Ensure the application's visual and interactive elements are consistent. | Manual Review| Uniform appearance and behavior across all app components. |                 |

## Code Validation

| Test Type     | Description                                           | Tools/Methods   | Expected Outcome                            | Actual Outcomes |
|---------------|-------------------------------------------------------|-----------------|--------------------------------------------|-----------------|
| Code Structure| Validate the use of semantic HTML, CSS and organization of JavaScript files. | HTML Validator, CSS Validator, Linting Tools | Code meets industry standards for semantics and organization. |                 |

## API Testing

| Test Case ID | API Feature                        | Test Case Description                                      | Steps to Execute                                                                                         | Expected Outcome                                      | Actual Outcomes |
|--------------|------------------------------------|------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------------------------------------------------------|-----------------|
| AT1          | Weather Data API                   | Test retrieval of weather data based on user location      | 1. Send a request to the weather API with a known location<br>2. Validate the response data matches the location | Accurate weather data for the specified location      |                 |
| AT2          | Location Services API              | Verify location-based music recommendations                | 1. Use the location services API to determine user's current location<br>2. Check if the music recommendations are relevant | Relevant music recommendations for the user's location |                 |
| AT3          | User Authentication and Authorization API | Test login and access control mechanisms                 | 1. Attempt to log in with valid credentials<br>2. Try accessing restricted endpoints without proper authorization | Successful login and appropriate access control       |                 |



## UX Testing

| Test Type          | Description                                                    | Tools/Methods   | Expected Outcome                                               | Actual Outcomes |
|--------------------|----------------------------------------------------------------|-----------------|-----------------------------------------------------------------|-----------------|
| User Testing       | Conduct sessions with real users to gather feedback on usability. | Interviews, Surveys | Insights into user satisfaction and areas for improvement. |                 |
| Observational Testing | Perform interviews to understand user interactions and preferences. | Interviews, Observation | Qualitative data on user experience and interaction patterns. |                 |
| Digital Testing    | Utilize card sorting, tree testing, A/B testing for UX evaluation. | Digital UX Tools | Quantitative data to inform UX decisions.                      |                 |
| Speed Testing      | Evaluate page load speed, mobile responsiveness, browser compatibility. | Lighthouse, Google PageSpeed Insights | Application performs optimally on various devices and browsers. |                 |

## User Testing

| Test Case ID | Test Case Description                                | Steps to Execute                                                                                       | Expected Outcome                                                      | Actual Outcomes |
|--------------|------------------------------------------------------|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|-----------------|
| UT1          | Ability to play a music                              | 1. Open Dhvani app<br>2. Browse or search for a track<br>3. Click the play button                     | Music starts playing without errors and with clear audio quality.     |                 |
| UT2          | Select mood and play music                           | 1. Open Dhvani app<br>2. Navigate to the mood selection feature<br>3. Select a mood<br>4. Play music  | Music that matches the selected mood starts playing.                  |                 |
| UT3          | Based on the climate play a music                    | 1. Open Dhvani app<br>2. Allow the app to access weather data<br>3. Music plays automatically         | Music that fits the current weather conditions starts playing.        |                 |
| UT4          | Based on the location play a music                   | 1. Open Dhvani app<br>2. Allow the app to access location data<br>3. Music plays automatically        | Music that fits the current location or cultural context starts playing. |                 |
| UT5          | Navigate through the app                              | 1. Open Dhvani app<br>2. Explore different sections like Playlist, Search, Settings                  | User can easily navigate and find different sections without confusion. |                 |
| UT6         | Feedback mechanism                                    | 1. Open Dhvani app<br>2. Navigate to the Feedback section<br>3. Submit feedback                       | Feedback is submitted successfully and user receives a confirmation.  |                 |

## SEO Testing

| Test Type     | Description                                      | Tools/Methods | Expected Outcome                                    | Actual Outcomes |
|---------------|--------------------------------------------------|---------------|------------------------------------------------------|-----------------|
| SEO Evaluation| Examine keyword usage, meta tags, URL structure, and image alt texts. | SEO Audit Tools | Enhanced visibility in search engine results.        |                 |

## Accessibility Testing

| Test Type     | Description                                                           | Tools/Methods | Expected Outcome                                  | Actual Outcomes |
|---------------|-----------------------------------------------------------------------|---------------|----------------------------------------------------|-----------------|
| Accessibility | Assess screen reader compatibility, keyboard navigation, color contrast. | WAVE, AXE     | The application is accessible to users with diverse abilities. |                 |

## Security Evaluation

| Test Type | Description                                                     | Tools/Methods       | Expected Outcome                              | Actual Outcomes |
|-----------|-----------------------------------------------------------------|---------------------|------------------------------------------------|-----------------|
| Security  | Test for proper permissions, login systems, and security models. | Security Audit Tools, Manual Testing | Secure application with no unauthorized access. |                 |

## Test Plan Graphical Representation

![diagram (1)](https://github.com/nic-dgl409-wi24/dgl-409-capstone-project-Sri01729/assets/113390354/91aad70a-2d10-4818-8ebb-b3209d82c0ab)
