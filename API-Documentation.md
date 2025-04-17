## Purpose
This document outlines the Web APIs and cloud functions utilized by our calendar synchronization application. The app integrates with Google Calendar API to sync user calendars and Claude API to provide an AI-powered chatbot assistant that helps users manage and understand their calendar events.

## API Endpoints

### Google Calendar API
- `https://www.googleapis.com/calendar/v3/calendars/{calendarId}/events`
  - Purpose: Fetch user's calendar events
  - Method: GET
  
- `https://www.googleapis.com/calendar/v3/calendars/{calendarId}/events`
  - Purpose: Create new calendar events
  - Method: POST

- `https://www.googleapis.com/calendar/v3/calendars/{calendarId}/events/{eventId}`
  - Purpose: Update existing calendar events
  - Method: PATCH/PUT

- `https://www.googleapis.com/calendar/v3/calendars/{calendarId}/events/{eventId}`
  - Purpose: Delete calendar events
  - Method: DELETE

### Claude API
- `https://api.anthropic.com/v1/messages`
  - Purpose: Send user queries to Claude for event management assistance and event breakdown
  - Method: POST