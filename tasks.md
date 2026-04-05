# Implementation Plan: She Shield AI

## Overview

Build a single-file SPA (`index.html`) with embedded CSS/JS and a Node.js AWS Lambda backend. Implementation proceeds from UI shell → core JS modules → AWS Lambda functions → wiring and integration. Property-based tests use fast-check and run in a minimal Node.js test harness alongside the frontend modules.

## Tasks

- [ ] 1. Project scaffold and design system
  - Create `index.html` with Bootstrap 5 CDN, CSS custom properties (`--primary`, `--secondary`, `--bg-dark`, glassmorphism card styles), and animation keyframes (SOS pulse glow, card hover lift, overlay entrance, mic breathing)
  - Add navigation bar with logo, hamburger collapse on <768px viewports
  - Add hero section: headline, subheadline, primary SOS button with pulsing glow ring, feature badge strip, particle/gradient background
  - Add section placeholders for: SOS panel, Voice Detection, Contacts, Fake Call, Safety Tips, Alert History
  - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6_

- [ ] 2. LocationService module
  - [ ] 2.1 Implement `LocationService` in a `<script>` block
    - `getCurrentPosition()` — Promise with 3s timeout, resolves `{lat, lng}`
    - `getLastKnown()` — returns cached coords or null
    - `startWatching()` / `stopWatching()` — continuous background tracking with cache update
    - GPS timeout fallback: resolve with last-known coords and set `isLastKnown: true`; if no cache, reject with `'LOCATION_UNAVAILABLE'`
    - _Requirements: 1.1, 1.5_

  - [ ]* 2.2 Write unit tests for LocationService
    - Test timeout fallback returns last-known coords
    - Test rejection when no cache exists
    - _Requirements: 1.1, 1.5_

- [ ] 3. APIClient module
  - [ ] 3.1 Implement `APIClient` with `post`, `get`, `put`, `delete` methods
    - Wrap `fetch` with retry logic: up to 3 attempts, 2-second interval between retries
    - Inject `Authorization` header (placeholder bearer token)
    - On all 3 attempts exhausted, throw a structured error `{code: 'MAX_RETRIES_EXCEEDED'}`
    - _Requirements: 1.6_

  - [ ]* 3.2 Write property test for retry exhaustion (Property 8)
    - **Property 8: SOS retry exhaustion produces error notification**
    - **Validates: Requirements 1.6**
    - Use `fc.constant('network-error')` × 3 to simulate 3 consecutive failures; assert no 4th attempt and error is thrown

- [ ] 4. ContactManager module
  - [ ] 4.1 Implement `ContactManager.validate(contact)`
    - Validate phone against E.164 regex `/^\+[1-9]\d{1,14}$/`
    - Validate name (1–100 chars), optional email format
    - Return `{valid: Boolean, errors: string[]}`
    - _Requirements: 3.2_

  - [ ]* 4.2 Write property test for phone validation (Property 1)
    - **Property 1: Phone number validation rejects all non-E.164 strings**
    - **Validates: Requirements 3.2, 3.4**
    - Use `fc.string()` filtered to exclude valid E.164 patterns; assert `validate()` returns `{valid: false}`

  - [ ] 4.3 Implement `ContactManager.add`, `list`, `update`, `remove`
    - `add`: check duplicate phone → reject with inline error; check list length ≤ 5 → reject if at limit; call `APIClient.post('/contacts', contact)`; update local state
    - `list`: call `APIClient.get('/contacts')`; cache locally
    - `update`: pre-populate form; call `APIClient.put('/contacts/{id}', data)`; apply same validation
    - `remove`: call `APIClient.delete('/contacts/{id}')`; update displayed list within 2s
    - On DynamoDB op failure: display descriptive error, preserve unsaved form data
    - _Requirements: 3.1, 3.3, 3.4, 3.5, 3.6, 3.7_

  - [ ]* 4.4 Write property test for duplicate rejection (Property 2)
    - **Property 2: Duplicate phone numbers are always rejected**
    - **Validates: Requirements 3.4**
    - Use `fc.array(contactArb)` with a duplicate phone appended; assert `add()` returns validation error and list length unchanged

  - [ ]* 4.5 Write property test for max 5 contacts (Property 3)
    - **Property 3: Contact list never exceeds 5 entries**
    - **Validates: Requirements 3.1**
    - Use `fc.array(contactArb, {maxLength: 20})`; run all adds; assert `list.length <= 5`

  - [ ] 4.6 Render contacts UI
    - Contact list cards with name, phone, edit/delete buttons
    - Add/edit modal form with inline validation error display
    - Success confirmation on save; error message with preserved form data on failure
    - _Requirements: 3.1, 3.3, 3.5, 3.6, 3.7_

