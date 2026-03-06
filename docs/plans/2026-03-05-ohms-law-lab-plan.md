# Ohm's Law Lab Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a premium interactive Ohm's Law simulator with animated circuits and a realistic virtual DMM, as the flagship "maximum effort" simulation for the CAET Prep Course platform.

**Architecture:** Single HTML file (`simulations/ohms-law-lab.html`) built on an existing visual mockup (`simulations/ohms-law-lab-mockup.html`) that already contains the premium canvas rendering engine (3-pass glowing wires, electron particles with motion trails, heat-glow resistors, metallic battery, animated test points). The implementation adds interactive DMM, probe dragging, measurement scoring, sound effects, and phase transitions on top of this foundation.

**Tech Stack:** Vanilla HTML/CSS/JS, HTML5 Canvas API, Web Audio API, shared `sim-base.css` design system, `sim-analytics.js` SimTracker integration.

**Note on Testing:** This is a canvas-based visual simulation with no test framework. Each task's verification is done by opening the file in a browser and confirming behavior visually. "Verify" steps replace traditional test-running steps.

---

## Reference Files

| File | Purpose |
|------|---------|
| `simulations/ohms-law-lab-mockup.html` (1597 lines) | Starting point — contains HTML structure, CSS, premium canvas rendering engine, slider interactions, Ohm's Law calculations |
| `simulations/sim-base.css` (355 lines) | Shared design system — CSS custom properties (`--sim-bg`, `--sim-sky`, `--sim-green`, `--sim-amber`), component classes (`.sim-container`, `.sim-panel`, `.sim-btn`) |
| `simulations/sim-analytics.js` (136 lines) | `SimTracker` class — `constructor(simName, nodeId)`, `.recordStep({stepId, correct, points, loId, category})`, `.getScore()`, `.calculateXP()`, `.complete()` |
| `docs/plans/2026-03-05-ohms-law-lab-design.md` | Approved design document with all specifications |

## Design System Tokens (from sim-base.css)

```
--sim-bg: #020617          (deep navy background)
--sim-bg-panel: #0f172a    (panel background)
--sim-bg-elevated: #1e293b (elevated surface)
--sim-border: #334155      (border color)
--sim-text: #f8fafc        (primary text)
--sim-text-secondary: #e2e8f0
--sim-text-muted: #94a3b8
--sim-text-dim: #64748b
--sim-red: #ef4444
--sim-sky: #38bdf8         (current / primary accent)
--sim-green: #10b981       (resistance)
--sim-amber: #f59e0b       (voltage)
--sim-purple: #a78bfa      (power)
--sim-font-body: 'Inter', sans-serif
--sim-font-mono: 'Share Tech Mono', monospace
```

## Ohm's Law Reference

```
Series:   R_total = R1 + R2           | I = V / R_total
          V_R1 = I * R1               | V_R2 = I * R2
Parallel: R_total = (R1*R2)/(R1+R2)  | I_total = V / R_total
          I_R1 = V / R1              | I_R2 = V / R2
Power:    P = V * I = I^2 * R = V^2 / R
```

---

## Task 1: Production Scaffold

**Goal:** Copy the mockup to the production file, add SimTracker integration, clean up metadata, and establish the file as the real simulation.

**Files:**
- Copy: `simulations/ohms-law-lab-mockup.html` -> `simulations/ohms-law-lab.html`
- Modify: `simulations/ohms-law-lab.html` (the new copy)

**Step 1: Copy mockup to production file**

```bash
cp simulations/ohms-law-lab-mockup.html simulations/ohms-law-lab.html
```

**Step 2: Update HTML head and title**

In `simulations/ohms-law-lab.html`, change:
- `<title>` from "Ohm's Law Lab - Layout Mockup" to "Ohm's Law Lab | CAET Prep Course"
- Add `<script src="sim-analytics.js"></script>` before the closing `</body>` tag (BEFORE the inline `<script>` block)
- Add meta description: `<meta name="description" content="Interactive Ohm's Law simulator with virtual multimeter for CAET exam preparation">`

**Step 3: Add SimTracker initialization**

At the top of the `<script>` block (after existing variable declarations), add:

```javascript
// ── SimTracker ────────────────────────────────────────────
let tracker;
try {
  tracker = new SimTracker('ohms-law-lab', 'W3-Z2-N2');
} catch (e) {
  console.warn('[OhmsLawLab] SimTracker unavailable:', e);
  tracker = { recordStep() {}, getScore() { return { pct: 0, correct: 0, total: 0, points: 0 }; }, calculateXP() { return 0; }, complete() {} };
}
```

**Step 4: Add ARIA landmarks to canvas**

On the `<canvas id="mainCanvas">` element, add:
```html
<canvas id="mainCanvas" role="img" aria-label="Interactive circuit diagram showing a series circuit with voltage source and two resistors"></canvas>
```

**Step 5: Verify in browser**

