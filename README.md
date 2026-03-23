# 3D Pattern Puzzle Game

A browser-based 3D puzzle game built with Three.js. Match the colored tiles to the target pattern by rotating rows and columns.

## 🎮 How to Play

1. Open `index.html` in a modern browser
2. **Goal:** Match all 9 tiles to the faded "TARGET" pattern shown on the right
3. Use the control buttons to rotate:
   - Row buttons shift the row left (counter-clockwise)
   - Column buttons shift the column down (clockwise)
4. Drag with mouse to rotate the camera view
5. Click **Shuffle** to reset with a new random pattern
6. Win message appears when pattern matches!

## 🛠️ Tech Stack

- [Three.js](https://threejs.org/) - 3D graphics library (r128)
- OrbitControls - Camera rotation
- Pure vanilla JavaScript - no build step required

## 🚀 Quick Start

```bash
# Clone or download this repo
# Simply open index.html in your browser
# No npm install, no build process needed
```

Or serve with a local server for development:

```bash
npx http-server .
# Then visit http://localhost:8080
```

## 📁 Project Structure

```
threejs-puzzle-game/
├── index.html      # Complete game (HTML + CSS + JS)
├── README.md       # This file
├── LICENSE         # MIT License
└── .gitignore      # Git ignore rules
```

## 🎯 Game Features

- 3x3 grid with 9 distinct colors
- Rows rotate left (cyclic shift)
- Columns rotate down (cyclic shift)
- Random target pattern each session
- Win detection with celebration message
- Fully 3D with adjustable camera view
- Responsive design (works on desktop, limited mobile support)

## 🔮 Future Enhancements (Ideas)

- [ ] Configurable grid size (4x4, 5x5, etc.)
- [ ] Timer and move counter
- [ ] Difficulty levels (more colors, fewer color repeats)
- [ ] Sliding puzzle variant
- [ ] Sound effects
- [ ] Mobile touch controls
- [ ] Leaderboard / high scores
- [ ] Multiple puzzle themes
- [ ] Undo/redo functionality

## 🎨 Customization

You can easily modify:

- **Colors:** Edit the `colors` array in the JavaScript section (line 40)
- **Grid size:** Change `const size = 3` to 4, 5, etc. (line 29)
- **Tile appearance:** Modify `THREE.BoxGeometry` parameters (line 58)
- **Background color:** Change `scene.background` (line 36)

## 📝 License

MIT - feel free to use, modify, and distribute.

## 🙏 Credits

Built with Three.js and inspired by classic pattern-matching puzzles.

---

**Enjoy the game! Star ⭐ this repo if you like it.**
