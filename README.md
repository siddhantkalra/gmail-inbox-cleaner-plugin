# Gmail Inbox Cleaner — Claude Plugin

> Systematic Gmail inbox overhaul for Claude Cowork and Claude Code. Claude reads every email, you approve every action.

Most inbox cleanup tools nuke emails by category or hand you a list of unsubscribe links. This plugin does neither. It reads your actual emails, tells you what it found, and asks before touching anything. Four stages: audit first, act second, future-proof third, safety-check last.

---

## 📦 Installation

### Cowork

```
claude plugin marketplace add siddhantkalra/gmail-inbox-cleaner-plugin
claude plugin install gmail-inbox-cleaner@gmail-inbox-cleaner-plugin
```

Restart Cowork after installing to activate the Gmail MCP connector.

### Claude Code

```bash
claude plugin marketplace add siddhantkalra/gmail-inbox-cleaner-plugin
claude plugin install gmail-inbox-cleaner@gmail-inbox-cleaner-plugin
```

---

## ✅ Commands

| Command | Stage | What it does |
|---------|-------|--------------|
| `/gmail-prepare` | Preparation | Tool check, full inbox audit (ALL subject lines + bodies for ambiguous senders), unread review |
| `/gmail-cleanup` | Action | Bulk delete by Claude's content analysis, then sender-by-sender review loop |
| `/gmail-future-proof` | Future Proofing | Label + filter system derived from the review, unsubscribe sweep |
| `/gmail-bin-audit` | Safety Review | Trash scan for false positives, restore plan, final report |

Run them in order. Each stage builds on the last.

---

## 🔑 Prerequisites

1. **Gmail MCP connected** — reads and searches your inbox (Tier 1)
2. **Claude in Chrome** — needed for bulk UI actions and unsubscribe button clicks (Tier 2). Enable at Settings → Desktop app → Claude in Chrome
3. **Python + Gmail API client** — precision operations: batch actions, filter management, accurate trash search (Tier 3)
   ```bash
   pip install google-api-python-client google-auth-oauthlib
   ```
4. **Google Cloud credentials** — a `credentials.json` from Google Cloud Console with an OAuth 2.0 client configured for Gmail

The plugin works with just Tier 1, but Tier 3 unlocks all capabilities. `/gmail-prepare` reports exactly what's available before starting.

---

## 🔐 OAuth Setup

Two scopes are required: `gmail.modify` (message operations) and `gmail.settings.basic` (filter management).

Standard local-server OAuth doesn't work in this environment — the sandbox localhost isn't reachable from your browser. The plugin uses a manual code-capture flow instead:

1. Claude generates the auth URL
2. You open it and click Allow
3. Browser shows "connection refused" — expected
4. Claude reads the auth code from your browser URL bar automatically
5. Token is saved with your refresh token

Run when ready:
```bash
python3 scripts/oauth_setup.py --credentials credentials.json --token token.json
```

---

## ⚡ Quickstart

Try these once installed:

- *"Clean my inbox"* — triggers the full skill, Claude walks you through all four stages
- *"/gmail-prepare"* — start the preparation stage manually
- *"/gmail-cleanup"* — jump straight to the action stage (requires preparation to have run first)
- *"/gmail-bin-audit"* — run the safety review before emptying your trash

---

## 🧠 How it works

**Why not just bulk-delete by Gmail category?**
Promotions, Social, and Updates tabs contain real emails — invoices from services, receipts, account alerts. Category-based deletion nukes them. This plugin reads actual content.

**Why sender-first?**
Processing emails in time order means you see the same sender across multiple batches and make inconsistent decisions. Sender-first means you see the full relationship — all 47 emails from that newsletter, the full date range, all subjects — before deciding once.

**Why a bin audit?**
Bulk delete is fast and catches a lot. But it can catch emails that looked like noise by sender name but contained a receipt number or confirmation code. The bin audit runs targeted scans before you empty trash, so false positives are recoverable.

---

## 🗂 State Files

The plugin maintains persistent state across sessions so a timeout or reset doesn't lose your progress:

| File | Contents |
|------|----------|
| `sender_index.json` | All inbox messages grouped by sender + resume pointer |
| `inbox_decisions.json` | Every decision made — append-only, survives resets |
| `filters_backup.json` | Filter snapshot before any bulk filter operation |
| `unsub_log.json` | Unsubscribe outcomes |
| `token.json` | OAuth token with refresh_token |

---

## 🔧 Scripts

All Python scripts have a CLI interface and live in `gmail-inbox-cleaner/scripts/`:

| Script | Purpose |
|--------|---------|
| `oauth_setup.py` | OAuth flow with dual-scope token |
| `gmail_service.py` | Shared authenticated service (imported by all other scripts) |
| `build_sender_index.py` | Groups all inbox messages by sender |
| `batch_action.py` | Trash / archive / label / mark-read / restore |
| `manage_labels.py` | Create, list, get label IDs |
| `manage_filters.py` | Create, backup, audit, delete filters |
| `search_trash.py` | Accurate trash search (MCP can't isolate trash reliably) |
| `get_unsubscribe_url.py` | Extracts List-Unsubscribe header or HTML hrefs |

---

## 📄 License

MIT — see [LICENSE](gmail-inbox-cleaner/LICENSE) for details.

Built by [Siddhant Kalra](https://github.com/siddhantkalra).
