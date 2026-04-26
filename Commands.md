# Commands

**Alias:** `/smh` and `/stackmyhead` work identically everywhere.

---

## Player commands

Permission: `stackmyhead.vote` (default: **all players**)

| Command | Description |
|---------|-------------|
| `/smh list` | List all polls — upcoming, open, and closed |
| `/smh <poll-id>` | Show poll details. Active polls show clickable vote options; closed polls show results with percentages and voter names |
| `/smh help` | Show all available commands with descriptions |

---

## Admin commands

Permission: `stackmyhead.admin` (default: **operators**)

### Poll management

| Command | Description |
|---------|-------------|
| `/smh reload` | Reload `polls.yml` and rebuild all in-world displays |

### Head stack positions

| Command | Description |
|---------|-------------|
| `/smh setlocation <id> <option>` | Set the base position of a head stack (stand at the spot) |
| `/smh removelocation <id> <option>` | Remove the head stack position override |

### Text stand positions

| Command | Description |
|---------|-------------|
| `/smh setanswer <id> <option>` | Place an answer + percentage text stand at your position |
| `/smh removeanswer <id> <option>` | Remove the answer text stand |
| `/smh setquestion <id>` | Place a question text stand at your position |
| `/smh removequestion <id>` | Remove the question text stand |
| `/smh setstatus <id>` | Place a status text stand at your position (shows PENDING/ACTIVE/CLOSED) |
| `/smh removestatus <id>` | Remove the status text stand |

### Button voting

| Command | Description |
|---------|-------------|
| `/smh setbutton <id> <option>` | Link the button block you're looking at (max 5 blocks) to a poll option |
| `/smh removebutton <id> <option>` | Remove the button link for an option |

### Testing

| Command | Description |
|---------|-------------|
| `/smh addtestheads <id> <option> <n>` | Add `n` placeholder heads to preview stack algorithms |
| `/smh removetestheads <id> <option>` | Remove all placeholder test heads |

---

## The `<option>` parameter

Option indices are **0-based** — they refer to the position of the option in your `polls.yml` list:

```yaml
options:
  - "Hufflepuff"   # index 0
  - "Slytherin"    # index 1
  - "Ravenclaw"    # index 2
  - "Gryffindor"   # index 3
```

So `/smh setlocation hogwarts-house 2` sets the head stack for "Ravenclaw".

---

## Tab completion

All commands support tab completion for poll IDs and option indices.
