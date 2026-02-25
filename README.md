# Polpo-dash
Index.html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no" />
  <title>Tap Dash — Polpo in Fuga</title>
  <style>
    html, body { margin:0; padding:0; height:100%; overflow:hidden; background:#021024; font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif; }
    canvas { width:100vw; height:100vh; display:block; touch-action: manipulation; }
    .hint {
      position: fixed; left: 12px; right: 12px; bottom: 10px;
      color: rgba(255,255,255,0.78); font-size: 12px; line-height: 1.25;
      text-shadow: 0 2px 12px rgba(0,0,0,0.55);
      user-select:none; pointer-events:none;
    }
  </style>
</head>
<body>
<canvas id="c"></canvas>
<div class="hint">Tap per saltare • 1 km = 100 punti • +1 vita ogni 3 km • 10 km = SUPER traguardo</div>

<script>
(() => {
  "use strict";

  // ---------- Canvas ----------
  const canvas = document.getElementById("c");
  const ctx = canvas.getContext("2d", { alpha: false });

  function resize() {
    const dpr = Math.max(1, Math.min(2, window.devicePixelRatio || 1));
    canvas.width  = Math.floor(innerWidth  * dpr);
    canvas.height = Math.floor(innerHeight * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
  }
  addEventListener("resize", resize, { passive:true });
  resize();

  // ---------- Helpers ----------
  const clamp = (v,a,b)=>Math.max(a,Math.min(b,v));
  const rand = (a,b)=>a + Math.random()*(b-a);
  const lerp = (a,b,t)=>a+(b-a)*t;

  // ---------- Tunings ----------
  // "World" is 2D side scroller: floor is seabed. Tap = jump.
  const GROUND_RATIO = 0.80;

  const GRAVITY = 2350;
  const JUMP_V  = -840;

  // Distance -> km
  const KM_PX = 1500;             // 1500 px ~ 1 km (tuning)
  const POINTS_PER_KM = 100;

  // Difficulty curve: slow start, then ramps hard.
  // Goal: 10 km feels big, 13–15 is brutal.
  const SPEED_START = 250;        // slow entry
  const SPEED_SOFT_MAX = 560;     // around 7–10 km
  const SPEED_HARD_MAX = 860;     // late game

  // Spawn
  const SPAWN_START = 1.20;       // seconds
  const SPAWN_MIN   = 0.38;       // near impossible
  const GAP_START   = 360;
  const GAP_MIN     = 165;

  // Lives
  const START_LIVES = 2;
  const LIFE_EVERY_KM = 3;        // +1 life each 3 km
  const HIT_INVINC
