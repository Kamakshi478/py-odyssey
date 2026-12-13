# API
- AI APIs let your Python code send prompts or data to hosted AI models over the internet and receive generated responses without running heavy hardware locally.
- To build with them, you need to understand how web requests work, how to authenticate with keys, and how to structure requests in Python.
## What Is an AI API?
  - An Application Programming Interface (API) is a bridge that lets two software programs talk to each other. Instead of downloading and running a massive model on your own machine, your code sends a message to a provider's server (like OpenAI, Google, or Anthropic).
  - The Request. Your Python script packages your prompt, model choice, and settings (like temperature or max_tokens) into a structured text format called JSON.
  - The Endpoint. You send this JSON package to a specific URL (called an endpoint), usually using an HTTP POST method because you are submitting new data to be processed.
  - The Response. The AI server runs your prompt through the model and returns a JSON object containing the generated answer, token usage, and an HTTP status code (e.g., 200 for success, 401 for invalid key, 429 for rate limits).
## Understanding API Keys and Security
  - An API key is a unique secret string that acts like a digital ID badge and billing tracker. It tells the AI provider who is making the request, checks if you have permission, and tracks your usage for billing.
### Best Practices for Handling Keys:
  - Never hardcode keys. Do not paste your key directly into your .py script—especially if you push code to GitHub.
  - Use environment variables. Store your key in a hidden .env file on your machine and load it into your Python script using the python-dotenv library.
  - Add .env to .gitignore. Always ensure your version control ignores your environment file so your secret key never leaks publicly.

