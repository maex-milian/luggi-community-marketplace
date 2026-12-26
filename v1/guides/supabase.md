# Supabase Management API Setup

Connect Luggi to the **Supabase Management API** to inspect and manage organizations, projects, databases, edge functions, and secrets.

## Create a Personal Access Token

1. Open [Supabase Account Tokens](https://supabase.com/dashboard/account/tokens).
2. Click **Generate new token**, give it a name (e.g. `Luggi`), and copy it.

## After Installing in Luggi

- The **Base URL** is preconfigured to `https://api.supabase.com`.
- Paste your token into the **Bearer Token** field — Luggi stores it securely in your macOS Keychain.
- Tip: Disable destructive endpoints (like project deletion or secret modification) under the API's endpoint list if you only need inspection.
