# Telegram AI Assistant Bot

A comprehensive Telegram bot powered by AI that handles various tasks including email management, calendar scheduling, contact management, web searches, and social media posting.

## Features

- **Telegram Integration**: Responds to messages and voice notes via Telegram
- **Email Management**: Read, send and manage Gmail messages
- **Calendar Operations**: Create, update and delete Google Calendar events
- **Contact Management**: Store and retrieve contacts from Google Sheets
- **Web Search**: Perform searches across web, Hacker News and Wikipedia
- **Social Media**: Create and post content to X (Twitter)
- **Voice Processing**: Transcribes voice messages and converts text responses to speech

## Architecture

The system consists of several interconnected workflows:

### Main Components
- **Telegram Handler**: Processes incoming messages and voice notes
- **AI Agent**: Core decision-making component that routes requests to appropriate tools
- **Memory System**: Maintains conversation context with window buffer memory

### Specialized Agents
- **Email Agent**: Handles Gmail operations
- **Calendar Agent**: Manages Google Calendar events
- **Contact Agent**: Manages contact storage in Google Sheets
- **Search Agent**: Performs web searches using multiple sources
- **Social Media Agent**: Creates posts for X (Twitter)

## How It Works

1. **Message Reception**: Telegram trigger receives messages and voice notes
2. **Input Processing**: Switch node determines if input is text or audio
3. **Voice Transcription**: Audio inputs are transcribed using OpenAI Whisper
4. **AI Processing**: Main agent processes the query and selects appropriate tools
5. **Response Generation**: Response is sent back via Telegram
6. **Voice Responses**: For specific users, responses can be converted to audio

## Setup Requirements

- Telegram Bot Token
- OpenAI API Key
- Google Services (Calendar, Sheets, Gmail) OAuth credentials
- Gmail API credentials

## Special Features

- **Sarcastic Commentary**: Includes a secondary response system that provides humorous commentary on topics
- **User Verification**: Restricts functionality to verified users
- **Error Handling**: Comprehensive error handling with fallback responses
- **Context Awareness**: Maintains conversation history for contextual responses

## Usage

Simply send a message or voice note to the Telegram bot. The AI will automatically determine the appropriate action based on your request and route it to the correct service.

For example:
- "Schedule a meeting tomorrow at 2 PM" → Calendar Agent
- "Send an email to..." → Email Agent  
- "Find information about..." → Search Agent
- "Save contact..." → Contact Agent
- "Create a Twitter post about..." → Social Media Agent