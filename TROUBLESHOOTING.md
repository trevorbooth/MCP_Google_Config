# Troubleshooting

## Error: `{"error":"invalid_request","error_description":"Invalid redirect_uri"}`

Cause:

- Default `codex mcp login google-drive` may use a callback style rejected by the current Pipedream OAuth client.

Fix:

Use the explicit callback command:

```bash
codex -c 'mcp_oauth_callback_url="http://localhost:55111/callback"' -c mcp_oauth_callback_port=55111 mcp login google-drive
```

Then retry the auth URL from terminal.

## Pipedream page shows generic Server Components render error

Cause:

- Stale / partial Pipedream web session during OAuth consent.

Fix:

1. Sign in to Pipedream directly first: `https://mcp.pipedream.com/sign-in`
2. Re-run login command
3. Open the fresh auth URL

## Message asks to connect account again

Cause:

- MCP OAuth is active, but app-level connection (Google Drive app in Pipedream) is not complete.

Fix:

- Complete the exact connect URL returned by the MCP tool call.
- Confirm Drive scope is selected:
  - `https://www.googleapis.com/auth/drive`

## `google-drive` shows as unknown in an active Codex chat

Cause:

- MCP server list in the current chat session is stale.

Fix:

- Start a new chat/session after login.

## Verify everything end-to-end

```bash
codex mcp list
```

Expect `google-drive` with `Auth: OAuth`.

Then run:

```bash
codex exec --skip-git-repo-check --ephemeral -C "$PWD" \
  "Use mcp__google-drive__google_drive-get-current-user and return the current user info."
```

If user metadata returns, access is working.
