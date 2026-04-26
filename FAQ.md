# FAQ

---

### How do I remove armor stands once I no longer need them?

The correct way is to use the command `/smh cleardisplay <id>`. If you haven't done that and have already removed the data from `polls.yml` or `votes.yml`, your only options are a kill command or a WorldEdit trick using the command `//cut -e`.

---

### A poll's duration expired but it still shows as ACTIVE

Poll expiry is **not** checked by a background timer — it's checked lazily the next time a player accesses the poll (via `/smh list`, `/smh <id>`, or a chat click). On an active server this usually happens within seconds. If you need to force a status update, run `/smh reload`.

---

### I renamed a poll's ID in `polls.yml` and the vote data is gone

The poll ID (the YAML key like `my-poll`) is how votes are stored in `votes.yml`. Renaming it creates a brand-new poll with no history. The old vote data is still in `votes.yml` under the old ID — you can manually rename the key there if needed, but don't forget to remove the old one.

---

### Players click a button but nothing happens

Check the following:
- The admin must be within **5 blocks** of the button when running `/smh setbutton`
- The block must be a `*_BUTTON` type (oak, stone, birch, etc.) — levers and pressure plates don't work
- The poll must be **ACTIVE** — clicking a button for a PENDING or CLOSED poll shows an error
- The player needs the `stackmyhead.vote` permission (default: all players)

---

### Can I close a poll manually before it expires?

Not with a command yet — manual close is a planned feature. As a workaround: set `duration` to `1m` in `polls.yml` and run `/smh reload`. The poll will close on the next access after 1 minute.

---

### Can polls be in multiple worlds?

Yes. Each location (head stack, text stands, buttons) references a world by name. You can have different options of the same poll in different worlds, or separate polls in each world.

---

### Can players vote multiple times?

Players can **change** their vote while a poll is ACTIVE — clicking a different option (or button) replaces their previous vote. Each player has exactly one vote per poll at any time.
