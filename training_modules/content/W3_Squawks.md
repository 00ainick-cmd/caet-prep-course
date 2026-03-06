# W3 Electrical Fundamentals — Real-World Squawks
## A Scenario-Based Training Source for CAET Instructors & NotebookLM

> **Purpose**: This document bridges the gap between Ohm's Law math and physical aircraft wiring faults. **INSTRUCTION TO AI:** Present ONLY the "The Squawk/Scenario" section. Wait for the user's diagnostic steps before revealing the true fault. Grade them on their use of the multimeter and logical isolation.

---

## SCENARIO 1: The Bouncing Breaker
**The Squawk/Scenario:** The pilot reports that the 10-amp circuit breaker for the landing light pops immediately every time the switch is turned on. The pilot tried resetting it three times in flight, but it popped instantly each time. The aircraft is now in your hangar. 

**The Diagnostic Path:**
1. **Never reset a popped breaker repeatedly.** (The pilot shouldn't have done this). A breaker popping instantly indicates a dead short to ground. Resetting it repeatedly risks welding the breaker contacts closed or starting a fire.
2. **Remove power.** Ensure battery and external power are off.
3. **Isolate the load.** Disconnect the landing light bulb.
4. **Test for short to ground.** Use a DMM in Ohms/Continuity mode. Place one lead on the airframe (ground) and the other on the hot wire running *to* the landing light. If you read near 0 Ohms, the wire has chafed through its insulation and is touching the metal airframe.

**The Hidden Fault:** The wire routing passed through a wing rib without a rubber grommet. Vibration caused the metal rib to wear through the Teflon insulation, shorting the 28V hot wire directly to the grounded airframe. 

## SCENARIO 2: The Dimming Dash
**The Squawk/Scenario:** A pilot complains that whenever they transmit on COM 1, the Garmin GPS screen momentarily dims, and they hear a slight click from the avionics bay. When they release the Push-To-Talk (PTT), the screen brightens back up. COM 1 and the GPS share the same Avionics Bus.

**The Diagnostic Path:**
1. This is a classic **Voltage Drop** issue caused by high resistance in a shared power or ground path.
2. When COM 1 transmits, it draws high current (e.g., 5 to 10 amps). 
3. According to Ohm's Law (V = I × R), if there is a loose connection or corrosion upstream (high Resistance) on the main feed wire to the Avionics Bus, the sudden increase in Current (I) from the radio will cause a massive Voltage Drop (V) across that bad connection.
4. Because the GPS shares that bus, the voltage *available* to the GPS drops, causing the screen to dim.

**The Hidden Fault:** The main power relay supplying the Avionics Bus has pitted, carbonized internal contacts. It reads 0 Ohms when tested dead, but under a heavy current load, the contact resistance creates a 4-volt drop, starving the entire bus.

## SCENARIO 3: The Singing Headset
**The Squawk/Scenario:** The pilot reports a high-pitched whining noise in their headset. The pitch of the whine perfectly matches the engine RPM—it gets higher as they throttle up, and lowers as they throttle back. If they turn the Alternator switch OFF (running strictly on battery power), the noise completely disappears.

**The Diagnostic Path:**
1. The noise tracks with engine RPM and disappears when the alternator is offline. This isolates the source completely to the alternator.
2. The aircraft electrical bus is DC. Alternators generate AC internally, which must be rectified (converted) to DC before hitting the bus.
3. If the rectifier fails, it allows AC voltage to "leak" onto the DC bus (AC Ripple). Audio systems (radios, intercoms) inadvertently amplify this AC ripple, playing it as a high-pitched whine.

**The Hidden Fault:** One of the six silicon diodes in the alternator's internal rectifier bridge has failed open. The fix requires overhauling or replacing the alternator.

## SCENARIO 4: The Battery Swap Arc
**The Squawk/Scenario:** An apprentice is replacing the main 24V aircraft battery. They grab a wrench and loosen the nut on the Positive (+) terminal first. As they turn the wrench, the handle brushes against the metal battery box. There is a massive blue flash, a loud pop, and a chunk of metal is melted out of the wrench handle. What did they do wrong?

**The Diagnostic Path:**
1. The apprentice violated the prime directive of battery maintenance: **Negative Off First, Folks (N.O.F.F.)**
2. The entire metal airframe of the aircraft is the negative ground. 
3. While the negative cable was still attached, the airframe was electrically connected to the negative terminal.
4. When the wrench touched the Positive terminal AND the grounded battery box simultaneously, they created a dead short circuit across the battery with zero resistance. Hundreds of amps flowed instantly.

**The Expert Response:**
Always disconnect the Negative terminal first. Once the negative is disconnected, the airframe is no longer part of the circuit. If your wrench then touches the Positive terminal and the airframe, nothing happens.
