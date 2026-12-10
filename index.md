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
      <button id="elf" type="button" style="padding:7px 12px;border:radius:7px;border:2px solid gold;background:#14532d;color:#fff;cursor:pointer;">+ Elf (+<span id="r">1</span>/s) - <span id="c">10</span> Gifts</button>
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

<!-- 3. GIFT JUMPER (2D PLATFORMER) -->
<div style="margin-top:20px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;background:#232b38;padding:8px;border-radius:8px;margin-bottom:8px;">
    <button id="p-play" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#e09132;color:#111;font-weight:bold;cursor:pointer;">Play</button>
    <button id="p-pause" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#9a7b1c;color:#111;font-weight:bold;cursor:pointer;">Pause</button>
    <button id="p-stop" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#991b1b;color:#fff;font-weight:bold;cursor:pointer;">Stop</button>
    <span style="padding:6px 10px;background:#181e27;border:1px solid #4b5563;border-radius:6px;font-size:13px;">Gift Jumper</span>
    <select id="p-lvl" style="padding:6px 10px;background:#181e27;color:#f3f4f6;border:1px solid #4b5563;border-radius:6px;font-size:13px;">
      <option value="1">Level 1: Easy Hops</option>
      <option value="2">Level 2: Wide Gaps</option>
    </select>
  </div>
  <div style="background:#232b38;padding:7px 10px;border-radius:8px;margin-bottom:8px;font-size:13px;">
    Game Status: <strong id="p-st">Not Started</strong> | Controls: <strong>A/D or Left/Right</strong> to move, <strong>W/Up/Space</strong> to jump
  </div>
  <div style="background:#0c192c;border:2px solid #c88a2b;border-radius:8px;overflow:hidden;text-align:center;">
    <canvas id="p-game" width="480" height="240" style="display:block;width:100%;max-width:480px;margin:0 auto;"></canvas>
  </div>
</div>

