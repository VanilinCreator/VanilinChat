# Vanilin Chat — web preview

This repository contains the first public web interface for Vanilin Chat. It is a responsive, ChatGPT-style shell with a chat sidebar, local preview history, a profile entry, and shortcuts for photo, video, search, voice, and support.

## Current status

The current page is a **front-end preview**. It saves its sample conversations only in the browser's local storage. It does not yet call Ollama, WanGP, Telegram, or a user database. Do not enter secrets or private information into the preview.

## Publish with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **GitHub Actions** as the source.
3. The workflow in \`.github/workflows/pages.yml\` publishes the site after a push to \`main\`.

The project website URL will be shown on the repository's Pages settings after the first successful deployment.

## Production architecture

To make the features work for users worldwide, the browser needs a secured API backend. That backend will authenticate users, store their separate chat histories and profiles, and connect to the existing bot services. Since Ollama and WanGP currently run on the Windows PC, that PC (or a separately hosted GPU server) must be online for those local generation features to work. Never put Telegram bot tokens, model-server credentials, or administrator secrets in this public repository or browser code.
