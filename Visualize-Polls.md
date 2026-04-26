# Visualize Polls

StackMyHead places invisible armor stands in the world to visualize your polls. You control exactly where each element appears.

<img width="1932" height="1173" alt="grafik" src="https://github.com/user-attachments/assets/0fd04983-bc84-412d-87f6-d7d09c048321" />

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

Set `stack-algorithm` in `polls.yml` to choose how heads are arranged. All examples below use the same 20-head dataset.

---

### STRAIGHT
Heads stack in a clean vertical column.

<!-- TODO: Screenshot #9 — STRAIGHT algorithm with ~20 heads -->
> 📸 *Screenshot: STRAIGHT stack*

Best for: clean builds, narrow spaces.

---

### WOBBLE
Heads drift slightly left and right as they rise — organic, handpiled look.

<!-- TODO: Screenshot #10 — WOBBLE algorithm with ~20 heads -->
> 📸 *Screenshot: WOBBLE stack*

Best for: casual polls, relaxed builds.

---

### SPIRAL
Heads rotate in a helix around a central axis.

<!-- TODO: Screenshot/GIF #11 — SPIRAL algorithm with ~20 heads, preferably a GIF to show the rotation -->
> 📸 *GIF/Screenshot: SPIRAL stack*

Best for: eye-catching centerpieces.

---

### ZIGZAG
Heads alternate sharply left and right as they rise.

<!-- TODO: Screenshot #12 — ZIGZAG algorithm with ~20 heads -->
> 📸 *Screenshot: ZIGZAG stack*

Best for: bold, angular builds.

---

### WAVE
Heads swing smoothly back and forth in a sine wave.

<!-- TODO: Screenshot #13 — WAVE algorithm with ~20 heads -->
> 📸 *Screenshot: WAVE stack*

Best for: flowing, decorative areas.

---

### CONE
Heads fan outward as they rise, forming a pyramid/cone shape.

<!-- TODO: Screenshot #14 — CONE algorithm with ~20 heads, ideally from above to show the spread -->
> 📸 *Screenshot: CONE stack (front and top view)*

Best for: wide open spaces, impressive tallies.

---

## Tips

- **Heads persist** after a poll closes — they serve as a permanent monument until you remove them with `/smh reload` (which rebuilds all displays).
- **Multiple worlds** are supported — each location references a world by name.
- **All locations are saved in `votes.yml`** — they survive reloads and server restarts.
