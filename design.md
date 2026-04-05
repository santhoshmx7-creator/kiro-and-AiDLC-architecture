# Design Document: She Shield AI

## Overview

She Shield AI is a serverless, AI-assisted women safety web application built for a college innovation challenge. It delivers real-time emergency response through a polished, pink-themed single-page application (SPA) hosted on AWS S3/CloudFront. The frontend is pure HTML/CSS/JavaScript with Bootstrap 5; the backend is fully serverless using AWS API Gateway, Lambda, DynamoDB, and SNS.

The application targets mobile-first usage under stress, so every interaction is designed for speed (single tap, voice command) and clarity (large buttons, high-contrast pink palette, minimal cognitive load).

### Key Design Goals

- Sub-3-second SOS dispatch from tap to SMS delivery
- Zero-server-management via AWS serverless stack
- Offline-resilient: last-known GPS coordinates used as fallback
- Hackathon-grade UI: premium animations, glassmorphism cards, gradient hero

---

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph Browser["Browser (S3 + CloudFront)"]
        UI[HTML/CSS/JS SPA]
        SR[SpeechRecognition API]
        GEO[Geolocation API]
        WAA[Web Audio API]
    end

    subgraph AWS["AWS Cloud"]
        CF[CloudFront CDN]
        S3[S3 Static Hosting]
        APIGW[API Gateway REST API]
        subgraph Lambda["Lambda Functions"]
            SOS_FN[sos-handler]
            CONTACT_FN[contacts-handler]
            ALERT_FN[alerts-handler]
        end
        DDB[(DynamoDB)]
        SNS[SNS Topic]
        CW[CloudWatch Logs]
    end

    UI -->|HTTPS| CF
    CF --> S3
    UI -->|POST /sos| APIGW
    UI -->|CRUD /contacts| APIGW
    UI -->|GET /alerts| APIGW
    APIGW --> SOS_FN
    APIGW --> CONTACT_FN
    APIGW --> ALERT_FN
    SOS_FN --> DDB
    SOS_FN --> SNS
    SOS_FN --> CW
    CONTACT_FN --> DDB
    CONTACT_FN --> CW
    ALERT_FN --> DDB
    SNS -->|SMS| PhoneNumbers[Emergency Contact Phones]
```

### Request Flow: SOS Trigger

```mermaid
sequenceDiagram
    participant U as User
    participant UI as SPA (Browser)
    participant GEO as Geolocation API
    participant APIGW as API Gateway
    participant FN as sos-handler (Lambda)
    participant SNS as AWS SNS
    participant DDB as DynamoDB

    U->>UI: Tap SOS Button
    UI->>UI: Start 10s countdown overlay
    UI->>GEO: getCurrentPosition()
    GEO-->>UI: {lat, lng} (≤3s)
    UI->>APIGW: POST /sos {userId, lat, lng, timestamp}
    APIGW->>FN: invoke
    FN->>DDB: GetItem contacts for userId
    DDB-->>FN: contact list
    FN->>SNS: Publish SMS to each contact
    SNS-->>FN: MessageId
    FN->>DDB: PutItem alert record
    FN-->>APIGW: 200 {alertId, status}
    APIGW-->>UI: 200 response
    UI-->>U: "Alert sent" confirmation
