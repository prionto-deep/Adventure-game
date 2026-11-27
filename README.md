# The Last Light of Asterfall 🏮

> *A complete browser adventure game — no downloads, no installs, just open and play.*

---

## ▶ Playing the Game

### Local (Instant)
1. Open the `Game/` folder
2. Double-click **`index.html`**  
   *(or drag it into Chrome / Firefox / Edge / Safari)*
3. Click **New Journey** and play!

> No server, no build step, no dependencies — it's entirely vanilla HTML+CSS+JS.

### Online (GitHub Pages)
1. Create a new GitHub repository
2. Upload all 3 files (`index.html`, `style.css`, `game.js`)
3. Go to **Settings → Pages → Source: main branch / (root)**
4. Your game is live at `https://yourusername.github.io/your-repo/`

---

## 🎮 Controls

| Action | Keyboard | Mobile |
|--------|----------|--------|
| Move | WASD / Arrow Keys | D-Pad |
| Interact | **E** | USE button |
| Echo Lantern | **Space** | 🏮 button |
| Inventory | **I** | INV button |
| Quest Journal | **J** | *(use keyboard)* |
| World Map | **M** | *(use keyboard)* |
| Pause | **Escape** | *(tap ESC button)* |

---

## 📖 The Story

The stars of Asterfall are vanishing, one by one. You arrive at the Forgotten Village carrying an ancient lantern that reveals hidden truths. Your journey takes you through **4 distinct regions**:

1. **🏘️ The Forgotten Village** — Begin here. Meet Elder Mira, Old Thomas, and Young Pip. Uncover the secret in the ancient well.
2. **🌲 The Whispering Forest** — Help the Forest Guardian restore three Phantom Blooms to earn passage east.
3. **🔭 The Sunken Observatory** — Discover Dr. Kaspar's ghostly echo and assemble the Celestial Key from two hidden components.
4. **🌟 The Celestial Temple** — Face the Void Mouth, solve the star puzzle, and make a choice that changes everything.

**Two possible endings** based on your final decision.

---

## ✦ Features

- **Echo Lantern mechanic** — reveals hidden objects, memories, and secret paths
- **Full quest system** with main story quests and side quests
- **Inventory panel** with 20 unique collectible items
- **Quest journal** tracking all objectives
- **World map** that reveals as you explore
- **13 achievements** to unlock
- **4 memory shards** that reveal Dr. Kaspar's haunting backstory
- **Procedural audio** — all music and sound effects generated via Web Audio API (no audio files!)
- **Particle effects** for discoveries, lantern use, and endings
- **Save/load** via localStorage
- **Mobile responsive** with touch D-pad and action buttons
- **Animated pixel-art tiles** (grass, water, trees, crystals, void, etc.)
- **Smooth camera** following the player

---

## 🗂 Project Structure

```
Game/
├── index.html   — Main HTML (162 lines)
├── style.css    — All styling, animations, responsive layout (939 lines)
└── game.js      — Complete game engine (3020 lines)
```

*No build tools. No npm. No external libraries. No images. Everything is code.*

---

## 🧩 Puzzle Solutions (Spoilers)

<details>
<summary>Click to reveal</summary>

**Village — Echo Well:**  
Collect the Echo Lantern from the buried chest (use lantern near the pond south of the map). Then activate the lantern [Space] while standing next to the well.

**Forest — Phantom Blooms:**  
Find all 3 blooms in the dark patches (northwest, center-east, far east). Activate lantern near each one, then press [E] to restore them. Return to the Forest Guardian.

**Observatory — Celestial Key:**  
1. Use lantern energy on the Telescope (north room) → get Observatory Lens  
2. Activate lantern, then interact with the Generator (south room) → get Celestial Seed  
3. Bring both to the Assembly Station (east room) → Celestial Key!

**Temple — Star Puzzle:**  
Activate the 4 pedestals in order: **North → West → East → South**  
(Wrong order resets all pedestals.)

</details>

---

## 🏆 All Achievements

| Icon | Name | How to Earn |
|------|------|-------------|
| 🏮 | First Light | Collect the Echo Lantern |
| 🔍 | Curious Mind | Use the lantern 20 times |
| 🎒 | Collector | Collect 10+ different items |
| 🌿 | Forest Friend | Help the Forest Guardian |
| 🔭 | Star Gazer | Unlock the Observatory |
| 🔮 | Truth Seeker | Discover the full truth |
| ⭐ | Completionist | Complete all quests |
| 🗺️ | Explorer | Discover all 4 regions |
| 💫 | Memory Keeper | Collect all 4 memory shards |
| 🌟 | The Liberator | Free ending |
| 🌙 | The Keeper | Contain ending |
| 🌸 | Secret Garden | Find the hidden garden in the forest |
| ✨ | Lantern Master | Fully upgrade the Echo Lantern |

---

## 🌐 Deploy to Netlify (Alternative)

1. Go to [netlify.com](https://netlify.com)
2. Drag the `Game/` folder onto the deploy area
3. Done — instant live URL!

---

*"May your lantern always find light in the dark between stars."*