Open `http://localhost:8000/ohms-law-lab.html` — should look identical to the mockup. Check browser console for no errors. Confirm SimTracker initializes (may show a warning if AceSupabase isn't loaded, which is fine).

**Step 6: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: scaffold Ohm's Law Lab from mockup with SimTracker"
```

---

## Task 2: Sound Engine

**Goal:** Add a Web Audio API sound system with synthesized effects for dial clicks, probe connections, measurement chimes, and completion fanfare. Muted by default.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Add SoundEngine class**

Insert this class at the top of the `<script>` block (after color constants, before existing functions):

```javascript
// ── Sound Engine (Web Audio API) ──────────────────────────
class SoundEngine {
  constructor() {
    this.ctx = null;
    this.muted = true; // Muted by default
  }

  _ensureCtx() {
    if (!this.ctx) {
      this.ctx = new (window.AudioContext || window.webkitAudioContext)();
    }
    return this.ctx;
  }

  _osc(freq, type, duration, volume = 0.15) {
    if (this.muted) return;
    const c = this._ensureCtx();
    const osc = c.createOscillator();
    const gain = c.createGain();
    osc.type = type;
    osc.frequency.value = freq;
    gain.gain.setValueAtTime(volume, c.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, c.currentTime + duration);
    osc.connect(gain);
    gain.connect(c.destination);
    osc.start();
    osc.stop(c.currentTime + duration);
  }

  dialClick() { this._osc(800, 'square', 0.05, 0.08); }

  probeConnect() { this._osc(1200, 'sine', 0.1, 0.1); }

  probeDisconnect() { this._osc(400, 'sine', 0.08, 0.08); }

  measureComplete() {
    if (this.muted) return;
    const c = this._ensureCtx();
    [660, 880].forEach((freq, i) => {
      setTimeout(() => this._osc(freq, 'sine', 0.2, 0.12), i * 120);
    });
  }

  allComplete() {
    if (this.muted) return;
    [523, 659, 784, 1047].forEach((freq, i) => {
      setTimeout(() => this._osc(freq, 'sine', 0.3, 0.15), i * 150);
    });
  }

  toggle() {
    this.muted = !this.muted;
    if (!this.muted) this._ensureCtx(); // Resume on first unmute
    return this.muted;
  }
}

const sound = new SoundEngine();
```

**Step 2: Wire up mute button**

Find the sound icon button in HTML (the `&#128266;` button). Give it an id:
```html
<button class="icon-btn" id="muteBtn" title="Sound">&#128266;</button>
```

Add event handler:
```javascript
document.getElementById('muteBtn').addEventListener('click', () => {
  const muted = sound.toggle();
  document.getElementById('muteBtn').innerHTML = muted ? '&#128263;' : '&#128266;';
  document.getElementById('muteBtn').title = muted ? 'Unmute' : 'Mute';
});
```

**Step 3: Verify**

Open the file, click the sound button to unmute, then confirm no console errors. The sounds will be tested when dial/probe interactions are built in later tasks.

**Step 4: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add Web Audio sound engine with synth effects"
```

---

## Task 3: Phase Transition Animation System

**Goal:** Replace the basic opacity toggle with a smooth 600ms staggered animation when transitioning between Phase 1 (Explore) and Phase 2 (Measure).

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Add CSS transition classes**

In the `<style>` block, add:

```css
/* ── Phase Transition Animations ────────────────── */
.panel-section {
  transition: opacity 0.4s ease, filter 0.4s ease;
}
.panel-section.locked {
  opacity: 0.35;
  pointer-events: none;
  filter: grayscale(0.3);
}
.panel-section.activating {
  animation: dmmActivate 0.6s ease forwards;
}
@keyframes dmmActivate {
  0%   { opacity: 0.35; transform: scale(0.98); }
  50%  { opacity: 0.8; transform: scale(1.01); }
  100% { opacity: 1; transform: scale(1); }
}
@keyframes jackPulse {
  0%, 100% { box-shadow: 0 0 0 rgba(56, 189, 248, 0); }
  50%      { box-shadow: 0 0 15px rgba(56, 189, 248, 0.6); }
}
.jack-pulsing {
  animation: jackPulse 1s ease infinite;
}
```

**Step 2: Rewrite the phase toggle handler**

Replace the existing `phaseBtn` click handler with:

```javascript
document.getElementById('phaseBtn').addEventListener('click', () => {
  phase = phase === 1 ? 2 : 1;
  const badge = document.getElementById('phaseBadge');
  const btn = document.getElementById('phaseBtn');
  const dmm = document.getElementById('dmmPanel');
  const sliders = document.getElementById('sliderPanel');
  const jacks = document.querySelectorAll('.dmm-jack');

  if (phase === 2) {
    // Phase 1 -> 2: Lock sliders, activate DMM
    badge.textContent = 'Phase 2: Measure';
    btn.innerHTML = '&larr; Back to Explore';

    // Step 1: Lock sliders (0ms)
    sliders.classList.add('locked');
    document.querySelectorAll('#sliderPanel input[type="range"]').forEach(s => s.disabled = true);

    // Step 2: Activate DMM (200ms delay)
    setTimeout(() => {
      dmm.classList.remove('locked');
      dmm.style.opacity = '';
      dmm.style.pointerEvents = '';
      dmm.classList.add('activating');
      dmm.addEventListener('animationend', () => dmm.classList.remove('activating'), { once: true });
    }, 200);

    // Step 3: Pulse jacks (400ms delay)
    setTimeout(() => {
      jacks.forEach(j => j.classList.add('jack-pulsing'));
      setTimeout(() => jacks.forEach(j => j.classList.remove('jack-pulsing')), 3000);
    }, 400);

    sound.dialClick();
  } else {
    // Phase 2 -> 1: Unlock sliders, deactivate DMM
    badge.textContent = 'Phase 1: Explore';
    btn.innerHTML = 'Start Measuring &rarr;';

    dmm.classList.add('locked');
    dmm.style.opacity = '0.35';
    dmm.style.pointerEvents = 'none';
    jacks.forEach(j => j.classList.remove('jack-pulsing'));

    setTimeout(() => {
      sliders.classList.remove('locked');
      document.querySelectorAll('#sliderPanel input[type="range"]').forEach(s => s.disabled = false);
    }, 200);

    // Reset probe connections when returning to explore
    resetProbes();
  }
});

function resetProbes() {
  // Placeholder — will be implemented in Task 6
}
```

**Step 3: Remove old inline styles**

On `dmmPanel`, change `style="opacity: 0.35; pointer-events: none;"` to `class="panel-section locked"`:
```html
<div class="panel-section locked" id="dmmPanel">
```

**Step 4: Verify**

Open the file, click "Start Measuring" — sliders should fade/lock, DMM should animate in with scale bounce, jacks should pulse blue for 3 seconds. Click "Back to Explore" — should reverse smoothly.

**Step 5: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add 600ms staggered phase transition animations"
```

---

## Task 4: DMM 7-Segment LCD Display

**Goal:** Replace the HTML-based DMM display with a canvas-rendered 7-segment LCD that shows dark inactive segments behind active lit segments, auto-ranges values, and shows the current mode.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Replace the HTML display with a canvas**

In the HTML, replace the `.dmm-display` div contents:

```html
<div class="dmm-display" style="padding: 0; border: none; background: none;">
  <canvas id="dmmDisplay" width="308" height="90"></canvas>
</div>
```

**Step 2: Add the 7-segment renderer**

Add this class in the `<script>` block:

```javascript
// ── 7-Segment LCD Renderer ────────────────────────────────
const LCD = {
  // Segment map: which segments [a,b,c,d,e,f,g] are lit for each character
  //   a
  //  f b
  //   g
  //  e c
  //   d
  CHARS: {
    '0': [1,1,1,1,1,1,0], '1': [0,1,1,0,0,0,0], '2': [1,1,0,1,1,0,1],
    '3': [1,1,1,1,0,0,1], '4': [0,1,1,0,0,1,1], '5': [1,0,1,1,0,1,1],
    '6': [1,0,1,1,1,1,1], '7': [1,1,1,0,0,0,0], '8': [1,1,1,1,1,1,1],
    '9': [1,1,1,1,0,1,1], '-': [0,0,0,0,0,0,1], ' ': [0,0,0,0,0,0,0],
    'O': [1,1,1,1,1,1,0], 'L': [0,0,0,1,1,1,0],
  },

  drawSegment(ctx, x, y, w, h, horizontal, lit, color) {
    ctx.save();
    ctx.globalAlpha = lit ? 1.0 : 0.06;
    ctx.fillStyle = lit ? color : '#1a3a4a';
    ctx.beginPath();
    if (horizontal) {
      const hw = w * 0.1;
      ctx.moveTo(x + hw, y);
      ctx.lineTo(x + w - hw, y);
      ctx.lineTo(x + w, y + h/2);
      ctx.lineTo(x + w - hw, y + h);
      ctx.lineTo(x + hw, y + h);
      ctx.lineTo(x, y + h/2);
    } else {
      const hh = h * 0.1;
      ctx.moveTo(x + w/2, y);
      ctx.lineTo(x + w, y + hh);
      ctx.lineTo(x + w, y + h - hh);
      ctx.lineTo(x + w/2, y + h);
      ctx.lineTo(x, y + h - hh);
      ctx.lineTo(x, y + hh);
    }
    ctx.closePath();
    ctx.fill();
    if (lit) {
      ctx.shadowColor = color;
      ctx.shadowBlur = 6;
      ctx.fill();
    }
    ctx.restore();
  },

  drawDigit(ctx, char, x, y, size, color) {
    const segs = this.CHARS[char] || [0,0,0,0,0,0,0];
    const sw = size * 0.6;  // segment width
    const sh = size * 0.12; // segment height
    const gap = size * 0.04;
    const vw = sh;           // vertical segment width
    const vh = (size - sh * 3 - gap * 4) / 2; // vertical segment height

    // a (top horizontal)
    this.drawSegment(ctx, x + vw + gap, y, sw, sh, true, segs[0], color);
    // b (top-right vertical)
    this.drawSegment(ctx, x + vw + gap + sw + gap, y + sh + gap, vw, vh, false, segs[1], color);
    // c (bottom-right vertical)
    this.drawSegment(ctx, x + vw + gap + sw + gap, y + sh*2 + vh + gap*3, vw, vh, false, segs[2], color);
    // d (bottom horizontal)
    this.drawSegment(ctx, x + vw + gap, y + sh*2 + vh*2 + gap*4, sw, sh, true, segs[3], color);
    // e (bottom-left vertical)
    this.drawSegment(ctx, x, y + sh*2 + vh + gap*3, vw, vh, false, segs[4], color);
    // f (top-left vertical)
    this.drawSegment(ctx, x, y + sh + gap, vw, vh, false, segs[5], color);
    // g (middle horizontal)
    this.drawSegment(ctx, x + vw + gap, y + sh + vh + gap*2, sw, sh, true, segs[6], color);
  },

  drawDot(ctx, x, y, size, color) {
    ctx.save();
    ctx.fillStyle = color;
    ctx.shadowColor = color;
    ctx.shadowBlur = 4;
    const r = size * 0.08;
    ctx.beginPath();
    ctx.arc(x + size * 0.5, y + size - size * 0.15, r, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  },

  render(ctx, text, unit, mode, w, h) {
    // Background
    ctx.fillStyle = '#050a0e';
    ctx.fillRect(0, 0, w, h);

    // Subtle LCD gradient
    const grad = ctx.createLinearGradient(0, 0, 0, h);
    grad.addColorStop(0, 'rgba(56, 189, 248, 0.03)');
    grad.addColorStop(1, 'transparent');
    ctx.fillStyle = grad;
    ctx.fillRect(0, 0, w, h);

    const color = '#38bdf8';
    const digitSize = 42;
    const startX = w - 20 - (text.replace('.','').length * (digitSize * 0.85));
    let curX = startX;

    // Draw each character
    for (const ch of text) {
      if (ch === '.') {
        this.drawDot(ctx, curX - digitSize * 0.35, 8, digitSize, color);
      } else {
        this.drawDigit(ctx, ch, curX, 8, digitSize, color);
        curX += digitSize * 0.85;
      }
    }

    // Mode label (top-left)
    ctx.font = '11px "Share Tech Mono", monospace';
    ctx.fillStyle = 'rgba(56, 189, 248, 0.5)';
    ctx.textAlign = 'left';
    ctx.fillText(mode, 8, 16);

    // Unit label (bottom-right)
    ctx.font = '13px "Share Tech Mono", monospace';
    ctx.fillStyle = 'rgba(56, 189, 248, 0.7)';
    ctx.textAlign = 'right';
    ctx.fillText(unit, w - 10, h - 8);
  }
};
```

**Step 3: Add the display update function**

```javascript
// DMM state
let dmmMode = 'off';       // 'off', 'dcv', 'acv', 'ohm', 'ma', 'cont'
let dmmReading = null;      // null = dashes, number = reading
let dmmUnit = 'Volts DC';

function updateDMMDisplay() {
  const dmmC = document.getElementById('dmmDisplay');
  const dmmCtx2 = dmmC.getContext('2d');

  let text = '- - . - -';
  let unit = '';
  let mode = '';

  if (dmmMode === 'off') {
    text = '      ';
    unit = '';
    mode = '';
  } else if (dmmReading === null) {
    text = '- - . - -';
    mode = getModeLabel(dmmMode);
    unit = getModeUnit(dmmMode);
  } else if (dmmReading === 'OL') {
    text = ' OL';
    mode = getModeLabel(dmmMode);
    unit = getModeUnit(dmmMode);
  } else {
    const formatted = formatReading(dmmReading, dmmMode);
    text = formatted.text;
    unit = formatted.unit;
    mode = getModeLabel(dmmMode);
  }

  LCD.render(dmmCtx2, text, unit, mode, dmmC.width, dmmC.height);
}

function getModeLabel(mode) {
  return { dcv: 'DC V', acv: 'AC V', ohm: 'OHM', ma: 'DC mA', cont: 'CONT', off: '' }[mode] || '';
}

function getModeUnit(mode) {
  return { dcv: 'Volts DC', acv: 'Volts AC', ohm: 'Ohms', ma: 'mA DC', cont: '', off: '' }[mode] || '';
}

function formatReading(value, mode) {
  if (mode === 'dcv' || mode === 'acv') {
    return { text: value.toFixed(1), unit: 'Volts DC' };
  } else if (mode === 'ohm') {
    if (value >= 1000) return { text: (value / 1000).toFixed(2), unit: 'kOhm' };
    return { text: value.toFixed(1), unit: 'Ohms' };
  } else if (mode === 'ma') {
    return { text: (value * 1000).toFixed(1), unit: 'mA DC' };
  }
  return { text: value.toFixed(1), unit: '' };
}
```

**Step 4: Call updateDMMDisplay() in the animation loop**

In the main `draw()` or animation function, add a call to `updateDMMDisplay()` so it refreshes each frame (or call it only when state changes, which is more efficient).

**Step 5: Verify**

Open the file — the DMM display area should now show dark 7-segment outlines with "- - . - -" in glowing cyan. No reading yet since probes aren't connected.

**Step 6: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add canvas-rendered 7-segment LCD display for DMM"
```

---

## Task 5: DMM Rotary Dial Interaction

**Goal:** Make the rotary dial interactive — clicking on position labels or the dial area selects that mode, with a 150ms snap animation and overshoot easing. The dial indicator rotates to point at the selected position.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Define dial positions**

```javascript
// ── Rotary Dial ───────────────────────────────────────────
const DIAL_POSITIONS = [
  { id: 'off',  label: 'OFF',  angle: -150 },
  { id: 'dcv',  label: 'DC V', angle: -90  },
  { id: 'acv',  label: 'AC V', angle: -30  },
  { id: 'ohm',  label: '\u03A9',   angle: 30   },
  { id: 'ma',   label: 'mA',  angle: 90   },
  { id: 'cont', label: 'Cont', angle: 150  },
];

let dialAngle = -150; // Start at OFF
let dialTargetAngle = -150;
let dialAnimating = false;
```

**Step 2: Rewrite drawDial function**

Replace the existing `drawDial()` function with one that renders:
- Dark circular background
- Position labels around the perimeter
- Active position highlighted brightly
- Center knob with metallic gradient
- Indicator line pointing at current position

```javascript
function drawDial() {
  const dc = document.getElementById('dmmDial');
  const dctx = dc.getContext('2d');
  const cx = dc.width / 2;
  const cy = dc.height / 2;
  const r = Math.min(cx, cy) - 8;

  dctx.clearRect(0, 0, dc.width, dc.height);

  // Outer ring
  dctx.save();
  dctx.beginPath();
  dctx.arc(cx, cy, r, 0, Math.PI * 2);
  dctx.strokeStyle = '#334155';
  dctx.lineWidth = 2;
  dctx.stroke();
  dctx.fillStyle = '#0a0f18';
  dctx.fill();

  // Position labels
  dctx.font = '10px "Share Tech Mono", monospace';
  dctx.textAlign = 'center';
  dctx.textBaseline = 'middle';

  DIAL_POSITIONS.forEach(pos => {
    const rad = (pos.angle - 90) * Math.PI / 180;
    const lx = cx + (r - 18) * Math.cos(rad);
    const ly = cy + (r - 18) * Math.sin(rad);

    // Detent dot
    const dotR = cx + (r - 5) * Math.cos(rad);
    const dotY = cy + (r - 5) * Math.sin(rad);
    dctx.beginPath();
    dctx.arc(dotR, dotY, 2, 0, Math.PI * 2);
    dctx.fillStyle = pos.id === dmmMode ? '#38bdf8' : '#475569';
    dctx.fill();

    // Label
    dctx.fillStyle = pos.id === dmmMode ? '#38bdf8' : '#94a3b8';
    dctx.fillText(pos.label, lx, ly);
  });

  // Center knob
  const knobGrad = dctx.createRadialGradient(cx - 4, cy - 4, 0, cx, cy, 22);
  knobGrad.addColorStop(0, '#3a4a5a');
  knobGrad.addColorStop(0.7, '#1e293b');
  knobGrad.addColorStop(1, '#0f172a');
  dctx.beginPath();
  dctx.arc(cx, cy, 22, 0, Math.PI * 2);
  dctx.fillStyle = knobGrad;
  dctx.fill();
  dctx.strokeStyle = '#475569';
  dctx.lineWidth = 1.5;
  dctx.stroke();

  // Indicator line
  const iRad = (dialAngle - 90) * Math.PI / 180;
  const ix = cx + 18 * Math.cos(iRad);
  const iy = cy + 18 * Math.sin(iRad);
  dctx.beginPath();
  dctx.moveTo(cx, cy);
  dctx.lineTo(ix, iy);
  dctx.strokeStyle = '#38bdf8';
  dctx.lineWidth = 3;
  dctx.lineCap = 'round';
  dctx.shadowColor = '#38bdf8';
  dctx.shadowBlur = 8;
  dctx.stroke();

  dctx.restore();
}
```

**Step 3: Add click handler for dial**

```javascript
document.getElementById('dmmDial').addEventListener('click', (e) => {
  if (phase !== 2) return;
  const dc = document.getElementById('dmmDial');
  const rect = dc.getBoundingClientRect();
  const x = e.clientX - rect.left - dc.width / 2;
  const y = e.clientY - rect.top - dc.height / 2;
  const clickAngle = Math.atan2(y, x) * 180 / Math.PI + 90;

  // Find closest position
  let closest = DIAL_POSITIONS[0];
  let minDist = Infinity;
  DIAL_POSITIONS.forEach(pos => {
    let diff = Math.abs(((clickAngle - pos.angle + 540) % 360) - 180);
    if (diff < minDist) { minDist = diff; closest = pos; }
  });

  setDialPosition(closest.id);
});

function setDialPosition(posId) {
  const pos = DIAL_POSITIONS.find(p => p.id === posId);
  if (!pos || pos.id === dmmMode) return;

  dmmMode = pos.id;
  dialTargetAngle = pos.angle;
  sound.dialClick();
  animateDial();
  updateDMMDisplay();
  updateMeasurement(); // Will be implemented in Task 7
}

function animateDial() {
  if (dialAnimating) return;
  dialAnimating = true;
  const startAngle = dialAngle;
  const startTime = performance.now();
  const duration = 150;

  function tick(now) {
    let t = Math.min((now - startTime) / duration, 1);
    // Overshoot easing
    t = 1 + 2.7 * Math.pow(t - 1, 3) + 1.7 * Math.pow(t - 1, 2);
    dialAngle = startAngle + (dialTargetAngle - startAngle) * t;
    drawDial();
    if (t < 1) {
      requestAnimationFrame(tick);
    } else {
      dialAngle = dialTargetAngle;
      dialAnimating = false;
      drawDial();
    }
  }
  requestAnimationFrame(tick);
}

function updateMeasurement() {
  // Placeholder — implemented in Task 7
}
```

**Step 4: Verify**

Open the file, switch to Phase 2, click around the dial — the indicator should snap to the closest position with a satisfying overshoot animation. Labels should highlight in cyan when selected.

**Step 5: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add interactive rotary dial with snap animation"
```

---

## Task 6: Probe Drag System

**Goal:** Implement draggable DMM probe leads. The user drags from a jack (COM or Red), a wire follows the cursor, and dropping on a test point connects the probe. Dropping off-target snaps the lead back with spring easing. Connected probes render a premium glow wire from jack to test point.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Define test point positions and probe state**

```javascript
// ── Test Points ───────────────────────────────────────────
// These are calculated dynamically based on canvas size and circuit layout.
// Each test point has: { id, label, x, y } (x,y in canvas coordinates)
function getTestPoints() {
  const w = canvas.width;
  const h = canvas.height;
  // Positions match the circuit rendering in the draw functions
  if (circuitType === 'series') {
    return [
      { id: 'A', label: 'A', x: w * 0.15, y: h * 0.15 },  // Before R1
      { id: 'B', label: 'B', x: w * 0.50, y: h * 0.15 },  // Between R1 and R2
      { id: 'C', label: 'C', x: w * 0.85, y: h * 0.15 },  // After R2
      { id: 'GND', label: 'GND', x: w * 0.15, y: h * 0.85 }, // Ground return
    ];
  } else {
    return [
      { id: 'A', label: 'A', x: w * 0.35, y: h * 0.38 },  // Junction before split
      { id: 'C', label: 'C', x: w * 0.55, y: h * 0.38 },  // After R1
      { id: 'D', label: 'D', x: w * 0.55, y: h * 0.58 },  // After R2
      { id: 'GND', label: 'GND', x: w * 0.15, y: h * 0.85 }, // Ground
    ];
  }
}

// Probe state
let probes = {
  black: { dragging: false, connected: null, dragX: 0, dragY: 0 }, // connected = test point id or null
  red:   { dragging: false, connected: null, dragX: 0, dragY: 0 },
};
const PROBE_HIT_RADIUS = 25; // pixels — how close cursor must be to test point
```

**Step 2: Add drag event handlers on the canvas**

The probe jacks in the HTML panel initiate the drag. The wire renders on the main canvas overlay. Use `mousedown` on the jack elements, `mousemove` on the document, `mouseup` on the document.

```javascript
// ── Probe Drag Handlers ───────────────────────────────────
function initProbeDrag() {
  const jacks = document.querySelectorAll('.dmm-jack');
  // jacks[0] = COM (black), jacks[1] = Red (VΩ), jacks[2] = Red (mA)
  // For simplicity: COM jack = black probe, either red jack = red probe

  jacks[0].addEventListener('mousedown', (e) => startDrag(e, 'black'));
  jacks[0].addEventListener('touchstart', (e) => startDrag(e, 'black'), { passive: false });
  jacks[1].addEventListener('mousedown', (e) => startDrag(e, 'red'));
  jacks[1].addEventListener('touchstart', (e) => startDrag(e, 'red'), { passive: false });
  jacks[2].addEventListener('mousedown', (e) => startDrag(e, 'red'));
  jacks[2].addEventListener('touchstart', (e) => startDrag(e, 'red'), { passive: false });

  document.addEventListener('mousemove', onDragMove);
  document.addEventListener('touchmove', onDragMove, { passive: false });
  document.addEventListener('mouseup', onDragEnd);
  document.addEventListener('touchend', onDragEnd);

  // Also allow clicking directly on test points on the canvas to connect
  canvas.addEventListener('click', onCanvasClick);
}

function startDrag(e, color) {
  if (phase !== 2 || dmmMode === 'off') return;
  e.preventDefault();
  probes[color].dragging = true;
  probes[color].connected = null;
  const pos = getEventPos(e);
  probes[color].dragX = pos.x;
  probes[color].dragY = pos.y;
}

function onDragMove(e) {
  const active = Object.entries(probes).find(([_, p]) => p.dragging);
  if (!active) return;
  e.preventDefault();
  const pos = getEventPos(e);
  active[1].dragX = pos.x;
  active[1].dragY = pos.y;
}

function onDragEnd(e) {
  const active = Object.entries(probes).find(([_, p]) => p.dragging);
  if (!active) return;
  const [color, probe] = active;

  // Check if near a test point
  const canvasRect = canvas.getBoundingClientRect();
  const cx = (probe.dragX - canvasRect.left) * (canvas.width / canvasRect.width);
  const cy = (probe.dragY - canvasRect.top) * (canvas.height / canvasRect.height);

  const testPoints = getTestPoints();
  let hit = null;
  for (const tp of testPoints) {
    const dist = Math.hypot(cx - tp.x, cy - tp.y);
    if (dist < PROBE_HIT_RADIUS * 2) { hit = tp; break; }
  }

  if (hit) {
    probe.connected = hit.id;
    sound.probeConnect();
  } else {
    probe.connected = null;
    sound.probeDisconnect();
    // Snap-back animation handled visually in draw loop
  }
  probe.dragging = false;
  updateMeasurement();
}

function onCanvasClick(e) {
  // Allow clicking test points directly to cycle probe connections
  // This is a convenience — primary interaction is drag from jacks
}

function getEventPos(e) {
  if (e.touches && e.touches.length > 0) {
    return { x: e.touches[0].clientX, y: e.touches[0].clientY };
  }
  return { x: e.clientX, y: e.clientY };
}

// Initialize when DOM is ready
initProbeDrag();
```

**Step 3: Draw probe wires on canvas**

Add a `drawProbes()` function called in the main animation loop, AFTER the circuit is drawn:

```javascript
function drawProbes() {
  if (phase !== 2) return;

  const testPoints = getTestPoints();

  Object.entries(probes).forEach(([color, probe]) => {
    const wireColor = color === 'black' ? '#666' : '#ef4444';

    if (probe.dragging) {
      // Draw wire from canvas edge (jack area) to cursor position
      const canvasRect = canvas.getBoundingClientRect();
      const cx = (probe.dragX - canvasRect.left) * (canvas.width / canvasRect.width);
      const cy = (probe.dragY - canvasRect.top) * (canvas.height / canvasRect.height);
      const startY = canvas.height; // Bottom of canvas (near jacks)
      const startX = color === 'black' ? canvas.width * 0.8 : canvas.width * 0.9;

      drawProbeWire(startX, startY, cx, cy, wireColor);

      // Highlight nearby test points
      testPoints.forEach(tp => {
        const dist = Math.hypot(cx - tp.x, cy - tp.y);
        if (dist < PROBE_HIT_RADIUS * 2) {
          ctx.save();
          ctx.beginPath();
          ctx.arc(tp.x, tp.y, 15, 0, Math.PI * 2);
          ctx.fillStyle = wireColor + '33';
          ctx.fill();
          ctx.strokeStyle = wireColor;
          ctx.lineWidth = 2;
          ctx.stroke();
          ctx.restore();
        }
      });
    } else if (probe.connected) {
      const tp = testPoints.find(t => t.id === probe.connected);
      if (tp) {
        const startY = canvas.height;
        const startX = color === 'black' ? canvas.width * 0.8 : canvas.width * 0.9;
        drawProbeWire(startX, startY, tp.x, tp.y, wireColor);

        // Draw probe tip circle at test point
        ctx.save();
        ctx.beginPath();
        ctx.arc(tp.x, tp.y, 6, 0, Math.PI * 2);
        ctx.fillStyle = wireColor;
        ctx.shadowColor = wireColor;
        ctx.shadowBlur = 10;
        ctx.fill();
        ctx.restore();
      }
    }
  });
}

function drawProbeWire(x1, y1, x2, y2, color) {
  ctx.save();
  // Glow pass
  ctx.beginPath();
  ctx.moveTo(x1, y1);
  ctx.quadraticCurveTo(x1, (y1 + y2) / 2, x2, y2);
  ctx.strokeStyle = color + '44';
  ctx.lineWidth = 8;
  ctx.stroke();
  // Body pass
  ctx.beginPath();
  ctx.moveTo(x1, y1);
  ctx.quadraticCurveTo(x1, (y1 + y2) / 2, x2, y2);
  ctx.strokeStyle = color;
  ctx.lineWidth = 3;
  ctx.stroke();
  ctx.restore();
}
```

**Step 4: Implement resetProbes()**

Replace the placeholder:

```javascript
function resetProbes() {
  probes.black = { dragging: false, connected: null, dragX: 0, dragY: 0 };
  probes.red = { dragging: false, connected: null, dragX: 0, dragY: 0 };
  dmmReading = null;
  updateDMMDisplay();
}
```

**Step 5: Call drawProbes() in the animation loop**

In the main `draw()` function, add `drawProbes()` as the last rendering call before `requestAnimationFrame`.

**Step 6: Verify**

Open the file, switch to Phase 2, set dial to DC V. Drag from the COM jack toward a test point on the canvas — a wire should follow the cursor. Nearby test points should glow. Drop on a test point — wire should stay connected. Drop off-target — wire should disappear.

**Step 7: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add draggable DMM probe system with test point targeting"
```

---

## Task 7: Measurement Readings Engine

**Goal:** Calculate and display correct DMM readings based on the current dial mode and which test points the probes are connected to.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Implement updateMeasurement()**

Replace the placeholder:

```javascript
function updateMeasurement() {
  if (phase !== 2 || dmmMode === 'off') {
    dmmReading = null;
    updateDMMDisplay();
    return;
  }

  const blackTP = probes.black.connected;
  const redTP = probes.red.connected;

  // Need both probes connected
  if (!blackTP || !redTP) {
    dmmReading = null;
    updateDMMDisplay();
    return;
  }

  // Same test point
  if (blackTP === redTP) {
    dmmReading = 0;
    updateDMMDisplay();
    return;
  }

  // Sort probe pair for consistent lookup (alphabetical)
  const pair = [blackTP, redTP].sort().join('-');
  const reading = calculateReading(pair, dmmMode);
  dmmReading = reading.value;
  dmmUnit = reading.unit;

  // Show educational toast for wrong mode
  if (reading.toast) {
    showToast(reading.toast);
  }

  updateDMMDisplay();
}

function calculateReading(pair, mode) {
  const I = calcCurrent();
  const Rt = calcTotal();

  if (circuitType === 'series') {
    return calculateSeriesReading(pair, mode, I, Rt);
  } else {
    return calculateParallelReading(pair, mode, I, Rt);
  }
}

function calculateSeriesReading(pair, mode, I, Rt) {
  // Series test points: A (before R1), B (between), C (after R2), GND (return)
  const vR1 = I * r1;
  const vR2 = I * r2;

  if (mode === 'dcv') {
    switch (pair) {
      case 'A-GND': return { value: voltage, unit: 'Volts DC' };          // Total voltage
      case 'A-B':   return { value: vR1, unit: 'Volts DC' };              // Across R1
      case 'B-C':   return { value: vR2, unit: 'Volts DC' };              // Across R2
      case 'A-C':   return { value: voltage, unit: 'Volts DC' };          // Across both (= total)
      case 'B-GND': return { value: vR2, unit: 'Volts DC' };              // R2 to ground
      case 'C-GND': return { value: 0, unit: 'Volts DC' };                // After R2 to ground
      default:       return { value: 0, unit: 'Volts DC' };
    }
  } else if (mode === 'ohm') {
    const toast = 'In practice, disconnect power before measuring resistance';
    switch (pair) {
      case 'A-B':   return { value: r1, unit: 'Ohms', toast };
      case 'B-C':   return { value: r2, unit: 'Ohms', toast };
      case 'A-C':   return { value: r1 + r2, unit: 'Ohms', toast };
      default:       return { value: 'OL', unit: 'Ohms' };
    }
  } else if (mode === 'ma') {
    // In series, current is the same everywhere
    if (pair === 'A-B' || pair === 'B-C' || pair === 'A-C') {
      return { value: I, unit: 'mA DC' };
    }
    return { value: 'OL', unit: 'mA DC' };
  } else if (mode === 'acv') {
    return { value: 0, unit: 'Volts AC', toast: 'This is a DC circuit — no AC voltage present' };
  } else if (mode === 'cont') {
    // Continuity — just beep if resistance is low
    return { value: 'OL', unit: '' };
  }

  return { value: null, unit: '' };
}

function calculateParallelReading(pair, mode, Itotal, Rt) {
  // Parallel test points: A (before split), C (after R1), D (after R2), GND (return)
  const IR1 = voltage / r1;
  const IR2 = voltage / r2;

  if (mode === 'dcv') {
    switch (pair) {
      case 'A-GND': return { value: voltage, unit: 'Volts DC' };
      case 'A-C':   return { value: voltage, unit: 'Volts DC' };   // Across R1 (parallel = full V)
      case 'A-D':   return { value: voltage, unit: 'Volts DC' };   // Across R2
      case 'C-D':   return { value: 0, unit: 'Volts DC' };         // Both at same potential
      case 'C-GND': return { value: 0, unit: 'Volts DC' };
      case 'D-GND': return { value: 0, unit: 'Volts DC' };
      default:       return { value: 0, unit: 'Volts DC' };
    }
  } else if (mode === 'ohm') {
    const toast = 'In practice, disconnect power before measuring resistance';
    switch (pair) {
      case 'A-C':   return { value: r1, unit: 'Ohms', toast };
      case 'A-D':   return { value: r2, unit: 'Ohms', toast };
      default:       return { value: 'OL', unit: 'Ohms' };
    }
  } else if (mode === 'ma') {
    switch (pair) {
      case 'A-C':   return { value: IR1, unit: 'mA DC' };     // Through R1 branch
      case 'A-D':   return { value: IR2, unit: 'mA DC' };     // Through R2 branch
      default:       return { value: 'OL', unit: 'mA DC' };
    }
  } else if (mode === 'acv') {
    return { value: 0, unit: 'Volts AC', toast: 'This is a DC circuit — no AC voltage present' };
  }

  return { value: null, unit: '' };
}
```

**Step 2: Add toast notification system**

```javascript
let toastTimeout;
function showToast(message) {
  clearTimeout(toastTimeout);
  const fb = document.querySelector('.feedback-bar .fb-text');
  const icon = document.querySelector('.feedback-bar .fb-icon');
  fb.textContent = message;
  icon.innerHTML = '&#9888;'; // Warning icon
  document.querySelector('.feedback-bar').style.borderColor = 'var(--sim-amber)';
  document.querySelector('.feedback-bar').style.background = 'rgba(245, 158, 11, 0.06)';

  toastTimeout = setTimeout(() => {
    fb.textContent = 'Drag probes from the DMM jacks to test points on the circuit.';
    icon.innerHTML = '&#9889;';
    document.querySelector('.feedback-bar').style.borderColor = '';
    document.querySelector('.feedback-bar').style.background = '';
  }, 4000);
}
```

**Step 3: Verify**

Phase 2, set dial to DC V, connect black probe to GND and red to A — should read the full voltage (e.g., "28.0 Volts DC"). Switch dial to Ohm, probes on A-B — should read R1 value and show a warning toast.

**Step 4: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add measurement readings engine with educational toasts"
```

---

## Task 8: Measurement Checklist + Scoring

**Goal:** Add a scored measurement checklist in Phase 2. Students complete specific measurements to earn XP. Track first-try bonuses and integrate with SimTracker.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Add checklist HTML**

After the phase button div, add a checklist container (hidden in Phase 1):

```html
<div class="panel-section" id="checklistPanel" style="display: none;">
  <div class="panel-label">Measurement Checklist</div>
  <div id="checklistItems" aria-live="polite"></div>
  <div id="checklistScore" class="checklist-score" style="display: none;"></div>
</div>
```

**Step 2: Add checklist CSS**

```css
.checklist-item {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 8px 12px;
  border-radius: var(--sim-radius-xs);
  margin-bottom: 4px;
  font-family: var(--sim-font-mono);
  font-size: 0.8rem;
  color: var(--sim-text-muted);
  transition: all 0.3s;
}
.checklist-item.completed {
  color: var(--sim-green);
  background: rgba(16, 185, 129, 0.06);
}
.checklist-item .check {
  width: 18px;
  height: 18px;
  border: 2px solid var(--sim-border);
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.7rem;
  flex-shrink: 0;
  transition: all 0.3s;
}
.checklist-item.completed .check {
  border-color: var(--sim-green);
  background: rgba(16, 185, 129, 0.15);
  color: var(--sim-green);
}
```

**Step 3: Define checklist tasks**

```javascript
const CHECKLIST = {
  series: [
    { id: 'sv_total', label: 'Measure total voltage',       mode: 'dcv', pair: 'A-GND', xp: 20 },
    { id: 'sv_r1',    label: 'Measure voltage across R1',   mode: 'dcv', pair: 'A-B',   xp: 20 },
    { id: 'sv_r2',    label: 'Measure voltage across R2',   mode: 'dcv', pair: 'B-C',   xp: 20 },
    { id: 'si_total', label: 'Measure total current',       mode: 'ma',  pair: 'A-B',   xp: 20 },
    { id: 'sr_r1',    label: 'Measure R1 resistance',       mode: 'ohm', pair: 'A-B',   xp: 20 },
  ],
  parallel: [
    { id: 'pv_total', label: 'Measure total voltage',       mode: 'dcv', pair: 'A-GND', xp: 20 },
    { id: 'pv_r1',    label: 'Measure voltage across R1',   mode: 'dcv', pair: 'A-C',   xp: 20 },
    { id: 'pv_r2',    label: 'Measure voltage across R2',   mode: 'dcv', pair: 'A-D',   xp: 20 },
    { id: 'pi_r1',    label: 'Measure R1 branch current',   mode: 'ma',  pair: 'A-C',   xp: 20 },
    { id: 'pi_r2',    label: 'Measure R2 branch current',   mode: 'ma',  pair: 'A-D',   xp: 20 },
    { id: 'pr_r1',    label: 'Measure R1 resistance',       mode: 'ohm', pair: 'A-C',   xp: 20 },
  ],
};

let completedMeasurements = new Set();
let measurementAttempts = {}; // { taskId: numberOfWrongAttempts }
let totalXP = 0;
```

**Step 4: Build and render the checklist**

```javascript
function renderChecklist() {
  const container = document.getElementById('checklistItems');
  const tasks = CHECKLIST[circuitType];
  container.innerHTML = tasks.map(task => `
    <div class="checklist-item ${completedMeasurements.has(task.id) ? 'completed' : ''}" data-task="${task.id}">
      <div class="check">${completedMeasurements.has(task.id) ? '&#10003;' : ''}</div>
      <span>${task.label}</span>
    </div>
  `).join('');
}

function checkMeasurement() {
  if (phase !== 2) return;

  const blackTP = probes.black.connected;
  const redTP = probes.red.connected;
  if (!blackTP || !redTP) return;

  const pair = [blackTP, redTP].sort().join('-');
  const tasks = CHECKLIST[circuitType];

  for (const task of tasks) {
    if (completedMeasurements.has(task.id)) continue;
    if (task.mode === dmmMode && task.pair === pair) {
      // Correct measurement!
      completedMeasurements.add(task.id);
      const isFirstTry = !(measurementAttempts[task.id]);
      const xp = task.xp + (isFirstTry ? 5 : 0);
      totalXP += xp;

      tracker.recordStep({
        stepId: task.id,
        correct: true,
        points: xp,
        loId: 'LO-3.2',
        category: 'Ohms Law'
      });

      sound.measureComplete();
      renderChecklist();

      showToast(`&#10003; ${task.label} — +${xp} XP${isFirstTry ? ' (first try!)' : ''}`);

      // Check if all done
      if (completedMeasurements.size === tasks.length) {
        setTimeout(() => showCompletion(), 1000);
      }
      return;
    }
  }

  // Wrong measurement attempt — track for first-try bonus
  const activeTasks = tasks.filter(t => !completedMeasurements.has(t.id));
  activeTasks.forEach(t => {
    measurementAttempts[t.id] = (measurementAttempts[t.id] || 0) + 1;
  });
}
```

**Step 5: Show/hide checklist on phase transition**

In the phase toggle handler, show the checklist panel when entering Phase 2 and hide when returning to Phase 1:

```javascript
// Add to Phase 2 entry:
document.getElementById('checklistPanel').style.display = '';
renderChecklist();

