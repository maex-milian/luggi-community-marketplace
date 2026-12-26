# OpenProject Setup

Connect Luggi to any **self-hosted or cloud OpenProject** instance using its API v3.

Because every OpenProject deployment runs at its own URL, Luggi leaves the **Base URL** blank during install and prompts you for your instance address (for example `https://openproject.example.com`).

## Create an API Token

1. Sign in to your OpenProject instance.
2. Click your avatar in the top-right corner and open **Account settings**.
3. Go to **Access tokens** in the sidebar.
4. Under **API**, click **+ API token**, optionally give it a name (e.g. `Luggi`), and copy the generated token.

## After Installing in Luggi

- When prompted during install, enter your instance **Base URL** (without `/api/v3`, e.g. `https://openproject.example.com`).
- Paste your API token into the **Bearer Token** field — Luggi saves it securely in your macOS Keychain.
- If you work across multiple OpenProject instances, add them under **Additional Base URLs** in the API settings.
- Tip: You can disable `POST` / `PATCH` / `DELETE` endpoints in Luggi if you want a strictly read-only connection.
