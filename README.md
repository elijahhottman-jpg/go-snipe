# Multiplayer Fortnite-Style Game

This is a **multiplayer browser-based game** with Fortnite-style visuals and mechanics, playable via WebSocket.

## Features

* Realistic + Fortnite visuals
* Player movement (W, A, S, D)
* Weapons: SMG, LMG, Sniper, Assault Rifle
* Shooting mechanics with tracers
* Weapon switching (1-4)
* Building: walls, floors, ramps with ghost preview
* Storm circle shrinking
* Lobby system
* Skins selection
* Multiplayer via WebSocket

## Deployment on Render

### Step 1: Prepare the Project

Make sure your project folder contains:

* `Full-multiplayer-game.js`
* `package.json` with dependencies (`ws`)

Example `package.json`:

```json
{
  "name": "fortnite-multiplayer",
  "version": "1.0.0",
  "main": "Full-multiplayer-game.js",
  "dependencies": {
    "ws": "^8.13.0"
  },
  "scripts": {
    "start": "node Full-multiplayer-game.js"
  }
}
```

### Step 2: Create a Web Service on Render

1. Go to [https://render.com](https://render.com) and log in.
2. Click **New** → **Web Service**.
3. Connect your Git repository or choose **Manual Deploy** and upload your project.
4. Set **Start Command**:

```
node Full-multiplayer-game.js
```

5. Set **Environment**: Node
6. Click **Create Web Service** → **Deploy**

### Step 3: Access the Game

* After deployment, Render provides a public URL, e.g. `https://your-game.onrender.com`.
* Open this URL in your browser to play.
* Other players can join using the same URL.

### Step 4: Test Multiplayer

* Open multiple browser tabs to test multiple players.
* Lobby, building, shooting, and storm work in real time.

---

Enjoy your public multiplayer game!
