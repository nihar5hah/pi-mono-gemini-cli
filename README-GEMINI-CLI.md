# Pi Coding Agent — Google Gemini CLI & Antigravity Restored

> A fork of [pi](https://github.com/badlogic/pi-mono) with the built-in **Google Gemini CLI** and **Google Antigravity** OAuth providers re-enabled.

## Why This Fork Exists

Starting with **pi v0.71.0**, the official release [removed](https://github.com/badlogic/pi-mono/blob/main/packages/ai/CHANGELOG.md) built-in support for:
- **Google Gemini CLI** — OAuth-based login for Google Cloud Code Assist models (Gemini 2.5, Gemini 3.1, Claude via Cloud Code)
- **Google Antigravity** — Google's experimental AI coding assistant

These providers required **no API key** — just sign in with your Google account. This fork restores that experience.

---

## What's Restored

| Provider | Auth | Models Available |
|----------|------|-----------------|
| `google-gemini-cli` | OAuth (Google account) | `gemini-2.0-flash`, `gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-2.5-pro-preview`, `gemini-3-flash-preview`, `gemini-3-pro-preview`, `gemini-3.1-flash-lite-preview`, `gemini-3.1-pro-preview` |
| `google-antigravity` | OAuth (Google account) | `gemini-3.1-pro-preview`, `gemini-3.1-flash-lite-preview`, `claude-sonnet-4-6`, `claude-sonnet-4-5` |

---

## Quick Start

### 1. Install (from this fork)

```bash
git clone https://github.com/nihar5hah/pi-mono-gemini-cli.git
cd pi-mono-gemini-cli
npm install
npm run build
cd packages/coding-agent
npm link
```

### 2. Login with Google

```bash
pi /login
# Select "Google Cloud Code Assist (Gemini CLI)"
# Browser opens → Sign in with Google → Done
```

### 3. Use Gemini models

```bash
pi --provider google-gemini-cli --model gemini-3.1-pro-preview
```

Or switch interactively with `/model` (Ctrl+L).

---

## How This Was Built

The original removal was in commit [`fe66edd9`](https://github.com/badlogic/pi-mono/commit/fe66edd943691f8eac295fef68ce36930c35fa05). This fork reverts those changes and resolves merge conflicts with the latest `main` branch.

Key files restored:
- `packages/ai/src/providers/google-gemini-cli.ts` — Cloud Code Assist API provider
- `packages/ai/src/utils/oauth/google-gemini-cli.ts` — OAuth login flow
- `packages/ai/src/utils/oauth/google-antigravity.ts` — Antigravity OAuth flow
- `packages/coding-agent/src/core/model-resolver.ts` — Model registration

---

## Keeping Up-to-Date

Since this is a fork, **it won't auto-update** when the official pi releases new versions.

To sync with upstream:

```bash
git fetch upstream
git merge upstream/main
# Resolve any conflicts (usually in register-builtins.ts, model-resolver.ts)
npm run build
cd packages/coding-agent && npm link
```

Or just re-clone and re-apply the patch.

---

## Differences from Official Pi

| | Official pi | This Fork |
|--|-------------|-----------|
| Google Gemini CLI | ❌ Removed | ✅ Restored |
| Google Antigravity | ❌ Removed | ✅ Restored |
| All other providers | ✅ | ✅ |
| Version | Latest official | Same base + restored providers |

---

## Troubleshooting

### "Google Cloud Code Assist requires OAuth authentication"
Run `pi /login` and select Google Gemini CLI first.

### Empty responses or rate limits
Gemini CLI uses Google's Cloud Code Assist API which can be rate-limited. The provider includes automatic retry with exponential backoff.

### Project provisioning errors
If you see errors about Google Cloud projects, set:
```bash
export GOOGLE_CLOUD_PROJECT=your-project-id
```

---

## Credits

- Original pi by [Mario Zechner](https://github.com/badlogic) and contributors
- This fork simply reverts the removal commit and keeps the providers alive

## License

Same as upstream: MIT
