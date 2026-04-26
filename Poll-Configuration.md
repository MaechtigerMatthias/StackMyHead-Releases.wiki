# Poll Configuration

All polls are defined in `plugins/StackMyHead/polls.yml`.

---

## Full example

```yaml
polls:
  my-poll-id:                      # Unique ID — used in all commands and is seen by players using /smh list, no spaces
    question: "Your question?"
    duration: "7d"                 # How long the poll stays open
    start: "2025-06-15"            # Optional: schedule for a future date
    creator: "Admin"               # Name shown in chat
    permission: "stackmyhead.poll.my-poll-id"  # Optional: only players with this node may vote
    stack-algorithm: STRAIGHT      # Optional: Visual style of the head stack
    head-scale: 1                  # Optional: Size of the heads (uses the armorstand scale attribute)
    options:
      - text: "Option A"
        location: "world,100,64,200,0"   # Optional: In-world position for the head stack
      - text: "Option B"                  # No location = chat-only, no armor stand
      - "Option C"                        # Short form (no location)
```

> **Note:** `votes.yml` is managed automatically by the plugin. Never edit it manually.

---

## Field reference

| Field | Required | Description |
|-------|----------|-------------|
| `question` | ✅ Yes | The question shown to players |
| `duration` | ✅ Yes | How long voting stays open (`30m`, `2h`, `7d`) |
| `creator` | ✅ Yes | Creator name shown in poll details |
| `start` | ❌ Optional | Scheduled start date — omit to start immediately |
| `stack-algorithm` | ❌ Optional | Head stack visual style (default: `STRAIGHT`) |
| `options` | ✅ Yes | List of answer options (2 or more) |

---

## Duration format

| Format | Meaning | Example |
|--------|---------|---------|
| `Xm` | X minutes | `30m` |
| `Xh` | X hours | `2h` |
| `Xd` | X days | `7d` |

> **Heads-up:** Poll expiry is checked when a player next accesses the poll (e.g. `/smh list`), not by a background timer. A poll that expires at 3 PM will show as closed the next time someone runs a poll command — which is usually within seconds on an active server.

---

## Start date (Scheduled polls)

Omit `start` for an immediately active poll. Set it to schedule a poll in advance:

```yaml
start: "2025-06-15"              # Opens at midnight UTC on June 15th
start: "2025-06-15T18:00:00Z"    # Opens at 18:00 UTC on June 15th
```

A scheduled poll shows as **Upcoming** in `/smh list` until it opens. Players can see it but can't vote yet.

Poll lifecycle: **PENDING** → **ACTIVE** → **CLOSED**

---

## Options

**Short form** — text only, no in-world display:
```yaml
options:
  - "Flight"
  - "Invisibility"
  - "Telekinesis"
```

**Full form** — with a static in-world head stack location:
```yaml
options:
  - text: "Hufflepuff"
    location: "world,100,64,200"
  - text: "Gryffindor"
    location: "world,103,64,200"
```

> **Tip:** You don't have to set locations in `polls.yml`. Use `/smh setlocation <id> <option>` in-game to set the position by standing at the spot — much easier than finding coordinates manually. Locations set this way are saved in `votes.yml` and take priority over `polls.yml`.

### Location format

`world,x,y,z` or `world,x,y,z,yaw`

| Part | Description |
|------|-------------|
| `world` | World name (case-sensitive) |
| `x`, `y`, `z` | Block coordinates |
| `yaw` | Rotation in degrees (optional, default 0) |

---

## Stack algorithms

See **[Visualize Polls](Visualize-Polls)** for a visual comparison of all 6 algorithms.

| Value | Pattern |
|-------|---------|
| `STRAIGHT` | Clean vertical column (default) |
| `WOBBLE` | Slight random sway |
| `SPIRAL` | Corkscrew helix |
| `ZIGZAG` | Sharp left-right alternation |
| `WAVE` | Smooth sine-wave swing |
| `CONE` | Spreading outward cone |

---

## Head scale

Default-Value is `1.0`. You can pick any size between `0.0625` and `16.0`. Bigger than `2.0` not recommened.

| `head-scale: 0.2`| `head-scale: 1` | `head-scale: 2` |
|--------|-----------|-----------|
| <img width="auto" height="auto" alt="Screenshot 2026-04-26 115852" src="https://github.com/user-attachments/assets/3b0a2ff5-a89c-4640-a738-eedeac440ec9" /> | <img width="auto" height="auto" alt="Screenshot 2026-04-26 115921" src="https://github.com/user-attachments/assets/3aa5ff98-9d32-4f2a-b8f0-e53874042b2b" /> | <img width="auto" height="auto" alt="Screenshot 2026-04-26 115950" src="https://github.com/user-attachments/assets/e7e6546a-9999-4d95-ada3-54f41fe4f270" /> |

---

## Changing a poll

Edit `polls.yml` and run `/smh reload`.

> ⚠️ **Renaming the poll ID** (the YAML key like `my-poll-id`) will lose all vote data for that poll. The ID is how votes are stored in `votes.yml`.
