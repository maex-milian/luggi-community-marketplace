# Mattermost REST API Setup

Connect Luggi to your **Mattermost** workspace to inspect teams, channels, posts, threads, and users.

## Create a Personal Access Token

1. Enable personal access tokens in **System Console → Integrations → Integration Management** if not already enabled.
2. Open **Profile → Security → Personal Access Tokens → Create Token** in Mattermost.
3. Give the token a description (e.g. `Luggi`) and copy it.

## After Installing in Luggi

- Enter your Mattermost server **Base URL** when prompted (e.g. `https://mattermost.example.com`).
- Paste your token into the **Bearer Token** field — Luggi stores it securely in your macOS Keychain.
- Tip: You can disable `POST` / `PUT` / `DELETE` endpoints under the API's endpoint list if you want a read-only connection.
