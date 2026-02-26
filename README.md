# MCP Google Config

Team documentation for connecting Codex to Google Drive / Google Docs via MCP (Pipedream), including the known OAuth redirect workaround.

## Goal

Enable Codex to:

- Read Google Drive files and folders
- Read and write Google Docs
- Work under each user's own Google account permissions

## Audience

- A new Codex machine setup
- A different user on the same team

## Prerequisites

- Codex desktop app installed
- `codex` CLI available in terminal
- GitHub CLI (`gh`) logged in
- User has Google account access to target Drive content

## 1. Configure MCP server

Add the shared Google MCP server:

```bash
codex mcp add google-drive --url https://mcp.pipedream.net/v2
```

Check it exists:

```bash
codex mcp list
```

Expected before login:

- `google-drive` shows `Status: enabled`
- `Auth: Not logged in`

## 2. Login (required workaround)

Use this login command (fixed callback host/port):

```bash
codex -c 'mcp_oauth_callback_url="http://localhost:55111/callback"' -c mcp_oauth_callback_port=55111 mcp login google-drive
```

Open the auth URL shown in terminal.

## 3. Pipedream connect flow

In browser:

1. If prompted, sign in to Pipedream first.
2. Click `Select apps`.
3. Enable:
   - `Google Drive`
   - `Google Docs`
4. Approve Google consent.
5. Make sure Drive scope is checked:
   - `https://www.googleapis.com/auth/drive`

## 4. Verify access

Check auth state:

```bash
codex mcp list
```

Expected:

- `google-drive` shows `Auth: OAuth`

Run a real read check (example):

```bash
codex exec --skip-git-repo-check --ephemeral -C "$PWD" \
  "Use mcp__google-drive__google_drive-get-current-user and confirm access."
```

Run a folder read check (replace folder id):

```bash
codex exec --skip-git-repo-check --ephemeral -C "$PWD" \
  "Use mcp__google-drive__google_drive-list-files for folder ID <FOLDER_ID>."
```

## 5. New user onboarding

Each user must do their own OAuth login. Do not share tokens.

Per-user steps:

1. Install Codex
2. Add MCP server (`codex mcp add ...`)
3. Run login workaround command
4. Connect Google Drive + Google Docs in Pipedream
5. Verify with `google_drive-get-current-user`

## Security notes

- Never share Google password in chat
- Never commit OAuth tokens
- OAuth state is local to each user machine/account

## Troubleshooting

See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md).
