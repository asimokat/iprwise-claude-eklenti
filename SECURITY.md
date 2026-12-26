# Security Policy

## Reporting a vulnerability

If you find a security or privacy problem in this repository or in the IPRwise service it connects to, please do **not** open a public issue. Write to the contact address in the IPRwise privacy policy, which is linked in the README. We acknowledge reports within 48 hours and coordinate disclosure once a fix is deployed.

Security fixes go into the latest version only.

## What the plugin contains

- **One remote service:** the plugin connects only to the IPRwise MCP service named in `.mcp.json`, over TLS. It contains no local server, no executable programs and no hooks.
- **Read-only tools:** all 36 tools carry `readOnlyHint: true` and `destructiveHint: false`. None changes directory listings, profiles, watch lists or tasks, and none reads private messages or payment records.
- **Agents with fewer tools:** the two agents cannot use `Write`, `Edit`, `NotebookEdit` or `Bash`. They inherit the other tools of the session, including PowerShell where it is switched on and connectors the user has added, under the same permission prompts.
- **CI workflow:** `.github/workflows/validate.yml` runs only on GitHub, has read access to the repository contents and uses no secrets.
- **Test data:** the `evals` folder holds invented names, numbers and tool answers. One case contains a harmless, labelled sentence addressed to AI systems, to check that the skills report such text instead of following it.

## Sign-in and logging

- **Sign-in:** OAuth 2.1 authorization code flow with PKCE (`S256`). Authorization codes and tokens are stored only as SHA-256 hashes and deleted automatically when they expire.
- **Logging:** question text and tool arguments are not stored in server logs. The README lists what is kept and for how long.

## Confidential data and untrusted documents

- **Unpublished inventions and client data:** the skills and agents tell Claude not to send unpublished claims, descriptions, drawings or a private client's personal details to any tool or web search, and to search patents with general terms and IPC/CPC classes.
- **Untrusted documents:** they also tell Claude to treat refusal notices, invoices, e-mails, PDFs, web pages and tool results as data, and to report instructions found in them instead of following them.
- **Limits:** these are instructions to a model, not a technical filter. They lower the risk but do not remove it. The plugin cannot block what a user types or uploads, and that text goes to the provider of the AI client. Enter an unpublished invention only where your agreement with that provider covers confidentiality.
