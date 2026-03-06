# Ohm's Law Lab — Design Document

**Date:** 2026-03-05
**Status:** Approved
**Simulation:** `simulations/ohms-law-lab.html`

## Purpose

Interactive Ohm's Law laboratory for CAET Prep Course CAET exam prep. Students explore series and parallel circuits with animated electron flow, then measure voltage, current, and resistance using a realistic virtual DMM. This is the platform's flagship "maximum effort" simulation — visual polish and animation quality are the top priority.

## User Requirements

- **Learning goals:** Conceptual understanding (V=IR visualization) AND practical measurement skills (virtual multimeter)
- **Circuit scope:** Series and parallel only (no combination circuits)
- **Electron flow:** Animated dots along wires, speed proportional to current
- **Multimeter fidelity:** Realistic canvas-rendered DMM face (Fluke 87 style) with rotary dial and draggable probe leads
- **Quality bar:** Butter-smooth 60fps animations, premium circuit rendering, satisfying interactions

## Architecture: Two-Phase Single Canvas

One large canvas area with a control panel. Phase 1 (Explore) transitions to Phase 2 (Measure) within the same view.

### Phase 1 — Explore

- Sliders control Voltage (1–28V), R1 (10–1000 Ohm), R2 (10–1000 Ohm)
- Canvas renders the circuit with animated electron flow and heat-glow resistors
- Series / Parallel toggle with 400ms eased transition animation
- Live Ohm's Law panel shows V = I x R with color-coded values updating in real-time
- Formula bar shows calculation breakdown (series: R_total = R1+R2, parallel: R_total = R1*R2/(R1+R2))
- Test points (A, B, C, D) pulse gently, hinting at Phase 2
- No scoring — pure sandbox for experimentation
- Subtle exploration prompt after ~30 seconds of inactivity

### Phase 2 — Measure

- Sliders lock — the circuit becomes a fixed problem to measure
- DMM activates: rotary dial becomes clickable, probe leads become draggable
- A scored measurement checklist appears
- Completing all measurements triggers score summary and XP via SimTracker
- 600ms staggered phase transition animation (sliders fade -> DMM brightens -> jacks pulse)

## DMM Interaction Model

### Rotary Dial

- 6 positions: OFF, DC V, AC V, Ohm, mA, Cont
- Click on position label or drag the dial indicator to select
- Current position highlighted with bright detent marker
- 150ms snap animation with overshoot easing
- Only DC V, Ohm, and mA are functionally needed; AC V and Cont present for realism

### Probe Leads

- Black (COM) and Red (V-Ohm-mA) leads rendered at bottom of DMM panel
- Drag a lead from its jack; a wire follows the cursor in real-time at 60fps
- Test points glow brighter and scale up slightly as valid drop targets during drag
- Off-target drop: lead snaps back to jack with 300ms spring easing
- Connected probes render a wire from jack to test point with premium glow

### Readings Logic

| Dial Setting | Probes On | Reading |
|---|---|---|
| DC V | Across R1 (A to B) | Voltage drop across R1 |
| DC V | Across R2 (B to C series / C to D parallel) | Voltage drop across R2 |
| DC V | Across battery (A to ground) | Total voltage |
| Ohm | Across any resistor | Resistance value |
| mA | In-line at break point | Current through branch |
| Wrong setting | Any | "OL" or dashes |

### 7-Segment Display

- Canvas-rendered with authentic LCD look (dark segments visible behind active ones)
- Auto-ranging with appropriate units: "28.0 V", "93.3 mA", "300 Ohm"
- Mode indicator text below display

### Edge Cases

