# Interview-Anki

## Secrets

Passwords, API keys, tokens and connection strings with a password live in ignored files (`.env`, `.dev.vars`) or the host's secret store. No tracked file holds one: not provider config (`wrangler.jsonc` `vars` or `localConnectionString`), code fallbacks, docs, tests or `.example` files. Code that needs a missing secret fails with a clear error instead of using a default value.

A secret that reached a commit is leaked, even after its removal, so tell the owner to rotate it. The local `pre-commit` hook checks staged changes for secrets; when it blocks a commit, move the secret instead of using `--no-verify`. Git does not copy hooks to a fresh clone: install it from `scripts/pre-commit` of the `free-tier-app-deploy` skill.
