Broo 😂❤️ Full **EXP 5** ready-ah kudukuren. Un friend record format-la same headings maintain panni, project, algorithm, prompts, AI outputs, comparison scores, analysis, validation ellame different-ah change panniruken.

# **EXP 5 – COMPARING PROMPTING TECHNIQUES THROUGH ENGINEERING PROBLEM-SOLVING SCENARIOS**

## **AIM**

To compare different prompting techniques and evaluate their effectiveness in solving real-world engineering problems using Artificial Intelligence. The experiment focuses on analysing how different prompt structures influence the relevance, accuracy, clarity and completeness of AI-generated solutions.

## **AI TOOLS REQUIRED**

- ChatGPT
- Python
- ESP32
- Ultrasonic Sensor
- IoT Dashboard

## **EXPERIMENT OVERVIEW**

In this experiment, an engineering problem is selected and given to an AI system using different prompting techniques. The generated responses are collected and compared based on relevance, accuracy, completeness, clarity, feasibility and usefulness.

The main objective is to understand how different prompting techniques improve AI-generated engineering solutions.

## **EXPERIMENT PROCEDURE**

**Step 1 – Select the Engineering Problem**

Choose an engineering problem related to a real-world application.

**Step 2 – Write the Base Prompt**

Prepare a simple prompt describing the selected problem.

**Step 3 – Apply Different Prompting Techniques**

Rewrite the same problem using different prompting techniques:

1. Straightforward Prompting
2. Role-Based Prompting
3. Context-Based Prompting
4. Step-by-Step Prompting
5. Constraint-Based Prompting
6. Few-Shot Prompting

**Step 4 – Generate AI Responses**

Enter each prompt into ChatGPT and record the generated responses.

**Step 5 – Evaluate the Responses**

Compare the responses based on quality, accuracy, depth and practical usefulness.

**Step 6 – Select the Best Technique**

Identify the prompting technique that produces the most useful engineering solution.

## **DELIVERABLES**

- Project title and problem statement.
- Selected engineering scenario.
- Base prompt.
- Different improved prompts.
- AI-generated outputs.
- Comparison and evaluation table.
- Analysis and observations.
- Final selected prompting technique.
- Engineering validation.

# **STUDENT SUBMISSION FORMAT**

## **1. Project Title**

**IoT-Based Smart Parking Slot Detection and Availability Monitoring System**

## **2. Problem Statement**

Finding an available parking space in crowded places such as shopping malls, colleges and commercial buildings is difficult. Drivers spend more time searching for empty parking spaces, resulting in traffic congestion and fuel wastage.

The proposed system uses IoT technology to identify available parking slots automatically. Sensors detect the presence of vehicles and update the parking information through an online dashboard.

## **3. Selected Engineering Scenario**

Develop a smart parking system using the following components:

- ESP32 microcontroller.
- Ultrasonic sensors.
- IR sensors.
- Python programming.
- IoT dashboard.
- LED indicators.

