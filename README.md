# ♔ Chess Engine

A fully-featured chess engine built with **JavaScript** featuring an AI opponent powered by the **Minimax algorithm with Alpha-Beta Pruning**.

🔗 **[Play Live](https://aman-singh-x-dev.github.io/chess-engine/)**

---

## Features

- ✅ Complete chess rules — all pieces, castling, en passant, pawn promotion
- ✅ AI opponent with **Minimax + Alpha-Beta Pruning**
- ✅ **3 difficulty levels** — Easy (depth 2), Medium (depth 3), Hard (depth 5)
- ✅ **Piece-Square Tables** for positional evaluation
- ✅ Move ordering for faster pruning
- ✅ Play as White or Black
- ✅ Check / Checkmate / Stalemate detection
- ✅ Move history in algebraic notation
- ✅ Undo move
- ✅ Flip board
- ✅ Beautiful modern dark UI

---

## How the AI Works

### Minimax Algorithm
The AI explores all possible moves up to a set depth, assuming both sides play optimally. White maximizes the score, Black minimizes it.

### Alpha-Beta Pruning
Cuts off branches that cannot affect the final result, allowing the AI to search deeper in the same time.

### Evaluation Function
Positions are scored using:
- **Material value** — Pawn=100, Knight=320, Bishop=330, Rook=500, Queen=900
- **Piece-Square Tables** — bonuses for well-placed pieces (e.g. knights in the center, pawns pushed forward)

### Difficulty Levels
| Level  | Search Depth | Effective Nodes (with pruning) |
|--------|-------------|-------------------------------|
| Easy   | 2           | ~900                          |
| Medium | 3           | ~5,000                        |
| Hard   | 5           | ~50,000+                      |

---

## How to Run Locally

```bash
git clone https://github.com/aman-singh-x-dev/chess-engine.git
cd chess-engine
# Just open index.html in any browser — no build step needed!
open index.html
```

---

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your live link: `https://aman-singh-x-dev.github.io/chess-engine/`

---

## Tech Stack

- Vanilla JavaScript (no frameworks, no dependencies)
- HTML5 + CSS3
- Staunton SVG chess pieces (solid black and white)

### Browser Support
Works offline in any modern desktop or mobile browser (Chrome, Edge, Firefox, Safari) with zero build step or external assets required.

### Controls & Accessibility
Includes live ARIA status announcements for turns/checkmate, labeled board region, and direct controls for starting a new game, undoing moves, flipping board orientation, and switching AI search depth.

---

## Author

**Aman Singh** — MCA Student, JD College of Engineering & Management, Nagpur  
📧 amankrishnasingh344@gmail.com | [GitHub](https://github.com/aman-singh-x-dev)