```

---

## Components and Interfaces

### Frontend Components

#### 1. `SOSController`
Orchestrates the SOS flow: countdown timer, GPS acquisition, API call, retry logic, and UI state transitions.

```javascript
// Public interface
SOSController.activate()          // Start SOS flow
SOSController.cancel()            // Cancel within countdown window
SOSController.getStatus()         // Returns: 'idle' | 'countdown' | 'sending' | 'sent' | 'error'
```

#### 2. `VoiceDetector`
Wraps the browser `SpeechRecognition` API with phrase matching and confidence filtering.

```javascript
VoiceDetector.start()             // Begin continuous listening
VoiceDetector.stop()              // Stop and release microphone
VoiceDetector.isSupported()       // Returns boolean
VoiceDetector.onTrigger(callback) // Fires when phrase detected above threshold
// Config
VoiceDetector.triggerPhrases = ["help me", "sos", "she shield"]
VoiceDetector.confidenceThreshold = 0.75
```

#### 3. `ContactManager`
Handles CRUD for emergency contacts with client-side validation and API integration.

```javascript
ContactManager.add(contact)       // POST /contacts
ContactManager.update(id, data)   // PUT /contacts/{id}
ContactManager.remove(id)         // DELETE /contacts/{id}
ContactManager.list()             // GET /contacts → Contact[]
ContactManager.validate(contact)  // Returns {valid: bool, errors: string[]}
```

#### 4. `FakeCallModule`
Manages the fake call overlay lifecycle and Web Audio API ringtone.

```javascript
FakeCallModule.schedule(config)   // config: {callerName, delaySeconds}
FakeCallModule.answer()           // Transition to in-call screen
FakeCallModule.hangup()           // Dismiss overlay, stop audio
```

#### 5. `LocationService`
Wraps `navigator.geolocation` with timeout handling and last-known-coordinates caching.

```javascript
LocationService.getCurrentPosition()  // Promise<{lat, lng}> (3s timeout)
LocationService.getLastKnown()        // Returns cached coords or null
LocationService.startWatching()       // Continuous background tracking
LocationService.stopWatching()        // Release watcher
```

#### 6. `APIClient`
Thin HTTP client wrapping `fetch` with retry logic (3 attempts, 2s interval) and auth header injection.

```javascript
APIClient.post(path, body)        // Returns Promise<Response>
APIClient.get(path)               // Returns Promise<Response>
APIClient.put(path, body)         // Returns Promise<Response>
APIClient.delete(path)            // Returns Promise<Response>
// Internal: retries up to 3 times on network failure
```

#### 7. `SafetyTipsSection`
Renders tip cards and handles client-side category filtering.

```javascript
SafetyTipsSection.render(tips)    // Render all tip cards
SafetyTipsSection.filter(category) // Filter by category (≤300ms, no reload)
SafetyTipsSection.getCategories() // Returns string[]
```

### Backend Lambda Functions

#### `sos-handler`
- **Trigger**: `POST /sos`
- **Input**: `{ userId, lat, lng, timestamp }`
- **Logic**: Fetch contacts from DynamoDB → publish SNS SMS per contact → write alert record
- **Output**: `{ alertId, status, contactsNotified }`

#### `contacts-handler`
- **Trigger**: `GET|POST|PUT|DELETE /contacts`
- **Input**: varies by method
- **Logic**: CRUD operations on DynamoDB contacts table
- **Output**: contact object(s) or confirmation

#### `alerts-handler`
- **Trigger**: `GET /alerts`
- **Input**: `{ userId }` (query param)
- **Logic**: Query DynamoDB alert history for userId
- **Output**: `Alert[]`

### API Gateway Endpoints

| Method | Path | Lambda | Description |
|--------|------|--------|-------------|
| POST | /sos | sos-handler | Trigger SOS alert |
| GET | /contacts | contacts-handler | List contacts |
| POST | /contacts | contacts-handler | Add contact |
| PUT | /contacts/{id} | contacts-handler | Update contact |
| DELETE | /contacts/{id} | contacts-handler | Delete contact |
| GET | /alerts | alerts-handler | Get alert history |

---

## Data Models

### DynamoDB Table: `she-shield-users`

**Partition Key**: `userId` (String)  
**Sort Key**: `sk` (String) — used as a composite key discriminator

#### Contact Record
```json
{
  "userId": "user_abc123",
  "sk": "CONTACT#contact_001",
  "contactId": "contact_001",
  "name": "Jane Doe",
  "phone": "+14155552671",
  "email": "jane@example.com",
  "createdAt": "2024-01-15T10:30:00Z"
}
```

#### Alert Record
```json
{
  "userId": "user_abc123",
  "sk": "ALERT#2024-01-15T10:35:00Z",
  "alertId": "alert_xyz789",
  "lat": 37.7749,
  "lng": -122.4194,
  "timestamp": "2024-01-15T10:35:00Z",
  "contactsNotified": ["+14155552671"],
  "deliveryStatus": {
    "+14155552671": "delivered"
  }
}
```

### Client-Side Contact Object (JavaScript)
```javascript
{
  id: String,          // UUID
  name: String,        // 1–100 chars
  phone: String,       // E.164 format: /^\+[1-9]\d{1,14}$/
  email: String|null,  // optional, valid email format
  createdAt: String    // ISO 8601
}
```

### SOS Payload (POST /sos)
```javascript
{
  userId: String,
  lat: Number,         // -90 to 90
  lng: Number,         // -180 to 180
  timestamp: String,   // ISO 8601
  isLastKnown: Boolean // true if GPS timed out
}
```

### Safety Tip Object
```javascript
{
  id: String,
  title: String,
  description: String,
  category: "travel" | "digital" | "self-defence" | "general",
  icon: String         // Bootstrap icon class
}
```

---

## UI Design System

### Color Palette & Tokens
```css
:root {
  --primary: #E91E8C;
  --secondary: #FF6B9D;
  --bg-dark: #0D0D0D;
  --bg-card: rgba(255, 255, 255, 0.05);
  --text-primary: #FFFFFF;
  --text-muted: rgba(255, 255, 255, 0.6);
  --gradient-hero: linear-gradient(135deg, #E91E8C 0%, #FF6B9D 50%, #C2185B 100%);
  --glow-sos: 0 0 40px rgba(233, 30, 140, 0.8);
  --transition-fast: 300ms ease;
}
```

### Hero Section Structure
```
┌─────────────────────────────────────────────┐
│  [Nav: Logo + Hamburger on mobile]           │
├─────────────────────────────────────────────┤
│                                             │
│   She Shield AI          [Particle BG]      │
│   AI-Powered Safety for Every Woman         │
│                                             │
│   [🆘 ACTIVATE SOS]  [Learn More ↓]        │
│                                             │
│   ✦ Voice Detection  ✦ GPS Alert  ✦ Fake Call│
└─────────────────────────────────────────────┘
```

### Animation Specifications
- SOS button: pulsing glow ring (`box-shadow` keyframe, 1.5s infinite)
- Card hover: `translateY(-4px)` + shadow increase, 300ms ease
- Overlay entrance: `scale(0.9) → scale(1)` + `opacity 0 → 1`, 300ms
- Microphone indicator: breathing opacity animation when active
- Page transitions: `fadeIn` 200ms on section reveal

---

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Phone number validation rejects all non-E.164 strings

*For any* string that does not match the E.164 format (`/^\+[1-9]\d{1,14}$/`), `ContactManager.validate()` SHALL return `{ valid: false }` and the contact SHALL NOT be persisted.

**Validates: Requirements 3.2, 3.4**

---

### Property 2: Duplicate phone numbers are always rejected

*For any* contact list and any new contact whose phone number already exists in that list, `ContactManager.add()` SHALL return a validation error and the list length SHALL remain unchanged.

**Validates: Requirements 3.4**

---

### Property 3: Contact list never exceeds 5 entries

*For any* sequence of add operations, the contact list length SHALL never exceed 5 regardless of how many valid contacts are submitted.

**Validates: Requirements 3.1**

---

### Property 4: SOS payload always contains coordinates

*For any* SOS activation, the payload sent to `POST /sos` SHALL always contain a `lat` and `lng` value — either from the current GPS fix or from the last-known cached coordinates — and SHALL never be dispatched with null/undefined coordinates.

**Validates: Requirements 1.1, 1.5**

---

### Property 5: Voice trigger only fires above confidence threshold

*For any* speech recognition result, `VoiceDetector` SHALL only invoke the SOS flow when the detected phrase matches a trigger phrase AND the confidence score is strictly greater than 0.75. Results below or equal to 0.75 SHALL be silently ignored.

**Validates: Requirements 2.2, 2.3**

---

### Property 6: Safety tip filtering is complete and sound

*For any* category filter applied to the full tip list, every returned tip SHALL belong to the selected category, and no tip belonging to that category SHALL be omitted from the results.

**Validates: Requirements 5.3**

---

### Property 7: Fake call overlay appears within timing bounds

*For any* configured delay `d` in [0, 60] seconds, the fake call overlay SHALL appear no earlier than `d` seconds and no later than `d + 0.5` seconds after activation.

**Validates: Requirements 4.1, 4.2**

---

### Property 8: SOS retry exhaustion produces error notification

*For any* sequence of 3 consecutive API failures, the `SOSController` SHALL display an error notification to the user and SHALL NOT make a 4th attempt.

**Validates: Requirements 1.6**

---

## Error Handling

### Client-Side Error Hierarchy

| Scenario | Handling Strategy | User Feedback |
|----------|------------------|---------------|
| GPS timeout (>3s) | Use last-known coords; set `isLastKnown: true` | Yellow warning banner: "Using last known location" |
| GPS unavailable (no cache) | Block SOS dispatch | Red error: "Location unavailable — enable GPS" |
| API failure (attempt 1–3) | Exponential backoff retry (2s interval) | Spinner with "Retrying…" |
| API failure (attempt 4) | Abort, log to console | Red toast: "Alert failed. Call 911 immediately." |
| SpeechRecognition unsupported | Disable voice toggle | Info notice: "Voice detection not supported in this browser" |
| Audio autoplay blocked | Mute ringtone, show notice | Yellow notice: "Tap to enable audio" |
| DynamoDB contact op failure | Preserve form data in state | Red inline error with descriptive message |
| Duplicate phone number | Client-side pre-validation | Inline field error before API call |

### Lambda Error Response Format
```json
{
  "statusCode": 400,
  "body": {
    "error": "VALIDATION_ERROR",
    "message": "Phone number must be in E.164 format",
    "requestId": "abc-123"
  }
}
```

### CloudWatch Logging
Every Lambda invocation logs:
- `requestId`, `userId`, `operation`, `durationMs`
- On error: `errorType`, `errorMessage`, `stackTrace`

---

## Testing Strategy

### Unit Tests (Example-Based)

Focus on specific behaviors and edge cases:

- `LocationService`: timeout fallback returns last-known coords
- `ContactManager.validate()`: E.164 regex boundary cases (valid/invalid formats)
- `VoiceDetector`: phrase matching with exact confidence boundary (0.75 vs 0.76)
- `FakeCallModule`: delay scheduling with 0s and 60s bounds
- `SafetyTipsSection.filter()`: empty category, unknown category, all-match category
- `APIClient`: retry count stops at 3, correct backoff timing
- Lambda `sos-handler`: missing fields return 400, valid payload returns 200

### Property-Based Tests

Property-based testing applies to this feature because the core logic — input validation, filtering, coordinate handling, retry counting — involves pure functions with large input spaces where edge cases are hard to enumerate manually.

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript)  
**Minimum iterations per property**: 100

Each test is tagged with:
```
// Feature: she-shield-ai, Property N: <property_text>
```

| Property | Test Description | Generator |
|----------|-----------------|-----------|
| P1: Phone validation | Arbitrary strings → validate() returns false for non-E.164 | `fc.string()` excluding valid E.164 |
| P2: Duplicate rejection | Arbitrary contact list + duplicate phone → add() rejected | `fc.array(contactArb)` |
| P3: Max 5 contacts | Arbitrary sequence of adds → list.length ≤ 5 | `fc.array(contactArb, {maxLength: 20})` |
| P4: SOS always has coords | Arbitrary GPS states → payload.lat/lng never null | `fc.option(coordArb)` |
| P5: Voice confidence gate | Arbitrary transcripts + confidence → SOS only fires >0.75 | `fc.float()` + `fc.string()` |
| P6: Filter completeness | Arbitrary tip list + category → all matching tips returned | `fc.array(tipArb)` + `fc.constantFrom(...categories)` |
| P7: Fake call timing | Arbitrary delay in [0,60] → overlay within bounds | `fc.integer({min:0, max:60})` |
| P8: Retry exhaustion | 3 failures → error shown, no 4th attempt | `fc.constant('network-error')` × 3 |

### Integration Tests

- `POST /sos` end-to-end: real API Gateway → Lambda → DynamoDB write + SNS publish (1–2 examples with test phone numbers)
- `GET/POST/PUT/DELETE /contacts`: full CRUD cycle against DynamoDB
- CloudWatch log verification: Lambda error logs appear after forced failure

### Smoke Tests

- S3 bucket public read + CloudFront distribution returns 200 for `index.html`
- API Gateway stage deployed and reachable
- DynamoDB table exists with correct key schema
- SNS topic ARN configured in Lambda environment variables
