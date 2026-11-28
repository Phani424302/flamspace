# SyncSpace — Real-Time Collaborative Whiteboard

A multiplayer real-time collaborative whiteboard built with a multi-layer HTML5 Canvas engine and Socket.io. Features an infinite pan/zoom viewport, smooth Bézier freehand strokes, geometric shapes, synchronized sticky notes and freeform text labels, live cursor chat, emoji reaction bursts, attention radar pings, multi-room URL routing, and touch/pinch gestures for mobile.

**Live Demo:** [https://flamspace.onrender.com/](https://flamspace.onrender.com/)

---

## Features

### 1. Infinite Viewport & Responsive Grid
- **Infinite Pan & Zoom:** Smoothly zoom from 20% to 400% anchored at the cursor (`Ctrl + Wheel`, `+` / `-`, or pinch-to-zoom on touch devices). Pan with `Space + Drag`, Middle Mouse drag, or two-finger drag.
- **World/Screen Coordinate Mapping:** Seamless conversion between viewport coordinates and infinite world coordinates.
- **Adaptive Dot Grid:** Dynamically scales and aligns with pan and zoom offsets.

### 2. Drawing, Shapes & Notes
- **Smooth Pen & Highlighter:** Quadratic Bézier midpoint smoothing for fluid strokes.
- **Geometric Shapes:** Rectangles, Circles/Ellipses, Directional Arrows, and Lines with live drag preview.
- **Collaborative Sticky Notes & Freeform Text:** Draggable pastel sticky notes with live synced editing plus standalone text labels (`T`).
- **Eraser & Undo/Redo:** Precision element/stroke eraser and `Ctrl+Z` / `Ctrl+Y` history synced across connected clients.

### 3. Real-Time Multiplayer Sync
- **Live Cursor Chat (`/`):** Press `/` to type ephemeral messages floating above your cursor in real time.
- **Emoji Reaction Bursts:** Broadcast animated floating emoji reactions (🔥, ❤️, 🎉, 🚀, 👍) across the room.
- **Attention Radar Ping:** Double-click on the canvas to emit an expanding radar ring visible to all collaborators.
- **Presence & Custom Profiles:** Create or join rooms with a custom display name and cursor/avatar color.

### 4. Export & Multi-Room Sharing
- **High-Res PNG Export:** Exports a 2× resolution PNG snapshot of the canvas.
- **JSON Save & Load:** Export the board state as `.json` and import saved boards back into a room.
- **Shareable Room URLs:** Partitioned via URL query (`?room=<room-code>`).

---

## Tech Stack & Architecture

- **Frontend:** Multi-layer HTML5 Canvas (`gridCanvas`, `board`, `draftLayer`, `domLayer`, `cursorLayer`) + Vanilla JavaScript + CSS Glassmorphism.
- **Backend:** Node.js, Express, and Socket.io for low-latency WebSocket event broadcasting, per-room state management, and automatic inactive room cleanup.

---

## Keyboard Shortcuts

| Key | Tool / Action |
| :--- | :--- |
| `V` | Select / Pan Mode |
| `P` | Smooth Pen |
| `H` | Highlighter |
| `E` | Eraser |
| `R` | Rectangle |
| `O` | Circle / Ellipse |
| `A` | Arrow |
| `L` | Line |
| `S` | Sticky Note |
| `T` | Text Label |
| `/` | Live Cursor Chat |
| `Space + Drag` | Pan Canvas |
| `Ctrl + Wheel` / `+ -` | Zoom In / Out |
| `Ctrl + Z` / `Ctrl + Y` | Undo / Redo |
| `Del / Backspace` | Delete Selected |
| `?` | Toggle Shortcuts Modal |

---

## Run Locally

```bash
npm install
npm start
```

Open `http://localhost:3000/?room=demo` in two browser windows side-by-side to test live multiplayer sync.

---

## Deploy on Render

1. Push this repository to GitHub:
   ```bash
   git init
   git add .
   git commit -m "feat: initial SyncSpace collaborative whiteboard"
   git branch -M main
   git remote add origin https://github.com/Phani424302/syncspace.git
   git push -u origin main
   ```
2. On [Render](https://render.com), select **New +** &rarr; **Web Service** and connect the repository.
3. Configure:
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
4. Deploy to get a live HTTPS URL (e.g. `https://syncspace.onrender.com/?room=demo`).

---

## Author

- **Phani Bhushan Reddy** — [@Phani424302](https://github.com/Phani424302)
