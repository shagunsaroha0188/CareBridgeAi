# CareBridge AI — Demo Video Script (2-3 minutes)

Use this script while screen recording. Speak slowly. Keep each action visible for 2-3 seconds.

## 0:00 - 0:15 | Intro
**Screen:** Open the live app or local app. Show the login page.
**Voiceover:** "Hi, this is CareBridge AI, a full-stack healthcare companion. It helps patients track daily care, talk to Dr. Priya AI, manage medical records, book appointments, and keep caregivers in sync."

## 0:15 - 0:30 | Login and account
**Screen:** Show signup or login. Show email verification message.
**Voiceover:** "Users can sign up, verify email, reset password, and edit or delete their account. Login uses secure JWT tokens."

## 0:30 - 0:45 | Dashboard
**Screen:** Open the patient dashboard. Show health score, reminders, and daily tasks.
**Voiceover:** "The dashboard shows daily care tasks, reminders, and an adherence score. Tasks reset daily and sync to linked caregivers."

## 0:45 - 1:05 | Dr. Priya AI
**Screen:** Open Dr. Priya chat. Type a symptom. Show the reply. Show an OpenFDA drug check.
**Voiceover:** "Dr. Priya AI gives symptom triage using Gemini, with Groq and clinical rules as fallback. It also checks drug safety with the live OpenFDA API. It does not diagnose or prescribe."

## 1:05 - 1:25 | Medical records
**Screen:** Open Medical Records. Upload a PDF. Open the in-app viewer. Show download and close.
**Voiceover:** "Patients can upload real PDF, JPG, PNG, or DOCX files up to 50 MB. Files open inside the app. Linked caregivers can view or download them."

## 1:25 - 1:40 | Appointments
**Screen:** Open appointments. Pick a doctor, choose a slot, confirm. Show the Jitsi Meet link.
**Voiceover:** "Patients can book appointments with live slot checks. If a slot is taken, the app blocks it. Video consults use Jitsi Meet links."

## 1:40 - 2:00 | Caregiver sync
**Screen:** Show the 8-character invite code. Link a caregiver account. Show a live update on the caregiver dashboard.
**Voiceover:** "Patients share an 8-character invite code. Caregivers link and see live updates through WebSocket, with a 15-second backup poll."

## 2:00 - 2:15 | SOS and alerts
**Screen:** Trigger SOS as patient. Show the red alert banner on the caregiver dashboard. Show the alert delivery status.
**Voiceover:** "Only patients can send SOS. Caregivers monitor and acknowledge alerts. SOS creates a dashboard alert and tries email. SMS is optional through Twilio or Sent."

## 2:15 - 2:25 | Role safety
**Screen:** Show caregiver view. Point out there are no patient action buttons.
**Voiceover:** "Role safety is enforced. Caregivers are read-only and cannot perform patient actions."

## 2:25 - 2:40 | Deployment
**Screen:** Show the live URL or Railway dashboard. Show the single Docker service.
**Voiceover:** "The app is deployed on Railway as one Docker service. FastAPI serves the React build. SQLite and uploads persist on a mounted volume."

## 2:40 - 2:50 | Closing
**Screen:** Show the safety note and live URL.
**Voiceover:** "In a real emergency, always call 112 or 108. CareBridge AI supports care. It does not replace a doctor. Thank you."

## Recording tips
- Record at 1080p.
- Use a demo account with no real personal data.
- Zoom to 110% so text is readable.
- Highlight the cursor.
- Keep each screen visible for at least 2 seconds.
- If email is not configured in production, say "email alerts are coded and run when SMTP is set."
