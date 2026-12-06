# J.A.R.V.I.S. Voice AI Agent

A real-time, interactive voice AI agent built for the Twilio Voice AI Hackathon. J.A.R.V.I.S. answers live phone calls, holds natural conversations, handles interruptions, and answers questions about world constitutions (including the US and Haiti).

## Live Demo

Call this Twilio number to talk to J.A.R.V.I.S:
[Insert your Twilio Phone Number Here]

## Features

- Real-Time Voice Conversation: Uses Twilio Conversation Relay for speech-to-text, text-to-speech, and turn-taking.
- Interruption Handling (Barge-In): Callers can interrupt J.A.R.V.I.S mid-sentence and he will stop and listen.
- Custom AI Brain: Connects to OpenAI (or Groq) for intelligent, context-aware responses.
- Constitution Knowledge Base: Trained to answer questions about the US and Haiti constitutions.
- Low Latency: Optimized WebSocket loop for fast responses.
- Open Source: MIT License.

## Architecture

1. Caller dials the Twilio number.
2. Twilio triggers the `/voice` webhook on our Express server.
3. The server responds with TwiML containing `<Connect><ConversationRelay>`.
4. Twilio opens a WebSocket connection to our server (`/ws`).
5. Caller speech is transcribed by Twilio and sent to our server as text.
6. Our server sends the text to the LLM (OpenAI/Groq) and gets a response.
7. The response text is sent back to Twilio, which converts it to speech and plays it to the caller.

## Technologies Used

- Node.js
- Express
- WebSockets (express-ws)
- Twilio Conversation Relay
- OpenAI API (or Groq API)
- ngrok (for local development)

## Setup Instructions

1. Clone this repository.
2. Run `npm install` to install dependencies.
3. Create a `.env` file with the following variables:
   OPENAI_API_KEY=your_api_key
   DOMAIN=your_ngrok_url
4. Run `npm start` to start the server.
5. Use `ngrok http 8080` to expose your local server.
6. In the Twilio Console, set your phone number's webhook to `https://your_ngrok_url/voice`.
7. Call your Twilio number and talk to J.A.R.V.I.S.

## Judging Criteria Alignment

- Technological Implementation: Uses Twilio Conversation Relay and integrates a custom LLM backend.
- Design: Natural voice, clear turn-taking, and graceful interruption handling.
- Potential Impact: An educational tool for learning about world constitutions via phone.
- Innovation: A character-driven assistant, not a generic support bot.
- Presentation: A live demo video showing a real call working end to end.

## Contact

Name: Gesner Deslandes
Role: Software Developer
Phone: (509)-47385663
Email: deslandes78@gmail.com
Website: https://deslandes1.github.io/Let-s-Play-with-Jarvis/

## License

MIT License
