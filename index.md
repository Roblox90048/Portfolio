---
layout: home
title: Portfolio Home
show_reading_time: false
permalink: /
---

Hi! My name is Utkarsh Raj

<!-- 1. CHRISTMAS BELL CLICKER -->
<div style="margin-top:16px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;background:#232b38;padding:8px;border-radius:8px;margin-bottom:8px;">
    <button id="play" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#e09132;color:#111;font-weight:bold;cursor:pointer;">Play</button>
    <button id="pause" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#9a7b1c;color:#111;font-weight:bold;cursor:pointer;">Pause</button>
    <button id="stop" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#991b1b;color:#fff;font-weight:bold;cursor:pointer;">Stop</button>
    <span style="padding:6px 10px;background:#181e27;border:1px solid #4b5563;border-radius:6px;font-size:13px;">Engine v1.1</span>
    <select id="lvl" style="padding:6px 10px;background:#181e27;color:#f3f4f6;border:1px solid #4b5563;border-radius:6px;font-size:13px;">
      <option value="1">Level 1: Christmas Eve</option>
      <option value="2">Level 2: North Pole Rush</option>
      <option value="3">Level 3: Santa Workshop</option>
    </select>
  </div>
  <div style="background:#232b38;padding:7px 10px;border-radius:8px;margin-bottom:8px;font-size:13px;">Game Status: <strong id="st">Not Started</strong></div>
  <div style="min-height:210px;background:#091f13;border:2px solid #c88a2b;border-radius:8px;display:flex;align-items:center;justify-content:center;padding:16px;text-align:center;">
    <div id="idle" style="color:#d1d5db;">Press <strong>Play</strong> to start Christmas Bell Clicker.</div>
    <div id="game" style="display:none;color:#fff;">
      <div style="font-weight:bold;color:#ffd700;margin-bottom:8px;">* CHRISTMAS BELL CLICKER *</div>
      <div style="margin-bottom:12px;">Gifts: <strong id="g">0</strong> | Elves: <strong id="e">0</strong></div>
      <button id="bell" type="button" style="width:96px;height:96px;border-radius:50%;border:3px solid gold;background:crimson;color:#ffd700;font-weight:bold;cursor:pointer;margin-bottom:12px;">RING</button><br>
      <button id="elf" type="button" style="padding:7px 12px;border-radius:7px;border:2px solid gold;background:#14532d;color:#fff;cursor:pointer;">+ Elf (+<span id="r">1</span>/s) - <span id="c">10</span> Gifts</button>
    </div>
  </div>
</div>

