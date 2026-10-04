| # | Questions | Answers | Objective | Function | Constraint |
|---|---|---|:---:|:---:|:---:|
| 1 | What is the main purpose of the robot? | To automatically sweep and collect dust from domestic floors with minimal human intervention. | Yes | Yes | |
| 2 | Where will the robot be primarily used? | On smooth indoor surfaces like marble, wood, and tiles. | Yes | | |
| 3 | What is the maximum manufacturing budget for the robot? | The total component cost must not exceed ₹4000. | Yes | | Yes |
| 4 | What should be the maximum weight of the portable bot? | It should weigh less than 3 kg to ensure easy lifting and carrying. | | | Yes |
| 5 | How will the bot physically move across the floor? | By using DC gear motors connected to rubber-grip drive wheels. | | | |
| 6 | What primary cleaning mechanism will the robot use? | High-speed rotating side brushes to agitate and sweep dirt inward. | Yes | Yes | |
| 7 | How will the robot collect and store the swept dust? | Using a motorized central brush that sweeps dirt directly into a removable bin. | | Yes | |
| 8 | What is the required capacity of the dust collection bin? | The dustbin must have a minimum volume capacity of 400 ml. | Yes | | Yes |
| 9 | What is the required capacity of the dust collection bin? | The total height of the robot must be strictly under 10 cm. | | | Yes |
| 10 | How will the bot detect obstacles in its path? | Using HC-SR04 ultrasonic sensors mounted on the front bumper. | | Yes | |
| 11 | How long must the robot operate on a single charge? | It must run continuously for at least 2 hours (120 minutes). | Yes | | Yes |
| 12 | What electrical power source will drive the bot? | A rechargeable 12V Lithium-ion battery pack. | | Yes | |
| 13 | What is the maximum acceptable noise level during operation? | The noise produced must be below 65 dB to avoid disturbing users. | Yes | | Yes |
| 14 | What acts as the central brain/controller of the robot? | A programmable Arduino Uno or ESP32 microcontroller board. | | Yes | |
| 15 | How much floor area should it clean in one battery cycle? | It should cover a minimum area of 500 square feet before recharging. | | | Yes |
| 16 | How will the user power on or interact with the bot? | Through a physical toggle switch and visual LED status indicators. | | Yes | |
| 17 | How efficiently must the robot filter exhaust air? | It must trap particles using a filter with at least 95% efficiency to prevent dust redistribution. | yes | Yes | Yes |
| 18 | What is the maximum time allowed for a full battery recharge? | The battery must fully recharge from 0% to 100% within 3 hours. | | | Yes |
| 19 | What is the required speed for the rotating side brushes? | The side brushes must operate at a fixed speed of 150 RPM for optimal dust sweeping. | | Yes | Yes |
| 20 | How frequently should the dustbin require emptying by the user? | The bin volume should allow emptying only once after 3 cleaning cycles. | | | Yes |
| 21 | What should be the outer body shape of the robot? | A circular chassis design to prevent getting stuck in tight corners. | Yes | Yes | |
| 22 | What is the maximum operating voltage for the motor driver? | The electrical system must safely operate under a strict 12V DC limit. | | | Yes |

---

## Problem Definintion

To design and develop a compact, portable and low cost floor cleaning robot that can automatically sweep and mop smooth indoor floors with minimal human intervention. The robot should be lightweight, operate safely on a rechargeable 12V battery, detect and avoid obstacles, collect dust, and mop the floor using a controlled water supply. It should have a compact circular design with a height below 10cm so that it can clean under furniture, while providing at least 2 hours of continuous operation within a limited manufacturing budget.

**1. OBJECTIVES:** Develop a low-cost automatic floor cleaning machine that efficiently cleans smooth indoor floors with minimal human intervention, using an effective brush mechanism and dust collection system, while achieving long operating time, adequate cleaning coverage, low noise, efficient filtration, and safe 12 V operation.
To develop a low-cost automatic floor cleaning machine that efficiently cleans smooth indoor floors with minimal human intervention.

    To integrate an effective brush mechanism and dust collection system for superior particulate removal.

    To achieve a long continuous operating time of at least 2 hours on a single charge.

    To ensure comprehensive cleaning coverage and efficient exhaust air filtration.

    To maintain low operating noise and safe 12V battery operation.


**2. FUNCTIONS:** To develop a floor cleaning machine that can sweep and collect dust, use a rotating brush mechanism, store the collected dust, detect obstacles, operate continuously, control operating noise, clean the required floor area, filter exhaust air, maintain the required brush speed, and prevent the machine from getting stuck.
The machine should be capable of sweeping and collecting dust from smooth indoor floors.

    The machine should mop the floor using a controlled water supply system.

    The machine should utilize a rotating brush mechanism for active debris agitation.

    The machine should store the collected dust securely within an onboard bin.

    The machine should detect obstacles and execute avoidance routines to prevent getting stuck.

    The machine should operate continuously for at least 2 hours while maintaining required brush speeds.

    The machine should control operating noise and filter exhaust air effectively.


**3. CONSTRAINTS:** To develop a floor cleaning machine that operates within the specified constraints of weight, movement, dust-bin capacity, operating time, noise level, filtration efficiency, battery recharge time, brush speed, dust-bin emptying frequency, and a suitable outer body design.
 Dimensions & Height: The robot must feature a compact circular design with a total height strictly below 10 cm to ensure it can clean underneath furniture.

    Power & Safety: The machine must operate safely using a rechargeable 12V battery pack.

    Operating Time: The system must provide at least 2 hours of continuous operation on a single charge.

    Cost & Portability: The total manufacturing budget and weight must remain low to ensure a lightweight, low-cost, and portable device.

    Operational Limits: The machine must operate within specified constraints regarding movement capability, dust-bin capacity, noise levels, filtration efficiency, battery recharge time, and brush speed.