// Add to Phase 1 return:
document.getElementById('checklistPanel').style.display = 'none';
```

**Step 6: Call checkMeasurement() when probes connect**

In the `onDragEnd` handler, after `updateMeasurement()`, add:

```javascript
checkMeasurement();
```

**Step 7: Verify**

Phase 2, set DC V, connect probes to A and GND — checklist item "Measure total voltage" should complete with green checkmark and XP toast.

**Step 8: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add scored measurement checklist with XP tracking"
```

---

## Task 9: Completion Screen

**Goal:** Show a score breakdown overlay when all measurements are completed. Offer buttons to try the other circuit or return to explore mode.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Add completion overlay HTML**

Add at the end of `.lab-container`, before `</div>`:

```html
<div class="completion-overlay" id="completionOverlay" style="display: none;">
  <div class="completion-card">
    <h2 class="completion-title">&#127942; Circuit Mastered!</h2>
    <div class="completion-circuit" id="completionCircuit"></div>
    <div class="completion-breakdown" id="completionBreakdown"></div>
    <div class="completion-total" id="completionTotal"></div>
    <div class="completion-actions">
      <button class="sim-btn" id="tryOtherBtn">Try Other Circuit</button>
      <button class="sim-btn primary" id="exploreAgainBtn">Explore Again</button>
    </div>
  </div>
</div>
```

