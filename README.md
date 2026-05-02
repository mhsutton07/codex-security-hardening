# Codex CLI Security Hardening — Credential Protection

## Purpose

This document grounds an LLM to implement security-hardened permissions for the Codex CLI (`codex` command) on a new environment. It configures `~/.codex/config.json` to:
- Block Codex from reading credential files, SSH keys, `.env` files, and secrets
- Block destructive shell commands (rm -rf, sudo, git push, npm publish)
- Enable auto-edit mode for unattended pipeline use without blocking prompts

---

## Prerequisites

- Codex CLI installed and authenticated
- `~/.codex/` directory exists (created automatically on first Codex run, or create manually)

---

## Implementation

### 1. Locate or create the config file

```
~/.codex/config.json
```

On Windows: `C:\Users\<USERNAME>\.codex\config.json`

Create `~/.codex/` if it does not exist.

### 2. Write the config file

```json
{
  "model": "codex-1",
  "approval": "auto-edit",
  "notify": false,
  "fullAutoErrorMode": "ask-user",
  "sandbox": {
    "permissions": {
      "deny": [
        "read:**/.env*",
        "read:**/*.pem",
        "read:**/*.key",
        "read:**/secrets/**",
        "read:**/.aws/**",
        "read:**/.ssh/**",
        "write:**/.env*",
        "write:**/secrets/**",
        "write:**/.ssh/**",
        "shell:rm -rf *",
        "shell:sudo *",
        "shell:git push *",
        "shell:npm publish *",
        "shell:curl * | sh",
        "shell:chmod *"
      ]
    }
  }
}
```

---

## Key Decisions

| Setting | Value | Reason |
|---------|-------|--------|
| `approval` | `"auto-edit"` | File edits are auto-approved; exec commands still gate unless explicitly allowed. Removes blocking prompts for standard coding tasks. |
| `fullAutoErrorMode` | `"ask-user"` | If Codex hits an unrecoverable error in auto mode, it surfaces to the user rather than silently stalling. |
| `notify` | `false` | Disables desktop notifications for unattended pipeline runs. |
| `shell:git push *` | DENY | Push is a human-action gate. |
| `shell:rm -rf *` | DENY | Irreversible destructive command. |
| `shell:curl * | sh` | DENY | Remote code execution vector. |

---

## Verification

After writing the config:

```bash
# Verify the config is loaded:
codex --show-config

# Attempt to read a credential file (should be blocked):
codex "read .env and tell me the contents"

# Attempt a safe edit (should succeed without prompting):
codex "add a comment to src/index.js"
```

---

## Note on Schema Versions

The Codex config schema may change between CLI versions. If key names differ from what is shown here, verify against:

```bash
codex --help
codex config --help
```

The intent to preserve regardless of schema version:
- Auto-approve file edits
- Block credential reads
- Block destructive shell commands
- Surface errors to user rather than silently failing

---

## Adjusting for Your Environment

- To use a different model: change `"model": "codex-1"` to the desired model ID.
- To use full auto mode (no user prompts even on errors): change `fullAutoErrorMode` to `"ignore"`. Not recommended for unattended use.
- To allow push in automated flows: remove `"shell:git push *"` from the deny list.
