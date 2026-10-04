# ED4-PA: Product Architecture

## Activity 2.1 & 2.2: Functional Clustering & Subsystem List

| SL. No. | Subsystem | Functional Clustering |
| :---: | :--- | :--- |
| **1** | **Clean Floor** | Dust collection, sweeping, agitation, filtering |
| **2** | **Locomotion** | Movement, steering, stability, speed control |
| **3** | **Navigation** | Obstacle detection, distance calculation, collision avoidance, wall proximity |
| **4** | **Indications** | User interface switches, status LEDs, stall alerts, logic distribution |
| **5** | **Casing** | Modular housing, dustbin sealing, component mounting, impact protection |

---

## Activity 3: Interaction Details

### Subsystem 1: Clean Floor
*(Components: Side Sweeping, Main Brush Agitation, Debris Routing, Exhaust Filtering)*

| Interaction Type | Status | Interaction Details |
| :--- | :---: | :--- |
| **Spatial** | Yes | Physical connection and precise positioning of brushes and filter. |
| **Data** | - | No data exchange. |
| **Material** | Yes | Dust, hair, and debris transfer through the physical mechanism. |

---

### Subsystem 2: Locomotion
*(Components: Forward/Reverse, Differential Steering, 3-Point Stability, PWM Speed Control)*

| Interaction Type | Status | Interaction Details |
| :--- | :---: | :--- |
| **Spatial** | Yes | Physical positioning of JGA25 motors, L298N driver, and caster wheel. |
| **Data** | Yes | Control signals (PWM) exchanged for direction and motor speed. |
| **Material** | - | No material transfer; only mechanical motion and torque. |

---

### Subsystem 3: Navigation
*(Components: Obstacle Detection, Distance Calculation, Collision Avoidance, Wall Proximity)*

| Interaction Type | Status | Interaction Details |
| :--- | :---: | :--- |
| **Spatial** | Yes | HC-SR04 sensors are physically positioned around the front bumper. |
| **Data** | Yes | Sensor Trigger/Echo data directly guides the ESP32 navigation logic. |
| **Material** | - | No material transfer. |

---

### Subsystem 4: Indications
*(Components: On/Off UI Switch, System Status LED, Motor Stall Alert, Logic Distribution)*

| Interaction Type | Status | Interaction Details |
| :--- | :---: | :--- |
| **Spatial** | Yes | User interface components are physically connected to the top casing. |
| **Data** | Yes | Digital HIGH/LOW command flags and status signals are exchanged. |
| **Material** | - | No material transfer; only electrical current and signal flow. |

---

### Subsystem 5: Casing
*(Components: Modular Kit Housing, Dustbin Sealing, Component Mounting, Impact Protection)*

| Interaction Type | Status | Interaction Details |
| :--- | :---: | :--- |
| **Spatial** | Yes | 3D-printed chassis parts are physically fastened together to hold all modules. |
| **Data** | - | No direct data exchange with the physical plastic casing. |
| **Material** | Yes *(Dustbin Sealing)* | Airtight sealing prevents collected dust material from escaping. |
<img width="1264" height="843" alt="finalFlowChart" src="https://github.com/user-attachments/assets/dc3dfc3e-3708-4156-b3ea-06663e22bd01" />
