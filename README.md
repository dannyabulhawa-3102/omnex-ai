# Onex AI

Onex AI is a local-first AI chatbot web app built as a single HTML application. It is designed as an early product prototype with sign-in, plan selection, checkout flow, chat history, and a real local model connection through Ollama.

The app currently runs locally in the browser and talks to a local Ollama server at `http://localhost:11434`.

## What It Does

- Provides a clean sign-in screen and guest entry flow
- Shows selectable pricing tiers, including Ultra Pro and UMI tiers
- Includes a checkout-style activation screen for paid plans
- Opens a black themed AI chat workspace after plan selection
- Connects to a local Ollama model, currently `llama3.2:3b`
- Falls back to simple offline responses if the model is not available
- Saves chat history locally in the browser
- Supports quick prompts, chat clearing, and chat export
- Includes a small PowerShell server so the app can run at `http://localhost:8080`

## Local Model Setup

Install Ollama, then pull the starter model:

```powershell
ollama pull llama3.2:3b
```

Start Ollama if it is not already running:

```powershell
& "C:\Users\Danny Abulhawa\AppData\Local\Programs\Ollama\ollama.exe" serve
```

If PowerShell says the port is already in use, that usually means Ollama is already running.

## Run The App

From the project folder:

```powershell
powershell -ExecutionPolicy Bypass -File .\serve-onex.ps1
```

Then open:

```text
http://localhost:8080/
```

The app should redirect away from `file:///` mode because the local web server is more reliable for browser-to-Ollama requests.

## Files

- `index.html` - The full Onex AI web app
- `serve-onex.ps1` - Small local web server for running the app on port `8080`
- `README.md` - Project overview and setup notes

## Current Status

This is an early working prototype. The local model connection is real through Ollama, while login, pricing, and checkout are frontend prototype flows ready to be replaced with real backend services later.
