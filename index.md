---
layout: home
title: Portfolio Home
show_reading_time: false
permalink: /
---

Hi! My name is Utkarsh Raj

<div id="eng" style="margin-top:16px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
  <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;background:#232b38;padding:8px;border-radius:8px;margin-bottom:8px;">
    <button id="play" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#e09132;color:#111;font-weight:bold;cursor:pointer;">Play</button>
    <button id="pause" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#9a7b1c;color:#111;font-weight:bold;cursor:pointer;">Pause</button>
    <button id="stop" type="button" style="padding:6px 12px;border:none;border-radius:6px;background:#991b1b;color:#fff;font-weight:bold;cursor:pointer;">Stop</button>
    <span style="padding:6px 10px;background:#181e27;border:1px solid #4b5563;border-radius:6px;font-size:13px;">Engine v1.2</span>
    <select id="lvl" style="padding:6px 10px;background:#181e27;color:#f3f4f6;border:1px solid #4b5563;border-radius:6px;font-size:13px;">
      <option value="1">Level 1: Christmas Eve</option>
      <option value="2">Level 2: North Pole Rush</option>
      <option value="3">Level 3: Santa Workshop</option>
    </select>
  </div>

  <div style="background:#232b38;padding:7px 10px;border-radius:8px;margin-bottom:8px;font-size:13px;">
    Game Status: <strong id="st">Not Started</strong> | Score: <strong id="sc">0</strong>
  </div>

  <div style="background:#0c192c;border:2px solid #c88a2b;border-radius:8px;overflow:hidden;text-align:center;">
    <canvas id="game" width="480" height="260" style="display:block;width:100%;max-width:480px;margin:0 auto;cursor:pointer;"></canvas>
  </div>
</div>

<script>
document.addEventListener("DOMContentLoaded", function () {
  const $ = (id) => document.getElementById(id);
  const canvas = $("game"), ctx = canvas.getContext("2d");

  let mode = "stop", score = 0, sleighY = 120, velocity = 0, pipes = [], frame = 0;
  const speed = () => Number($("lvl").value) + 1.5;

  function reset() {
    score = 0; sleighY = 120; velocity = 0; pipes = []; frame = 0;
    $("sc").textContent = 0;
  }

  function flap() {
    if (mode === "run") velocity = -5.5;
  }

  // Controls: Click canvas or press Spacebar to fly
  canvas.onclick = flap;
  document.onkeydown = (e) => { if (e.code === "Space") { e.preventDefault(); flap(); } };

  $("play").onclick = () => {
    if (mode === "over") reset();
    mode = "run";
    $("st").textContent = "Running (Lv " + $("lvl").value + ")";
  };
  $("pause").onclick = () => { if (mode === "run") { mode = "pause"; $("st").textContent = "Paused"; } };
  $("stop").onclick = () => { mode = "stop"; reset(); $("st").textContent = "Not Started"; };

  function drawChimney(x, topH, gap) {
    ctx.fillStyle = "#b91c1c"; // Brick red
    ctx.fillRect(x, 0, 44, topH); // Top chimney
    ctx.fillRect(x, topH + gap, 44, canvas.height); // Bottom chimney

    ctx.fillStyle = "#f8fafc"; // Snow rims
    ctx.fillRect(x - 3, topH - 10, 50, 10);
    ctx.fillRect(x - 3, topH + gap, 50, 10);
  }

  function loop() {
    // 1. Draw night sky & snowy ground
    ctx.fillStyle = "#0c192c";
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    ctx.fillStyle = "#f8fafc";
    ctx.fillRect(0, canvas.height - 12, canvas.width, 12);

    if (mode === "run") {
      // 2. Sleigh physics
      velocity += 0.3;
      sleighY += velocity;
      frame++;

      // 3. Spawn chimneys every 110 frames
      if (frame % 110 === 0) {
        pipes.push({ x: canvas.width, top: Math.random() * 100 + 30, passed: false });
      }

      // 4. Move chimneys & check collisions
      for (let p of pipes) {
        p.x -= speed();
        if (!p.passed && p.x + 44 < 60) { p.passed = true; $("sc").textContent = ++score; }

        // Hit chimney or floor/ceiling
        if ((78 > p.x && 52 < p.x + 44 && (sleighY - 12 < p.top || sleighY + 12 > p.top + 95)) ||
            sleighY > canvas.height - 20 || sleighY < 10) {
          mode = "over";
          $("st").textContent = "Game Over! Press Play";
        }
      }
    }

    // 5. Draw chimneys & Santa's sleigh
    pipes.forEach(p => drawChimney(p.x, p.top, 95));

    ctx.font = "28px serif";
    ctx.textAlign = "center";
    ctx.fillText("🛷", 65, sleighY + 10);

    // 6. Overlay message when not playing
    if (mode !== "run") {
      ctx.fillStyle = "rgba(0,0,0,0.5)";
      ctx.fillRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "#ffd700";
      ctx.font = "bold 18px system-ui, sans-serif";
      ctx.fillText(mode === "over" ? "Crashed! Press Play to try again" : "Press Play, then Click or Spacebar to fly!", canvas.width / 2, 130);
    }

    requestAnimationFrame(loop);
  }

  loop();
});
</script>