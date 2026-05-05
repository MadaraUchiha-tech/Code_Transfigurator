# AI Agent CLI Tool - Website Cloner

## Introduction
This project is an AI-powered conversational CLI tool built with Node.js. It acts as an agent that can reason through complex instructions and execute actions to achieve a goal. Specifically, this agent is tuned to clone websites (like Scaler Academy) by generating high-fidelity HTML, CSS, and JavaScript files directly in your workspace.

The agent uses a custom **THOUGHT → ACTION → DATA** loop to plan its work, create files step-by-step, and ensure the resulting webpage visually matches the target design.

## Features
- **Conversational Interface:** Chat with the agent directly in your terminal using natural language.
- **Reasoning Loop:** The agent thinks through each step before taking action, allowing for complex multi-file builds.
- **File System Integration:** Automatically creates and writes `.html`, `.css`, and `.js` files to your project directory.
- **GitHub Models Support:** Configured to work with GitHub Marketplace Models or the standard OpenAI API.
- **Rich Terminal UI:** Uses `chalk` for color-coded status updates and feedback.

## Setup Instructions

### 1. Prerequisites
- Ensure you have **Node.js** (v18 or higher) installed on your machine.
- An API Key from **GitHub Marketplace Models** or **OpenAI**.

### 2. Installation
Clone this repository or navigate to the project folder and install the dependencies:
```bash
npm install
```

### 3. Environment Configuration
Copy the `.env.example` file to create your own `.env` file:
```bash
cp .env.example .env
```
Open the `.env` file and add your API key:
- If using OpenAI: `OPENAI_API_KEY=your_openai_key_here`
- If using GitHub Models: `GITHUB_TOKEN=your_github_token_here`

### 4. Running the App
Start the CLI agent by running:
```bash
node index.js
```

## Usage Example
Once the CLI is running, you can give it a prompt like:
> "Clone the Scaler Academy website with a header, hero section, and footer."

The agent will then:
1. **THINK** about the layout and styling required.
2. **ACTION: create_file** for `index.html`.
3. **ACTION: create_file** for `styles.css`.
4. **ACTION: create_file** for `script.js`.
5. **ACTION: done** when the files are complete.

You can then open the generated `index.html` in your browser to see the result.
# Code_Transfigurator