**Step 2: Add completion CSS**

```css
.completion-overlay {
  position: fixed;
  inset: 0;
  background: rgba(2, 6, 23, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 100;
  backdrop-filter: blur(4px);
}
.completion-card {
  background: var(--sim-bg-panel);
  border: 2px solid var(--sim-green);
  border-radius: var(--sim-radius);
  padding: 32px 40px;
  max-width: 500px;
  width: 90%;
  text-align: center;
  box-shadow: 0 0 40px rgba(16, 185, 129, 0.2);
}
.completion-title {
  font-family: var(--sim-font-body);
  font-size: 1.5rem;
  font-weight: 800;
  color: var(--sim-green);
  margin: 0 0 8px 0;
}
.completion-circuit {
  font-family: var(--sim-font-mono);
  font-size: 0.8rem;
  color: var(--sim-text-dim);
  margin-bottom: 20px;
  text-transform: uppercase;
  letter-spacing: 1px;
}
.completion-breakdown {
  text-align: left;
  margin-bottom: 20px;
}
.completion-breakdown .cb-row {
  display: flex;
  justify-content: space-between;
  padding: 6px 0;
  font-family: var(--sim-font-mono);
  font-size: 0.85rem;
  color: var(--sim-text-secondary);
  border-bottom: 1px solid rgba(51, 65, 85, 0.3);
}
.completion-breakdown .cb-row .cb-xp {
  color: var(--sim-green);
  font-weight: 700;
}
.completion-total {
  font-family: var(--sim-font-mono);
  font-size: 1.8rem;
  color: var(--sim-green);
  text-shadow: 0 0 15px rgba(16, 185, 129, 0.5);
  margin: 16px 0;
}
.completion-actions {
  display: flex;
  gap: 12px;
  justify-content: center;
  margin-top: 20px;
}
```

