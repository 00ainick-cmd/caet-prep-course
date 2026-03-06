# W5 Aircraft Wiring & Harness — What Students Get Wrong
## A Source Engineering Document for CAET Instructors & NotebookLM

> **Purpose**: Wiring errors don't just fail exams — they cause in-flight fires and crashes. This document targets the hands-on and conceptual mistakes that apprentice avionics technicians make most frequently with aircraft wiring.

---

## MISCONCEPTION 1: "Soldering a crimp makes it stronger"
**The Wrong Assumption:** Students think adding solder to a crimped connection gives extra strength and conductivity.  
**The Truth:** This is the **#1 prohibited practice** in aviation wiring. Soldering a crimp creates a **stress riser** — the solder wicks up the stranded wire, creating a rigid section immediately next to a flexible section. Under aircraft vibration, the wire fatigues and fractures at this exact boundary. The crimp alone, properly done with a calibrated ratcheting tool and the correct die, creates a **gas-tight cold weld** that is stronger, more fatigue-resistant, and more reliable than any solder joint. Adding solder literally makes the connection WEAKER and more prone to failure.  
**The Exam Trap:** "Is it acceptable to solder a crimp contact for added reliability?" Answer: **NEVER.** This is explicitly prohibited.

## MISCONCEPTION 2: "A good crimp is one that holds when you tug it"
**The Wrong Assumption:** Students think a simple pull test validates a crimp.  
**The Truth:** The tug test only confirms the crimp won't fall off. It tells you nothing about whether a proper cold weld was formed. A good crimp requires:
- **Correct wire gauge matched to correct terminal size** (not "close enough")
- **Correct die in the crimp tool** matched to both the terminal and wire size
- **Calibrated ratcheting crimp tool** that won't release until full crimping force is applied (hand squeeze pliers are PROHIBITED)
- **Correct strip length** — insulation should come to within 1/32" of the barrel
- **No visible strands outside the barrel** — stray strands = short circuit hazard
- **Inspection**: The crimp barrel should show a bell-mouth shape at the wire entry end, the wire should be visible through the inspection window (if applicable), and the insulation grip should hold without cutting into the insulation

## MISCONCEPTION 3: "Shielding blocks interference — ground it at both ends"
**The Wrong Assumption:** Grounding a shield at both ends doubles the protection.  
**The Truth:** Grounding a shield at **both ends creates a ground loop**. The shield becomes a conductor carrying ground current between two different ground points (which are never at exactly the same potential). This ground current flowing through the shield actually **INJECTS noise** into the signal wire it's supposed to protect. The correct practice:
- **Ground the shield at ONE end only** (typically the connector/equipment end)
- The other end is left floating — trim it back and insulate/shrink-tube it
- Exception: some manufacturer procedures specify dual-end grounding with specific bonding requirements — always follow the approved data

**Memory device:** "**One end only, or you're making an antenna.**"

## MISCONCEPTION 4: "Wire gauge is just about fitting through the hole"
**The Wrong Assumption:** Students think gauge selection is about physical size and connector fit.  
**The Truth:** Wire gauge is an engineered selection based on **three critical factors**:
1. **Current capacity (ampacity)**: The wire must carry the circuit's maximum current without overheating. A wire that's too small will heat up, degrade the insulation, and eventually cause a fire.
2. **Voltage drop**: Longer runs require larger gauge to keep voltage drop within limits. A 50-foot run of 22AWG might deliver only 24V at the load on a 28V bus — that 4V drop could cause equipment malfunction.
3. **Mechanical strength**: The wire must withstand vibration, flexing during maintenance, and environmental exposure without breaking.

**The Exam Trap:** "What determines minimum wire gauge?" Answer: The greater of current capacity requirements OR voltage drop calculations for the run length. NOT the connector size.

## MISCONCEPTION 5: "Service loops are a nice-to-have"
**The Wrong Assumption:** Students skip service loops to make cleaner-looking installations.  
**The Truth:** Service loops are **mandatory** for a reason: the next technician (which might be you) needs enough slack to:
- Disconnect and reconnect connectors without straining the wires
- Re-terminate a wire if a crimp fails
- Reroute around a new obstacle if the panel layout changes
Without a service loop, the next repair requires pulling entirely new wire. The industry standard is enough slack for **two re-terminations plus connector mate/demate clearance.**

## MISCONCEPTION 6: "MIL-spec wire and automotive wire are interchangeable"
**The Wrong Assumption:** Wire is wire — copper is copper.  
**The Truth:** Aircraft wire is built to survive conditions that would destroy automotive wire:
- **PTFE (Teflon) insulation**: Withstands -65°F to +392°F, resists jet fuel, hydraulic fluid, and solvents
- **Tin or nickel-plated conductors**: Prevents corrosion and improves solderability
- **MIL-W-22759 specification**: Tested for altitude, vibration, flame resistance, and fluid exposure
Automotive wire uses PVC insulation that melts at engine temperatures, becomes brittle in cold, and dissolves when exposed to Skydrol. Using automotive wire in an aircraft is a **federal violation** and a fire hazard.

## MISCONCEPTION 7: "Bend radius is about neatness"
**The Wrong Assumption:** Students think bend radius rules are about making harnesses look professional.  
**The Truth:** Every wire has a **minimum bend radius** (typically 10× the wire diameter for single conductors, larger for multi-conductor cables). Bending tighter than the minimum:
- **Cracks the conductor strands** — they may not break immediately but will fracture under vibration
- **Damages the insulation** — creating a thin spot that eventually arcs to adjacent wires or structure
- **Creates mechanical stress** — the wire will try to spring back, putting constant tension on terminal connections
Coaxial cables are especially sensitive — kinking a coax permanently changes its impedance, causing signal reflections and loss.

---

## PROHIBITED PRACTICES CHECKLIST (EXAM FAVORITE)

| Practice | Why It's Prohibited |
|----------|-------------------|
| Soldering a crimp contact | Creates stress riser → fatigue fracture |
| Using non-ratcheting crimp tools | Cannot ensure consistent crimp force |
| Automotive wire in aircraft | Wrong insulation specs → fire hazard |
| Acid-core solder (plumbing solder) | Acid corrodes copper → connection failure |
| Shield grounded at both ends | Creates ground loop → injects noise |
| Wire bent tighter than minimum radius | Conductor cracking, insulation damage |
| Stray strands outside crimp barrel | Short circuit to adjacent terminals |
| Using the wrong die in crimp tool | Over/under-crimped → connection failure |

## MEMORY DEVICES
- **Never solder a crimp** — "Solder on a crimp is like pouring concrete on a spring"
- **One-end shield grounding** — "One end only, or you're making an antenna"
- **Service loops** — "Two re-terms plus clearance"
- **N.O.F.F.** — Negative Off First (battery disconnect)
