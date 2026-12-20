<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
<title>SOLAR SMASH 3D: QUANTUM EDITION</title>
<style>
  * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; user-select: none; }
  html, body {
    margin: 0;
    padding: 0;
    width: 100%;
    height: 100%;
    overflow: hidden;
    background: #050814;
    color: #eef4ff;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    touch-action: none;
  }
  #canvas-wrap {
    position: fixed;
    inset: 0;
    width: 100%;
    height: 100%;
    z-index: 1;
  }
  canvas { display: block; width: 100%; height: 100%; }

  /* Top HUD */
  #top-hud {
    position: fixed;
    top: 10px;
    left: 10px;
    right: 68px;
    z-index: 20;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    align-items: center;
    justify-content: space-between;
    pointer-events: none;
  }
  .hud-group {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    align-items: center;
    pointer-events: auto;
    background: rgba(10, 16, 34, 0.75);
    backdrop-filter: blur(10px);
    border: 1px solid rgba(130, 175, 255, 0.24);
    border-radius: 12px;
    padding: 6px 8px;
  }

  #pinned-menu-btn {
    position: fixed;
    top: 10px;
    right: 10px;
    z-index: 35;
    background: linear-gradient(135deg, #2563eb, #06b6d4);
    border: 1px solid #bae6fd;
    border-radius: 12px;
    padding: 8px 12px;
    font-size: 12px;
    font-weight: 700;
    color: #ffffff;
    cursor: pointer;
    box-shadow: 0 6px 20px rgba(14, 165, 233, 0.35);
  }
  #pinned-menu-btn:active { transform: scale(0.96); }

  button, select, input[type="number"], input[type="range"] {
    font-family: inherit;
    color: #eef4ff;
  }
  .btn {
    background: rgba(28, 42, 78, 0.85);
    border: 1px solid rgba(145, 190, 255, 0.32);
    border-radius: 9px;
    padding: 6px 10px;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    transition: transform 0.12s ease, background 0.15s ease, border-color 0.15s ease;
    display: inline-flex;
    align-items: center;
    gap: 5px;
    white-space: nowrap;
  }
  .btn:hover { background: rgba(45, 68, 122, 0.95); }
  .btn:active { transform: scale(0.96); }
  .btn.active {
    background: linear-gradient(135deg, #2563eb, #06b6d4);
    border-color: #7dd3fc;
    color: #ffffff;
    box-shadow: 0 0 14px rgba(56, 189, 248, 0.45);
  }
  .btn.warn {
    background: rgba(127, 29, 29, 0.78);
    border-color: rgba(248, 113, 113, 0.5);
  }
  .btn.warn:hover { background: rgba(153, 27, 27, 0.95); }

  .hud-label {
    font-size: 11px;
    color: #9fb7e6;
    font-weight: 600;
    padding: 0 2px;
  }
  .zoom-readout {
    font-size: 11px;
    min-width: 42px;
    text-align: center;
    font-variant-numeric: tabular-nums;
    color: #bae6fd;
    font-weight: 700;
  }

  /* Collapsible Drawer */
  #drawer {
    position: fixed;
    top: 58px;
    right: 10px;
    bottom: 10px;
    width: min(350px, calc(100vw - 20px));
    z-index: 25;
    background: rgba(9, 15, 32, 0.88);
    backdrop-filter: blur(14px);
    border: 1px solid rgba(130, 175, 255, 0.28);
    border-radius: 14px;
    padding: 12px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 12px;
    box-shadow: 0 14px 36px rgba(0, 0, 0, 0.55);
    transition: transform 0.22s ease, opacity 0.2s ease;
  }
  #drawer.collapsed {
    transform: translateX(calc(100% + 24px));
    opacity: 0;
    pointer-events: none;
  }
  .section {
    border-top: 1px solid rgba(148, 185, 255, 0.15);
    padding-top: 10px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }
  .section:first-child { border-top: none; padding-top: 0; }
  .section-title {
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.06em;
    color: #7dd3fc;
    font-weight: 700;
  }
  .grid-2 { display: grid; grid-template-columns: repeat(2, 1fr); gap: 6px; }
  .grid-3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 6px; }
  .row { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
  .row label { font-size: 12px; color: #cbd9f5; flex: 1; }
  .row input[type="range"] { flex: 1.2; accent-color: #38bdf8; }
  .row .val { font-size: 11px; color: #7dd3fc; min-width: 38px; text-align: right; font-variant-numeric: tabular-nums; }

  .num-input {
    width: 64px;
    background: rgba(15, 23, 42, 0.9);
    border: 1px solid rgba(148, 185, 255, 0.35);
    border-radius: 7px;
    padding: 5px 7px;
    font-size: 12px;
    text-align: center;
  }

  #status-toast {
    position: fixed;
    left: 12px;
    bottom: 12px;
    z-index: 22;
    background: rgba(11, 19, 41, 0.82);
    border: 1px solid rgba(125, 211, 252, 0.3);
    border-radius: 10px;
    padding: 7px 11px;
    font-size: 12px;
    color: #dbeafe;
    pointer-events: none;
    max-width: min(440px, calc(100vw - 24px));
  }

  #webgl-fallback {
    position: fixed;
    inset: 0;
    z-index: 50;
    display: none;
    align-items: center;
    justify-content: center;
    background: #070b17;
    padding: 20px;
    text-align: center;
  }
  #webgl-fallback.show { display: flex; }
</style>
</head>
<body>
<div id="canvas-wrap"></div>

<button id="pinned-menu-btn" title="Mở / Gập bảng điều khiển">☰ Tab</button>

<div id="top-hud">
  <div class="hud-group">
    <button id="btn-mode-planet" class="btn active">🌍 Hành tinh</button>
    <button id="btn-mode-star" class="btn">☀️ Hệ sao</button>
    <button id="btn-mode-galaxy" class="btn">🌌 Thiên hà</button>
    <button id="btn-drag-merge" class="btn">✋ Kéo hợp thể</button>
    <button id="btn-4d" class="btn">🧊 4D</button>
  </div>

  <div class="hud-group">
    <span class="hud-label">Tốc độ:</span>
    <button class="btn speed-btn" data-speed="1">1x</button>
    <button class="btn speed-btn active" data-speed="2">2x</button>
    <button class="btn speed-btn" data-speed="4">4x</button>
    <button class="btn speed-btn" data-speed="8">8x</button>
  </div>

  <div class="hud-group">
    <button id="btn-zoom-out" class="btn" title="Thu nhỏ">−</button>
    <span id="zoom-readout" class="zoom-readout">100%</span>
    <button id="btn-zoom-in" class="btn" title="Phóng to">+</button>
    <button id="btn-zoom-reset" class="btn" title="Đặt lại góc nhìn">⟲</button>
    <button id="btn-fix" class="btn warn">🛠️ Fix lỗi</button>
  </div>
</div>

<aside id="drawer">
  <div class="section">
    <div class="section-title">Chế độ & Không gian 4D</div>
    <div class="grid-3">
      <button id="drawer-mode-planet" class="btn active">🌍 Hành tinh</button>
      <button id="drawer-mode-star" class="btn">☀️ Hệ sao</button>
      <button id="drawer-mode-galaxy" class="btn">🌌 Thiên hà</button>
    </div>
    <div class="grid-2">
      <button id="drawer-drag-merge" class="btn">✋ Kéo hợp thể: Tắt</button>
      <button id="drawer-4d" class="btn">🧊 Không gian 4D: Tắt</button>
    </div>
    <div id="panel-4d" style="display:none; flex-direction:column; gap:6px; background:rgba(20,33,66,0.55); padding:8px; border-radius:10px;">
      <div class="row">
        <label>Xoay XW</label>
        <input id="rot-xw" type="range" min="-3.14" max="3.14" step="0.02" value="0.65" />
        <span id="val-xw" class="val">0.65</span>
      </div>
      <div class="row">
        <label>Xoay YW</label>
        <input id="rot-yw" type="range" min="-3.14" max="3.14" step="0.02" value="0.45" />
        <span id="val-yw" class="val">0.45</span>
      </div>
      <div class="row">
        <label>Xoay ZW</label>
        <input id="rot-zw" type="range" min="-3.14" max="3.14" step="0.02" value="0.30" />
        <span id="val-zw" class="val">0.30</span>
      </div>
      <div class="row">
        <label>Lát cắt W</label>
        <input id="slice-w" type="range" min="-1.5" max="1.5" step="0.02" value="0.00" />
        <span id="val-w" class="val">0.00</span>
      </div>
      <div class="row">
        <label>Độ sâu chiếu</label>
        <input id="proj-d" type="range" min="1.8" max="5.0" step="0.05" value="2.80" />
        <span id="val-d" class="val">2.80</span>
      </div>
    </div>
  </div>

  <div class="section">
    <div class="section-title">Triệu hồi ngay trong chế độ hiện tại</div>
    <div class="row">
      <label>Số lượng gọi:</label>
      <button class="btn count-preset active" data-count="1">1</button>
      <button class="btn count-preset" data-count="2">2</button>
      <button class="btn count-preset" data-count="5">5</button>
      <input id="custom-count" class="num-input" type="number" min="1" max="16" value="1" />
    </div>
    <div class="grid-2">
      <button id="btn-two-suns" class="btn">☀️☀️ Gọi 2 Mặt Trời</button>
      <button id="btn-eight-planets" class="btn">🪐 8 Hành tinh</button>
      <button id="btn-neutron-pair" class="btn">💫 2 Sao Neutron</button>
      <button id="btn-black-hole" class="btn">🕳️ Hố đen</button>
      <button id="btn-sonic" class="btn">⚡ Sonic Siêu Tốc</button>
      <button id="btn-clear-spawned" class="btn">🧹 Xóa vật triệu hồi</button>
    </div>
    <div class="grid-2" id="planet-buttons"></div>
  </div>

  <div class="section">
    <div class="section-title">Phá hủy thiên hà</div>
    <div class="grid-2">
      <button id="btn-galaxy-shape" class="btn">🌀 Dạng: Xoắn ốc</button>
      <button id="btn-supernova" class="btn">💥 Siêu tân tinh lõi</button>
      <button id="btn-cluster-collapse" class="btn">☄️ Sụp đổ cụm sao</button>
      <button id="btn-galaxy-reset" class="btn">🔄 Tái tạo thiên hà</button>
    </div>
  </div>

  <div class="section">
    <div class="section-title">Vũ khí & Va chạm</div>
    <div class="grid-2">
      <button class="btn weapon-btn active" data-weapon="none">👆 Chạm / Xoay</button>
      <button class="btn weapon-btn" data-weapon="meteor">☄️ Mưa thiên thạch</button>
      <button class="btn weapon-btn" data-weapon="laser">🔦 Tia hủy diệt</button>
      <button class="btn weapon-btn" data-weapon="vortex">🌀 Hố xoáy lượng tử</button>
      <button class="btn weapon-btn" data-weapon="slime_pink">🩷 Slime Hồng</button>
      <button class="btn weapon-btn" data-weapon="slime_boom">🧨 Slime Nổ</button>
      <button class="btn weapon-btn" data-weapon="slime_rad">☢️ Slime Phóng Xạ</button>
      <button class="btn weapon-btn" data-weapon="slime_quantum">⚛️ Slime Lượng Tử</button>
    </div>
    <div style="font-size:11px; color:#9fb7e6; line-height:1.45;">
      • Ở chế độ <b>Thiên hà</b>, lõi hố đen trung tâm sẽ hút và nuốt hành tinh / vật thể đưa vào gần (nổ & tan thành mây). Bật <b>Kéo hợp thể</b> để kéo các thiên thể va chạm hoặc hợp nhất.
    </div>
  </div>
</aside>

<div id="status-toast">Chế độ: Hành tinh | Tốc độ: 2x | Sẵn sàng</div>

<div id="webgl-fallback">
  <div>
    <h2>Không khởi tạo được WebGL</h2>
    <p>Trình duyệt hoặc thiết bị hiện đang tắt hoặc giới hạn WebGL. Hãy thử nhấn nút Fix lỗi hoặc mở trên trình duyệt hỗ trợ WebGL 3D.</p>
    <button id="btn-fallback-fix" class="btn warn">🛠️ Thử khôi phục WebGL</button>
  </div>
</div>

<script type="importmap">
{
  "imports": {
    "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
    "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
  }
}
</script>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

class SoundEngine {
  constructor() {
    this.ctx = null;
    this.compressor = null;
    this.master = null;
  }
  ensure() {
    if (this.ctx) {
      if (this.ctx.state === 'suspended') this.ctx.resume().catch(() => {});
      return;
    }
    const AudioCtx = window.AudioContext || window.webkitAudioContext;
    if (!AudioCtx) return;
    this.ctx = new AudioCtx();
    this.compressor = this.ctx.createDynamicsCompressor();
    this.compressor.threshold.value = -16;
    this.compressor.knee.value = 18;
    this.compressor.ratio.value = 8;
    this.compressor.attack.value = 0.004;
    this.compressor.release.value = 0.14;

    this.master = this.ctx.createGain();
    this.master.gain.value = 0.28;

    this.compressor.connect(this.master);
    this.master.connect(this.ctx.destination);
  }
  playTone(freqStart, freqEnd, duration, type = 'sine', gainPeak = 0.25) {
    this.ensure();
    if (!this.ctx) return;
    const now = this.ctx.currentTime;
    const osc = this.ctx.createOscillator();
    const gain = this.ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(Math.max(24, freqStart), now);
    osc.frequency.exponentialRampToValueAtTime(Math.max(24, freqEnd), now + duration);

    gain.gain.setValueAtTime(0.0001, now);
    gain.gain.linearRampToValueAtTime(gainPeak, now + 0.015);
    gain.gain.exponentialRampToValueAtTime(0.0001, now + duration);

    osc.connect(gain);
    gain.connect(this.compressor);
    osc.start(now);
    osc.stop(now + duration + 0.02);
  }
  playExplosion(scale = 1) {
    this.ensure();
    if (!this.ctx) return;
    const dur = Math.min(0.9, 0.35 + scale * 0.16);
    const len = Math.floor(this.ctx.sampleRate * dur);
    const buf = this.ctx.createBuffer(1, len, this.ctx.sampleRate);
    const data = buf.getChannelData(0);
    for (let i = 0; i < len; i++) {
      data[i] = (Math.random() * 2 - 1) * Math.pow(1 - i / len, 1.8);
    }
    const src = this.ctx.createBufferSource();
    src.buffer = buf;

    const filter = this.ctx.createBiquadFilter();
    filter.type = 'lowpass';
    filter.frequency.setValueAtTime(420, this.ctx.currentTime);
    filter.frequency.exponentialRampToValueAtTime(65, this.ctx.currentTime + dur);

    const gain = this.ctx.createGain();
    gain.gain.setValueAtTime(Math.min(0.55, 0.22 * scale), this.ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + dur);

    src.connect(filter);
    filter.connect(gain);
    gain.connect(this.compressor);
    src.start();
    this.playTone(130, 34, dur * 0.8, 'triangle', 0.2);
  }
  playMerge() {
    this.playTone(220, 580, 0.26, 'sine', 0.22);
    setTimeout(() => this.playTone(330, 780, 0.22, 'triangle', 0.16), 70);
  }
  playSummon() {
    this.playTone(180, 440, 0.18, 'sine', 0.16);
  }
}

const sound = new SoundEngine();

function hash2(x, y) {
  const s = Math.sin(x * 127.1 + y * 311.7) * 43758.5453123;
  return s - Math.floor(s);
}
function smoothNoise(x, y) {
  const ix = Math.floor(x);
  const iy = Math.floor(y);
  const fx = x - ix;
  const fy = y - iy;
  const ux = fx * fx * (3 - 2 * fx);
  const uy = fy * fy * (3 - 2 * fy);
  const a = hash2(ix, iy);
  const b = hash2(ix + 1, iy);
  const c = hash2(ix, iy + 1);
  const d = hash2(ix + 1, iy + 1);
  return a + (b - a) * ux + (c - a) * uy + (a - b - c + d) * ux * uy;
}
function fbm(x, y, octaves = 4) {
  let val = 0;
  let amp = 0.5;
  let freq = 1;
  for (let i = 0; i < octaves; i++) {
    val += amp * smoothNoise(x * freq, y * freq);
    freq *= 2.02;
    amp *= 0.5;
  }
  return val;
}
function smoothstep(edge0, edge1, x) {
  const t = Math.max(0, Math.min(1, (x - edge0) / (edge1 - edge0)));
  return t * t * (3 - 2 * t);
}
function lerpColor(c1, c2, t) {
  return [
    c1[0] + (c2[0] - c1[0]) * t,
    c1[1] + (c2[1] - c1[1]) * t,
    c1[2] + (c2[2] - c1[2]) * t,
  ];
}

const PLANET_SPECS = [
  { id: 'mercury', name: 'Sao Thủy', radius: 0.72, colorA: [130, 128, 124], colorB: [176, 170, 162], atmo: null },
  { id: 'venus', name: 'Sao Kim', radius: 1.05, colorA: [212, 162, 86], colorB: [242, 206, 134], atmo: 0xf5c97b },
  { id: 'earth', name: 'Trái Đất', radius: 1.25, colorA: [16, 86, 182], colorB: [42, 156, 224], landA: [48, 138, 86], landB: [106, 168, 92], atmo: 0x38bdf8, earthLike: true },
  { id: 'mars', name: 'Sao Hỏa', radius: 0.92, colorA: [178, 72, 46], colorB: [218, 114, 74], atmo: 0xf97316 },
  { id: 'jupiter', name: 'Sao Mộc', radius: 2.1, colorA: [188, 146, 108], colorB: [228, 198, 164], band: true, atmo: 0xfde68a },
  { id: 'saturn', name: 'Sao Thổ', radius: 1.8, colorA: [204, 178, 124], colorB: [236, 216, 168], band: true, ring: true, atmo: 0xfef08a },
  { id: 'uranus', name: 'Sao Thiên Vương', radius: 1.45, colorA: [92, 204, 226], colorB: [152, 236, 248], atmo: 0x67e8f9, smoothBlue: true },
  { id: 'neptune', name: 'Sao Hải Vương', radius: 1.42, colorA: [28, 76, 196], colorB: [64, 132, 238], atmo: 0x60a5fa, smoothBlue: true },
];

const textureCache = new Map();
function getPlanetTextures(spec) {
  if (textureCache.has(spec.id)) return textureCache.get(spec.id);
  const w = 384, h = 192;
  const colorCanvas = document.createElement('canvas');
  colorCanvas.width = w;
  colorCanvas.height = h;
  const cCtx = colorCanvas.getContext('2d');
  const cImg = cCtx.createImageData(w, h);

  const bumpCanvas = document.createElement('canvas');
  bumpCanvas.width = w;
  bumpCanvas.height = h;
  const bCtx = bumpCanvas.getContext('2d');
  const bImg = bCtx.createImageData(w, h);

  for (let y = 0; y < h; y++) {
    const v = y / (h - 1);
    const lat = Math.abs(v - 0.5) * 2;
    for (let x = 0; x < w; x++) {
      const u = x / w;
      const idx = (y * w + x) * 4;
      const n1 = fbm(u * 5.0, v * 3.0, 4);
      const n2 = fbm(u * 10.0 + 13.7, v * 6.0 + 7.1, 3);

      let rgb;
      let bumpVal = 128;

      if (spec.earthLike) {
        const continent = smoothstep(0.49, 0.56, n1 + (n2 - 0.5) * 0.14);
        const oceanMix = smoothstep(0.2, 0.8, n2);
        const oceanRgb = lerpColor(spec.colorA, spec.colorB, oceanMix);
        const landMix = smoothstep(0.3, 0.8, n2);
        const landRgb = lerpColor(spec.landA, spec.landB, landMix);
        rgb = lerpColor(oceanRgb, landRgb, continent);
        const polar = smoothstep(0.84, 0.96, lat + (n2 - 0.5) * 0.08);
        rgb = lerpColor(rgb, [238, 246, 255], polar);
        bumpVal = Math.round(115 + continent * 32 + (n2 - 0.5) * 14);
      } else if (spec.smoothBlue) {
        const wave = 0.5 + 0.5 * Math.sin(v * Math.PI * 6 + (n1 - 0.5) * 1.4);
        const mixT = smoothstep(0.15, 0.85, wave * 0.65 + n1 * 0.35);
        rgb = lerpColor(spec.colorA, spec.colorB, mixT);
        bumpVal = Math.round(124 + (mixT - 0.5) * 14);
      } else if (spec.band) {
        const bandWave = 0.5 + 0.5 * Math.sin(v * Math.PI * 12 + (n1 - 0.5) * 2.2);
        const t = smoothstep(0.1, 0.9, bandWave * 0.75 + n2 * 0.25);
        rgb = lerpColor(spec.colorA, spec.colorB, t);
        bumpVal = Math.round(125 + (t - 0.5) * 12);
      } else {
        const t = smoothstep(0.22, 0.78, n1 * 0.7 + n2 * 0.3);
        rgb = lerpColor(spec.colorA, spec.colorB, t);
        bumpVal = Math.round(120 + (t - 0.5) * 22);
      }

      cImg.data[idx] = Math.max(0, Math.min(255, Math.round(rgb[0])));
      cImg.data[idx + 1] = Math.max(0, Math.min(255, Math.round(rgb[1])));
      cImg.data[idx + 2] = Math.max(0, Math.min(255, Math.round(rgb[2])));
      cImg.data[idx + 3] = 255;

      bImg.data[idx] = bumpVal;
      bImg.data[idx + 1] = bumpVal;
      bImg.data[idx + 2] = bumpVal;
      bImg.data[idx + 3] = 255;
    }
  }
  cCtx.putImageData(cImg, 0, 0);
  bCtx.putImageData(bImg, 0, 0);

  const map = new THREE.CanvasTexture(colorCanvas);
  map.colorSpace = THREE.SRGBColorSpace;
  map.wrapS = THREE.RepeatWrapping;
  map.wrapT = THREE.ClampToEdgeWrapping;

  const bumpMap = new THREE.CanvasTexture(bumpCanvas);
  bumpMap.wrapS = THREE.RepeatWrapping;
  bumpMap.wrapT = THREE.ClampToEdgeWrapping;

  const res = { map, bumpMap };
  textureCache.set(spec.id, res);
  return res;
}

const container = document.getElementById('canvas-wrap');
const fallbackEl = document.getElementById('webgl-fallback');
const toastEl = document.getElementById('status-toast');

let renderer, scene, camera, controls;
let starfield, tesseractGroup, galaxyGroup;
let activeMode = 'planet';
let speedMultiplier = 2;
let dragMergeEnabled = false;
let mode4DEnabled = false;
let activeWeapon = 'none';
let spawnCount = 1;
let galaxySpiral = true;
let shakeIntensity = 0;

