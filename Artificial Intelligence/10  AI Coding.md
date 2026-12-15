# AI Coding 
## Build a basic AI chatbot using Python and an AI API.
To build this from scratch, follow these seven steps from setting up your folder to chatting in your terminal.
### Step 1: Create a Project Folder
  - Open your terminal (Command Prompt, PowerShell, or macOS/Linux Terminal) and create a dedicated folder for your project.

        mkdir my-ai-chatbot
        cd my-ai-chatbot
### Step 2: Set Up a Virtual Environment
  - A virtual environment keeps your project's packages isolated from the rest of your computer.
  - 1- Create the environment:

        python -m venv venv
  - 2- Activate the environment
  - Windows (Command Prompt): venv\Scripts\activate
  - Windows (PowerShell): .\venv\Scripts\Activate.ps1
  - macOS/Linux: source venv/bin/activate
### Step 3: Install required Packages 
  - Install the official Google Gen AI SDK and python-dotenv (which lets you safely load your API key from a file).

         pip install google-genai python-dotenv
### Step 4: Get your API key 
  - Go to Google AI Studio and sign in with your Google account.
  - Click Get API key in the left menu and generate a new key.
  - Copy the key string to your clipboard.
### Step 5: Store your API key safely 
  - Never paste your API key directly into your Python script. Instead, store it in a hidden environment file:
  - 1. Inside your my-ai-chatbot folder, create a new file named .env (make sure there is no .txt at the end).
  - 2. Open .env and paste the following line, replacing the placeholder with your actual key:
    
            GEMINI_API_KEY=AIzaSyYourActualApiKeyHere
  - save and close the file
### Write the chatbot script 
  - Create a new file named chatbot.py in the same folder and paste in this code:


            import os
        from dotenv import load_dotenv
        from google import genai
        from google.genai import types

        # Load the GEMINI_API_KEY from your .env file
         load_dotenv()

        if not os.environ.get("GEMINI_API_KEY"):
         raise ValueError("API key not found. Check your .env file.")

        # Initialize the AI client
        client = genai.Client()

        # Start a chat session (this tracks conversation history automatically)
         chat = client.chats.create(
         model="gemini-3.8-flash",
         config=types.GenerateContentConfig(
        system_instruction="You are a friendly, concise assistant.",
        temperature=0.7,
         ),
        )

        print("Chatbot is live! Type 'exit' to quit.\n")

         # Loop continuously to keep the conversation going
        while True:
                user_message = input("You: ").strip()

         if user_message.lower() in ["exit", "quit"]:
        print("Bot: Goodbye!")
        break

        if not user_message:
              continue

         try:
            response = chat.send_message(user_message)
            print(f"\nBot: {response.text}\n")
        except Exception as e:
            print(f"\nError: {e}\n")
### Step 7:Run your Chatbot 
  - Make sure your (venv) is still active in your terminal, then run:

        python chatbot.py



