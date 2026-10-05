# ED2-CD: Concept Design & Customer-to-Designer Translation

## Activity 1: Customer-to-Designer Function Translation

| Sr. No. | Function from User Perspective | Functions from Designer Perspective |
| :--- | :--- | :--- |
| 1 | Picks up all the dust, crumbs, and hair from the floor. | Generates sufficient mechanical agitation via rotary brushes and inward sweeping motion to collect particulates. |
| 2 | Reaches dirt in tight corners and along the edges of walls. | Utilizes high-RPM extended side brushes to deflect debris from the chassis perimeter into the central collection path. |
| 3 | Doesn't smash into or scratch my furniture. | Incorporates HC-SR04 ultrasonic sensors to measure proximity and execute collision-avoidance logic via the ESP32. |
| 4 | Runs for a long time to clean the entire room on one charge. | Utilizes high-RPM extended side brushes to deflect debris from the chassis perimeter into the central collection path. |
| 5 | Simple to turn on without reading a complex manual. | Employs a one-touch illuminated push-button UI interfaced directly with the master microcontroller. |
| 6 | Easy to empty the collected dirt without making a mess. | Features a modular, quick-release mechanical dustbin cassette that detaches smoothly from the 3D-printed chassis. |
| 7 | Doesn't blow fine dust back into the air while sweeping. | Routes all internal airflow and agitated debris through a high-efficiency pleated particulate filter (HEPA). |
| 8 | Lightweight enough to easily carry up the stairs. | Optimizes the custom 3D-printed circular chassis to support the modular kit while keeping total mass strictly under 3 kg. |
| 9 | Affordable to buy and cheap to fix if it breaks. | Utilizes standardized off-the-shelf 12V DC gear motors and the college-supplied modular kit to keep costs under ₹4000. |
| 10 | Moves smoothly and covers the floor in straight lines. | Implements differential drive kinematics and PWM (Pulse Width Modulation) via the L298N motor drivers for precise steering. |
| 11 | Safely stops if it gets picked up or gets tangled in wires. | Monitors motor current draw to detect stalls, triggering an automatic shut-off safety protocol in the ESP32 logic. |
| 12 | Doesn't take up too much floor space when stored in the closet. | Confines all hardware, motors, and the college modular kit within a highly compact, 350mm diameter O-shape footprint. |

---

## Activity 3: Morphological Chart

| Serial No. | Subfunctions | Means 1 | Means 2 | Means 3 | Means 4 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **power source** | Lithium ion Battery | 12-V Lead acid battery | 8x AA battery holder | 12V Li-Po drone battery |
| **2** | **Cleaning Method** | Robot vacuum rotating side brush | Robot vacuum cylindrical roller brush | 12V DC vacuum suction fan | Static microfiber floor sweeping pad |
| **3** | **Dirt collection** | Curved robot vacuum dustbin | Central cylindrical dust hopper | Disposable paper dust bag | Top loading dirt cassette with HEPA filter |
| **4** | **User Interface/ display** | Illuminated LED push button | OLED Display | Smartphone IOT control interface | Infrared IR remote control |
| **5** | **Navigation/obstacle detection** | HC-SR04 Ultrasonic sensor | Limit switch | IR obstacle avoidance sensor | VL53L0X Time of flight laser sensor |
| **6** | **Locomotion** | JGA25 12-V DC metal gear motor with wheel | N20 micro gear motar with encoder | 4 wheel drive rectangular robot | NEMA 17 stepper motor |
| **7** | **Charging Method** | 3D printed circular robot | Laser cut acrylic robot | Aluminium robot  | MDF wood circular robot |

---
## Activity 4: Concept design Chart

| Serial No. | Subfunctions | Concept 1 | Concept 2 | Concept 3 | Concept 4 | Concept 5 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | Dirt Removal | Rotating Brush | Roller Brush | Mop Pad | Vacuum Suction | 12V Radial Blower Fan |
| **2** | Dirt Collection | Vacuum Suction | Tank Collection | Absorbent Roll | Drainage Channel | Top-Loading Removable Dustbin Cassette |
| **3** | Movement | Manual Push | Motorized Wheels | Caster Wheels | Track Drive | JGA25 High-Torque DC Motors |
| **4** | Control & UI | Push Buttons | Switches | Microcontroller (ESP32) | Bluetooth Connect | ESP32 + LCD Display |
| **5** | Power & Charging | Float Sensor | Battery Holder | Drone Battery | Lead-Acid | 12V Li-ion Battery Pack |
| **6** | Obstacle Detection | Ultrasonic Sensor | IR Sensor | Bumper Switch | LiDAR | HC-SR04 Sensors |

## Function Tree
(<img width="1600" height="558" alt="Functional Tree" src="https://github.com/user-attachments/assets/cec931e1-801e-45ad-9a58-a092c58770ee" />)