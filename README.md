# Linux Admin Week 5: CI/CD and a self-hosted LLM chat

Flask chat app that talks to a local Ollama model on my cPouta server.
Every push to `main` is tested and deployed automatically with GitHub Actions.

Chat: http://195.148.22.86/viikko5/

## Setup

 Run `bash scripts/server-setup.sh qwen2.5:1.5b` on the server
 (installs Ollama, the model, the database and the `chatapp` user).
 Add `include snippets/chatapp.conf;` to the existing Nginx site and reload Nginx.
 Create a separate SSH key for GitHub Actions and add the public key to the server.
 Add GitHub secrets: `CPOUTA_HOST`, `CPOUTA_USER`, `CPOUTA_SSH_KEY`, `CPOUTA_KNOWN_HOSTS`.
 Push to `main`. GitHub Actions runs the tests and `scripts/deploy.sh`.
