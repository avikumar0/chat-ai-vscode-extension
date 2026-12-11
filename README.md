# Chat with AI: VS Code Extension

A VS Code extension that opens a chat panel inside the editor, so you can ask an OpenAI model questions without switching windows.

![Chat with AI](resources/chatWithAI.jpeg)

## Features

- Chat panel built as a VS Code **Webview**, with its own HTML, CSS and JS in `media/`
- Adds a "Chat with AI" icon to the activity bar and a **Send Message** command
- Asks for your OpenAI API key the first time you use it and saves it in your VS Code settings (`chatWithAI.apiKey`)
- Keeps the conversation history while the panel is open

## How it works

```
extension.ts ── registers command ──▶ ChatWebviewPanel (singleton)
                                          │  postMessage
                       webview (media/main.js) ◀──▶ extension host ──▶ OpenAI API
```

The webview and the extension host talk to each other through `postMessage`. The OpenAI call runs in the extension host, so the API key never reaches the webview.

## Tech stack

TypeScript · VS Code Extension API · Webview API · OpenAI Node SDK · ESLint · @vscode/test-electron

## Run locally

```bash
git clone https://github.com/avikumar0/chat-ai-vscode-extension.git
cd chat-ai-vscode-extension
npm install
npm run compile
```

Open the folder in VS Code and press **F5** to start an Extension Development Host. Then run **Send Message** from the Command Palette.

To package it:

```bash
npx @vscode/vsce package
```
