# W8 Flight Instruments — Real-World Squawks
## A Scenario-Based Training Source for CAET Instructors & NotebookLM

> **Purpose**: This document aggressively targets the "fatal combination" logic of pitot-static failures, and the transition from mechanical gyros to AHRS. **INSTRUCTION TO AI:** Present ONLY the "The Squawk/Scenario" section. Wait for the user's response. Demand they clearly differentiate between pitot pressure and static pressure effects on the ASI.

---

## SCENARIO 1: The High-Speed Climb
**The Squawk/Scenario:** An aircraft flew through a swarm of heavy insects on takeoff. The pilot climbs out and notices something terrifying: even though engine power is steady and the nose is pitched up, the Airspeed Indicator (ASI) needle is rapidly accelerating toward the "red line" (Vne - never exceed speed). Panicking, the pilot pulls the nose up higher to slow the plane down, but the airspeed needle climbs even faster. The Altimeter and VSI appear normal. What is actually happening?

**The Diagnostic Path:**
1. This is the classic "altimeter behavior" of a fatally blocked pitot tube.
2. The bug swarm completely sealed the front ram-air inlet of the pitot tube AND the tiny drain hole on the bottom, trapping a fixed pocket of air pressure inside the pitot line.
3. The ASI works by subtracting Static Pressure (outside ambient) from Total Pressure (pitot line).
4. As the aircraft climbs, the air gets thinner (Static pressure Drops).
5. The trapped air in the pitot tube stays at a high sea-level pressure. 
6. (High Trapped Pressure) - (Dropping Static Pressure) = a massive, false increase in indicated dynamic pressure.

**The Expert Response:**
The pitot system is completely blocked (inlet and drain). The ASI is falsely acting like an altimeter, indicating an accelerating climb speed. By pulling the nose up to "slow down," the pilot actually climbed faster, lowering the static pressure further, pushing the false airspeed needle higher. The tragic result is often an aerodynamic stall because the actual airspeed drops to zero while the pilot stares at an indicated airspeed in the yellow arc. 

## SCENARIO 2: The Frozen Sky
**The Squawk/Scenario:** Cruising at 10,000 feet in light rain, the pilot realizes the altimeter hasn't moved a single foot in twenty minutes, despite feeling several updrafts. They glance at the VSI, and it rests perfectly at 0 fpm. They try to descend 500 feet, but the altimeter stays bolted at 10,000 and the VSI stays bolted at zero. The airspeed indicator, however, seems erratic—it reads high when they descend, and low when they climb. What failed?

**The Diagnostic Path:**
1. What ties the Altimeter and VSI together? They ONLY use the **Static port**.
2. If the static port freezes over (solid ice blockage), the static lines trap 10,000-foot pressure inside the aircraft.
3. The Altimeter is a barometer. If the trapped pressure never drops, the needle never moves. The altimeter is effectively dead.
4. The VSI measures the *rate of change* of static pressure through a calibrated leak. If the pressure is trapped and perfectly stable, the rate of change is zero.
5. The ASI uses BOTH pitot and static. With the static pressure fixed at 10,000-foot pressure, changes in actual altitude mess up the differential math, causing inverse readings during climbs/descents.

**The Expert Response:**
The static port is blocked (likely by ice). The pilot must immediately activate the **Alternate Static Source** valve in the cockpit, which opens a vent inside the cabin. Cabin air pressure is slightly lower than outside air pressure (due to the aerodynamic venturi effect over the fuselage), so when activated, the altimeter will instantly jump up slightly, but normal functionality will return.

## SCENARIO 3: The Tumbling Gyros
**The Squawk/Scenario:** The pilot reports that both the Attitude Indicator (AI) and the Heading Indicator (HI) slowly tilted over an 8-minute period until the AI showed the aircraft completely upside down, even though they were flying straight and level. However, the Turn Coordinator worked perfectly the entire flight. The aircraft has an old-school mechanical "six-pack" panel. What is the most likely single point of failure?

**The Diagnostic Path:**
1. You have a dual-instrument failure: AI and HI.
2. What do the AI and HI share in a legacy light aircraft? The **engine-driven vacuum pump system**. Both of these gyros spin using pneumatic suction.
3. What powers the Turn Coordinator? It is specifically designed to run on a completely **independent electric motor**.
4. The FAA requires this split power source (vacuum + electric) so that a single failure (like an engine pump dying or an alternator dying) doesn't take out all attitude reference gyros simultaneously.

**The Expert Response:**
The engine-driven vacuum pump suffered a catastrophic failure (likely a sheared drive spindle or shattered carbon vanes). Without suction, the heavy brass rotors inside the AI and HI slowly spun down over a few minutes. As they lost RPM, they lost their "rigidity in space," drooped, and eventually tumbled completely. The Turn Coordinator survived because it was running off the electrical bus. 

## SCENARIO 4: The Bouncing Baro
**The Squawk/Scenario:** An aircraft lands in Denver (Elevation ~5,000 ft). A high-pressure weather system rolls in overnight. The next morning, the pilot hops in, starts the engine, and looks at the altimeter. It reads 5,300 feet. The pilot writes a squawk: "Altimeter defective, reads 300 feet high while sitting on the ramp." Is the altimeter broken?

**The Diagnostic Path:**
1. An altimeter is a dumb barometer. It only measures the pressure and converts it to altitude based on a mechanical mathematical model.
2. Atmospheric pressure changes constantly with weather. 
3. If the barometric pressure gets significantly HIGHER, the thick air pushes harder on the internal aneroid wafers. Thicker air implies lower altitude.
4. Wait, "High to low, look out below." A higher pressure setting *compresses* the wafers, making the instrument think it is at a lower altitude unless corrected.
5. If the weather pressure dropped significantly overnight (a low-pressure system), the thinner air would make the altimeter think it had climbed. 300 feet of positive error on the ground implies the local ambient pressure dropped roughly 0.30 inches of Mercury (1" Hg ≈ 1,000 feet).

**The Expert Response:**
The altimeter is likely fine. The pilot forgot to rotate the "Kollsman Window" knob to dial in the current local altimeter setting (barometric pressure provided by the ATIS radio broadcast) before declaring the instrument broken. Once the proper local pressure is dialed in, the needles should rotate back to indicate field elevation (within a ±75 foot tolerance).
