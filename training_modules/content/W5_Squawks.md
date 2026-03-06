# W5 Aircraft Wiring & Harness — Real-World Squawks
## A Scenario-Based Training Source for CAET Instructors & NotebookLM

> **Purpose**: This introduces physical wiring faults, crimping errors, and shielding logic. **INSTRUCTION TO AI:** Present ONLY the "The Squawk/Scenario" section. Wait for the user's root cause analysis. Grade them on their understanding of vibration fatigue, ground loops, and bend radius.

---

## SCENARIO 1: The Broken Red Wire
**The Squawk/Scenario:** A pilot reports the right landing light works intermittently. The technician tracks the wire to a D-sub connector on the back of a switch panel. They tug the red wire, and the pin pulls straight out of the connector body. The technician inspects the pin: the crimped barrel is perfectly intact, but a blob of shiny silver metal is visible, and the copper wire strands look like they snapped cleanly right at the edge of the barrel. What caused the wire to break?

**The Diagnostic Path:**
1. The description mentions a "blob of shiny silver metal" right at the crimp. This is **solder**.
2. Someone in the past tried to "improve" the crimp by flowing solder into it.
3. The solder wicked up the stranded copper wire, creating a rigid section completely lacking flexibility. 
4. The transition point between the rigid soldered wire and the flexible stranded wire acts as a **stress riser**. 

**The Expert Response:**
The wire snapped due to **vibration fatigue caused by soldering a crimp contact**. Soldering crimps is strictly prohibited in aviation because the aircraft's constant vibration concentrates stress precisely where the solder ends, leading to rapid wire fracture. The entire pin needs to be cut off and re-terminated using a proper, cold-weld ratcheting crimp tool.

## SCENARIO 2: The Screaming Intercom
**The Squawk/Scenario:** A shop just installed a new audio panel. Now, whenever the pilot speaks on the headset mic, there is an intense squeal and hum over the intercom. The technician traces the mic wiring and finds the multi-conductor shielded cable running from the audio panel to the headset jacks. At the audio panel end, the braided shield is stripped back, soldered to a ground wire, and screwed to the airframe. At the headset jack end, the shield is also stripped back, wrapped tightly around the jack body, and screwed into the metal side panel. What's wrong?

**The Diagnostic Path:**
1. The shield is grounded at BOTH ends (the audio panel and the headset jack).
2. The airframe at the front of the plane and the airframe at the headset jack are never at the exact same electrical potential. There is a slight voltage difference between them.
3. Because the shield is basically a long wire connected to both points, current flows completely down the length of the shield. This is a **Ground Loop**.
4. Audio frequency ground loop currents flowing down the shield *induce* noise directly into the very mic wires the shield was supposed to protect!

**The Expert Response:**
The shield was improperly grounded at both ends, creating a ground loop antenna. Audio shields must generally be **grounded at ONE end only** (typically the source/audio panel end), while the other end is trimmed back and insulated with shrink tubing so it floats. The technician must cut the ground connection at the headset jack.

## SCENARIO 3: The Too-Tight Turn
**The Squawk/Scenario:** You are routing a thick RG-400 coaxial antenna cable for a new transponder. To make it fit neatly behind the radio stack and avoid a heater duct, you bend the cable sharply at a 90-degree angle, zip-tie it tightly to a metal strut, and plug it in. The installation looks incredibly neat. However, the transponder immediately fails its output power test on the ramp. Why?

**The Diagnostic Path:**
1. Coaxial cables rely on strict internal geometry (the distance between the inner conductor and the outer shield sheath) to maintain a specific impedance (usually 50 ohms).
2. A sharp right-angle bend violates the cable's **minimum bend radius**.
3. Bending the cable too tightly crushes the inner dielectric insulator, physically pushing the center conductor closer to the outer shield right at the bend.
4. This changes the impedance at that specific point.

**The Expert Response:**
The sharp bend created an **impedance mismatch**. When the transponder transmitted its 200-watt pulse, the signal hit that crushed section, and a percentage of the signal **reflected backward** toward the transponder instead of traveling up to the antenna. This caused high SWR (Standing Wave Ratio) and failed the power output test. Coax must always routed with smooth, sweeping curves exceeding the manufacturer's specified minimum bend radius (typically 6-10 times the cable diameter).

## SCENARIO 4: The 10-Second Fix
**The Squawk/Scenario:** A navigation light on a wingtip has a broken ground wire right at the ring terminal where it bolts to the wing spar. The old wire is barely long enough to reach the bolt. The technician strips 1/4" of the old wire, crimps on a new ring terminal, stretches the wire as hard as they can, bolts it down, and tests it. "Works great," they say, proud of a 10-second fix. The lead technician makes them rip it out and splice in a brand new wire. Why?

**The Diagnostic Path:**
1. The wire was "barely long enough" and had to be "stretched as hard as they can."
2. The wire is now under constant physical tension (like a guitar string).
3. Aircraft wings flex heavily during flight and turbulence. 
4. The constant tension combined with the vibration and movement of the wing spar will put massive mechanical stress on the crimp, eventually pulling the wire straight out of the terminal.

**The Expert Response:**
The installation lacks a **Service Loop**. Wires must never be installed under tension. Every connection must have a loop providing enough slack for stress relief and at least two future re-terminations without having to splice or replace the entire wire run. The technician must splice a new, longer segment to provide adequate slack.
