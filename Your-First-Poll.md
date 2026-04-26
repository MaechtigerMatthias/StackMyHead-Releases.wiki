# Your First Poll

> Get a poll up and running in under 5 minutes.

---

## Step 1 — Edit `polls.yml`

Open `plugins/StackMyHead/polls.yml` and add your poll:

```yaml
polls:
  my-first-poll:
    question: "Cats or dogs?"
    duration: "3d"       # poll stays open for 3 days
    creator: "Admin"
    options:
      - "Cats 🐱"
      - "Dogs 🐶"
```

> **Tip:** The key `my-first-poll` is the poll's ID — it's used in all commands. No spaces allowed.

<!-- TODO: Screenshot #5 — polls.yml open in a text editor showing the example above -->
> 📸 *Screenshot: polls.yml in editor*

---

## Step 2 — Reload

Run this command in-game or in the console:

```
/smh reload
```

The plugin loads your poll immediately — no server restart needed.

---

## Step 3 — Check it in chat

```
/smh list
```

Your poll should appear under **Open Polls**. Click it (or run `/smh my-first-poll`) to see the detail view.

<!-- TODO: Screenshot #6 — /smh my-first-poll showing clickable "Cats 🐱" and "Dogs 🐶" options -->
> 📸 *Screenshot: poll detail with clickable options*

Click an option to vote. You'll see a confirmation:

<!-- TODO: Screenshot #7 — vote confirmation message "You voted for Cats 🐱!" -->
> 📸 *Screenshot: vote confirmation in chat*

---

## That's it!

Your poll is live. Players with the `stackmyhead.vote` permission (default: everyone) can vote from anywhere in chat.

---

## What's next?

- ➡️ **[Poll Configuration](Poll-Configuration)** — start dates, algorithms, in-world locations
- ➡️ **[In-World Display](In-World-Display)** — set up head stacks and text stands
- ➡️ **[Button Voting](Button-Voting)** — let players vote by clicking a block