<!-- 2. FLAPPY SANTA -->
<div style="margin-top:20px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;background:#232b38;padding:8px;border-radius:8px;margin-bottom:8px;">
    <button id="f-play" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#e09132;color:#111;font-weight:bold;cursor:pointer;">Play</button>
    <button id="f-pause" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#9a7b1c;color:#111;font-weight:bold;cursor:pointer;">Pause</button>
    <button id="f-stop" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#991b1b;color:#fff;font-weight:bold;cursor:pointer;">Stop</button>
    <span style="padding:6px 10px;background:#181e27;border:1px solid #4b5563;border-radius:6px;font-size:13px;">Flappy Santa</span>
    <select id="f-lvl" style="padding:6px 10px;background:#181e27;color:#f3f4f6;border:1px solid #4b5563;border-radius:6px;font-size:13px;">
      <option value="1">Level 1: Easy</option>
      <option value="2">Level 2: Fast</option>
      <option value="3">Level 3: Blizzard</option>
    </select>
  </div>
  <div style="background:#232b38;padding:7px 10px;border-radius:8px;margin-bottom:8px;font-size:13px;">
    Game Status: <strong id="f-st">Not Started</strong> | Score: <strong id="f-sc">0</strong>
  </div>
  <div style="background:#0c192c;border:2px solid #c88a2b;border-radius:8px;overflow:hidden;text-align:center;">
    <canvas id="f-game" width="480" height="240" style="display:block;width:100%;max-width:480px;margin:0 auto;cursor:pointer;"></canvas>
  </div>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const $ = (id) => document.getElementById(id);

  // Bell Clicker
  let gifts = 0, elves = 0, cost = 10, mode = "stop";
  const mult = () => Number($("lvl").value);
  const draw = () => {
    $("g").textContent = gifts; $("e").textContent = elves; $("c").textContent = cost; $("r").textContent = mult();
    $("bell").disabled = mode !== "run";
    $("elf").disabled = mode !== "run" || gifts < cost;
  };
  $("play").onclick = () => { mode = "run"; $("st").textContent = "Running (Lv " + mult() + ")"; $("idle").style.display = "none"; $("game").style.display = "block"; draw(); };
  $("pause").onclick = () => { if (mode === "run") { mode = "pause"; $("st").textContent = "Paused"; draw(); } };
  $("stop").onclick = () => { mode = "stop"; gifts = 0; elves = 0; cost = 10; $("st").textContent = "Not Started"; $("game").style.display = "none"; $("idle").style.display = "block"; draw(); };
  $("lvl").onchange = () => { if (mode === "run") $("st").textContent = "Running (Lv " + mult() + ")"; draw(); };
  $("bell").onclick = () => { if (mode === "run") { gifts += mult(); draw(); } };
  $("elf").onclick = () => { if (mode === "run" && gifts >= cost) { gifts -= cost; elves++; cost = Math.floor(cost * 1.4); draw(); } };
  setInterval(() => { if (mode === "run") { gifts += elves * mult(); draw(); } }, 1000);
  draw();

  // Flappy Santa
  const canvas = $("f-game"), ctx = canvas.getContext("2d");
  let fMode = "stop", score = 0, sleighY = 110, vel = 0, pipes = [], frame = 0;
  const speed = () => Number($("f-lvl").value) + 1.5;
  const resetFlappy = () => { score = 0; sleighY = 110; vel = 0; pipes = []; frame = 0; $("f-sc").textContent = 0; };
  const flap = () => { if (fMode === "run") vel = -5.2; };

  canvas.onclick = flap;
  document.onkeydown = (e) => { if (e.code === "Space" && fMode === "run") { e.preventDefault(); flap(); } };
  $("f-play").onclick = () => { if (fMode === "over") resetFlappy(); fMode = "run"; $("f-st").textContent = "Running"; };
  $("f-pause").onclick = () => { if (fMode === "run") { fMode = "pause"; $("f-st").textContent = "Paused"; } };
  $("f-stop").onclick = () => { fMode = "stop"; resetFlappy(); $("f-st").textContent = "Not Started"; };

  function loop() {
    ctx.fillStyle = "#0c192c"; ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "#f8fafc"; ctx.fillRect(0, canvas.height - 12, canvas.width, 12);

    if (fMode === "run") {
      vel += 0.28; sleighY += vel; frame++;
      if (frame % 110 === 0) pipes.push({ x: canvas.width, top: Math.random() * 90 + 25, passed: false });
      for (let p of pipes) {
        p.x -= speed();
        if (!p.passed && p.x + 44 < 60) { p.passed = true; $("f-sc").textContent = ++score; }
        if ((78 > p.x && 52 < p.x + 44 && (sleighY - 12 < p.top || sleighY + 12 > p.top + 95)) || sleighY > canvas.height - 20 || sleighY < 10) {
          fMode = "over"; $("f-st").textContent = "Game Over! Press Play";
        }
      }
    }

    for (let p of pipes) {
      ctx.fillStyle = "#b91c1c"; ctx.fillRect(p.x, 0, 44, p.top); ctx.fillRect(p.x, p.top + 95, 44, canvas.height);
      ctx.fillStyle = "#f8fafc"; ctx.fillRect(p.x - 3, p.top - 10, 50, 10); ctx.fillRect(p.x - 3, p.top + 95, 50, 10);
    }

    ctx.font = "28px serif"; ctx.textAlign = "center"; ctx.fillText("🛷", 65, sleighY + 10);

    if (fMode !== "run") {
      ctx.fillStyle = "rgba(0,0,0,0.5)"; ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#ffd700"; ctx.font = "bold 17px system-ui, sans-serif";
      ctx.fillText(fMode === "over" ? "Crashed! Press Play to retry" : "Press Play, then Click or Spacebar to fly!", canvas.width / 2, 120);
    }
    requestAnimationFrame(loop);
  }
  loop();
});
</script>