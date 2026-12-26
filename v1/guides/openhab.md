# openHAB REST API Setup

Connect Luggi to your **openHAB** instance (3.x / 4.x+) to read items, send commands, inspect things, rules, and persistence data.

During install, Luggi prompts for your openHAB **Base URL** (e.g. `http://192.168.1.50:8080` or `https://openhab.example.com`) and fetches its live OpenAPI 3 specification from `<base-url>/rest/spec`.

## Create an API Token

1. Sign in to the openHAB Main UI as an administrator.
2. Click your profile in the bottom-left corner → **API Security → Create new API token**.
3. Give the token a name (e.g. `Luggi`) and copy it.

## After Installing in Luggi

- Paste your API token into the **Bearer Token** field — Luggi stores it securely in your macOS Keychain.
- If your local instance does not require authentication for REST reads, you can switch **Authentication** to **None**.
