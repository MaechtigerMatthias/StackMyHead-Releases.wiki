# Button Voting

Players can vote by **right-clicking a button block** in the world — no chat required.

<!-- TODO: GIF #16 — player right-clicks a button → vote message appears → their head lands on the stack -->
> 📸 *GIF: button click → vote confirmation → head appears on stack*

---

## Setup

**1. Place a button**

Any button type works: oak, stone, birch, jungle, etc. Place it anywhere in your build — on a wall, a pedestal, a voting booth.

**2. Look at the button**

Stand within **5 blocks** and make sure your crosshair is on the button.

**3. Run the command**

```
/smh setbutton <poll-id> <option-index>
```

Example — link a button to the first option of the `hogwarts-house` poll:
```
/smh setbutton hogwarts-house 0
```

The button is now linked. Any player who right-clicks it casts a vote for that option.

---

## Removing a button link

```
/smh removebutton hogwarts-house 0
```

The physical button stays in the world but is no longer linked to any poll.

---


## Notes

- **Chat voting and button voting work simultaneously** — players can use either for the same poll.
- **Re-votes are allowed** — clicking the button again updates the player's vote.
- If a poll is CLOSED or PENDING, clicking the button shows an error message — no vote is cast.
- Button links are stored in `votes.yml` and survive reloads and restarts.
- Only `*_BUTTON` block types are detected — not levers or pressure plates.
