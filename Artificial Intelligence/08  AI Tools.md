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


## Perplexity 
  - Perplexity AI is an AI-powered answer engine that combines real-time web search with Large Language Models (LLMs) to deliver direct, cited answers. Unlike traditional search engines that give you a list of links, or standard chatbots that rely mostly on static training data, Perplexity searches the live internet for every query and backs up every claim with clickable sources.
### How Perplexity Works Under the Hood
  - Perplexity operates on a Retrieval-Augmented Generation (RAG) workflow and is model-agnostic, meaning it lets you switch between top AI models from OpenAI, Anthropic (Claude), Google (Gemini), and its own in-house Sonar models. When you ask a question, it runs through four steps:
  - Query understanding. It analyzes your prompt and asks clarifying follow-up questions if your intent is broad or ambiguous.
  - Real-time web search. It queries the live web, academic papers, news outlets, or specific domains to gather current facts.
  - Relevance ranking. It filters out low-quality pages and ranks the most reliable sources.
  - Synthesis and citation. An LLM summarizes the retrieved information into a conversational response with numbered inline footnotes linking directly to the original sources.

### Core Features You Can Use 
  - Pro Search. An advanced search mode that breaks complex questions into multiple sub-queries, reads dozens of web pages, and synthesizes a thorough, structured answer.
  - Deep Research. Acts like an autonomous research analyst—spending several minutes iteratively searching, cross-checking conflicting claims, and compiling comprehensive, report-style documents.
  - Perplexity Computer. An agentic workspace that breaks high-level projects into sub-tasks, routes each task to the best-suited AI model, and executes multi-step workflows (such as building spreadsheets, dashboards, or mini web apps) in the background.
  - Comet Browser. Perplexity's dedicated Chromium-based AI web browser featuring a built-in sidebar assistant that can summarize open tabs, compare pages, and automate web tasks.
  - Spaces & File Analysis. Lets you upload PDFs, CSVs, and documents into organized project hubs so Perplexity can search across both your private files and the live web.

### Pricing & Access 
  - Free ($0/month). Includes unlimited basic cited searches, the Comet browser, and limited daily access to Pro Search and Deep Research.
  - Pro ($20/month, or ~$17/month billed annually). Unlocks unlimited Pro Searches, higher Deep Research limits, model switching (GPT, Claude, Gemini), file uploads, and expanded Perplexity Computer access.
  - Max ($200/month). Built for heavy research and agentic workloads with maximum Perplexity Computer credits, frontier models, and priority access to new features.
  - Education & Enterprise Plans. Discounted Education Pro plans ($10/month) for verified students/educators, and Enterprise plans ($40+/seat/month) with team data privacy and single sign-on
