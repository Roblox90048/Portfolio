---
layout: home
title: Portfolio Home
show_reading_time: false
permalink: /
---

Hi! My name is Utkarsh Raj.

<div id="eng" style="margin-top:16px;background:#1b222c;border:2px solid #c88a2b;border-radius:10px;padding:10px;color:#f3f4f6;font-family:system-ui,sans-serif;">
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

<script>
document.addEventListener("DOMContentLoaded", function () {
  let gifts = 0, elves = 0, cost = 10, mode = "stop";
  const $ = (id) => document.getElementById(id);
  const mult = () => Number($("lvl").value);

  const draw = () => {
    $("g").textContent = gifts;
    $("e").textContent = elves;
    $("c").textContent = cost;
    $("r").textContent = mult();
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
});
</script>