**Step 3: Implement showCompletion()**

```javascript
function showCompletion() {
  const tasks = CHECKLIST[circuitType];
  const completionBonus = 25;
  const finalXP = totalXP + completionBonus;

  // Fire SimTracker
  tracker.complete();
  sound.allComplete();

  // Build breakdown
  const overlay = document.getElementById('completionOverlay');
  document.getElementById('completionCircuit').textContent =
    circuitType.toUpperCase() + ' CIRCUIT COMPLETE';

  const breakdown = document.getElementById('completionBreakdown');
  breakdown.innerHTML = tasks.map(task => {
    const firstTry = !(measurementAttempts[task.id]);
    const xp = task.xp + (firstTry ? 5 : 0);
    return `<div class="cb-row">
      <span>&#10003; ${task.label}</span>
      <span class="cb-xp">+${xp} XP${firstTry ? ' &#9733;' : ''}</span>
    </div>`;
  }).join('') + `<div class="cb-row">
    <span>&#127942; Completion Bonus</span>
    <span class="cb-xp">+${completionBonus} XP</span>
  </div>`;

  document.getElementById('completionTotal').textContent = finalXP + ' XP EARNED';
  overlay.style.display = 'flex';
}

// Button handlers
document.getElementById('tryOtherBtn').addEventListener('click', () => {
  document.getElementById('completionOverlay').style.display = 'none';
  const otherType = circuitType === 'series' ? 'parallel' : 'series';
  switchCircuit(otherType);
  resetPhase2();
});

document.getElementById('exploreAgainBtn').addEventListener('click', () => {
  document.getElementById('completionOverlay').style.display = 'none';
  // Return to Phase 1
  document.getElementById('phaseBtn').click();
});

function resetPhase2() {
  completedMeasurements = new Set();
  measurementAttempts = {};
  totalXP = 0;
  resetProbes();
  dmmMode = 'off';
  dialAngle = -150;
  dialTargetAngle = -150;
  drawDial();
  renderChecklist();
}
```

