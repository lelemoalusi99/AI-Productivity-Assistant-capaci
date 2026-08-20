# Workbench — AI-Powered Workplace Productivity Assistant

A single AI chatbot that helps with five common workplace tasks: email drafting, meeting summarization, task planning, research assistance, and general chat.

## Features

- ✉️ **Email Generator** — describe what you need to say, get a full professional email
- 📝 **Meeting Summarizer** — paste notes or a transcript, get key points, decisions, and action items
- ✅ **Task Planner** — turn a goal into a clear, ordered action plan
- 🔎 **Research Assistant** — ask a question, get a structured explainer
- 💬 **Chat Assistant** — general-purpose workplace chatbot

Each tool keeps its own conversation history, so you can go back and forth within a mode.

## How it was built

Built using AI-assisted development (Claude) — I directed the design, the five task modes, and the prompt engineering behind each one (the instructions each tool gives the AI to keep its responses on-task and well-formatted).

## Demo

The assistant makes live AI calls, which requires it to be opened inside Claude (its API connection is handled by that environment). To see it working:

1. Open `assistant.html` inside a Claude conversation (upload the file and ask Claude to open/preview it)
2. Try each of the 5 tools in the sidebar with a real input, e.g.:
   - **Email:** "Ask my manager for Friday off for a family event"
   - **Meeting:** paste a few lines of rough meeting notes
   - **Tasks:** "Prepare for next week's quarterly review"
   - **Research:** "What should I know before negotiating a salary?"
   - **Chat:** ask it anything

A short screen recording of these 5 tools in action is included with this submission as the functional demo.

## Prompt engineering approach

Each tool has its own system prompt that defines its role, output format, and constraints — for example, the Meeting Summarizer is instructed to always return three sections (Key Discussion Points, Decisions Made, Action Items) even if some are empty, so the output is consistent and easy to scan every time.

## Responsible & ethical use

- The Research Assistant tool is explicitly told to flag that it works from general knowledge, not live web search, and to note when a topic is debated or time-sensitive
- No user data is stored or sent anywhere beyond the single AI request/response
- All tools are designed for legitimate workplace tasks, not for generating misleading or harmful content

## Author

Lesedi Moalusi — AI Skills Acceleration Programme
