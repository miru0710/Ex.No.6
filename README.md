# Ex.No.6 AI-Assisted Programming and Debugging

# Date:11/12/2026
# Register no.:212225220063
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

## AI Tools Required

- ChatGPT
- GitHub
- Python (for proposed implementation and testing)
- Flowchart tool (Draw.io or any similar tool)

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.

## Project Title

**AI-Based Smart Traffic Management System**

## Problem Statement

Traffic congestion is a major problem in cities, especially during peak hours. Traditional traffic signals operate using fixed time intervals without considering the actual number of vehicles on each road.

This can cause unnecessary waiting time, fuel wastage and increased air pollution.

The proposed AI-Based Smart Traffic Management System aims to analyse traffic density using camera images or simulated vehicle data and adjust traffic signal timings based on the number of vehicles on each road.

The system is intended to reduce waiting time, improve traffic flow and make better use of existing road infrastructure.

## Selected Engineering Scenario

**Domain:** Artificial Intelligence and Transportation Engineering

**Scenario:** Developing an intelligent traffic management system that detects traffic density and dynamically controls traffic signals.

### Proposed System Workflow

Problem Identification  
↓  
Requirement Analysis  
↓  
System Architecture  
↓  
Traffic Density Detection  
↓  
Signal Timing Algorithm  
↓  
Python Implementation  
↓  
Testing and Evaluation  
↓  
Documentation

## Base Prompt (Naïve Prompt)

**Prompt:**

"Develop an AI-based smart traffic management system to reduce traffic congestion."

### Expected AI Output

An AI-based smart traffic management system can use cameras and artificial intelligence to detect the number of vehicles on roads. Based on traffic density, the system can automatically adjust traffic signal timings.

For example, roads with more vehicles can receive longer green signal durations, while roads with fewer vehicles can receive shorter durations. This can help reduce traffic congestion and waiting time.

## Different Prompting Techniques

The same engineering problem is given to ChatGPT using five different prompting techniques.

### Technique 1 – Straightforward Prompt

**Prompt:**

"Suggest a method to develop an AI-based smart traffic management system that detects traffic density and automatically controls traffic signal timings."

**Expected AI Output:**

The system can use cameras to capture road images and computer vision techniques to detect vehicles. The number of detected vehicles can be used to estimate traffic density.

Based on the density, the traffic signal controller can allocate green signal time. A higher traffic density receives more green time, while a lower traffic density receives less green time.

**Observation:**

The prompt provides a direct solution but does not explain the complete system architecture or implementation details.

### Technique 2 – Role-Based Prompting

**Prompt:**

"Act as an AI and transportation engineering expert. Design an AI-based smart traffic management system that detects vehicle density and dynamically controls traffic signals. Explain the technologies, system components and working process in simple technical language."

**Expected AI Output:**

The proposed system consists of the following components:

1. **Camera Module:** Captures images or video of vehicles on the road.
2. **Vehicle Detection Module:** Uses computer vision to identify and count vehicles.
3. **Traffic Density Module:** Classifies traffic as low, medium or high.
4. **Signal Control Module:** Determines the green signal duration based on traffic density.
5. **Monitoring Module:** Displays traffic information and signal status.

Technologies that can be considered include Python, OpenCV and machine learning models.

The system analyses traffic conditions and updates signal timings based on the detected traffic density.

**Observation:**

Role-based prompting provides a more technical and structured response by assigning a specific role to ChatGPT.

### Technique 3 – Step-by-Step Prompting

**Prompt:**

"Explain how to develop an AI-based smart traffic management system step by step. Divide the solution into problem analysis, requirement identification, system design, vehicle detection, traffic density calculation, signal timing algorithm, Python implementation and testing."

**Expected AI Output:**

**Step 1: Problem Analysis**

Identify traffic congestion and fixed signal timing as the main problems.

**Step 2: Requirement Identification**

Identify the required hardware and software components, such as cameras, a computer, Python and OpenCV.

**Step 3: System Design**

Design a system in which traffic images are processed and signal timings are automatically calculated.

**Step 4: Vehicle Detection**

Use computer vision to identify and count vehicles from images or video.

**Step 5: Traffic Density Calculation**

Calculate the number of vehicles and classify the traffic density as low, medium or high.

**Step 6: Signal Timing Algorithm**

Allocate green signal time according to traffic density, subject to minimum and maximum timing limits.

**Step 7: Python Implementation**

Develop the vehicle detection and signal timing logic using Python.

**Step 8: Testing**

Test the system with different traffic conditions and compare its performance with fixed-time signals.

**Observation:**

Step-by-step prompting gives an organized development process and makes the solution easier to understand and implement.

### Technique 4 – Constraint-Based Prompting

