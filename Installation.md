# Installation

## Requirements

| | |
|---|---|
| 🖥️ **Server software** | Paper 1.21.1 |
| ☕ **Java** | 21 or newer |

> StackMyHead does **not** work on vanilla Spigot — it requires the Paper API.

---

## Setup

**1. Download the JAR**

Go to the [Releases page](../../releases) and download the latest `StackMyHead.jar`.

**2. Copy into your plugins folder**

```
your-server/
└── plugins/
    └── StackMyHead.jar   ← put it here
```

**3. Start (or restart) your server**

The plugin creates all config files automatically on first start:

```
plugins/
└── StackMyHead/
    ├── config.yml        ← language & command hooks
    ├── polls.yml         ← your poll definitions
    ├── votes.yml         ← auto-managed, don't edit
    └── lang/
        ├── en.yml
        └── de.yml
```

<!-- TODO: Screenshot #4 — the plugins/StackMyHead/ folder in a file manager or terminal after first start -->
> 📸 *Screenshot: folder contents after first server start*

---

## Verify it works

Run `/smh help` in-game or in the console. You should see the full command list.

If the plugin fails to load, check your server log for errors — the most common cause is running on vanilla Spigot instead of Paper.

---

➡️ Next: **[Your First Poll](Your-First-Poll)**