**Step 4: Verify**

Complete all measurements in Phase 2 — after the last one, a completion overlay should appear showing each measurement with XP earned, completion bonus, and total. "Try Other Circuit" should switch to the other circuit type. "Explore Again" should return to Phase 1.

**Step 5: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add completion screen with score breakdown and XP summary"
```

---

## Task 10: Accessibility, Edge Cases & Final Polish

**Goal:** Add comprehensive ARIA attributes, keyboard navigation for the DMM dial, handle edge cases (0V, extreme values), add exploration prompt timer, and verify responsive layout.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Add ARIA attributes throughout**

```html
<!-- On canvas -->
<canvas id="mainCanvas" role="img" aria-label="Interactive circuit diagram"></canvas>

<!-- On sliders -->
<input type="range" id="voltageSlider" ... aria-label="Voltage source" aria-valuetext="28.0 volts">
<input type="range" id="r1Slider" ... aria-label="Resistor R1" aria-valuetext="100 ohms">
<input type="range" id="r2Slider" ... aria-label="Resistor R2" aria-valuetext="200 ohms">

<!-- On circuit toggle buttons -->
<button class="active" id="btnSeries" role="tab" aria-selected="true">Series</button>
<button id="btnParallel" role="tab" aria-selected="false">Parallel</button>