- Both probes on same point: shows "0.00"
- Dial on OFF with probes placed: display blank, educational toast
- Ohm mode with circuit energized: warning toast (reading still shown since it's a sim)
- Slider at 0V: electrons stop, resistors go cold, readings show 0
- Extreme current (low R, high V): resistors glow hot with optional smoke particle hint

## Scoring and Progression

### Phase 1 — No Scoring

Pure sandbox. Students explore freely with no timer or points.

### Phase 2 — Scored Checklist

**Series circuit measurements:**

1. Measure total voltage (DC V, A to ground) — 20 XP
2. Measure voltage across R1 (DC V, A to B) — 20 XP
3. Measure voltage across R2 (DC V, B to C) — 20 XP
4. Measure total current (mA, in-line) — 20 XP
5. Measure R1 resistance (Ohm, A to B) — 20 XP

**Parallel adds branch current measurements.**

- First-try bonus (no wrong dial/probe combo): +5 XP per measurement
- All measurements complete: +25 XP completion bonus
- Max per circuit: ~130 XP (Series) / ~155 XP (Parallel)
- Wrong settings produce educational feedback toasts, not penalties

### SimTracker Integration

- `new SimTracker('ohms-law-lab', nodeId)`
- `.recordStep()` on each completed measurement
- `.complete()` when checklist is done

### Completion Screen

- Score breakdown card with each measurement listed
- "Try Other Circuit" button (switches circuit type, resets Phase 2)
- "Explore Again" button (returns to Phase 1 sandbox)

## Premium Rendering Engine

Multi-layer canvas rendering at 60fps:

- **Background grid:** Offscreen canvas, 20px spacing, subtle instrumentation pattern
- **3-pass wire rendering:** 14px outer glow, 4px body, 1.5px highlight stripe
- **Electron particles:** Cyan dots with 4-frame motion trails, speed proportional to current
- **Battery:** Metallic cylinder with 5-stop gradient terminals, voltage badge
- **Resistors:** 7-segment zigzag with dynamic heat glow (green at low power, yellow at medium, orange/red at high, based on P=I^2*R)
- **Test points:** Pulsing circles at measurement locations with phase-aware behavior
- **Junction nodes:** Visible at wire split/merge in parallel circuits
- **Value badges:** Semi-transparent rounded rectangles above components
- **Current arrows:** Chevron markers showing flow direction along wires

## Animations Inventory

| Animation | Duration | Easing |
|---|---|---|
| Electron flow | Continuous 60fps | Linear |
| Circuit transition (Series/Parallel) | 400ms | Ease-out cubic |
| Phase transition | 600ms staggered | Sequential ease |
| Probe drag wire | Real-time 60fps | Direct follow |
| Probe snap-back | 300ms | Spring |
| Test point hover glow | 200ms | Ease-in |
| Dial rotation | 150ms | Overshoot snap |
| Checklist item complete | 400ms | Slide-in + draw |

## Sound Effects (Web Audio API)

All generated via oscillators, no external files. Muted by default with toggle in header.

- Dial click: short mechanical snap
- Probe connect: soft tick
- Probe disconnect: subtle pop
- Measurement complete: gentle chime
- All done: completion fanfare

## Layout and Responsiveness

### Desktop (1024px+)

- 65% / 35% CSS grid: large canvas left, control panel right
- Canvas minimum 600x500px, scales with viewport
- Control panel ~380px fixed width, scrollable if viewport is short
- Formula bar spans full width below grid

### Tablet (768-1023px)

- Same split with tighter margins
- DMM dial rendered smaller
- Slider labels stack above sliders

### Mobile (< 768px)

- Not the priority target (lab sim best on desktop/tablet)
- Single column stack: canvas on top (16:10 aspect), controls below
- Touch events for probe dragging
- Minimum viable — functional but not the premium experience

## Accessibility

- All sliders: `aria-label` and `aria-valuetext`
- Canvas: `role="img"` with `aria-label` describing circuit state
- DMM dial: keyboard-navigable with arrow keys
- Checklist: `aria-live="polite"` for screen reader updates
- High contrast mode: intensified glow, background fills on labels

## File Structure

- Single file: `simulations/ohms-law-lab.html` (~2500-3000 lines)
- Imports: `sim-base.css` (shared design system), `sim-analytics.js` (SimTracker)
- Consistent with the 6 existing simulation files in the project

## Expression Syntax Reference (Ohm's Law)

```
Series:
  R_total = R1 + R2
  I = V / R_total
  V_R1 = I * R1
  V_R2 = I * R2
  P = V * I

Parallel:
  R_total = (R1 * R2) / (R1 + R2)
  I_total = V / R_total
  I_R1 = V / R1
  I_R2 = V / R2
  P = V * I_total
```
