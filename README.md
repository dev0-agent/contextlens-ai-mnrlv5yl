# ContextLens AI

> Illuminate the gaps in your information.

## Overview
ContextLens AI is a sophisticated client-side application designed to help writers, analysts, and communicators ensure their text is comprehensive and clear. Often, when drafting reports, emails, or project requirements, creators suffer from the "curse of knowledge", omitting crucial context that the reader needs. ContextLens solves this by acting as an objective reviewer.

The application evaluates input text against standard informational frameworks (such as the 5 Ws: Who, What, Where, When, Why, and How). It uses a local heuristic and pattern-recognition engine to identify missing elements, structural weaknesses, and crucial knowledge gaps. 

Targeted at professionals who rely on clear communication, ContextLens provides immediate, structured feedback without sending sensitive data to external servers. Everything runs locally in the browser, ensuring complete privacy and lightning-fast analysis.

## Tech Stack
*   **Framework:** React + Vite
*   **Styling:** Tailwind CSS
*   **UI Components:** shadcn/ui
*   **State Management:** React Context / Zustand
*   **Persistence:** Browser `localStorage`

## Features
*   **Interactive Input Workspace:** A clean, distraction-free text editor for drafting or pasting content.
*   **Local Context Analysis Engine:** Evaluates text for completeness based on informational frameworks.
*   **Gap Highlighting & Suggestions:** Visually flags missing context and provides actionable prompts to fill the gaps.
*   **Completeness Scoring:** Generates a 'Context Score' to gamify and quantify the clarity of the text.
*   **Analysis History:** Automatically saves past inputs and their analysis results to local storage for easy retrieval.
*   **Export & Share:** One-click export of the improved text and analysis summary to clipboard or text file.

## Getting Started

1.  **Install dependencies:**
    ```bash
    npm install
    ```
2.  **Start the development server:**
    ```bash
    npm run dev
    ```
3.  **Build for production:**
    ```bash
    npm run build
    ```

## Documentation
*   [TASKLIST.md](./TASKLIST.md) - Project plan and task breakdown
*   [LEARNINGS.md](./LEARNINGS.md) - Developer notes and architectural decisions
*   [.dev0/RULES.md](./.dev0/RULES.md) - Agent instructions and coding standards