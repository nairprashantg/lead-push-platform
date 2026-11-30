Safety Rules

These rules apply to everyone who contributes to this repository, and to any tool or AI assistant used on it.

1. Synthetic data only
All data in this repo (fixtures, seeds, test cases, screenshots, sample payloads, logs) must be synthetic.
Do not commit real customer, lead, policyholder or personal data of any kind.
2. No real organisation names or documents
Do not use real client, bank, insurer or employer names anywhere: code, comments, commit messages, docs, issues or sample data. Use neutral placeholders such as Example Bank and Example Insurer.
Do not commit real documents, contracts, specifications, policy wordings, internal emails or anything taken from an employer or client.
3. Secrets only in ignored env files
Credentials, API keys, tokens, certificates and private keys live only in local env files that are git-ignored (.env, .env.*, *.pem, *.key, secrets/).
Commit only a .env.example with placeholder values.
If a secret is ever committed, treat it as compromised: rotate it first, then remove it from history.
Before every commit
Check git status and git diff for real names, real data or secrets.
When in doubt, leave it out.
