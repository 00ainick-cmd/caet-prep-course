# W1 Safety & Human Factors — Real-World Squawks
## A Scenario-Based Training Source for CAET Instructors & NotebookLM

> **Purpose**: This document contains realistic hangar scenarios that test safety, human factors, and shop protocol. **INSTRUCTION TO AI:** When a user asks for a troubleshooting scenario or safety test, present ONLY the "The Squawk/Scenario" section. Wait for their response before revealing "The Hidden Hazard" or "The Expert Diagnostic Path." Grade their response on safety, not just technical accuracy.

---

## SCENARIO 1: The Invisible Killer (ESD)
**The Squawk/Scenario:** An apprentice just finished repairing a Garmin G1000 PFD display board on a grounded anti-static mat. They place the repaired, bare circuit board into a standard pink poly bag, seal it, and walk across the carpeted avionics shop to hand it to the QA inspector. The inspector refuses to accept it and writes up a safety violation. Why?

**The Hidden Hazard:** Pink poly bags are merely anti-static (they don't generate their own static charge when rubbed), but they provide **zero Faraday cage shielding** against external electric fields. Walking across a carpet generates thousands of volts of static electricity on the human body. That electric field easily penetrated the pink bag and likely struck the CMOS chips on the board.

**The Expert Response:** 
1. The inspector was correct to reject the handoff.
2. The board must be considered potentially damaged (latent ESD failure) because it was transported outside an ESD Safe Handling Area without Faraday shielding.
3. The apprentice should have placed the board inside a **silver/metallized shielding bag** before leaving the grounded mat.

## SCENARIO 2: The Hot Wire
**The Squawk/Scenario:** You are tasked with replacing a landing light bulb on a Cessna 172. The switch in the cockpit is in the OFF position. You climb a ladder, unscrew the retaining ring, and reach in with bare hands to pull the bulb. The bulb shatters, your hand brushes the filament posts, and you receive a painful electrical shock. How is this possible if the switch was off?

**The Hidden Hazard:** Never trust a switch. 
1. The switch could be wired incorrectly (switching the ground side instead of the hot side, leaving the socket permanently hot).
2. The switch internal contacts could be welded closed, meaning it's always passing current regardless of physical toggle position.
3. Someone in the cockpit could have bumped the switch while you were outside.

**The Expert Response:**
1. A switch is not a lockout/tagout (LOTO) device. 
2. Before touching exposed electrical contacts, you must **pull the applicable circuit breaker**, collar it (or zip-tie it), and hang a "DO NOT OPERATE" tag on it.
3. Even after pulling the breaker, you must verify the circuit is dead using a DMM before touching it.

## SCENARIO 3: The Missing 10mm
**The Squawk/Scenario:** A team is installing a new transponder antenna on the belly of a pressurized aircraft. After sealing the antenna and closing the interior floor panels, the lead technician does a tool inventory. A 10mm combination wrench is missing from the shadow board. The apprentice says, "I probably dropped it in the trash, it's just a $10 wrench, I'll buy a new one." 

**The Hidden Hazard:** A missing tool in an aircraft is a catastrophic FOD (Foreign Object Debris) hazard. A wrench left under the floorboards can migrate during flight, jam a flight control cable (elevator or rudder), or chafe through a pressurized hydraulic line or high-current electrical bus.

**The Expert Response:**
1. The aircraft is **grounded immediately**. It cannot be released for flight.
2. The trash must be searched. If not found, the floor panels must be reopened.
3. The search continues until the exact tool is physically located. Buying a replacement tool does not clear the safety hazard inside the aircraft.

## SCENARIO 4: The Hero Complex
**The Squawk/Scenario:** You walk into the battery room and see your coworker slumped over a lead-acid battery charger, unresponsive, with their bare arm resting across the exposed 24V bus bars. The charger is humming loudly. What is your immediate first action?

**The Hidden Hazard:** Electrical shock victims are part of the circuit. If you touch them to pull them to safety, the current will flow through you to ground, and you will become the second victim.

**The Expert Response:**
1. **DO NOT touch the victim.**
2. **De-energize the circuit:** Immediately throw the main breaker panel switch for the battery room or pull the charger plug from the wall.
3. If you cannot find the disconnect, use a non-conductive object (wooden broom handle, fiberglass hook) to physically push the victim off the bus bars.
4. Only AFTER they are separated from the power source do you check for breathing and begin CPR/call 911.
