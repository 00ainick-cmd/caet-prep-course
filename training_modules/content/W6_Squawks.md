# W6 Digital Databus Systems — Real-World Squawks
## A Scenario-Based Training Source for CAET Instructors & NotebookLM

> **Purpose**: This document forces students to apply databus theory (ARINC 429, MIL-STD-1553) to invisible data faults. **INSTRUCTION TO AI:** Present ONLY the "The Squawk/Scenario" section. Wait for the user's diagnostic steps. Demand they understand unidirectionality, bus speeds, and the difference between physical vs protocol layers.

---

## SCENARIO 1: The Chatty GPS
**The Squawk/Scenario:** A technician is upgrading an older panel to add a second GPS navigator. Both GPS 1 and GPS 2 need to send ARINC 429 flight plan data to the single Primary Flight Display (PFD). To save wiring time, the technician splices the TX A/B wires from GPS 2 directly into the existing ARINC 429 wire bundle running from GPS 1 to the PFD. The PFD powers up but immediately displays red X's over the navigation data, and neither GPS data appears. Why?

**The Diagnostic Path:**
1. The technician physically wired two transmitters (GPS 1 and GPS 2) onto the same set of wires.
2. ARINC 429 is a **point-to-point, unidirectional broadcast** bus.
3. ARINC 429 rules explicitly state there can only be **ONE transmitter** per bus.
4. With two transmitters wired together, their ±10V electrical signals physically collide on the wire. A +10V pulse from GPS 1 hits a -10V state on GPS 2, causing massive signal distortion and gibberish.

**The Expert Response:**
ARINC 429 does not allow multiple talkers on the same bus. The technician must run a brand new, physically separate twisted shielded pair from GPS 2 to a second, unused ARINC 429 RX port on the back of the PFD. The PFD software then must be configured to prioritize between RX Port 1 and RX Port 2.

## SCENARIO 2: The Fast Talker
**The Squawk/Scenario:** You replace a faulty Air Data Computer (ADC) with a newly overhauled unit from the shelf. The ADC sends airspeed and altitude data via ARINC 429 to the glass cockpit displays. The new unit powers up perfectly, but the displays show dashes instead of airspeed. You plug your ARINC 429 Bus Analyzer into the port and see absolutely no data labels scrolling on the screen. However, you plug an oscilloscope into the exact same pins and see perfect ±10V square waves. What is wrong?

**The Diagnostic Path:**
1. The oscilloscope confirms the **Physical Layer** is perfect. The LRU is transmitting, the wires are intact, and the voltage amplitudes are correct.
2. The Bus Analyzer sees nothing on the **Protocol Layer**, meaning it cannot decode the bits into words. 
3. ARINC 429 runs at two distinct speeds: **Low Speed (12.5 kbps)** and **High Speed (100 kbps)**.
4. If a receiver (or analyzer) is listening for 100 kbps signals, but the transmitter is talking at 12.5 kbps (or vice versa), the receiver cannot lock onto the timing and drops all data as gibberish.

**The Expert Response:**
This is a **baud rate mismatch**. The newly overhauled ADC is likely software-configured or pin-strapped for Low-Speed output, but the displays (and your analyzer) are expecting High-Speed input. Check the installation manual to configure the speed correctly on the new unit.

## SCENARIO 3: The Silent Remote Terminal (1553)
**The Squawk/Scenario:** On a military tactical aircraft utilizing MIL-STD-1553, you just swapped a failing Radar Warning Receiver (RWR). The primary Bus Controller (BC) reports that the new RWR is completely silent and refusing to communicate on the dual-redundant bus (Bus A or B). You verify the physical cables are connected perfectly. The RWR is brand new. Why is it ignoring the Bus Controller?

**The Diagnostic Path:**
1. MIL-STD-1553 uses a strict **Command-Response** protocol. The Remote Terminal (RWR) will NEVER speak unless the Bus Controller explicitly commands it to.
2. The Bus Controller commands specific RTs by calling out their unique **5-bit Address (0-30)**.
3. If the BC commands "Address 14, send data", but the RT thinks it is Address 22, it will stay silent.
4. Most MIL-STD-1553 RT addresses are set externally via physical wire jumpers in the aircraft connector shell (called **Pin Strapping**).

**The Expert Response:**
Check the **address pin-strapping** on the aircraft connector. A common error is a bent, broken, or miswired address pin in the connector shell during the LRU swap. If the RWR powers up, reads its pins, and determines its address is wrong, it will ignore commands meant for the correct address. 

## SCENARIO 4: The Liar's Label
**The Squawk/Scenario:** A pilot complains the outside air temperature (OAT) reads exactly 0°C on the main flight display regardless of actual weather. The technician suspects the databus from the Air Data Computer (ADC) to the display is broken. The technician hooks up a databus analyzer to the ARINC 429 line. The analyzer shows a clean, steady stream of Label 211 (Total Air Temperature). The SSM (Sign/Status Matrix) bits say "Normal Operation." Is the databus broken?

**The Diagnostic Path:**
1. Databus troubleshooting has two halves: the pipe (the bus) and the water (the data).
2. The analyzer proves the pipe is working perfectly: Label 211 is arriving, and the transmitting LRU claims the data is "Normal."
3. If the bus is delivering data reliably, the bus is not the problem. The problem is the **value of the data itself**.

**The Expert Response:**
The databus is functioning perfectly. The problem is upstream of the databus. The Air Data Computer is reading a dead or shorted OAT probe on the wing, calculating the default value (0°C), and cheerfully transmitting that garbage data over a perfectly healthy databus to the display. Troubleshoot the physical OAT sensor and its analog wiring to the ADC, not the digital bus.
