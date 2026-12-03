# Instructor Guide — Lesson 1.3: Electricity, Switches, and Transistors

## Placement and purpose
This lesson gives beginning software students a physically grounded but deliberately bounded model of digital computation. It is not an electronics-construction laboratory and does not authorize work on energized equipment.

## Expected time
- Reading and simulations: 90–120 minutes
- Guided observation and practice: 60–90 minutes
- Assignment: 90–150 minutes

## Prerequisites
Students should be able to define a computer, data, instruction, state, hardware, software, firmware, operating system, and interface from Lessons 1.1–1.2.

## Required mastery
- Knowledge check: at least 80%
- Assignment: at least 80/100
- No critical safety misconception
- No conflation of voltage with current
- No claim that a logical bit is literally a physical number inside a wire
- Student can explain why the transistor-as-switch analogy is useful and incomplete

## Teaching sequence
1. Establish safety and scope.
2. Introduce charge, current, voltage, resistance, and power.
3. Use the complete-path simulation.
4. Introduce voltage ranges and undefined regions before discussing bits.
5. Present the transistor as a controlled semiconductor device.
6. Build the NOT-gate abstraction.
7. Return to software through timing, validation, resources, and layered diagnosis.

## Answers and indicators
- Ideal calculations: 5 V / 1,000 Ω = 5 mA; 9 V / 3,000 Ω = 3 mA; 3.3 V / 330 Ω = 10 mA.
- Knowledge check: 1-B, 2-A, 3-C, 4-A, 5-B, 6-C, 7-A, 8-A, 9-B, 10-C.
- Bounce: acceptable evidence includes timestamp logging or instrument observation under qualified supervision. Acceptable software mitigation includes a requirement-appropriate debounce interval or state machine.
- Threshold/API transfer: both interpret inputs under explicit rules; electrical thresholds are physical/timing specifications, while API schemas are software contracts.

## Rubric guidance
A polished essay cannot compensate for incorrect physical claims. Deduct heavily for unsafe recommendations, units omitted from all calculations, or treating an analogy as literal fact. Reward explicit separation of observation, inference, simplified model, and real-system limitation.

## Remediation
Use three cards labeled VOLTAGE (difference), CURRENT (rate), and RESISTANCE (opposition). Have the learner narrate the ideal circuit without equations, then use V = IR. Next, use the threshold slider and require the learner to classify 0.5 V, 2.5 V, and 4.5 V. Only then return to transistor switching and NOT logic.

## Accessibility
All simulations have button or keyboard-operable controls and textual state. Do not require color alone to communicate HIGH/LOW, ON/OFF, or correct/incorrect status.