- [ ] 5. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. SOSController module
  - [ ] 6.1 Implement `SOSController.activate`, `cancel`, `getStatus`
    - On activate: show 10s countdown overlay with cancel button; call `LocationService.getCurrentPosition()`
    - On GPS success: build SOS payload `{userId, lat, lng, timestamp, isLastKnown}`; call `APIClient.post('/sos', payload)`
    - On GPS timeout: use `getLastKnown()` coords with `isLastKnown: true`; show yellow warning banner
    - On GPS unavailable (no cache): block dispatch; show red error "Location unavailable — enable GPS"
    - On API failure after 3 retries: show red toast "Alert failed. Call 911 immediately."
    - On success: show "Alert sent" confirmation; transition status to `'sent'`
    - `cancel()`: abort countdown, reset status to `'idle'`
    - _Requirements: 1.1, 1.2, 1.5, 1.6, 1.7_

  - [ ]* 6.2 Write property test for SOS payload always has coords (Property 4)
    - **Property 4: SOS payload always contains coordinates**
    - **Validates: Requirements 1.1, 1.5**
    - Use `fc.option(coordArb)` to simulate GPS states (fresh fix, cached, null); assert payload `lat`/`lng` are never null/undefined

  - [ ] 6.3 Render SOS UI panel
    - Large pulsing SOS button in hero section
    - Countdown overlay (10s timer + cancel button)
    - Status banners: warning (last-known), error (unavailable), success (sent), retry spinner
    - _Requirements: 1.7, 6.4_

- [ ] 7. VoiceDetector module
  - [ ] 7.1 Implement `VoiceDetector`
    - `isSupported()`: check `window.SpeechRecognition || window.webkitSpeechRecognition`; if false, disable toggle and show browser compatibility notice
    - `start()`: create `SpeechRecognition` instance, set `continuous: true`, attach `onresult` handler
    - `onresult` handler: for each result, check phrase match against `triggerPhrases` AND `confidence > 0.75`; if matched, call `SOSController.activate()`
    - `stop()`: call `recognition.stop()`, release microphone
    - `onTrigger(callback)`: register callback for phrase detection
    - Show breathing mic indicator while active
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6_

  - [ ]* 7.2 Write property test for voice confidence gate (Property 5)
    - **Property 5: Voice trigger only fires above confidence threshold**
    - **Validates: Requirements 2.2, 2.3**
    - Use `fc.float({min: 0, max: 1})` + `fc.string()`; assert SOS fires only when confidence > 0.75 and phrase matches trigger list

- [ ] 8. FakeCallModule
  - [ ] 8.1 Implement `FakeCallModule.schedule`, `answer`, `hangup`
    - `schedule({callerName, delaySeconds})`: validate delay in [0, 60]; use `setTimeout(delaySeconds * 1000)` to show overlay
    - Overlay: full-screen incoming call UI with caller name, answer/decline buttons; appears within 500ms for delay=0
    - `answer()`: transition to in-call screen with running call duration timer
    - `hangup()`: dismiss overlay, stop audio, return to main screen
    - Ringtone: generate tone via Web Audio API `OscillatorNode`; on autoplay block, show muted notice "Tap to enable audio"
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

  - [ ]* 8.2 Write property test for fake call timing bounds (Property 7)
    - **Property 7: Fake call overlay appears within timing bounds**
    - **Validates: Requirements 4.1, 4.2**
    - Use `fc.integer({min: 0, max: 60})`; mock `setTimeout`; assert overlay scheduled at `d * 1000`ms (±500ms tolerance)