**Prompt:**

"Design an AI-based smart traffic management system under the following constraints:

- Use Python as the main programming language.
- Use OpenCV for image processing.
- Keep the design suitable for a student mini-project.
- Use simulated traffic data if a real camera is unavailable.
- Include a simple traffic density classification method.
- Provide a basic signal timing algorithm.
- Explain the limitations and safety requirements."

**Expected AI Output:**

A student-level implementation can use Python and OpenCV to process sample traffic images or simulated vehicle counts.

The traffic density can be classified using vehicle count:

- Low density: 0–10 vehicles.
- Medium density: 11–25 vehicles.
- High density: More than 25 vehicles.

These are example thresholds and must be adjusted according to the selected road and testing data.

A simple signal timing approach can assign:

- Low density: 15 seconds.
- Medium density: 30 seconds.
- High density: 45 seconds.

The system should also maintain minimum and maximum signal limits and ensure that all directions receive a safe opportunity to proceed.

**Limitations:**

- Camera quality can affect vehicle detection.
- Poor lighting and weather may reduce accuracy.
- Simulated data may not represent actual traffic conditions.
- Emergency vehicles and pedestrian crossings require separate safety handling.

**Observation:**

Constraint-based prompting produces a more practical solution by considering the available resources and project limitations.

### Technique 5 – Prompt Chaining

**Prompt Chain:**

Instead of asking ChatGPT to generate the complete project in one prompt, the problem is divided into multiple connected prompts.

**Prompt 1 – Problem Analysis**

"Identify the major problems in traditional traffic signal systems and explain why an AI-based traffic management system is required."

**Expected Output:**

Traditional traffic signals generally use fixed timings. They may not respond to changing vehicle density, resulting in unnecessary waiting time and inefficient traffic flow.

**Prompt 2 – Requirement Analysis**

"Based on the smart traffic management problem, identify the functional and non-functional requirements of the proposed system."

**Expected Output:**

Functional requirements:
- Capture traffic images or accept simulated vehicle counts.
- Detect and count vehicles.
- Classify traffic density.
- Calculate signal timings.
- Display traffic information.

Non-functional requirements:
- Reliable operation.
- Fast processing.
- Safe signal control.
- Easy maintenance.
- Scalability.

**Prompt 3 – System Architecture**

"Design a simple system architecture for the proposed AI-based smart traffic management system. Explain the input, processing and output modules."

**Expected Output:**

Input Module → Camera Images / Simulated Data  
↓  
Processing Module → Vehicle Detection and Counting  
↓  
Decision Module → Traffic Density Classification  
↓  
Control Module → Signal Timing Calculation  
↓  
Output Module → Traffic Signal Status

**Prompt 4 – Algorithm**

"Develop a simple algorithm to calculate traffic signal duration based on vehicle density. Include suitable minimum and maximum timing limits."

**Expected Output:**

1. Start the system.
2. Collect vehicle count for each road.
3. Identify the road with the highest traffic density.
4. Calculate the green signal duration based on the vehicle count.
5. Apply minimum and maximum timing limits.
6. Give each road a safe signal opportunity.
7. Repeat the process continuously.

**Prompt 5 – Python Code**

"Write a beginner-friendly Python program that accepts vehicle counts from four roads, classifies traffic density and calculates green signal duration using a simple rule-based method."

**Expected Output:**

```python
roads = ["North", "South", "East", "West"]

for road in roads:
    count = int(input("Enter vehicle count for " + road + ": "))

    if count <= 10:
        time = 15
        density = "Low"
    elif count <= 25:
        time = 30
        density = "Medium"
    else:
        time = 45
        density = "High"

    print("\nRoad:", road)
    print("Traffic Density:", density)
    print("Green Signal Time:", time, "seconds")
```

**Prompt 6 – Testing**

"Suggest test cases to evaluate the smart traffic management system using different vehicle counts. Include expected results."

**Expected Output:**

| Test case | Vehicle count | Expected density | Signal time |
|---|---:|---|---:|
| 1 | 5 | Low | 15 seconds |
| 2 | 15 | Medium | 30 seconds |
| 3 | 30 | High | 45 seconds |
| 4 | 10 | Low | 15 seconds |
| 5 | 25 | Medium | 30 seconds |

**Prompt 7 – Documentation**

"Prepare a short technical documentation for the AI-based smart traffic management system, including its aim, working process, technologies, advantages and limitations."

**Expected Output:**

The AI-based Smart Traffic Management System is designed to improve traffic flow by adjusting signal timings according to vehicle density. It uses Python, OpenCV and computer vision concepts. The system can be tested using simulated vehicle data or camera images.