<!-- On DMM dial canvas -->
<canvas class="dmm-dial-canvas" id="dmmDial" role="slider" aria-label="DMM rotary dial"
  aria-valuemin="0" aria-valuemax="5" aria-valuenow="0" aria-valuetext="OFF"
  tabindex="0"></canvas>

<!-- On checklist -->
<div id="checklistItems" aria-live="polite" role="list"></div>
```

**Step 2: Add keyboard navigation for dial**

```javascript
document.getElementById('dmmDial').addEventListener('keydown', (e) => {
  if (phase !== 2) return;
  const posIndex = DIAL_POSITIONS.findIndex(p => p.id === dmmMode);
  let newIndex;

  if (e.key === 'ArrowRight' || e.key === 'ArrowDown') {
    newIndex = Math.min(posIndex + 1, DIAL_POSITIONS.length - 1);
  } else if (e.key === 'ArrowLeft' || e.key === 'ArrowUp') {
    newIndex = Math.max(posIndex - 1, 0);
  } else {
    return;
  }

  e.preventDefault();
  setDialPosition(DIAL_POSITIONS[newIndex].id);

  // Update ARIA
  const dial = document.getElementById('dmmDial');
  dial.setAttribute('aria-valuenow', newIndex);
  dial.setAttribute('aria-valuetext', DIAL_POSITIONS[newIndex].label);
});
```

**Step 3: Update aria-valuetext on sliders when values change**

In each slider input handler, add:
```javascript
e.target.setAttribute('aria-valuetext', voltage.toFixed(1) + ' volts');
// (similar for r1 and r2 with 'ohms')
```

**Step 4: Handle 0V edge case**

In the electron speed calculation (in `initElectrons` or wherever electron speed is set), clamp to 0 when voltage is 0:
```javascript
const speed = voltage === 0 ? 0 : (calcCurrent() / 0.5) * 2; // Scale factor
```

Ensure resistors show no heat glow when voltage is 0 (power = 0 → green/cold).

**Step 5: Add exploration prompt timer**

```javascript
let explorationTimer;
function startExplorationPrompt() {
  clearTimeout(explorationTimer);
  explorationTimer = setTimeout(() => {
    if (phase === 1) {
      const prompts = [
        'Try changing R1 and watch how current changes',
        'Switch to parallel and compare the total resistance',
        'Lower the voltage and watch the electron flow slow down',
        'Increase R2 — notice how the heat glow changes',
      ];
      const fb = document.querySelector('.feedback-bar .fb-text');
      fb.textContent = prompts[Math.floor(Math.random() * prompts.length)];
    }
  }, 30000); // 30 seconds
}

