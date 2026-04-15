A simple POE-compatible backend server that forwards chats to any OpenAI-compatible model API (currently configured for Mistral's OpenAI-style endpoint).  

## Features

- Simple FastAPI-based POE bot backend using `fastapi_poe`.  
- Uses OpenAI-compatible chat completions API (`AsyncOpenAI`) with a configurable base URL and API key.  
- Streams responses token-by-token back to POE for a responsive chat experience.  
- Maintains a short conversation history with a fixed system prompt.  

## How it works

The server defines a `MistralBot` class that extends `fp.PoeBot` from `fastapi_poe`.  
On each request, it builds an OpenAI-style `messages` array from the POE conversation, adds a system prompt, trims history to a maximum of 10 messages, and calls the configured OpenAI-compatible chat endpoint with streaming enabled.  
Each partial chunk from the model is forwarded to POE as a `PartialResponse`, so the user sees the answer as it is generated.  

Although the example uses Mistral’s OpenAI-compatible API (`base_url="https://api.mistral.ai/v1"` and `model="mistral-large-2411"`), you can point it to any OpenAI-supported or OpenAI-compatible model by changing the base URL, model name, and API key.  

## Environment variables

Set these environment variables before running the server:  

- `MISTRAL_API_KEY`: API key for your OpenAI-compatible provider (currently Mistral).  
- `POE_ACCESS_KEY`: Access key for your POE bot, used by `fastapi_poe.make_app`.  

If you switch providers, you can rename `MISTRAL_API_KEY` and update the code to use another environment variable, such as `OPENAI_API_KEY`.  

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ferritopia/poestopia-ai.git
   cd poestopia-ai
   ```

2. Create and activate a virtual environment (optional but recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # on Windows: .venv\Scripts\activate
   ```

3. Install dependencies (example):

   ```bash
   pip install fastapi fastapi-poe openai uvicorn
   ```

   Make sure you use the `openai` Python package version that supports `AsyncOpenAI`.  

## Running the server

After exporting the required environment variables, run the FastAPI app with Uvicorn:  

```bash
export MISTRAL_API_KEY="your-mistral-or-openai-compatible-key"
export POE_ACCESS_KEY="your-poe-access-key"

uvicorn main:app --host 0.0.0.0 --port 8000
```

The app object is created via `fp.make_app(MistralBot(), access_key=os.environ["POE_ACCESS_KEY"])`, so `main:app` is the correct entrypoint.  

## OR just use railway and deploy it directly 

## Configuring in POE

In the POE bot settings, configure your bot to use the URL where this FastAPI app is hosted.  
Once configured, messages sent to your POE bot will be proxied through this backend to your chosen OpenAI-compatible model.  

## Customization

- Change the system prompt in `get_response` to control the assistant persona.  
- Adjust `MAX_MESSAGES` if you want longer or shorter context.  
- Swap out `model="mistral-large-2411"` and `base_url` to use any other OpenAI-supported or compatible model (e.g., OpenAI, Groq, local gateways that mimic the OpenAI API).  

This makes `poestopia-ai` a minimal, flexible POE backend you can point at any OpenAI-style chat completion endpoint.  
