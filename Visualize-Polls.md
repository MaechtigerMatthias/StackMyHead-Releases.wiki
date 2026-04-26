# Visualize Polls

StackMyHead places invisible armor stands in the world to visualize your polls. You control exactly where each element appears.

<img src="https://github.com/user-attachments/assets/0fd04983-bc84-412d-87f6-d7d09c048321" style="max-width: 70%; height: auto;">

---

## Display elements

| Element | Set with | What it shows |
|---------|----------|---------------|
| 🧱 **Head Stack** | `/smh setlocation <id> <option>` | Stacked player skulls — one per vote |
| 📝 **Answer Text** | `/smh setanswer <id> <option>` | Option name + live vote percentage |
| ❓ **Question Text** | `/smh setquestion <id>` | The poll question |
| 🔵 **Status Text** | `/smh setstatus <id>` | PENDING / ACTIVE / CLOSED with date |
| 🔘 **Button** | `/smh setbutton <id> <option>` | See [Button Voting](Button-Voting) |

Every element is **optional** — a poll without any locations is chat-only. You can add as many or as few as you like.

---

## Setting up a location

For every element except buttons: **walk to the exact spot, then run the command.**

```
/smh setlocation hogwarts-house 0
```

The armor stand appears at your feet immediately. Move and run the command again to adjust.

<!-- TODO: GIF #8 — admin runs /smh setlocation, armor stand appears at their position -->
> 📸 *GIF: setting a head stack location in-game*

**Option indices are 0-based:**

| Index | Option |
|-------|--------|
| `0` | First option |
| `1` | Second option |
| `2` | Third option |
| … | … |

To remove a location override: `/smh removelocation <id> <option>`

---

## Status text examples

The status stand automatically updates its label:

| Poll state | Text shown |
|------------|-----------|
| PENDING | `Starts on 15.06.2025` |
| ACTIVE | `Ends on 22.06.2025` |
| CLOSED | `Voting ended on 22.06.2025` |

<!-- TODO: Screenshot #15 — three status stands side by side showing all three states -->
> 📸 *Screenshot: status stands in all three states (yellow / green / red)*

---

## Testing with placeholder heads

Before you have any real votes, use placeholder heads to preview how your stack will look:

```
/smh addtestheads hogwarts-house 0 15
```

This adds 15 animal-skin placeholder heads to option 0. The same heads are used for all 6 algorithm previews below.

Remove them when you're done:
```
/smh removetestheads hogwarts-house 0
```

---

## 6 Stack Algorithms

Set `stack-algorithm` in `polls.yml` to choose how heads are arranged. All examples below use the same 10-head dataset.

---

### STRAIGHT
Heads stack in a clean vertical column.

<img width="894" height="1116" alt="Screenshot 2026-04-26 113557" src="https://github.com/user-attachments/assets/74b25b03-ec8b-45ad-8173-e8b1def50271" />


---


### WOBBLE
Heads drift slightly left and right as they rise — organic, handpiled look.

<img width="910" height="1111" alt="Screenshot 2026-04-26 113640" src="https://github.com/user-attachments/assets/eef85953-10a6-4f20-907a-37c49a70ce4a" />

---

### SPIRAL
Heads rotate in a helix around a central axis.

<img width="868" height="1049" alt="Screenshot 2026-04-26 114701" src="https://github.com/user-attachments/assets/f48fd2ff-7b39-4d74-bff4-1862b7be8610" />

---

### ZIGZAG
Heads alternate sharply left and right as they rise.

<img width="897" height="1096" alt="Screenshot 2026-04-26 113802" src="https://github.com/user-attachments/assets/3cacbedb-c2b5-4a07-ba90-6baf9c916830" />

---

### WAVE
Heads swing smoothly back and forth in a sine wave.

<img width="908" height="1096" alt="Screenshot 2026-04-26 113825" src="https://github.com/user-attachments/assets/0514728c-2036-4172-a5ed-f3e38e354b59" />

---

### CONE
Heads fan outward as they rise, forming a pyramid/cone shape.

<img width="876" height="1101" alt="Screenshot 2026-04-26 113856" src="https://github.com/user-attachments/assets/7c1e4b48-2356-4904-beff-2cc475472839" />

---

## Tips

- **Heads persist** after a poll closes — they serve as a permanent monument until you remove them with `/smh reload` (which rebuilds all displays).
- **Multiple worlds** are supported — each location references a world by name.
- **All locations are saved in `votes.yml`** — they survive reloads and server restarts.
