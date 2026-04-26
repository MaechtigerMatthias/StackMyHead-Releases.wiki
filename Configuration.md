# Configuration

`plugins/StackMyHead/config.yml`

```yaml
# Available languages: en, de
language: en

# Command run as console when a player votes on a poll for the first time (re-votes do not trigger this).
# Placeholders: {player}, {poll-id}, {option}
# on-first-vote: "give {player} diamond 1"

# Command run as console when a poll expires.
# Placeholders: {poll-id}, {question}
# on-poll-close: "broadcast Poll {poll-id} has ended!"
```

---

## Language

| Value | Language |
|-------|----------|
| `en` | English (built-in) |
| `de` | German (built-in) |

Language files are stored in `plugins/StackMyHead/lang/`. To add a new language:

1. Copy `lang/en.yml` → rename to e.g. `lang/fr.yml`
2. Translate all strings
3. Set `language: fr` in `config.yml`
4. **Restart** the server (language changes don't apply on `/smh reload`)

---

## Command Hooks

Run any console command automatically at key moments. Remove the `#` to enable.

### `on-first-vote`

Fires the **first time** a specific player votes on a poll. Re-votes and changing votes do **not** re-trigger this.

**Placeholders:**

| Placeholder | Value |
|-------------|-------|
| `{player}` | The player's name |
| `{poll-id}` | The poll ID (e.g. `hogwarts-house`) |
| `{option}` | The option text they voted for |

**Examples:**

```yaml
# Give a diamond for participating
on-first-vote: "give {player} diamond 1"

# Announce in chat
on-first-vote: "say {player} just voted in poll {poll-id}!"

# Launch a rocket
on-first-vote: "execute as {player} at {player} run summon firework_rocket ~ ~1 ~"
```

### `on-poll-close`

Fires when a poll's duration runs out. Triggered lazily on the **first access after expiry** (e.g. when a player runs `/smh list`).

**Placeholders:**

| Placeholder | Value |
|-------------|-------|
| `{poll-id}` | The poll ID |
| `{question}` | The poll question text |

**Examples:**

```yaml
# Broadcast to all players
on-poll-close: "broadcast Poll '{question}' has ended! Check the results: /smh {poll-id}"
```

> **Note:** Both hooks run as the **server console** — they have full permissions and can run any command your server supports.

---

## Applying config changes

| Change type | How to apply |
|-------------|-------------|
| `polls.yml` edits | `/smh reload` |
| `language` change | Server restart |
| `on-first-vote` / `on-poll-close` | Server restart |
