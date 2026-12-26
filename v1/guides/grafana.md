# Grafana HTTP API Setup

Connect Luggi to your **Grafana** instance to inspect dashboards, folders, alerts, datasources, and annotations.

## Create a Service Account Token

1. Sign in to Grafana and go to **Administration → Users and access → Service accounts**.
2. Create a service account with the **Viewer** role (or **Editor** if your agent needs to create/update dashboards).
3. Click **Add service account token** and copy the generated token.

## After Installing in Luggi

- Enter your Grafana instance **Base URL** when prompted (e.g. `https://grafana.example.com` or `http://localhost:3000`).
- Paste your service account token into the **Bearer Token** field — Luggi stores it securely in your macOS Keychain.
