# W3 Electrical Fundamentals — What Students Get Wrong
## A Source Engineering Document for CAET Instructors & NotebookLM

> **Purpose**: Electrical theory is where the most exam failures occur. This document targets the conceptual errors that trip students from Ohm's Law through AC fundamentals.

---

## MISCONCEPTION 1: "Voltage is what kills you"
**The Wrong Assumption:** Students say "voltage kills" because they've heard it their whole life.  
**The Truth:** **Current kills.** Voltage drives current through resistance (V = IR). Your body's resistance varies from ~100kΩ (dry skin) to ~1kΩ (wet/broken skin). At 28VDC with wet hands: I = 28V / 1,000Ω = 28mA — that's in the **ventricular fibrillation range** (15-100mA). So 28V can absolutely be lethal in the right conditions. But it's the CURRENT through the heart that stops it, not the voltage itself.  
**The Exam Trap:** "What determines the severity of an electrical shock?" The answer is **current through the body**, not voltage.

## MISCONCEPTION 2: "Circuit breakers protect the equipment"
**The Wrong Assumption:** Students think the circuit breaker is there to protect the avionics box at the other end of the wire.  
**The Truth:** Circuit breakers protect **the wire**. They're sized to trip before the wire overheats and its insulation melts, which would cause a fire inside the aircraft structure where you can't see it. The avionics equipment has its own internal fuses and protection circuits. If you size a breaker based on the equipment's current draw instead of the wire's ampacity rating, you've just created a fire hazard — the wire melts before the breaker trips.  
**The Exam Trap:** "What does a circuit breaker protect?" Answer: **The wire/conductor.** NOT the equipment.

## MISCONCEPTION 3: "In a parallel circuit, voltage divides between branches"
**The Wrong Assumption:** Students confuse the behavior of series and parallel circuits.  
**The Truth:**
- **Series**: Current is the SAME everywhere. Voltage DIVIDES across components proportional to their resistance.
- **Parallel**: Voltage is the SAME across every branch. Current DIVIDES between branches inversely proportional to resistance.

**Memory device:** "**S**eries = **S**ame current. **P**arallel = **P**ressure (voltage) is the same."

**The killer question:** "What happens to total resistance when you add a resistor in parallel?" Answer: Total resistance **decreases** (more paths = less total resistance). Students always answer "increases" because more components feels like more resistance.

## MISCONCEPTION 4: "The battery disconnect sequence doesn't matter"
**The Wrong Assumption:** Students think you can disconnect battery cables in any order.  
**The Truth:** The sequence is critical:
- **Disconnect: Negative first, then positive** (N.O.F.F. — Negative Off First, Folks)
- **Reconnect: Positive first, then negative**

**Why?** The aircraft structure is the negative ground return. If you disconnect positive first while negative is still connected, and your wrench touches the airframe, you create a short circuit through the wrench — massive current, arc flash, potential fire. Disconnecting negative first breaks the circuit path, so if your wrench touches anything, there's no complete circuit.  
**Memory device:** **N.O.F.F.** = Negative Off First, Folks

## MISCONCEPTION 5: "A bus is just a wire that goes to multiple things"
**The Wrong Assumption:** Students think all buses are the same — just distribution points.  
**The Truth:** Modern aircraft have multiple electrically ISOLATED buses for a reason:
- **Main Bus**: Powers everything. Fed by the alternator/generator.
- **Avionics Bus**: Powers only avionics. Isolated via the **Avionics Master Switch** to protect sensitive electronics from the massive voltage transients that occur during engine start (starter motor can pull 200+ amps, causing voltage sags and spikes).
- **Essential Bus**: Powers flight-critical instruments. Has backup battery power.
- **Emergency Bus**: Absolute minimum instruments. Connected directly to the battery.

**The Exam Trap:** "Why does the Avionics Master Switch exist?" Answer: To protect sensitive avionics from **starter motor transient voltages**, NOT just as an on/off switch.

## MISCONCEPTION 6: "Alternators produce DC directly"
**The Wrong Assumption:** Students think because the aircraft electrical system is 28VDC, the alternator must produce DC.  
**The Truth:** Alternators produce **AC**. The output is then **rectified** to DC by an internal diode bridge (3-phase full-wave rectifier, typically 6 diodes). The voltage regulator controls the field winding current to maintain stable 28VDC output regardless of engine RPM. When a rectifier diode fails, **AC ripple leaks into the DC bus** — this shows up as a whine in the headset that changes pitch with engine RPM, which is one of the most common squawks technicians encounter.

## MISCONCEPTION 7: "Power factor doesn't apply to avionics"
**The Wrong Assumption:** Students skip AC concepts because "the bus is DC."  
**The Truth:** While the main distribution is 28VDC, many aircraft systems use AC:
- 400Hz AC for gyro instruments (older aircraft)
- 115VAC for larger loads (pumps, heaters)
- Inverters convert DC→AC for these loads
Understanding **reactance** (capacitive and inductive), **impedance**, and **power factor** is essential for troubleshooting AC-powered instruments and understanding why a motor draws more current at startup (inductive reactance is low at low frequency/startup).

---

## FORMULAS TO MEMORIZE

| Formula | What It Solves | Example |
|---------|---------------|---------|
| **V = I × R** | Any Ohm's Law question | 28V bus, 4Ω load → I = 7A |
| **P = V × I** | Power consumption | 28V bus, 2A draw → 56W |
| **P = I² × R** | Power dissipated in a wire | 7A through 0.5Ω wire → 24.5W heat |
| **R_total (series) = R1 + R2 + R3** | Total series resistance | 10Ω + 20Ω + 30Ω = 60Ω |
| **1/R_total = 1/R1 + 1/R2** | Total parallel resistance | Two 100Ω in parallel = 50Ω |

## RULES THAT CATCH STUDENTS

| Rule | Why Students Get It Wrong |
|------|--------------------------|
| Breakers protect the wire | They assume it's the equipment |
| Disconnect negative first | They think order doesn't matter |
| Adding parallel resistance LOWERS total R | Intuition says more = more |
| Alternators make AC, not DC | The bus is DC so they assume the source is |
| Avionics Master exists for transient protection | They think it's just a power switch |
