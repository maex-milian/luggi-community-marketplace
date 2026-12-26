# GitLab REST API Setup

Connect Luggi to **GitLab.com** or any **self-hosted GitLab** instance using its REST API v4.

## Create a Personal Access Token

1. Open **User Settings → Access Tokens** (`/-/user_settings/personal_access_tokens`) on your GitLab instance.
2. Create a token with the minimum scopes your agent needs (for example `read_api` for read-only access, or `api` for full access).
3. Copy the generated token.

## After Installing in Luggi

- Keep `https://gitlab.com` as the **Base URL** for GitLab.com, or enter your self-hosted instance URL (e.g. `https://gitlab.example.com`).
- Paste your token into the **Bearer Token** field — Luggi stores it securely in your macOS Keychain.
- Tip: You can disable `POST` / `PUT` / `DELETE` endpoints in Luggi for a read-only connection.
