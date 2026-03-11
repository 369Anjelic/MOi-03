# 🏓 Pong Game – Gebaut mit Claude Code

Ein klassisches Pong-Spiel, entwickelt mit Claude Code CLI und deployed auf Vercel. Spielbar im Browser, mit Two-Player Unterstützung und progressivem Schwierigkeitsgrad.

## 🎮 Features

- **Two-Player Modus**: Player 1 (W/S) vs Player 2 (↑/↓)
- **Responsive Design**: Funktioniert auf Desktop, Tablet und Handy
- **Progressive Difficulty**: Ball wird schneller nach jedem Hit
- **Spin Mechanics**: Hit-Position beeinflusst Ball-Spin
- **Real-time Score**: Live Scoreboard
- **Pause/Resume**: Beliebig pausieren
- **Reset**: Spiel zurücksetzen

## 🚀 Live Demo

```
https://pong-game-DEIN-NAME.vercel.app
```

## 🛠️ Tech Stack

- **Frontend**: HTML5 Canvas, Vanilla JavaScript
- **Styling**: Pure CSS (no framework)
- **Deployment**: Vercel (Auto-Deploy bei Git Push)
- **Development**: Claude Code CLI

## 📁 Projektstruktur

```
pong-game/
├── index.html          # Einstiegspunkt (Canvas + HTML)
├── style.css          # Styling (optional, inline in index.html)
├── game.js            # Game-Logik (optional, inline in index.html)
├── package.json       # Vercel Config
├── README.md          # Diese Datei
└── .gitignore         # Git-Ignores
```

## 🚦 Quick Start

### Local Development

```bash
# 1. Repository clonen
git clone https://github.com/DEIN-USERNAME/pong-game.git
cd pong-game

# 2. Local Server starten
npx serve .
# Oder mit Python:
python3 -m http.server 8000

# 3. Browser öffnen
# http://localhost:3000 (serve)
# http://localhost:8000 (python)
```

### Mit Claude Code arbeiten

```bash
# 1. Claude Code starten
claude-code

# 2. Feature anfragen, z.B.:
# "Add AI opponent for single player mode"
# "Add mobile touch controls"
# "Make ball speed more progressive"

# 3. Claude schreibt Code, du testtest lokal

# 4. Wenn alles gut aussieht: "Approve changes"

# 5. Claude pusht zu GitHub → Vercel deployt automatisch
```

## 🎮 Spielregeln

| Aktion | Player 1 | Player 2 |
|--------|----------|----------|
| Hoch | <kbd>W</kbd> | <kbd>↑</kbd> |
| Runter | <kbd>S</kbd> | <kbd>↓</kbd> |
| Pause | <kbd>Leertaste</kbd> oder Button | |
| Reset | Button | |

**Ziel**: Halt den Ball auf deiner Seite. Wenn der Ball an dir vorbei geht, bekommt der Gegner einen Punkt.

## 🎯 How The Game Works

```
1. Ball startet in der Mitte
2. Drücke eine Taste zum Starten
3. Bewege dein Paddle um den Ball zu treffen
4. Ball bounced ab von Wänden und Paddles
5. Ball wird schneller wenn er getroffen wird
6. Wenn Ball rechts raus geht → Player 1 kriegt Punkt
7. Wenn Ball links raus geht → Player 2 kriegt Punkt
```

## 🧠 Game Logic (vereinfacht)

```javascript
// Ball Physics
- Ball hat X/Y Position und Velocity
- Jedes Frame: Position += Velocity
- Collision mit Paddle: Velocity umkehren + Speed erhöhen

// Paddle Control
- W/S Keys steuern Player 1
- Arrow Up/Down steuern Player 2
- Paddles bleiben im Canvas

// Scoring
- Wenn Ball x < 0: Player 2 kriegt Punkt
- Wenn Ball x > canvas.width: Player 1 kriegt Punkt
- Ball reset in der Mitte
```

## 🔧 Development mit Claude Code

### Verfügbare Kommandos

```bash
# Session starten
claude-code

# Beispiel-Prompts:
"Add AI opponent"
"Implement keyboard shortcuts"
"Add sound effects"
"Create mobile version"
"Add highscore system"
```

### Workflow

1. **Brainstorm** → Was soll die Feature sein?
2. **Claude Code** → Claude schreibt den Code
3. **Local Test** → Test im Browser auf localhost
4. **Review** → Schaue dir den Code an
5. **Approve** → Claude pusht zu GitHub
6. **Vercel Deploy** → Automatisch live! 🚀

## 📊 Performance

- **Bundle Size**: ~15 KB (minified)
- **Frame Rate**: 60 FPS (mit requestAnimationFrame)
- **Browser Support**: Chrome, Firefox, Safari, Edge (alle modern)

## 🚨 Known Issues

Keine bekannten Bugs! 🎉

Wenn du einen Bug findest:
1. GitHub Issues öffnen
2. Beschreib den Bug
3. Steps to reproduce
4. Claude Code kann dann den Fix schreiben!

## 🤝 Contribute

Ideen für Features? Öffne ein Issue oder schreib:

```bash
claude-code
"Add feature: X"
```

Claude Code wird die Implementation vorschlagen!

## 📝 Claude Code Integration

Dieses Projekt wurde mit Claude Code CLI entwickelt:

```bash
# Installation
npm install -g @anthropic-ai/claude-code

# Setup
export ANTHROPIC_API_KEY="sk-ant-YOUR_KEY"
claude-code init

# Development
claude-code
# Dann: "Feature requests..." eingeben
```

## 🌐 Vercel Deployment

Auto-Deploy bei jedem Git Push:

```bash
git add .
git commit -m "Add feature"
git push origin main
# → Vercel deployt in 30 Sekunden! ✨
```

## 📚 Weitere Features (TODO)

- [ ] AI Single-Player Modus
- [ ] Sound Effects (Web Audio API)
- [ ] Touch Controls (Mobile)
- [ ] Highscore Leaderboard (localStorage)
- [ ] Custom Themes
- [ ] Replay System

## 📖 Ressourcen

- [MDN Canvas API](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API)
- [Vercel Docs](https://vercel.com/docs)
- [GitHub CLI](https://cli.github.com/)
- [Claude Code Documentation](https://docs.anthropic.com/claude-code)

## 🏆 Credits

Gebaut mit **Claude Code** von Anthropic.
Inspiration: Klassisches Atari Pong (1972)

## 📄 License

MIT License – Frei verwendbar!

---

**Happy Playing! 🎮**

Fragen? Issues öffnen oder Claude Code nutzen für Features.

