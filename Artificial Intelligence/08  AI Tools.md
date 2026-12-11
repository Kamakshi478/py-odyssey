## Github copilot
  - GitHub Copilot is an AI coding assistant that helps you write, understand, debug, and ship software directly inside your development workflow. Built by GitHub, it acts as an AI pair programmer and autonomous coding agent across your editor, terminal, and GitHub repositories

### How GitHub Copilot Works Under the Hood
  - Copilot relies on Large Language Models (LLMs) trained on massive datasets of publicly available source code and natural language. Rather than relying on a single model, it allows you to switch between leading models from OpenAI, Anthropic (Claude), and Google (Gemini) depending on your task
  - When you work in your editor, Copilot follows a continuous three-step loop
  -  Context gathering. The extension reads your active file, cursor position, nearby comments, imported libraries, and other open tabs to understand what you are building
  -  Prompt construction and inference. It packages that local context into a prompt and sends it securely to the underlying LLM, which predicts the most likely code continuation or solution.
  -  Suggestion and review. The predicted code appears in your editor for you to accept, reject, or modify.

### Core Features You Can Use
  - Inline Code Completions. As you type code or write a comment describing what you want, Copilot predicts and displays gray "ghost text" for single lines or entire multi-line functions. You press Tab to accept it.
  - Copilot Chat (Ask Mode). A conversational sidebar inside your IDE (such as VS Code, JetBrains, or Visual Studio) where you can ask questions about your codebase, generate unit tests, or use slash commands like /explain to break down complex logic.
  - Inline Chat & Copilot Edits. Highlighting code and pressing Ctrl+I (or Cmd+I) lets you refactor or document specific blocks in place. Copilot Edits expands this to apply coordinated changes across multiple files at once using natural language.
  - Agent Mode (Local). An autonomous mode inside your IDE that takes a high-level goal, plans the necessary steps, edits multiple files, runs terminal commands, and iterates on errors until the task is complete.
  - Coding Agent (Cloud / Asynchronous). Directly on GitHub.com, you can assign a GitHub Issue to Copilot. It spins up a cloud environment via GitHub Actions, writes and tests the code in the background, and opens a draft Pull Request for you to review.
  - CLI & GitHub Platform Integration. Copilot can translate plain English into shell commands in your terminal, write commit messages automatically, and summarize or review Pull Requests.

### Pricing & Access
GitHub offers several tiers depending on your needs:
  - Copilot Free. Gives individual developers limited monthly completions and chat requests at no cost.
  - Copilot Pro. A paid individual subscription offering unlimited completions, access to advanced models, and higher agent usage (also free for verified students, teachers, and popular open-source maintainers).
  - Copilot Business & Enterprise. Paid plans for teams and organizations that add centralized policy management, IP indemnity, and deep indexing of private company repositories.
