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

> **Note:** The key `my-first-poll` is the poll's ID — it is shown to players in `/smh list`.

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

<img width="auto" height="auto" alt="grafik" src="https://github.com/user-attachments/assets/ec621ba7-5887-465a-836d-80034de8f89a" />


Click an option to vote. You'll see a confirmation:

<img width="auto" height="auto" alt="grafik" src="https://github.com/user-attachments/assets/04a246e6-a878-4186-8021-97dad35e028a" />

---

## That's it!

Your poll is live. Players with the `stackmyhead.vote` permission (default: everyone) can vote from anywhere in chat.

---

## What's next?

- ➡️ **[Poll Configuration](Poll-Configuration)** — start dates, algorithms, in-world locations
- ➡️ **[Visualize Polls](Visualize-Polls)** — set up head stacks and text stands
- ➡️ **[Button Voting](Button-Voting)** — let players vote by clicking a block
