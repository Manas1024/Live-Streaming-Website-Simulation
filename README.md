# 🔴 StreamPulse — Live Stream Player Page

A pixel-perfect YouTube Live-style streaming page built with pure HTML, CSS, and JavaScript. No frameworks, no dependencies, no build step — just open the file and it works.

---

## 📸 What It Looks Like

- A full-screen dark-themed live stream layout (like YouTube Live)
- Embedded YouTube video with a **click-to-play overlay** (required by browsers to allow sound)
- YouTube-style **red live progress bar** at the bottom of the video that animates near the live edge
- Pulsing **🔴 LIVE** badge, viewer count overlay on the video
- Live chat panel on the right with auto-scrolling messages, badges (mod / sub / vip), and user input
- Stream stats cards: Live Viewers, Duration, Chat Messages, Reactions
- Active Viewer cards and a sticky nav bar with live pill and viewer count
- 5-second countdown screen before the stream loads
- Occasional buffering overlay simulation

---

## 🗂️ Project Structure

```
streampulse-live/
├── index.html       ← The entire app (single file)
└── README.md        ← You are here
```

Everything — HTML, CSS, and JavaScript — lives in a single `index.html` file. No external assets, no npm, no build tools.

---

## 🚀 How to Run

### Option 1 — Just Open the File

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/streampulse-live.git
cd streampulse-live

# Open directly in your browser
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

> ⚠️ **Important:** YouTube embeds require a proper HTTP server to work correctly (browsers block some iframe features on `file://` URLs). Use Option 2 for best results.

---

### Option 2 — Serve Locally (Recommended)

**Using Python (built-in, no install needed):**

```bash
# Python 3
python3 -m http.server 8080

# Python 2
python -m SimpleHTTPServer 8080
```

Then open: [http://localhost:8080](http://localhost:8080)

**Using Node.js:**

```bash
npx serve .
# or
npx http-server .
```

Then open the URL it prints (usually [http://localhost:3000](http://localhost:3000))

**Using VS Code:**
Install the [Live Server extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer), right-click `index.html` → **Open with Live Server**.

---

## 🌐 Deploy to GitHub Pages (Free Hosting)

1. Push this repo to GitHub:

```bash
git init
git add .
git commit -m "Initial commit — StreamPulse live page"
git remote add origin https://github.com/YOUR_USERNAME/streampulse-live.git
git push -u origin main
```

2. Go to your repo on GitHub → **Settings** → **Pages**
3. Under **Source**, select `main` branch → `/ (root)` → click **Save**
4. Your site will be live at: `https://YOUR_USERNAME.github.io/streampulse-live/`

---

## 🎬 How the Video Works

Browsers block video autoplay **with sound** unless the user has interacted with the page first. To work around this cleanly:

1. The page loads with the YouTube video **paused and muted**
2. A **"Click to Watch with Sound"** overlay is shown on top of the video
3. When the user clicks it, the overlay hides, the YouTube IFrame API calls `unMute()` + `playVideo()`, and a transparent blocker div replaces the overlay to prevent YouTube's native controls from appearing
4. A fallback `src` swap is also included for browsers where the IFrame API hasn't loaded yet

---

## 🛠️ Customisation

| What to change | Where to look |
|---|---|
| YouTube video | Change the video ID `pMaOKmqfKEE` in the `<iframe src="...">` (appears 3 times in the JS fallback too) |
| Stream title | Search for `stream-title` in the HTML |
| Streamer name / tag | Search for `streamer-name` and `streamer-tag` |
| Chat messages | Edit the `msgs` array in the `<script>` block |
| Colour scheme | Edit the CSS variables in `:root { }` at the top of the `<style>` block |
| Viewer count starting value | Change `let viewers=1300` in the script |

---

## 📦 Technologies Used

- **HTML5** — semantic structure
- **CSS3** — custom properties, grid, flexbox, animations
- **Vanilla JavaScript** — no frameworks
- **YouTube IFrame Player API** — programmatic play/mute control
- **Google Fonts** — Barlow Condensed + DM Sans

---

## 📄 License

MIT — free to use, modify, and share.
