# Repository Policy & Maintenance Rules (`doneintab-tools`)

This repository is a standalone public developer resource catalog for [DoneInTab](https://doneintab.com). It is permanently independent from any private application repository or deployment pipeline.

## Permanent Isolation Policy

Contributors and automated agents working in this repository must strictly enforce the following boundaries:

1. **Permanent repository independence**
   - This public repository must never be configured as an additional Git remote of any private application repository.
   - Never mirror, fork, synchronize, or push private branches or private Git commit history into this repository.

2. **No automated synchronization or deployment coupling**
   - Do not add GitHub Actions, webhooks, scheduled jobs, or sync scripts that automatically transfer contents from any private repository into this repository.
   - This repository must never trigger or connect to production website deployments.

3. **Explicit allowlist only**
   - Only intentionally published documentation (`README.md`, `CONTRIBUTING.md`, `AGENTS.md`, `LICENSE`), sanitized machine-readable catalog metadata (`tools.json`), and original synthetic educational examples (`examples/`) belong in this repository.
   - Never recursively copy directories from a private workspace.
   - Never copy `.git` directories, `.env*` files, credentials, tokens, analytics identifiers, private documentation, internal logs, unpublished or planned features, production configuration, or proprietary source code.

4. **Pre-commit and pre-push verification**
   - Before every commit or push, verify the current working directory and confirm the Git remote points exclusively to `https://github.com/1kalyan/doneintab-tools`.
   - Scan staged/modified files for secrets, local filesystem paths, private identifiers, or unintended files before committing.

5. **Manual, independently reviewed updates**
   - Future updates to this public catalog must be performed as explicit, independently reviewed maintenance tasks rather than automatic downstream mirrors of application changes.