[car parking system using IoT | ESP32 | Raspberr...](https://images.openai.com/static-rsc-4/sX4jlsS9m1TwTqj-m5PrMUWcv-8xfIjFAF3SpaYzxq8SRJF8CgwDMjutHhZC6xyu1IhS1nwYFCWpFrZvh2_nFpo7UQ4ADLWASqhmimt0j2m72y72FKxSdAQefmSZi9NltriZYl3TTfil0fROFdVo3gnTxBhDpwe_tV652lKpAho?purpose=inline)

[scoop.it](https://www.scoop.it/topic/raspberry-pi/p/4161240414/2024/09/23/car-parking-system-using-iot-esp32?utm_source=chatgpt.com)

## **4. Base Prompt (Straightforward Prompt)**

**Prompt:**

Suggest a method to identify available parking spaces using IoT technology.

**Sample AI-Generated Output:**

A smart parking system can be developed using ultrasonic sensors and an ESP32 microcontroller. Sensors detect whether a vehicle is present in a parking space. The controller processes the sensor readings and updates the availability status on an IoT dashboard.

## **5. Improved Prompts Using Different Techniques**

### **Technique 1 – Role-Based Prompting**

**Prompt:**

Act as an IoT system designer. Design a smart parking management system using ESP32 and ultrasonic sensors. Explain the components, connections, working process and monitoring method.

**Sample AI Output:**

1. Use ESP32 as the main processing unit.
2. Install ultrasonic sensors in individual parking slots.
3. Measure the distance between the sensor and nearby objects.
4. Identify vehicle presence based on the measured distance.
5. Display parking status using LED indicators.
6. Send parking information to an IoT dashboard.

### **Technique 2 – Context-Based Prompting**

**Prompt:**

I am developing a college-level smart parking project. The system should identify empty parking spaces and display the available slots to drivers. The project uses ESP32, ultrasonic sensors and Python. Suggest a suitable system design with a simple implementation method.

**Sample AI Output:**

The system can be divided into four main modules:

1. **Detection Module:** Sensors identify the presence of vehicles.
2. **Processing Module:** ESP32 processes the sensor readings.
3. **Communication Module:** Parking information is transmitted using Wi-Fi.
4. **Display Module:** An IoT dashboard displays available and occupied slots.

The system can also maintain a record of parking availability.

### **Technique 3 – Step-by-Step Prompting**

**Prompt:**

Explain how to develop an IoT-based smart parking system step by step. Include component selection, sensor installation, ESP32 programming, vehicle detection, dashboard integration and system testing.

**Sample AI Output:**

1. Identify the parking management requirements.
2. Select ESP32 and suitable ultrasonic sensors.
3. Install sensors in each parking slot.
4. Connect sensors to the ESP32.
5. Read distance measurements from the sensors.
6. Develop the vehicle detection logic.
7. Connect the controller to Wi-Fi.
8. Display parking status on the dashboard.
9. Test the system using different vehicle positions.
10. Verify the accuracy of parking detection.

### **Technique 4 – Constraint-Based Prompting**

**Prompt:**

Design a smart parking system using ESP32 and ultrasonic sensors with a hardware budget below ₹2,000. Use simple Python programming and avoid expensive cloud services. Explain the system architecture and suggest an affordable implementation method.

**Sample AI Output:**

A low-cost smart parking prototype can be developed using an ESP32 board and ultrasonic sensors. A local monitoring application can display parking availability.

The system can use a predefined distance threshold to detect vehicle presence. LED indicators can show the status of each parking slot. A local dashboard can be used instead of a paid cloud platform.

Actual component prices should be verified before purchasing.

### **Technique 5 – Few-Shot Prompting**

**Prompt:**

Consider the following examples:

- Example 1: Sensor detects a nearby vehicle → Parking slot occupied.
- Example 2: Sensor detects no vehicle within the detection range → Parking slot available.
- Example 3: Sensor reading is invalid → Display sensor error.

Based on these examples, design a parking slot detection system using ESP32. Explain how the system identifies each condition.

**Sample AI Output:**

The system can classify parking conditions using sensor distance measurements.

- If the measured distance is below the predefined threshold, the slot is marked as occupied.
- If the distance is above the threshold, the slot is marked as available.
- If the sensor provides an invalid reading, the system displays an error message.

The parking status is updated continuously on the monitoring dashboard.

# **6. Algorithm and Output**

## **Algorithm: Smart Parking Slot Detection**

1. Start the system.
2. Initialize the ESP32 microcontroller.
3. Configure ultrasonic sensors and LED indicators.
4. Set the total number of parking slots to five.
5. Read the distance values from all sensors.
6. Check whether the sensor readings are valid.
7. Compare each distance value with the predefined threshold.
8. If the distance is less than 10 cm, mark the slot as occupied.
9. Otherwise, mark the slot as available.
10. Count the occupied and available parking slots.
11. Display the status using red and green LED indicators.
12. Send the updated information to the IoT dashboard.
13. Repeat the process continuously.
14. Stop the system when switched OFF.

## **Pseudocode**

```
START

Initialize ESP32
Initialize ultrasonic sensors
Initialize LED indicators

SET total_slots = 5
SET threshold = 10

WHILE system is ON:

    occupied = 0
    available = 0

    FOR slot = 1 TO 5:

        Read sensor distance

        IF reading is invalid:
            Display SENSOR ERROR

        ELSE IF distance < threshold:
            Display OCCUPIED
            Turn ON RED LED
            occupied = occupied + 1

        ELSE:
            Display AVAILABLE
            Turn ON GREEN LED
            available = available + 1

        END IF

    END FOR

    Display occupied slots
    Display available slots

    Update IoT dashboard

END WHILE

STOP
```

## **Sample Input**

| Parking slot | Sensor distance |
| ------------ | --------------- |
| Slot 1       | 7 cm            |
| Slot 2       | 25 cm           |
| Slot 3       | 4 cm            |
| Slot 4       | 32 cm           |
| Slot 5       | 12 cm           |

## **Sample Output**

```
SMART PARKING SYSTEM
----------------------------

Slot 1 : OCCUPIED
Slot 2 : AVAILABLE
Slot 3 : OCCUPIED
Slot 4 : AVAILABLE
Slot 5 : AVAILABLE

----------------------------
Total Slots     : 5
Occupied Slots  : 2
Available Slots : 3
----------------------------

Red LED   : ON
Green LED : ON

Dashboard Updated Successfully
Parking Monitoring Active
```

[Smart Parking Solutions for Commercial & Public Spaces | ParkSense](https://images.openai.com/static-rsc-4/N9zUOA-CIyh92qfpkjA1gKxk9NWbN17DAfPsCSxZqOlBRPb8Wr4xClwzfaP_ZLglLcPgFinXwnbX7A4hX6XGKp4JtKWBbLy-P1wSI-7IATY7buRe-_rnPtR6cqQTKY15x6uclR1LqO0qvrBiScyp2khcE5UN00iyNj-z3nMEN-E?purpose=inline)

[innoway.co.in](https://www.innoway.co.in/blog/smart-parking-solutions-for-commercial-and-public-spaces-redefined-by-parksense?utm_source=chatgpt.com)

# **7. Comparison and Evaluation Table**

The following scores are illustrative evaluation scores based on a scale of 1 to 5.

| Evaluation criteria | Straightforward | Role-based | Context-based | Step-by-step | Constraint-based | Few-shot |
| ------------------- | --------------- | ---------- | ------------- | ------------ | ---------------- | -------- |
| Relevance           | 3               | 4          | 5             | 5            | 4                | 4        |
| Accuracy            | 3               | 4          | 4             | 5            | 4                | 4        |
| Completeness        | 2               | 4          | 5             | 5            | 4                | 4        |
| Clarity             | 3               | 4          | 4             | 5            | 5                | 4        |
| Feasibility         | 3               | 4          | 4             | 4            | 5                | 4        |
| Usefulness          | 2               | 4          | 5             | 5            | 4                | 4        |
| **Total / 30**      | **16**          | **24**     | **27**        | **29**       | **26**           | **24**   |

# **8. Analysis and Observations**

1. Straightforward prompting generated a basic explanation of the smart parking system.
2. Role-based prompting provided technically focused information about sensors and controllers.
3. Context-based prompting generated solutions according to the college project requirements.
4. Step-by-step prompting provided a clear development procedure.
5. Constraint-based prompting suggested an affordable system design within the given budget.
6. Few-shot prompting helped the AI understand different parking conditions through examples.

**Overall observation:**

Step-by-step prompting achieved the highest illustrative score because it provided a complete and organized implementation procedure. Constraint-based prompting was useful for developing a low-cost prototype.

# **9. Final Selected Prompting Technique**

**Selected Technique: Step-by-Step Prompting**

Step-by-step prompting is selected because it provides a structured explanation of the complete engineering process, from component selection to system testing.

It also makes the implementation easier for students to understand and follow.

# **10. Refined / Final Prompt**

**Final Prompt:**

Act as an experienced IoT engineer. I am developing an IoT-based smart parking slot detection and availability monitoring system using ESP32, ultrasonic sensors and Python.

Help me develop the project by following these steps:

1. Identify the parking management problem.
2. List the hardware and software requirements.
3. Explain the circuit connections.
4. Design the system architecture.
5. Develop the parking slot detection algorithm.
6. Explain how ultrasonic sensors detect vehicles.
7. Generate suitable ESP32 programming code.
8. Explain how to connect the system to an IoT dashboard.
9. Prepare test cases for occupied and available parking slots.
10. Explain the limitations and possible improvements.

Keep the project suitable for a college-level engineering prototype. Use affordable components and provide simple explanations with practical examples.

# **11. Engineering Validation**

The proposed system can be validated using the following test cases.

| Test case                 | Expected result           |
| ------------------------- | ------------------------- |
| Empty parking slot        | Available                 |
| Vehicle parked in slot    | Occupied                  |
| Vehicle removed from slot | Available                 |
| Multiple vehicles parked  | Correct occupied count    |
| Sensor disconnected       | Sensor error              |
| Wi-Fi disconnected        | Local detection continues |

**Validation methods:**

- Check the sensor readings at different distances.
- Verify vehicle detection in each parking slot.
- Compare the displayed status with the actual parking condition.
- Test the system with multiple vehicles.
- Verify dashboard updates.
- Calculate detection accuracy using test results.
- Check the system under different lighting and environmental conditions.

# **12. Conclusion**

This experiment demonstrates that different prompting techniques produce different levels of quality in AI-generated engineering solutions. Straightforward prompting provides general information, whereas role-based, context-based, step-by-step, constraint-based and few-shot prompting generate more detailed and useful responses.

Step-by-step prompting achieved the highest illustrative evaluation score in this experiment. It provided a clear and structured approach for developing the IoT-based smart parking system.

The experiment concludes that selecting a suitable prompting technique improves the effectiveness of AI in engineering problem-solving.

# **RESULT**

Thus, different prompting techniques were applied to the IoT-Based Smart Parking Slot Detection and Availability Monitoring System. The generated outputs were compared and evaluated successfully. Step-by-step prompting was identified as the most effective technique for this selected engineering scenario.
