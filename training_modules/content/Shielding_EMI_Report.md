# CAET Technical Report: Shielding, EMI, and Grounding Architecture

## Introduction to Electromagnetic Interference (EMI)
Aircraft systems operate in a highly dense electromagnetic environment (EME). Without proper mitigation, Electromagnetic Interference (EMI) can completely overwhelm weak analog signals, corrupt high-speed digital databuses, and cause catastrophic system failures. 

There are two primary ways EMI travels:
1. **Conducted EMI:** Travels physically through wires or shared grounds.
2. **Radiated EMI:** Transmitted as electromagnetic waves through space (RF energy).

---

## 🛡️ The Defensive Triad: Shielding, Routing, and Grounding

### 1. Shielding Principles
A wire shield acts as a Faraday Cage. It intercepts radiated EMI (like radio waves from a VHF comm antenna or lightning strikes) before it can induce an unwanted current on the inner conductor, and then channels that energy harmlessly to ground.

- **Types of Shields:** Braided copper (most common for aircraft flex flexibility), foil (often found in databuses), and sometimes double-braided for High Intensity Radiated Fields (HIRF).
- **Solder Sleeves (M83519):** The standard modern method to terminate a shield. These pre-fluxed, heat-shrinkable sleeves contain a pre-measured ring of solder to splice the braided shield to a jumper wire (drain wire) quickly and reliably.
- **Daisy-Chaining Danger:** A shield MUST be grounded. However, you should **never** "daisy chain" shields (tying multiple shields to one single drain wire) because a single break ruins the protection for all circuits. Each shield needs its own dedicated path.

### 2. Routing & Separation
Physical distance is the easiest way to prevent EMI (Cross-Talk).
- **Categories:** Wires are classified (e.g., Power, Audio, Databus, RF) and must be bundled and routed separately.
- **The 6-Inch Rule:** When a noisy power cable (like a 400Hz AC line) must cross a sensitive sensor cable (like a fuel quantity probe or ARINC 429 bus), they should **never** run parallel. They must cross at a **90-degree angle**, preferably with a minimum separation of 1/2 inch, though 6 inches is ideal running parallel.

### 3. Grounding & Bonding Architecture
A shield is useless if it isn't connected to a low-resistance ground path.
- **Ground Loops:** If a shield is grounded at BOTH ends of a wire, and there is a slight voltage difference between Ground A and Ground B (due to airframe resistance), current will flow *through the shield itself*. This is a Ground Loop, and it acts exactly like an antenna, *causing* catastrophic EMI.
  - *Audio & Low Frequency rule:* Ground at ONE end only.
  - *High Frequency (RF) rule:* Often grounded at both ends or multiple points depending on the wavelength.
- **Bonding:** The act of electrically connecting metallic structures to ensure a continuous, low-resistance path (usually < 0.003 Ohms). 
  - **Pigtail length:** The jumper wire from a shield to the airframe ground must be as short as physically possible (typically less than 3 inches). A long pigtail acts as an inductor and a radiating antenna for high-frequency noise.

---

## 🛠️ The "Stop-Work" Troubleshooting Guide for EMI

When a pilot reports "hum in the headset when the strobe flashes" or "erratic autopilot behavior near thunderstorms":
1. **Visual Inspection:** Look for broken shield pigtails near the LRU connectors.
2. **Bonding Check:** Use a milliohm meter to verify the LRU rack is bonded to the airframe at less than 0.003 Ohms.
3. **Routing Audit:** Verify no recent maintenance zip-tied a VHF coax cable against an unshielded power wire.
4. **Solder Sleeve Check:** Ensure the solder ring actually melted and flowed into the braid, and didn't simply shrink over the insulation.