<!-- 4. JULY 4TH RPG -->
<div style="margin-top:20px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;background:#232b38;padding:8px;border-radius:8px;margin-bottom:8px;">
    <button id="r-play" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#e09132;color:#111;font-weight:bold;cursor:pointer;">Play</button>
    <button id="r-pause" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#9a7b1c;color:#111;font-weight:bold;cursor:pointer;">Pause</button>
    <button id="r-stop" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#991b1b;color:#fff;font-weight:bold;cursor:pointer;">Stop</button>
    <span style="padding:6px 10px;background:#181e27;border:1px solid #4b5563;border-radius:6px;font-size:13px;">July 4th RPG</span>
    <select id="r-lvl" style="padding:6px 10px;background:#181e27;color:#f3f4f6;border:1px solid #4b5563;border-radius:6px;font-size:13px;">
      <option value="1">Level 1: Town Park</option>
      <option value="2">Level 2: Evening Fireworks</option>
    </select>
  </div>
  <div style="background:#232b38;padding:7px 10px;border-radius:8px;margin-bottom:8px;font-size:13px;">
    Game Status: <strong id="r-st">Not Started</strong> | Move: <strong>WASD / Arrows</strong> | Talk: <strong>E</strong>
  </div>
  <div style="background:#0c192c;border:2px solid #c88a2b;border-radius:8px;overflow:hidden;text-align:center;">
    <canvas id="r-game" width="480" height="220" style="display:block;width:100%;max-width:480px;margin:0 auto;"></canvas>
  </div>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const $ = (id) => document.getElementById(id);
  const keys = {};

  // --- 4. JULY 4TH RPG (EDIT NPC TEXT HERE) ---
  const rc = $("r-game"), rctx = rc.getContext("2d");
  let rMode = "stop", rx = 90, ry = 130, npcTalk = "";
  const npcX = 330, npcY = 130;
  const npcLine = "Happy 4th of July! Fireworks start soon—press E again anytime to chat!";

  const resetR = () => { rx = 90; ry = 130; npcTalk = ""; };
  $("r-play").onclick = () => { rMode = "run"; $("r-st").textContent = "Running"; };
  $("r-pause").onclick = () => { if (rMode === "run") { rMode = "pause"; $("r-st").textContent = "Paused"; } };
  $("r-stop").onclick = () => { rMode = "stop"; resetR(); $("r-st").textContent = "Not Started"; };

  document.onkeydown = (e) => {
    keys[e.code] = true;
    if (e.code === "Space" && (fMode === "run" || pMode === "run")) e.preventDefault();
    if (e.code === "Space" && fMode === "run") flap();
    if (e.code === "KeyE" && rMode === "run") {
      if (Math.hypot(rx - npcX, ry - npcY) < 55) npcTalk = npcLine;
    }
  };
  document.onkeyup = (e) => { keys[e.code] = false; };

  // --- 1. BELL CLICKER ---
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

  // --- 2. FLAPPY SANTA ---
  const fc = $("f-game"), fctx = fc.getContext("2d");
  let fMode = "stop", score = 0, sleighY = 110, vel = 0, pipes = [], frame = 0;
  const speed = () => Number($("f-lvl").value) + 1.5;
  const resetF = () => { score = 0; sleighY = 110; vel = 0; pipes = []; frame = 0; $("f-sc").textContent = 0; };
  const flap = () => { if (fMode === "run") vel = -5.2; };
  fc.onclick = flap;
  $("f-play").onclick = () => { if (fMode === "over") resetF(); fMode = "run"; $("f-st").textContent = "Running"; };
  $("f-pause").onclick = () => { if (fMode === "run") { fMode = "pause"; $("f-st").textContent = "Paused"; } };
  $("f-stop").onclick = () => { fMode = "stop"; resetF(); $("f-st").textContent = "Not Started"; };

  // --- 3. GIFT JUMPER (PLATFORMER) ---
  const pc = $("p-game"), pctx = pc.getContext("2d");
  let pMode = "stop", px = 30, py = 140, pvx = 0, pvy = 0, grounded = false;
  const plats = () => $("p-lvl").value === "1"
    ? [{x:10,y:175,w:90}, {x:135,y:150,w:80}, {x:250,y:125,w:80}, {x:365,y:100,w:95}]
    : [{x:10,y:180,w:70}, {x:145,y:145,w:60}, {x:270,y:115,w:55}, {x:390,y:90,w:70}];
  const resetP = () => { px = 30; py = 140; pvx = 0; pvy = 0; grounded = false; };
  $("p-play").onclick = () => { if (pMode === "over" || pMode === "win") resetP(); pMode = "run"; $("p-st").textContent = "Running"; };
  $("p-pause").onclick = () => { if (pMode === "run") { pMode = "pause"; $("p-st").textContent = "Paused"; } };
  $("p-stop").onclick = () => { pMode = "stop"; resetP(); $("p-st").textContent = "Not Started"; };
  $("p-lvl").onchange = resetP;

  function loop() {
    // 1. Flappy Santa
    fctx.fillStyle = "#0c192c"; fctx.fillRect(0, 0, 480, 240);
    fctx.fillStyle = "#f8fafc"; fctx.fillRect(0, 228, 480, 12);
    if (fMode === "run") {
      vel += 0.28; sleighY += vel; frame++;
      if (frame % 110 === 0) pipes.push({ x: 480, top: Math.random() * 90 + 25, passed: false });
      for (let p of pipes) {
        p.x -= speed();
        if (!p.passed && p.x + 44 < 60) { p.passed = true; $("f-sc").textContent = ++score; }
        if ((78 > p.x && 52 < p.x + 44 && (sleighY - 12 < p.top || sleighY + 12 > p.top + 95)) || sleighY > 220 || sleighY < 10) {
          fMode = "over"; $("f-st").textContent = "Game Over! Press Play";
        }
      }
    }
    for (let p of pipes) {
      fctx.fillStyle = "#b91c1c"; fctx.fillRect(p.x, 0, 44, p.top); fctx.fillRect(p.x, p.top + 95, 44, 240);
      fctx.fillStyle = "#f8fafc"; fctx.fillRect(p.x - 3, p.top - 10, 50, 10); fctx.fillRect(p.x - 3, p.top + 95, 50, 10);
    }
    fctx.font = "26px serif"; fctx.textAlign = "center"; fctx.fillText("🛷", 65, sleighY + 10);
    if (fMode !== "run") {
      fctx.fillStyle = "rgba(0,0,0,0.5)"; fctx.fillRect(0, 0, 480, 240);
      fctx.fillStyle = "#ffd700"; fctx.font = "bold 16px system-ui, sans-serif";
      fctx.fillText(fMode === "over" ? "Crashed! Press Play to retry" : "Press Play, then Click or Spacebar to fly!", 240, 120);
    }

    // 2. Gift Jumper
    pctx.fillStyle = "#0c192c"; pctx.fillRect(0, 0, 480, 240);
    pctx.fillStyle = "#0284c7"; pctx.fillRect(0, 212, 480, 28);
    const list = plats();
    for (let pl of list) {
      pctx.fillStyle = "#92400e"; pctx.fillRect(pl.x, pl.y, pl.w, 12);
      pctx.fillStyle = "#f8fafc"; pctx.fillRect(pl.x, pl.y, pl.w, 4);
    }
    const last = list[list.length - 1], gx = last.x + last.w - 28, gy = last.y - 24;
    pctx.font = "22px serif"; pctx.textAlign = "left"; pctx.fillText("🎁", gx, gy + 20);
    if (pMode === "run") {
      pvx = (keys.ArrowLeft || keys.KeyA) ? -3.2 : (keys.ArrowRight || keys.KeyD) ? 3.2 : 0;
      if ((keys.ArrowUp || keys.KeyW || keys.Space) && grounded) { pvy = -7.8; grounded = false; }
      pvy += 0.35; px += pvx; py += pvy; grounded = false;
      for (let pl of list) {
        if (px + 18 > pl.x && px < pl.x + pl.w && py + 22 >= pl.y && py + 22 <= pl.y + 12 && pvy >= 0) {
          py = pl.y - 22; pvy = 0; grounded = true;
        }
      }
      if (Math.abs(px - gx) < 22 && Math.abs(py - gy) < 24) { pMode = "win"; $("p-st").textContent = "You got the gift! Press Play"; }
      else if (py > 205) { pMode = "over"; $("p-st").textContent = "Fell in the water! Press Play"; }
    }
    pctx.fillText("🎅", px, py + 20);
    if (pMode !== "run") {
      pctx.fillStyle = "rgba(0,0,0,0.5)"; pctx.fillRect(0, 0, 480, 240);
      pctx.fillStyle = "#ffd700"; pctx.font = "bold 16px system-ui, sans-serif"; pctx.textAlign = "center";
      pctx.fillText(pMode === "win" ? "You reached the present! Press Play" : pMode === "over" ? "Splash! Press Play to try again" : "Press Play to jump across the platforms!", 240, 120);
    }

    // 3. July 4th RPG
    rctx.fillStyle = $("r-lvl").value === "2" ? "#0f172a" : "#1e3a8a";
    rctx.fillRect(0, 0, 480, 220);
    rctx.fillStyle = "#15803d";
    rctx.fillRect(0, 85, 480, 135);
    rctx.font = "20px serif"; rctx.textAlign = "center";
    rctx.fillText("🎆", 120, 45); rctx.fillText("🎇", 240, 35); rctx.fillText("🎆", 360, 45); rctx.fillText("🇺🇸", 240, 105);

    if (rMode === "run") {
      const s = 2.8;
      if (keys.ArrowLeft || keys.KeyA) rx -= s;
      if (keys.ArrowRight || keys.KeyD) rx += s;
      if (keys.ArrowUp || keys.KeyW) ry -= s;
      if (keys.ArrowDown || keys.KeyS) ry += s;
      rx = Math.max(16, Math.min(464, rx));
      ry = Math.max(95, Math.min(205, ry));
    }

    rctx.font = "24px serif";
    rctx.fillText("🧑‍🚒", npcX, npcY);
    rctx.fillStyle = "#ffd700"; rctx.font = "bold 11px system-ui, sans-serif";
    rctx.fillText(Math.hypot(rx - npcX, ry - npcY) < 55 ? "[E] Talk" : "NPC", npcX, npcY - 22);

    rctx.font = "24px serif";
    rctx.fillText("🧑", rx, ry);

    if (npcTalk) {
      rctx.fillStyle = "rgba(15,23,42,0.92)"; rctx.fillRect(20, 168, 440, 42);
      rctx.strokeStyle = "#ffd700"; rctx.strokeRect(20, 168, 440, 42);
      rctx.fillStyle = "#fff"; rctx.font = "13px system-ui, sans-serif";
      rctx.fillText(npcTalk, 240, 193);
    }

    if (rMode !== "run") {
      rctx.fillStyle = "rgba(0,0,0,0.5)"; rctx.fillRect(0, 0, 480, 220);
      rctx.fillStyle = "#ffd700"; rctx.font = "bold 16px system-ui, sans-serif";
      rctx.fillText("Press Play, walk to the NPC, and press E!", 240, 115);
    }

    requestAnimationFrame(loop);
  }
  loop();
});
</script>