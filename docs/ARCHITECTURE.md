# CareLine AI — System Architecture

## 1. Architecture Overview

CareLine AI uses Twilio Voice and Twilio Conversation Relay to provide multilingual, AI-powered administrative assistance over phone calls.

The initial implementation uses a Node.js backend, a WebSocket connection, an AI conversation engine, and SQLite for demonstration data.

## 2. High-Level Architecture

Patient
  |
  | Incoming phone call
  v
Twilio Voice
  |
  v
Twilio Conversation Relay
  |
  | WebSocket
  v
CareLine AI Backend
  |
  +--> Conversation Manager
  |
  +--> AI Language Model
  |
  +--> Appointment Service
  |      |
  |      v
  |    SQLite Database
  |
  +--> Clinic Information Service
  |
  +--> Human Handoff Manager
  |
  +--> Call Summary Generator

## 3. Main Components

### Twilio Voice
Receives incoming patient calls and connects them to the CareLine AI application.

### Twilio Conversation Relay
Provides the voice interaction connection between the caller and the backend through WebSocket.

### Node.js Backend
Processes incoming conversation events, manages application logic, and coordinates services.

### Fastify
Handles HTTP endpoints and application webhooks.

### WebSocket
Supports real-time communication between Conversation Relay and the backend.

### AI Conversation Engine
Understands caller requests and generates conversational responses in Indonesian or English.

### Appointment Service
Handles appointment availability, booking, rescheduling, and cancellation using demonstration data.

### SQLite Database
Stores fictional clinic information, demonstration appointments, and relevant application records.

### Human Handoff Manager
Coordinates the transfer of calls requiring staff assistance and prepares a concise context summary.

### Call Summary Generator
Creates a concise summary of the administrative interaction.

## 4. Main Call Flow

1. A patient calls the CareLine AI phone number.
2. Twilio Voice receives the incoming call.
3. Conversation Relay establishes the voice interaction connection.
4. The backend receives conversation events through WebSocket.
5. The AI identifies the caller's language and request.
6. The backend invokes the appropriate application service.
7. The service processes the request using demonstration data.
8. The AI communicates the result to the caller.
9. The system generates a call summary when the interaction ends.

## 5. Smart Continuity Handoff

When human assistance is required:

1. The AI identifies that the request needs staff assistance.
2. The backend prepares a concise handoff summary.
3. The handoff manager initiates the configured call-transfer workflow.
4. The summary provides staff with the caller's preferred language, request, and actions already completed.

The caller should not need to repeat information unnecessarily.

## 6. Safety and Privacy

- The system is for administrative assistance only.
- It must not diagnose, prescribe, or recommend treatment changes.
- Emergency-related requests must trigger an appropriate emergency guidance flow.
- Development and testing use fictional demonstration data.
- Sensitive information must not be unnecessarily collected or logged.
- Callers must be informed that they are speaking with an AI assistant.
- Secrets and API credentials must be stored in environment variables.

## 7. Initial Technology Stack

- Twilio Voice
- Twilio Conversation Relay
- Node.js
- Fastify
- WebSocket
- AI language model (to be selected)
- SQLite
- ngrok

## 8. Development Phases

1. Backend project setup.
2. HTTP webhook implementation.
3. Twilio Voice and Conversation Relay integration.
4. WebSocket conversation handling.
5. AI conversation engine.
6. Indonesian and English language support.
7. Appointment management.
8. Smart Continuity Handoff.
9. Call summaries.
10. Testing, documentation, and demo preparation.

## 9. Architecture Status

Proposed architecture. Implementation and integration testing are pending.