// Reset timer on any slider interaction
['voltageSlider', 'r1Slider', 'r2Slider'].forEach(id => {
  document.getElementById(id).addEventListener('input', startExplorationPrompt);
});
startExplorationPrompt();
```

**Step 6: Add canvas aria-label updates**

```javascript
function updateCanvasAriaLabel() {
  const I = calcCurrent();
  const R = calcTotal();
  const desc = `${circuitType} circuit with ${voltage.toFixed(1)} volt source, ` +
    `R1 ${r1} ohms, R2 ${r2} ohms. ` +
    `Total resistance ${R.toFixed(1)} ohms, current ${(I*1000).toFixed(1)} milliamps.`;
  canvas.setAttribute('aria-label', desc);
}
// Call in updateReadouts()
```

**Step 7: Verify**

- Tab to the DMM dial → use arrow keys to change positions
- Set voltage slider to minimum (1V) → electrons should barely move, resistors cold green
- Wait 30 seconds without touching sliders → should see an exploration prompt
- Screen reader test: all interactive elements should have meaningful labels

**Step 8: Commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "feat: add accessibility, edge cases, and exploration prompts"
```

---

## Task 11: Final Integration Test & Cleanup

**Goal:** End-to-end verification of the complete simulation. Clean up any debug code, verify all features work together, ensure the file is production-ready.

**Files:**
- Modify: `simulations/ohms-law-lab.html`

**Step 1: Full walkthrough verification**

Open `http://localhost:8000/ohms-law-lab.html` and verify:

1. **Phase 1 Series:** Sliders work, electrons flow, heat glow responds, Ohm's Law panel updates, formula bar accurate
2. **Phase 1 Parallel:** Toggle works with smooth 400ms transition, parallel circuit renders correctly, calculations correct
3. **Phase 2 Transition:** "Start Measuring" triggers staggered animation, sliders lock, DMM activates, jacks pulse
4. **DMM Dial:** All 6 positions clickable with snap animation, labels highlight
5. **Probe Drag:** Both probes draggable from jacks, test points glow on hover, snap-back on miss, connection persists
6. **Readings:** DC V shows correct voltages, Ohm shows resistances, mA shows currents, wrong mode shows OL/dashes
7. **Checklist:** Items complete with checkmarks, XP toasts appear, first-try bonus tracked
8. **Completion:** All items done → overlay with breakdown, "Try Other Circuit" and "Explore Again" work
9. **Sound:** Unmute → dial clicks, probe sounds, measurement chimes, completion fanfare
10. **Accessibility:** Keyboard dial navigation, ARIA labels, exploration prompts

**Step 2: Clean up**

- Remove any `console.log` debug statements
- Remove the mockup file reference from the title (should say "Ohm's Law Lab | CAET Prep Course")
- Ensure all CSS uses design system tokens (no hardcoded colors)
- Verify no dangling event listeners or memory leaks in animation loop

**Step 3: Final commit**

```bash
git add simulations/ohms-law-lab.html
git commit -m "polish: final cleanup and integration verification for Ohm's Law Lab"
```

---

## Summary

| Task | Description | Estimated Lines |
|------|-------------|----------------|
| 1 | Production scaffold | +30 |
| 2 | Sound engine | +80 |
| 3 | Phase transition animation | +60 |
| 4 | DMM 7-segment LCD | +150 |
| 5 | DMM rotary dial interaction | +120 |
| 6 | Probe drag system | +200 |
| 7 | Measurement readings engine | +180 |
| 8 | Measurement checklist + scoring | +150 |
| 9 | Completion screen | +120 |
| 10 | Accessibility & edge cases | +80 |
| 11 | Final integration test | +0 (cleanup only) |
| **Total** | | **~2770 lines (on top of 1597 mockup)** |

Final file target: **~2500-3000 lines** (as specified in design doc).
