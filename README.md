<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Play my portfolio</title>
<style>
:root{--bg:#eef0ff;--fg:#17123a;--card:#fff;--accent:#5b47c9;color-scheme:light}
@media(prefers-color-scheme:dark){:root{--bg:#0f0b26;--fg:#f2f0ff;--card:#1f1850;--accent:#9d8cff;color-scheme:dark}}
body{margin:0;background:var(--bg);color:var(--fg);font:16px system-ui,sans-serif;padding:16px}
main{max-width:800px;margin:auto}
h1{font:700 24px 'Courier New',monospace;margin:0 0 8px}
canvas{width:100%;display:block;border-radius:12px}
.card{background:var(--card);border:2px solid var(--accent);border-radius:10px;padding:8px 16px;margin-top:10px}
.card h2{margin:4px 0;font-size:18px}
a{color:var(--accent);margin-right:14px}
.pad{display:flex;gap:8px;margin-top:10px}
button{font:700 17px system-ui;padding:12px;border:0;border-radius:8px;background:#5b47c9;color:#fff;flex:1;touch-action:none;user-select:none;-webkit-user-select:none}
#all{width:100%;margin-top:8px}
</style>
</head>
<body>
<main>
<h1 id="title"></h1>
<canvas id="c" width="800" height="360" aria-label="Side-scrolling portfolio game"></canvas>
<div class="pad">
  <button data-k="left" aria-label="Move left">◀</button>
  <button data-k="jump">▲ Jump</button>
  <button data-k="right" aria-label="Move right">▶</button>
</div>
<div id="panel" aria-live="polite"></div>
<button id="all">Skip the game and read everything</button>
</main>
<script>
// ===== EDIT YOUR DETAILS HERE =====
const NAME = "YOUR NAME";
const GH = "https://github.com/YOUR_USERNAME";
const STOPS = [
  {x:500,  title:"About",    html:"I build <b>what you build</b> and I’m learning <b>a new skill</b>."},
  {x:1150, title:"Skills",   html:"HTML, CSS, JavaScript, React, Python, Git"},
  {x:1800, title:"Projects", html:`<a href="${GH}/PROJECT_ONE" target="_blank">Project one</a><a href="${GH}/PROJECT_TWO" target="_blank">Project two</a>`},
  {x:2450, title:"Contact",  html:`<a href="mailto:YOUR_EMAIL">Email</a><a href="https://www.linkedin.com/in/YOUR_LINKEDIN" target="_blank">LinkedIn</a><a href="${GH}" target="_blank">GitHub</a>`}
];
// ==================================

const $ = id => document.getElementById(id);
const g = $("c").getContext("2d");
const WORLD = 2800, FLOOR = 310, keys = {};
const p = {x:80, y:FLOOR, vy:0};
const coins = Array.from({length:20}, (_,i) => ({x:250+i*125, y:i%3 ? FLOOR-20 : FLOOR-100, got:false}));
const card = s => `<div class="card"><h2>${s.title}</h2><p>${s.html}</p></div>`;
const hint = '<p>Walk right with the arrow keys or buttons. Jump for the green commits.</p>';
let shown = -1, showAll = false, last = 0;
$("title").textContent = NAME + "’s world";
$("panel").innerHTML = hint;

const map = {ArrowLeft:"left", KeyA:"left", ArrowRight:"right", KeyD:"right", ArrowUp:"jump", KeyW:"jump", Space:"jump"};
addEventListener("keydown", e => { if (map[e.code]) { keys[map[e.code]] = true; e.preventDefault(); } });
addEventListener("keyup", e => { if (map[e.code]) keys[map[e.code]] = false; });
addEventListener("blur", () => { for (const k in keys) keys[k] = false; });
document.querySelectorAll("[data-k]").forEach(b => {
  b.onpointerdown = () => keys[b.dataset.k] = true;
  b.onpointerup = b.onpointerleave = b.onpointercancel = () => keys[b.dataset.k] = false;
  b.oncontextmenu = e => e.preventDefault();
});
$("all").onclick = () => {
  showAll = !showAll;
  shown = -1;
  $("panel").innerHTML = showAll ? STOPS.map(card).join("") : hint;
  $("all").textContent = showAll ? "Back to the game" : "Skip the game and read everything";
};

function box(color, x, y, w, h) { g.fillStyle = color; g.fillRect(x, y, w, h); }

function frame(t) {
  const dt = Math.min((t - last) / 1000, .05); last = t;
  const dir = (keys.right ? 1 : 0) - (keys.left ? 1 : 0);
  p.x = Math.max(30, Math.min(WORLD-30, p.x + dir*260*dt));
  if (keys.jump && p.y >= FLOOR) p.vy = -560;
  p.vy += 1600*dt;
  p.y = Math.min(FLOOR, p.y + p.vy*dt);
  if (p.y === FLOOR) p.vy = 0;

  const near = STOPS.findIndex(s => Math.abs(s.x - p.x) < 90);
  if (near >= 0) STOPS[near].seen = true;
  if (!showAll && near !== shown) {
    shown = near;
    $("panel").innerHTML = near < 0 ? hint : card(STOPS[near]);
  }

  const cam = Math.max(0, Math.min(WORLD-800, p.x-300));
  box("#1b1340", 0, 0, 800, 360);
  const greens = ["#1b1f3d","#0e4429","#006d32","#26a641","#39d353"];
  for (let i = 0; i < 24; i++) {
    const x = i*90 - cam*.4, h = 80 + (i*53)%150;
    box("#2a2060", x, FLOOR-h, 72, h);
    for (let r = 0; r < (h-16)/16; r++)
      for (let k = 0; k < 4; k++) box(greens[(i*7+r*3+k*k)%5], x+7+k*16, FLOOR-h+9+r*16, 10, 10);
  }
  box("#6d5bd0", 0, FLOOR, 800, 50);

  g.font = "bold 18px 'Courier New', monospace";
  g.textAlign = "center";
  for (const s of STOPS) {
    const x = s.x - cam, color = s.seen ? "#39d353" : "#ffd166";
    box(color, x-3, FLOOR-135, 6, 135);
    box(color, x-65, FLOOR-175, 130, 42);
    g.fillStyle = "#1b1340"; g.fillText(s.title, x, FLOOR-148);
  }
  for (const c of coins) {
    if (!c.got && Math.abs(c.x-p.x) < 26 && c.y > p.y-64 && c.y < p.y+4) c.got = true;
    if (!c.got) box("#39d353", c.x-cam-8, c.y-8, 16, 16);
  }

  const x = p.x-cam-23, y = p.y-60, step = dir ? Math.floor(t/110)%2*4 : 0;
  box("#ff6b9d", x+20, y, 6, 10);
  box("#4cc9f0", x, y+8, 46, 30);
  box("#1b1340", x+10, y+18, 8, 8);
  box("#1b1340", x+30, y+18, 8, 8);
  box("#ff6b9d", x+6, y+39, 34, 13);
  box("#4cc9f0", x+8, y+52, 10, 8-step);
  box("#4cc9f0", x+28, y+52, 10, 4+step);

  const score = coins.filter(c => c.got).length;
  g.textAlign = "left"; g.fillStyle = "#fff";
  g.fillText(score === 20 ? "All commits collected!" : `Commits: ${score}/20`, 16, 28);
  requestAnimationFrame(frame);
}
requestAnimationFrame(t => { last = t; frame(t); });
</script>
</body>
</html>