It can help reduce unnecessary waiting time. However, real-world deployment requires accurate vehicle detection, safety controls, hardware integration and extensive testing.

**Observation:**

Prompt chaining produces a connected development process. Each prompt builds on the output of the previous prompt, making it easier to develop the project systematically.

## Comparison of Different Prompting Techniques

The following table presents an illustrative comparison of the expected responses.

| Prompting technique | Quality | Accuracy | Depth |
|---|---|---|---|
| Naïve Prompt | Medium | Medium | Low |
| Straightforward Prompt | Good | Good | Medium |
| Role-Based Prompt | Good | Good | Good |
| Step-by-Step Prompt | Very Good | Good | Very Good |
| Constraint-Based Prompt | Very Good | Good | Very Good |
| Prompt Chaining | Very Good | Good | Very Good |

*Note: These are qualitative illustrative ratings, not measured experimental results. Actual ratings should be assigned after running and evaluating the prompts.*

## Analysis and Observations

1. The naïve prompt provides a general explanation but lacks technical details.
2. The straightforward prompt gives a direct solution to the selected problem.
3. Role-based prompting improves the technical explanation by assigning an expert role to the AI.
4. Step-by-step prompting divides the problem into smaller tasks and provides a clear development process.
5. Constraint-based prompting considers project requirements, available resources and limitations.
6. Prompt chaining connects multiple prompts and helps develop the solution from problem identification to documentation.

### Does ChatGPT consistently provide better results with improved prompts?

Generally, improved prompts provide more relevant and detailed responses because they clearly explain the task, requirements and expected output.

However, a simple prompt may work equally well for basic questions. The effectiveness of a prompting technique depends on the complexity of the engineering problem.

## Final Selected Prompting Technique

**Selected Technique: Prompt Chaining**

Prompt chaining is selected because the smart traffic management system involves several stages, including requirement analysis, architecture design, algorithm development, coding, testing and documentation.

Instead of generating the complete solution in one response, the problem is divided into smaller connected tasks.

This improves the organization, completeness and usefulness of the generated solution.

## Refined / Final Prompt

"Act as an AI and transportation engineering project guide. Help me design a student-level AI-based Smart Traffic Management System that detects vehicle density and dynamically adjusts traffic signal timings.

Develop the solution through the following stages:

1. Identify the engineering problem.
2. Analyse functional and non-functional requirements.
3. Design the system architecture.
4. Explain the vehicle detection and traffic density classification methods.
5. Develop a signal timing algorithm with safety constraints.
6. Provide beginner-friendly Python implementation.
7. Prepare test cases and expected results.
8. Identify limitations and possible improvements.
9. Prepare technical documentation.

Use Python and OpenCV as the proposed technologies. If real camera data is unavailable, use simulated vehicle counts. Clearly distinguish assumptions from verified results. Keep the design suitable for a student mini-project and do not claim that the system is ready for real-world traffic deployment without proper validation."

## Engineering Validation

The AI-generated solution must be checked before considering it a valid engineering solution.

| Validation aspect | Validation method |
|---|---|
| Vehicle counting | Compare detected counts with manually counted vehicles |
| Density classification | Check whether vehicle counts are classified correctly |
| Signal timing | Verify minimum and maximum timing limits |
| Algorithm | Test low, medium and high traffic conditions |
| Python code | Execute the program with different inputs |
| Safety | Verify that all directions receive safe signal opportunities |
| Practical feasibility | Check hardware, software and implementation requirements |

### Engineering Limitations

- The proposed Python program uses simulated vehicle counts; it does not perform actual image-based vehicle detection.
- OpenCV and a suitable vehicle detection model would be required for camera-based implementation.
- A real traffic signal controller requires hardware integration and safety approval.
- The example signal timings are assumed values and need calibration using actual traffic data.
- Pedestrian crossings, emergency vehicles and conflicting traffic movements must be handled before real-world deployment.

Therefore, the generated solution is a preliminary mini-project design and requires further implementation and testing.

## Final Result

Different prompting techniques were applied to the same engineering problem using ChatGPT. Their responses were compared based on quality, accuracy, completeness, clarity, feasibility and usefulness.

Prompt chaining provided a structured approach to solving the engineering problem by dividing it into smaller connected stages.

## Conclusion

This experiment helped demonstrate how different prompting techniques influence the quality of AI-generated engineering solutions.

The naïve prompt provided a basic solution, whereas role-based, step-by-step and constraint-based prompts generated more structured and detailed responses.

Prompt chaining was found to be a suitable technique for complex engineering problems because it divides the development process into smaller stages, from problem identification to testing and documentation.

Thus, effective prompt design helps improve the relevance, clarity and usefulness of AI-generated solutions for engineering applications.
