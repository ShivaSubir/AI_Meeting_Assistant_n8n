# AI_Meeting_Assistant_n8n

AI-powered meeting assistant built in n8n that schedules meetings, emails invites, and fetches Fireflies transcripts through Telegram

An n8n workflow that lets you manage meetings through a Telegram chat. Send a message and an AI agent can schedule a meeting, email the details, or retrieve the transcript and minutes of a recorded meeting.

Built as a hands-on exercise in the Be10X AI Accelerator Program, based on a trainer-led example.

What It Does:
- Schedule meetings: creates events in Google Calendar from a plain-language request
- Send emails: sends meeting details or follow-ups through Gmail
- Get transcripts and minutes of meeting: fetches the transcript of a recorded meeting from Fireflies.ai
- Remembers context: keeps conversation memory so follow-up requests make sense

How It Works
1. Telegram Trigger receives the user's message.
2. AI Agent (OpenAI chat model with Simple Memory) interprets the request and picks the right tool.
3. Tools: Google Calendar (create event), Gmail (send message), and an HTTP request to get the Transcript ID and Meeting ID.
4. Telegram sends the reply back to the user.
5. Fireflies is called to pull the transcript.

Tools Used:
n8n | OpenAI | Telegram Bot API | Google Calendar | Gmail | Fireflies.ai | HTTP Request | API 

LinkedIn: https://www.linkedin.com/in/shivangi-subir-088864249
