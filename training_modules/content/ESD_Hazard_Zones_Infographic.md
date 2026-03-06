# CAET Visual Map: ESD Hazard Zones & Mitigation Techniques

## The Invisible Threat
Electrostatic Discharge (ESD) is the hidden killer of modern avionics. A discharge as low as **20 Volts** can irreparably damage a Line Replaceable Unit (LRU) microchip, yet a human cannot even feel a shock until it reaches **3,000 Volts**.

---

## 🛑 Zone 0: Uncontrolled Workspace (The Tarmac / Hangar Floor)
**Risk Level:** EXTREME
**Typical Voltages Generated:** 5,000V - 15,000V
**Environment:** Un-grounded technicians walking across painted concrete, wind blowing across the fuselage, rolling toolboxes with non-conductive wheels.
**Mitigation:** 
- Keep all LRUs inside their static-shielding transport bags (Faraday cages).
- Never open a shielded bag on the hangar floor.
- Ensure the aircraft itself is properly grounded before removing/installing sensitive LRUs.

---

## ⚠️ Zone 1: The Transition Area (Shop Entrance / Parts Counter)
**Risk Level:** HIGH
**Typical Voltages Generated:** 1,000V - 5,000V
**Environment:** Technicians handing off parts to inspectors. Un-grounded carts, plastic bubble wrap, or styrofoam nearby.
**Mitigation:**
- Parts must remain in sealed electrostatic shielding bags (silver/metalized).
- *Pink Poly* bags are ONLY antistatic (they do not generate a charge), but they DO NOT shield from an external strike.
- No tape, standard plastics, or synthetic clothing should ever touch an exposed LRU.

---

## ✅ Zone 2: The ESD Protected Area (EPA) / Avionics Bench
**Risk Level:** CONTROLLED
**Typical Voltages Generated:** < 100V
**Environment:** A dedicated, grounded workstation designed to slowly bleed off static charges.
**Mitigation & Required Equipment:**
1. **Grounded Work Surface (Static Dissipative Mat):** Resistance usually between 1 Megohm - 1000 Megohms. Must be connected to a common point ground.
2. **Wrist Strap:** The **most critical** piece of primary PPE. It contains a 1 Megohm safety resistor to protect the technician from line voltage while slowly bleeding off static to ground.
3. **Common Point Ground:** Both the mat and the wrist strap must tie to a single common earth ground point to ensure everything is at the exact same electrical potential.
4. **ESD Smocks:** Worn to cover personal clothing (which acts as an insulator and holds massive static fields).
5. **Ionizers:** Used to neutralize charges on insulative materials (like certain plastics) that cannot be directly grounded.

---

## 🛠️ The "Golden Rules" of ESD Mitigation
> **1. Ground Yourself FIRST:** Never touch a sensitive component or board without being verified and grounded via a wrist strap.
> **2. The 1-Megohm Resistor:** Your wrist strap MUST have this. It prevents you from becoming a path to ground if you accidentally touch a live 115VAC circuit on the bench.
> **3. Shielding vs. Antistatic:** Know the difference. Silver bags shield (Faraday Cage). Pink bags are only antistatic (won't generate a charge).
> **4. Verify the EPA:** Test your wrist strap and bench ground daily using a calibrated tester. An EPA is only as good as its weakest ground link.
