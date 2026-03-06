# W6 Digital Databus Systems — What Students Get Wrong
## A Source Engineering Document for CAET Instructors & NotebookLM

> **Purpose**: Databuses are the most abstract topic in the CAET. Students can't touch or see data flowing on a bus, so they build wrong mental models. This document dismantles those wrong models.

---

## MISCONCEPTION 1: "ARINC 429 is like Ethernet — everything talks to everything"
**The Wrong Assumption:** Students think ARINC 429 is a multi-device network where any box can talk to any other box.  
**The Truth:** ARINC 429 is a **point-to-point, unidirectional broadcast** system:
- **ONE transmitter** per bus (ONLY one)
- Up to **20 receivers** on that same bus
- Data flows in **ONE direction ONLY** — from the single transmitter to the receivers
- If two boxes need to talk to each other, they need **TWO separate buses** — one in each direction

This is NOT a network. It's a one-way broadcast. Think of it like a radio station: one tower transmits, many radios receive. If you wire two transmitters to one ARINC 429 bus, **the signals collide and corrupt each other** — nothing works.  
**The Exam Trap:** "How many transmitters are allowed on a single ARINC 429 bus?" Answer: **ONE. Always one.**

## MISCONCEPTION 2: "MIL-STD-1553 lets devices talk whenever they want"  
**The Wrong Assumption:** Students think 1553 devices independently decide when to transmit.  
**The Truth:** MIL-STD-1553 uses a strict **command-response protocol** controlled by a **Bus Controller (BC)**:
- The BC is the traffic cop — NOTHING transmits without the BC's permission
- **Remote Terminals (RTs)** only talk when the BC commands them to
- Each RT has a unique **5-bit address** (0-30, with 31 reserved for broadcast)
- The bus is **dual-redundant** — Bus A and Bus B carry identical traffic for fault tolerance

**The #1 troubleshooting tip for 1553:** When an RT isn't responding, check the **address pin-strapping** first. RT addresses are set by physical pins/jumpers on the LRU. Wrong address = the BC commands address 5, but the box thinks it's address 7 = no response.

## MISCONCEPTION 3: "The ARINC 429 label tells you what box sent the data"
**The Wrong Assumption:** Students think the 8-bit label field identifies the source equipment.  
**The Truth:** The label identifies the **parameter type**, not the source. Label 203 (octal) always means "Magnetic Heading" regardless of which box transmitted it. The **SDI (Source/Destination Identifier)** field (bits 9-10) can optionally identify which of multiple boxes sent the data, but the label itself is about WHAT the data is, not WHO sent it.

**ARINC 429 32-bit word structure:**

| Bits | Field | Purpose |
|------|-------|---------|
| 1-8 | **Label** | Parameter type (in OCTAL) |
| 9-10 | **SDI** | Source/Destination ID |
| 11-28 | **Data** | The actual value (BNR or BCD format) |
| 29-30 | **SSM** | Sign/Status Matrix (data validity) |
| 31 | **Parity** | Odd parity error detection |
| 32 | *Pad* | Always zero |

**The Exam Trap:** "What does the ARINC 429 label field identify?" Answer: **The parameter type (what data is being sent)**, NOT the transmitting equipment.

## MISCONCEPTION 4: "RS-232 is the same as ARINC 429"
**The Wrong Assumption:** Students see serial data lines and assume all serial protocols work the same way.  
**The Truth:** RS-232 and ARINC 429 are fundamentally different:

| Feature | ARINC 429 | RS-232 |
|---------|-----------|--------|
| Physical layer | Differential twisted pair | Single-ended |
| Direction | Unidirectional ONLY | Full-duplex (TX + RX lines) |
| Voltage levels | ±10V differential (bipolar) | ±3V to ±15V |
| Speed | 12.5 kbps (Low) or 100 kbps (High) | Up to 115.2 kbps |
| Topology | 1 transmitter → up to 20 receivers | Point-to-point, 1:1 |
| Word size | 32 bits fixed | Variable (5-9 data bits) |
| Error checking | Odd parity (bit 31) | Optional parity |
| Aircraft use | Inter-LRU data exchange | Maintenance laptop connections, GPS data output |

## MISCONCEPTION 5: "If the databus is working, all the data is correct"
**The Wrong Assumption:** Students think bus integrity = data accuracy.  
**The Truth:** The bus can be electrically perfect while transmitting completely wrong data. Databus troubleshooting has TWO layers:
1. **Physical layer**: Is the signal present? Correct amplitude? Correct timing? (Oscilloscope verification)
2. **Protocol/data layer**: Is the correct LABEL being transmitted? Is the data VALID (check SSM field)? Is it the right VALUE?

A common failure: an LRU transmits label 203 (heading) with perfect electrical signal characteristics, but the data field reads 000.0° even though the aircraft is pointed east. The bus works. The data is wrong. Different problem, different fix.

## MISCONCEPTION 6: "Bus speed doesn't matter for troubleshooting"
**The Wrong Assumption:** Students ignore the speed specification when testing.  
**The Truth:** ARINC 429 runs at two specific speeds:
- **Low speed**: 12.5 kbps (12,500 bits per second)
- **High speed**: 100 kbps (100,000 bits per second)

If you configure your bus analyzer or oscilloscope for the wrong speed, you'll either see garbage data or miss messages entirely. Most modern avionics (FMS, GPS, EFIS) use high speed. Older systems and simple data (fuel quantity, engine instruments) often use low speed. **Always verify the speed specification in the ICD (Interface Control Document) before testing.**

---

## TROUBLESHOOTING DECISION TREE

```
Bus fault suspected
├── Check physical layer first
│   ├── Oscilloscope on bus lines
│   │   ├── No signal → Transmitter dead or wiring open
│   │   ├── Weak/distorted signal → Termination resistor issue, cable damage
│   │   └── Signal present and clean → Physical layer OK, check protocol
│   └── Check 429 bus voltage: should be ±10V differential (±5V per line)
└── Check protocol layer
    ├── Bus analyzer captures
    │   ├── All labels present? → Missing = transmitter config or failure
    │   ├── SSM fields valid? → Invalid = source sensor problem
    │   └── Data values correct? → Wrong = source equipment recalibration
    └── For 1553: verify RT addresses match ICD pin-strapping table
```

## NUMBERS TO MEMORIZE
- ARINC 429 word: **32 bits** (8 label + 2 SDI + 18 data + 2 SSM + 1 parity + 1 pad)
- ARINC 429 speeds: **12.5 kbps** (low) and **100 kbps** (high)
- ARINC 429 bus voltage: **±10V differential**
- ARINC 429 max receivers: **20** per bus
- ARINC 429 transmitters per bus: **ONE**
- MIL-STD-1553 RT addresses: **0-30** (5-bit), 31 = broadcast
- MIL-STD-1553 bus: **Dual redundant** (A and B)
- Labels are in **OCTAL** (not decimal, not hex)
