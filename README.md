# AppLander MCP server

Get a mobile app ready for the App Store and Google Play from Claude, Cursor, VS Code or Windsurf.

[AppLander](https://applander.io/?ref=github-mcp) hosts everything the stores ask for: a landing page, privacy policy, terms of service, cookie policy, support page, Google Play account-deletion URL, changelog, status page and app-ads.txt. Its remote MCP server lets your AI assistant create and update all of it, so you can say *"make my app store-ready"* instead of filling in forms.

This repository holds copy-paste configuration for each client. The server itself is hosted; there is nothing to install or run.

| | |
|---|---|
| Endpoint | `https://applander.io/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 in your browser (discovery, dynamic client registration, PKCE). No API key. |
| Tools | 126 |
| Registry name | `io.applander/applander` |

You need an AppLander account. The [Free plan](https://applander.io/plans?ref=github-mcp) works with MCP; Pro adds more apps and features.

## Connect

### Claude Code

```bash
claude mcp add --transport http applander https://applander.io/mcp
```

Then run `/mcp`, pick **applander** and choose **Authenticate**.

### Claude (claude.ai and Claude Desktop)

Settings → Connectors → **Add custom connector**. Name it `AppLander` and use the URL `https://applander.io/mcp`.

### Cursor

[Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=applander&config=eyJ1cmwiOiJodHRwczovL2FwcGxhbmRlci5pby9tY3AifQ==), or add this to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project) — [configs/cursor/mcp.json](configs/cursor/mcp.json):

```json
{
  "mcpServers": {
    "applander": {
      "url": "https://applander.io/mcp"
    }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"applander","type":"http","url":"https://applander.io/mcp"}'
```

Or create `.vscode/mcp.json` in your project — [configs/vscode/.vscode/mcp.json](configs/vscode/.vscode/mcp.json). It holds no secrets, so it is safe to commit:

```json
{
  "servers": {
    "applander": {
      "type": "http",
      "url": "https://applander.io/mcp"
    }
  }
}
```

### Windsurf (Devin Desktop)

Add this to `~/.config/devin/mcp_config.json` (all projects) or `.devin/mcp_config.json` (one project) — [configs/devin/mcp_config.json](configs/devin/mcp_config.json):

```json
{
  "mcpServers": {
    "applander": {
      "url": "https://applander.io/mcp",
      "transport": "http"
    }
  }
}
```

### Any other MCP client

Add a remote server with type **HTTP** (streamable HTTP) and URL `https://applander.io/mcp`. The client opens your browser to sign in the first time and refreshes the token itself.

## Check that it works

> List my apps on AppLander.

You should get your apps back with their names, statuses and IDs.

## Things to ask

- *Create a new app on AppLander called FitTrack. Write the landing page from my store listing, generate a privacy policy and terms covering GDPR and CCPA, add the ten FAQs a fitness app always gets asked, set up the support page, and publish it.*
- *My app was rejected for a missing support URL. Set one up and give me the link for App Store Connect.*
- *Google Play wants an account deletion URL. Create the page and give me the URL for the Data safety form.*
- *Check whether my newest app is ready to submit, and fix what's missing.*
- *Add a changelog entry for version 2.3 from these release notes.*
- *Show me open support tickets and draft replies.*

## What the tools cover

Apps and submit readiness, landing page sections and features, languages and translations, privacy policy / terms / cookie policy (questionnaire-generated, versioned, with diff and rollback), FAQs, guides, blog articles, changelog, status page and incidents, support tickets and canned responses, Google Play account-deletion requests, image uploads, and page-view analytics. The full list is in the [setup guide](https://applander.io/mcp?ref=github-mcp).

## Links

- [Setup guide and example prompts](https://applander.io/mcp?ref=github-mcp)
- [Free Google Play account deletion URL tool](https://applander.io/tools/google-play-account-deletion-url?ref=github-mcp)
- [Free App Store support URL tool](https://applander.io/tools/app-store-support-url?ref=github-mcp)
- [Privacy policy](https://applander.io/privacy) · [Terms](https://applander.io/terms) · [Contact](https://applander.io/contact)

The configuration files in this repository are MIT licensed. The AppLander service is subject to its [terms](https://applander.io/terms).
