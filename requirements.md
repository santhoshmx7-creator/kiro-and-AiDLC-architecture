# Requirements Document

## Introduction

She Shield AI is a professional, AI-powered women safety web application built for a college innovation challenge. The application provides real-time emergency response capabilities including SOS triggering with GPS location sharing, voice-activated emergency detection, fake call simulation for escape scenarios, emergency contact management, and curated safety tips. The frontend is built with HTML, CSS, JavaScript, and Bootstrap using a modern pink-themed responsive UI. The backend leverages AWS cloud services including API Gateway, Lambda, DynamoDB, SNS, and S3.

## Glossary

- **App**: The She Shield AI web application
- **SOS_System**: The emergency alert subsystem responsible for triggering alerts and broadcasting location
- **Voice_Detector**: The browser-based speech recognition module that listens for trigger phrases
- **Fake_Call_Module**: The UI component that simulates an incoming phone call
- **Contact_Manager**: The subsystem for storing and managing emergency contacts
- **Location_Service**: The browser Geolocation API wrapper that retrieves and tracks user coordinates
- **Notification_Service**: The AWS SNS-backed service that dispatches SMS/email alerts to emergency contacts
- **Lambda_Function**: AWS Lambda serverless function handling backend logic
- **API_Gateway**: AWS API Gateway endpoint exposing Lambda functions to the frontend
- **DynamoDB_Table**: AWS DynamoDB table persisting user profiles, contacts, and alert history
- **S3_Bucket**: AWS S3 bucket hosting static frontend assets
- **Safety_Tips_Section**: The UI section displaying curated personal safety advice
- **User**: A registered woman using the She Shield AI application

---

## Requirements

### Requirement 1: SOS Emergency Alert

**User Story:** As a User, I want to trigger an SOS alert with a single tap, so that my emergency contacts are immediately notified with my location.

#### Acceptance Criteria

1. WHEN the User activates the SOS button, THE SOS_System SHALL capture the User's current GPS coordinates via the Location_Service within 3 seconds.
2. WHEN GPS coordinates are obtained, THE SOS_System SHALL send an HTTP POST request to the API_Gateway containing the User's identifier, coordinates, and timestamp.
3. WHEN the API_Gateway receives the SOS request, THE Lambda_Function SHALL dispatch an SMS alert to all registered emergency contacts via the Notification_Service within 10 seconds.
4. WHEN the SMS alert is dispatched, THE Lambda_Function SHALL persist the alert record including coordinates, timestamp, and contact delivery status to the DynamoDB_Table.
5. IF the Location_Service fails to obtain GPS coordinates within 3 seconds, THEN THE SOS_System SHALL send the alert with the last known coordinates and display a warning message to the User.
6. IF the API_Gateway request fails, THEN THE SOS_System SHALL retry the request up to 3 times with a 2-second interval before displaying an error notification to the User.
7. WHEN an SOS alert is active, THE SOS_System SHALL display a visible countdown timer and a cancel option for 10 seconds before final dispatch.

---

### Requirement 2: Voice-Triggered Emergency Detection

**User Story:** As a User, I want the app to detect distress keywords from my voice, so that I can trigger an emergency alert hands-free.

#### Acceptance Criteria

1. WHEN the User enables voice detection, THE Voice_Detector SHALL activate the browser's SpeechRecognition API and begin continuous listening.
2. WHEN the Voice_Detector is active, THE Voice_Detector SHALL process audio input and match it against a configurable list of trigger phrases including "help me", "SOS", and "She Shield".
3. WHEN a trigger phrase is detected with a confidence score above 0.75, THE Voice_Detector SHALL invoke the SOS_System to initiate the emergency alert flow.
4. WHILE voice detection is active, THE App SHALL display a visible microphone indicator showing the listening state.
5. IF the browser does not support the SpeechRecognition API, THEN THE Voice_Detector SHALL display a browser compatibility notice and disable the voice detection toggle.
6. WHEN the User disables voice detection, THE Voice_Detector SHALL stop the SpeechRecognition session and release the microphone resource.

---

### Requirement 3: Emergency Contacts Management

**User Story:** As a User, I want to add, edit, and remove emergency contacts, so that the right people are notified during an emergency.

#### Acceptance Criteria

