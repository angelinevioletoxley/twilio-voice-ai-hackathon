# CareLine AI
## Product Requirements Document (PRD) v0.1

### 1. Product Overview
CareLine AI is a multilingual healthcare voice agent built with Twilio Voice. It helps patients access basic clinic information and manage appointments through natural phone conversations.

Tagline: Healthcare access, one phone call away.

### 2. Problem Statement
Patients may experience difficulty contacting clinics, obtaining basic service information, and managing appointments. CareLine AI aims to make these administrative interactions more accessible through phone calls.

### 3. Target Users
- Patients who need appointment assistance.
- Callers who need general clinic information.
- Clinics that want to automate routine administrative calls.

### 4. Core MVP Features
1. Real-time AI voice conversations.
2. Indonesian and English language support.
3. Appointment booking.
4. Appointment rescheduling and cancellation.
5. General clinic information.
6. Human handoff.
7. Call summaries.

### 5. Primary User Journey
1. Patient calls the CareLine AI phone number.
2. AI introduces itself and identifies the preferred language.
3. Patient requests an appointment.
4. AI checks available demonstration schedules.
5. Patient confirms a suitable time.
6. AI saves the appointment.
7. AI confirms the booking and ends the call.
8. The system generates a call summary.

### 6. Technology Direction
- Twilio Voice
- Twilio Conversation Relay
- Node.js
- Fastify
- WebSocket
- AI language model (to be selected)
- SQLite for the initial demonstration
- ngrok for local webhook testing

### 7. Safety and Privacy
- CareLine AI does not diagnose medical conditions.
- It does not prescribe medication or change treatment.
- Emergency-related requests must be directed to appropriate emergency assistance.
- Initial development uses fictional demonstration data.
- Sensitive patient information must not be unnecessarily collected or logged.
- AI identity must be disclosed to callers.

### 8. Differentiating Feature
Smart Continuity Handoff:
When a request requires human assistance, CareLine AI transfers the call with a concise context summary so the caller does not need to repeat everything.

### 9. Success Criteria
- Successful inbound phone calls through Twilio.
- Reliable real-time voice interaction.
- Successful appointment booking using demonstration data.
- Working Indonesian and English conversations.
- Successful human handoff.
- Clear call summaries.
- Public documentation and a demonstration video.

### 10. Development Status
Product concept approved. Technical implementation and MVP development are pending.

### 11. Project Scope
This project is an administrative healthcare voice assistant prototype, not a clinical decision-support or diagnostic system.
