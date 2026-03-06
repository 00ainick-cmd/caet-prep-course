# W1 Safety — What Students Get Wrong
## A Source Engineering Document for CAET Instructors & NotebookLM

> **Purpose**: This document explicitly lists the misconceptions, wrong assumptions, and knowledge gaps that first-year avionics apprentices consistently demonstrate on the topic of shop safety. When NotebookLM uses this as a source, it will generate quizzes, flashcards, and study materials that directly target these failure points.

---

## MISCONCEPTION 1: "I can't feel the shock, so it's safe"
**The Wrong Assumption:** Students believe that if they can't feel an electrical shock, no damage is happening.  
**The Truth:** Humans cannot feel static discharge below approximately 3,000 volts. But a discharge as low as **20 volts** can permanently destroy a sensitive CMOS chip inside an LRU. The component looks physically perfect — no burn marks, no visible damage — but it's dead. Worse, some ESD damage is *latent*: the component works now but fails unpredictably weeks later in flight. This is why ESD is called "the invisible killer."  
**The Exam Trap:** Questions will ask what voltage level can damage avionics components. Students who answer "hundreds of volts" or "thousands of volts" fail this question every time.

## MISCONCEPTION 2: "Pink bags and silver bags do the same thing"  
**The Wrong Assumption:** Students think all anti-static packaging provides the same protection.  
**The Truth:** There are two completely different technologies:
- **Silver/metallic shielding bags** create a **Faraday cage** that blocks external electric fields from reaching the component inside. These are mandatory for transporting ESD-sensitive LRUs.
- **Pink poly bags** are merely **antistatic** — they prevent the bag itself from generating static through triboelectric charging, but they provide **zero shielding** against external fields.
Putting a sensitive LRU in a pink bag and walking across a carpet is like putting on a raincoat with no bottom — you're still getting wet.  
**The Exam Trap:** "Which type of bag provides Faraday cage protection?" Answer: Silver/metallic shielding bag. NOT pink antistatic.

## MISCONCEPTION 3: "The wrist strap connects me directly to ground"  
**The Wrong Assumption:** Students think the wrist strap provides a direct, zero-resistance path to ground.  
**The Truth:** Every proper ESD wrist strap contains a **1-Megohm (1,000,000 ohm) safety resistor** in series. This resistor serves one critical purpose: if you accidentally touch a live 28V bus while wearing the strap, the resistor limits current through your body to a non-lethal level (I = V/R = 28V/1MΩ = 28 microamps). Without the resistor, the strap would make you a perfect conductor to ground — and that current could stop your heart.  
**Key Test:** Wrist straps must be verified daily using a dedicated tester. A strap that reads either 0 ohms (resistor bypassed — lethal hazard) or open (broken wire — no ESD protection) must be discarded immediately.

## MISCONCEPTION 4: "FOD is just about keeping things clean"  
**The Wrong Assumption:** Students treat FOD discipline as basic housekeeping — pick up trash, sweep the floor.  
**The Truth:** FOD (Foreign Object Debris/Damage) kills. A single loose washer left inside a turbine intake can destroy a $2 million engine. A forgotten safety wire clipping can short a bus bar and cause an in-flight electrical fire. FOD discipline means:
- **Tool accountability**: Every tool checked out must be checked back in. If a tool is missing, the aircraft does NOT fly until it's found.
- **Hardware accountability**: Every fastener, screw, nut, washer, and clipping must be accounted for.
- **Clean-as-you-go**: Not at the end of the day — continuously during work.
**The Exam Trap:** FOD isn't just cleanliness. It's a formal, auditable process with tool shadow boards, checkout logs, and mandatory aircraft grounding when a tool is unaccounted for.

## MISCONCEPTION 5: "I can just pull someone off a live circuit"  
**The Wrong Assumption:** When a coworker is being electrocuted, the instinct is to grab them and pull them away.  
**The Truth:** If you grab someone who is in contact with a live circuit, **you become part of the circuit**. The current flows through them, through your body, and to ground. Now there are two victims. The correct emergency sequence is:
1. **Ensure the area is safe** — assess the scene
2. **Disconnect the power source** — flip the breaker, pull the plug
3. If you cannot disconnect: use a **dry, non-conductive object** (wooden broom handle, fiberglass rod) to push or pull the victim away
4. **Never use metal tools or damp materials**
5. Call for emergency assistance, then provide first aid/CPR only after power is confirmed off

## MISCONCEPTION 6: "SDS sheets are just bureaucratic paperwork"  
**The Wrong Assumption:** Students view Safety Data Sheets as regulatory busywork they'll never actually need.  
**The Truth:** SDSs contain the information that saves your life: what happens if you inhale Skydrol (hydraulic fluid that causes chemical burns to skin and eyes), what PPE is required for MEK exposure, what to do if someone drinks isopropyl alcohol by mistake. Every chemical in the shop must have an SDS within arm's reach. The 16-section GHS format is standardized globally for a reason — so any technician in any shop can find the exposure limits, first aid procedures, and fire suppression requirements in the same location every time.

## MISCONCEPTION 7: "Fire extinguisher types don't matter — just grab one"  
**The Wrong Assumption:** Any extinguisher works on any fire.  
**The Truth:** Using the wrong extinguisher can make a fire worse or kill you:
- **Class A** (water/foam): Ordinary combustibles. NEVER use on electrical fires — water conducts electricity.
- **Class B** (CO₂/dry chemical): Flammable liquids (fuel, solvents).
- **Class C** (CO₂/dry chemical): Energized electrical equipment. Must be non-conductive.
- **Class D** (special powder): Combustible metals like magnesium.
In an avionics shop, most fires are **Class C** (electrical). Grabbing a Class A water extinguisher would electrocute you through the water stream.

---

## MEMORY DEVICES & RULES TO MEMORIZE

| Rule | Memory Device |
|------|--------------|
| ESD damage threshold | **20V kills chips, 3000V is when YOU feel it** |
| Silver bag vs. pink bag | **Silver = Shield, Pink = Prevents static only** |
| Wrist strap resistor | **1 Meg keeps your heart beating** |
| Shock response | **NEVER grab — disconnect first, then non-conductive push** |
| FOD discipline | **If a tool is missing, the aircraft is grounded** |

---

## FORMULAS & NUMBERS TO KNOW
- Human perception threshold: ~3,000V
- ESD component damage threshold: as low as **20V**  
- Wrist strap resistor: **1 MΩ**
- SDS sections: **16 sections** (GHS format)
- Fire extinguisher for electrical: **Class C** (never water)