- [ ] 9. SafetyTipsSection module
  - [ ] 9.1 Implement `SafetyTipsSection.render` and `filter`
    - Define at least 10 tip objects covering travel, digital, self-defence, general categories with `id`, `title`, `description`, `category`, `icon` (Bootstrap icon class)
    - `render(tips)`: generate tip cards with title, description, category icon badge
    - `filter(category)`: client-side filter, re-render matching cards within 300ms, no page reload
    - `getCategories()`: return distinct category list for filter buttons
    - Fully responsive: readable from 320px to 2560px
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

  - [ ]* 9.2 Write property test for filter completeness and soundness (Property 6)
    - **Property 6: Safety tip filtering is complete and sound**
    - **Validates: Requirements 5.3**
    - Use `fc.array(tipArb)` + `fc.constantFrom('travel','digital','self-defence','general')`; assert every returned tip matches category and no matching tip is omitted

- [ ] 10. Checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 11. AWS Lambda — contacts-handler (Node.js)
  - [ ] 11.1 Create `lambda/contacts-handler/index.js`
    - Handle `GET /contacts`: query DynamoDB `she-shield-users` by `userId`, filter `sk` beginning with `CONTACT#`
    - Handle `POST /contacts`: validate E.164 phone, check duplicate, check ≤5 limit, `PutItem` with `sk: CONTACT#<contactId>`
    - Handle `PUT /contacts/{id}`: validate, `UpdateItem`
    - Handle `DELETE /contacts/{id}`: `DeleteItem`
    - On failure: log `requestId`, `userId`, `operation`, `durationMs`, `errorType`, `errorMessage`, `stackTrace` to CloudWatch; return structured JSON error with appropriate HTTP status
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6, 3.7, 7.1, 7.2, 7.3, 7.6_

  - [ ]* 11.2 Write unit tests for contacts-handler
    - Test missing fields return 400
    - Test invalid E.164 returns 400
    - Test valid POST returns 201 with contact object
    - _Requirements: 3.2, 7.6_

- [ ] 12. AWS Lambda — sos-handler (Node.js)
  - [ ] 12.1 Create `lambda/sos-handler/index.js`
    - Validate input `{userId, lat, lng, timestamp}`; return 400 on missing/invalid fields
    - Query DynamoDB for contacts of `userId`
    - Publish SNS SMS to each contact phone number
    - `PutItem` alert record with `sk: ALERT#<timestamp>`, `alertId`, `contactsNotified`, `deliveryStatus`
    - Return `{alertId, status, contactsNotified}`
    - Log all fields to CloudWatch; on error return structured JSON error
    - _Requirements: 1.2, 1.3, 1.4, 7.1, 7.2, 7.3, 7.4, 7.6_

  - [ ]* 12.2 Write unit tests for sos-handler
    - Test missing `lat`/`lng` returns 400
    - Test valid payload returns 200 with `alertId`
    - _Requirements: 1.2, 1.3, 7.6_

- [ ] 13. AWS Lambda — alerts-handler (Node.js)
  - Create `lambda/alerts-handler/index.js`
  - Handle `GET /alerts?userId=...`: query DynamoDB for `sk` beginning with `ALERT#`, return sorted `Alert[]`
  - Log and return structured errors per CloudWatch pattern
  - _Requirements: 7.1, 7.2, 7.3, 7.6_

- [ ] 14. Wire frontend to live API
  - Set `APIClient` base URL to the deployed API Gateway stage URL (configurable constant at top of script)
  - Wire `SOSController` → `APIClient.post('/sos')`
  - Wire `ContactManager` CRUD → `APIClient` endpoints
  - Wire alert history fetch → `APIClient.get('/alerts')` and render history cards
  - Confirm voice detection toggle wires `VoiceDetector.start/stop` and updates mic indicator
  - Confirm fake call config form wires to `FakeCallModule.schedule`
  - _Requirements: 1.2, 2.1, 3.3, 7.2_

- [ ] 15. Final checkpoint — Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Property tests require `fast-check` (`npm install fast-check` in a minimal test directory or via CDN in a test HTML harness)
- Each property test is tagged `// Feature: she-shield-ai, Property N: <property_text>`
- Lambda functions require Node.js 18.x runtime; use AWS SDK v3 (`@aws-sdk/client-dynamodb`, `@aws-sdk/client-sns`)
- The `userId` for the hackathon demo can be a hardcoded constant or derived from `localStorage`
