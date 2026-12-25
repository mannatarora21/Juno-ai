# Juno — All-in-One AI Tools Website

> **Status:** 🚧 In development — TBI-GEU Winter Internship 2026–27 (AI-Assisted Full Stack Web Development).
> The features below are **planned** and will be built over the 10-week internship.

---

## Overview

Juno is an all-in-one AI website that brings several AI tools — chat, caption writer, email writer and summariser — into one place. Users save a short profile once, and Juno writes the prompts for them. They can type, speak or upload a photo, and get results in English, Hindi or Hinglish. Users can also create their own reusable AI tools without writing any code.

## Problem Statement

College students use AI every day to summarise notes, write emails and create social media captions. To do this, they switch between many AI websites and have to write long, detailed prompts — repeating who they are and what they want every time. Many do not know how to write effective prompts, so they get generic results.

## Target Audience

Indian college students who use AI for everyday tasks but switch between many AI tools and struggle to write effective prompts.

## Objectives

- Build a full-stack web application with user authentication and a database.
- Bring multiple AI tools together in one simple interface.
- Generate detailed prompts automatically from a user's plain request and saved profile.
- Support voice input, photo input and English, Hindi and Hinglish output.
- Let users create and reuse their own custom AI tools.
- Deploy a working version publicly by the end of the internship.

## Planned Features

| Feature | Description | Status |
|---|---|---|
| Login, profile and history | Secure accounts with Supabase Auth; a saved profile (tone, language, purpose); history of all outputs | Planned |
| Smart AI tools hub | Chat, caption writer, email writer and summariser, with prompts written automatically in English, Hindi or Hinglish | Planned |
| Voice input | Speak a request instead of typing it | Planned |
| Make Your Own Tool | Save a custom instruction as a reusable one-tap tool | Planned |
| Photo to content | Upload a photo, such as handwritten notes or a product, to get a summary or caption | Planned |

## AI Integration

Juno will use the **Google Gemini API** for text and image understanding.

- **Smart Prompt Builder:** the user types or speaks a plain request (e.g. "caption for my college fest poster"). Juno combines it with the saved profile, writes a detailed prompt, selects the right tool and generates the result.
- **Editable prompts:** users can view and edit the generated prompt before or after running it.
- **Photo to content:** Gemini's image understanding reads an uploaded photo and returns a summary, caption or description.
- **Custom tools:** each user-made tool is stored as a prompt template and filled in with the user's input.
- **Separated architecture:** all AI calls run through a server-side Next.js API route, kept separate from the frontend. The API key never reaches the browser.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js (React), Tailwind CSS |
| Backend | Next.js API routes |
| Database and authentication | Supabase (PostgreSQL + Auth) |
| AI | Google Gemini API (text and image) |
| Voice input | Web Speech API (built into the browser) |
| Version control | Git and GitHub |
| Deployment | Vercel |
| Development environment | GitHub Codespaces (VS Code in the browser) |

## Planned Folder Structure

    juno-ai/
    ├── app/
    │   ├── page.js                 # Landing page
    │   ├── login/page.js           # Sign-up and login
    │   ├── profile/page.js         # User profile (tone, language, purpose)
    │   ├── tools/page.js           # AI tools hub
    │   ├── tools/[toolId]/page.js  # Individual tool page
    │   ├── my-tools/page.js        # Create and manage custom tools
    │   ├── history/page.js         # Past outputs
    │   └── api/
    │       ├── generate/route.js   # Builds the prompt and calls Gemini
    │       └── photo/route.js      # Sends uploaded photos to Gemini
    ├── components/                 # Reusable UI (tool cards, chat box, mic button, upload box)
    ├── lib/
    │   ├── supabase.js             # Supabase client setup
    │   ├── gemini.js               # Gemini API helper
    │   └── prompts.js              # Prompt templates for each tool
    ├── public/                     # Images and icons
    ├── .env.example                # Example environment variables (no real keys)
    ├── .gitignore
    ├── package.json
    └── README.md

## Future Improvements

- Compare answers from two AI models side by side
- More built-in tools (resume reviewer, quiz generator, translator)
- Share custom tools with friends
- Mobile app version
- Smart model routing (use a faster, cheaper model for simple tasks)
- Usage dashboard showing time saved

## Author

**Mannat Arora** — B.Tech CSE, Graphic Era (Deemed to be University)
TBI-GEU Winter Internship Program 2026–27 · AI-Assisted Full Stack Web Development