1. THE Contact_Manager SHALL allow the User to add up to 5 emergency contacts, each with a name, phone number, and optional email address.
2. WHEN the User submits a new contact, THE Contact_Manager SHALL validate that the phone number matches the E.164 international format before saving.
3. WHEN a valid contact is submitted, THE Contact_Manager SHALL persist the contact to the DynamoDB_Table via the API_Gateway and display a success confirmation.
4. IF a duplicate phone number is submitted, THEN THE Contact_Manager SHALL display an inline validation error and reject the submission.
5. WHEN the User deletes a contact, THE Contact_Manager SHALL remove the contact from the DynamoDB_Table and update the displayed contact list within 2 seconds.
6. WHEN the User edits a contact, THE Contact_Manager SHALL pre-populate the edit form with existing contact data and apply the same validation rules on save.
7. IF the DynamoDB_Table operation fails, THEN THE Contact_Manager SHALL display a descriptive error message and preserve the unsaved form data.

---

### Requirement 4: Fake Call Feature

**User Story:** As a User, I want to simulate an incoming phone call, so that I can safely exit uncomfortable or dangerous situations.

#### Acceptance Criteria

1. WHEN the User activates the fake call feature, THE Fake_Call_Module SHALL display a full-screen incoming call overlay within 500 milliseconds.
2. THE Fake_Call_Module SHALL allow the User to configure a caller name and an optional delay of 0 to 60 seconds before the call overlay appears.
3. WHEN the fake call overlay is displayed, THE Fake_Call_Module SHALL play a ringtone audio loop using the browser's Web Audio API.
4. WHEN the User taps the answer button on the overlay, THE Fake_Call_Module SHALL transition to a simulated in-call screen displaying a call duration timer.
5. WHEN the User taps the end call button, THE Fake_Call_Module SHALL dismiss the overlay, stop the audio, and return the User to the main screen.
6. IF the browser blocks autoplay audio, THEN THE Fake_Call_Module SHALL display a muted call overlay and show a notice that audio requires user interaction.

---

### Requirement 5: Safety Tips Section

**User Story:** As a User, I want to browse curated personal safety tips, so that I can be better prepared for unsafe situations.

#### Acceptance Criteria

1. THE Safety_Tips_Section SHALL display a minimum of 10 categorised safety tips covering topics including travel safety, digital safety, and self-defence awareness.
2. WHEN the page loads, THE Safety_Tips_Section SHALL render all tip cards with a title, description, and category icon.
3. WHEN the User filters tips by category, THE Safety_Tips_Section SHALL display only the tips matching the selected category within 300 milliseconds without a page reload.
4. THE Safety_Tips_Section SHALL be fully readable and navigable on viewport widths from 320px to 2560px.

---

### Requirement 6: Responsive Pink-Themed UI

**User Story:** As a User, I want a modern, visually polished interface, so that the app feels trustworthy and easy to use under stress.

#### Acceptance Criteria

1. THE App SHALL apply a consistent pink-themed design system using a primary colour of #E91E8C, a secondary colour of #FF6B9D, and a dark background of #0D0D0D across all pages.
2. THE App SHALL use Bootstrap 5 grid and utility classes to ensure a fully responsive layout across mobile, tablet, and desktop viewports.
3. THE App SHALL include smooth CSS transitions of 300ms or less on all interactive elements including buttons, cards, and overlays.
4. THE App SHALL display a hero section on the landing page containing a headline, a subheadline, the primary SOS button, and a brief feature overview.
5. THE App SHALL load all static assets including HTML, CSS, JavaScript, and media files from the S3_Bucket.
6. WHEN the App is viewed on a viewport narrower than 768px, THE App SHALL collapse the navigation into a hamburger menu and stack all card components vertically.

---

### Requirement 7: AWS Cloud Architecture Integration

**User Story:** As a developer, I want the app to use AWS cloud services, so that the backend is scalable, serverless, and production-ready.

#### Acceptance Criteria

1. THE Lambda_Function SHALL handle all backend operations including SOS dispatch, contact CRUD, and alert history retrieval without requiring a persistent server.
2. THE API_Gateway SHALL expose RESTful endpoints for SOS trigger (`POST /sos`), contact management (`GET/POST/PUT/DELETE /contacts`), and alert history (`GET /alerts`).
3. THE DynamoDB_Table SHALL store User profiles, emergency contacts, and alert records using `userId` as the partition key and `timestamp` as the sort key where applicable.
4. THE Notification_Service SHALL use AWS SNS to send SMS messages to emergency contact phone numbers upon SOS activation.
5. THE S3_Bucket SHALL host all static frontend assets and be configured with a public read policy and CloudFront distribution for low-latency delivery.
6. WHEN a Lambda_Function execution fails, THE Lambda_Function SHALL log the error details to AWS CloudWatch and return a structured JSON error response with an appropriate HTTP status code.
