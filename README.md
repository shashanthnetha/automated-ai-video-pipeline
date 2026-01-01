# 🤖 Automated AI News-to-Video Pipeline

This project is a serverless automation workflow that monitors tech news and automatically generates short-form video content using Generative AI.

## 📸 Workflow Visualization
![Workflow Diagram](workflow.png)

## 🛠 Tech Stack
* **Orchestrator:** Make.com (formerly Integromat)
* **AI Scripting & Vision:** Google Vertex AI (Gemini Pro & Imagen)
* **Voice Synthesis:** Google Cloud Text-to-Speech
* **Storage Bridge:** Google Drive API
* **Video Rendering:** Creatomate API

## 🚀 How It Works
1.  **Trigger:** Watches an RSS Feed for new articles.
2.  **Processing:** Sends the headline to Gemini to write a script and an image prompt.
3.  **Generation:** Creates a voiceover (MP3) and an AI image (PNG).
4.  **Handling:** Uploads assets to a public Google Drive folder to generate accessible URLs.
5.  **Production:** Sends asset links to Creatomate to render the final MP4 video.

## 📦 How to Use
1.  Create a [Make.com](https://www.make.com) account.
2.  Create a new Scenario.
3.  Click "More" (...) -> **Import Blueprint**.
4.  Select the `blueprint.json` file from this repository.
5.  Connect your own Google Cloud and Creatomate API keys.
