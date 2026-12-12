# Ex.No.10

# Engineering Domain – Complete Prompt Engineering Solution Using AI Circuit Design Assistant

## Aim:

To develop an AI-based Circuit Design Assistant using Prompt Engineering techniques in the Electronics and Communication Engineering (ECE) domain. The objective is to demonstrate how effective prompt design, prompt iteration, AI output evaluation and ethical considerations can be used to solve engineering problems, generate circuit design suggestions, perform basic calculations and improve the quality, accuracy and relevance of AI-generated outputs using ChatGPT or similar models.

## Procedure:

1. **Selection of Engineering Domain:**

   Select one engineering domain for developing a Prompt Engineering solution.

   Examples:
   - Civil Engineering
   - Mechanical Engineering
   - Artificial Intelligence
   - Robotics
   - Agriculture
   - Healthcare
   - Manufacturing
   - Environmental Monitoring

   **Selected Domain:** Electronics and Communication Engineering (ECE).

2. **Problem Identification:**

   Identify a real-world problem in the selected engineering domain.

   In electronics, students often face difficulties in understanding circuit operation, selecting suitable components, performing circuit calculations and troubleshooting electronic circuits.

3. **Introduction to Prompt Engineering:**

   Understand the following prompting techniques:

   ○ **Query Decomposition:** Breaking complex engineering problems into smaller steps, such as identifying components, calculating values and explaining circuit operation.

   ○ **Decision Making:** Asking the AI model to select suitable components or design approaches based on given requirements.

   ○ **Answer Engineering:** Providing specific instructions about how the AI should organize its response, including formulas, calculations, tables and explanations.

   ○ **Fact Check List:** Verifying circuit calculations, component specifications and technical information.

   ○ **Tail Generation:** Extending the AI response with additional explanations, applications, advantages and limitations.

   ○ **Menu Actions:** Providing multiple options, such as circuit explanation, component selection, calculation and troubleshooting.

   ○ **Semantic Filter:** Controlling the language, technical depth and presentation style according to the target audience.

4. **Designing the AI Solution:**

   Develop an AI Circuit Design Assistant using ChatGPT.

   The system accepts electronic circuit requirements from users and generates:
   - Circuit explanations.
   - Component recommendations.
   - Basic electrical calculations.
   - Circuit design suggestions.
   - Troubleshooting guidance.

5. **Creating the Prompts:**

   ○ Begin with simple prompts to generate basic circuit explanations.

   ○ Add component values and technical requirements.

   ○ Apply advanced prompting techniques to improve the responses.

   ○ Refine the prompts by specifying the output format and calculation steps.

6. **Prompt Iteration:**

   Generate an initial response and gradually improve the prompt by adding more details, constraints and instructions.

   ○ Iteration 1: Basic circuit explanation.

   ○ Iteration 2: Add component values and calculations.

   ○ Iteration 3: Specify the output structure and explanation style.

   ○ Iteration 4: Verify calculations and technical accuracy.

7. **AI Output Evaluation:**

   Evaluate the generated responses based on:

   ○ Accuracy: Whether the calculations and technical information are correct.

   ○ Relevance: Whether the response addresses the engineering problem.

   ○ Clarity: Whether the explanation is understandable.

   ○ Completeness: Whether all required information is provided.

   ○ Consistency: Whether the component values and explanations remain consistent.

8. **Ethical Considerations:**

   Consider responsible AI usage by verifying technical information, protecting user privacy, avoiding misleading recommendations and ensuring that circuit designs meet appropriate safety requirements.

---

## Selected Engineering Project:

**AI Circuit Design Assistant Using Prompt Engineering**

### Problem Statement:

Students often experience difficulties in understanding electronic circuits, selecting appropriate components, performing calculations and identifying circuit faults.

The proposed AI Circuit Design Assistant helps students by providing circuit explanations, component suggestions, basic calculations and troubleshooting guidance through structured prompts.

### Proposed Solution:

The proposed solution uses ChatGPT as an AI-based electronics assistant. Users enter their circuit requirements, and the AI generates suitable explanations, calculations and component recommendations.

**Working Process:**

1. User enters the circuit requirement.
2. AI identifies the circuit type and requirements.
3. AI suggests suitable electronic components.
4. AI performs the required calculations.
5. AI generates circuit explanations and design suggestions.
6. The output is evaluated and improved through prompt iteration.

---

## Prompt Design:

Prompt design is the process of preparing effective instructions to guide the AI model and obtain accurate and relevant responses.

### Prompt 1 – Basic Prompt

**Input Prompt:**

"Explain how to design a simple LED circuit using a battery and resistor."

**AI Output:**

An LED circuit consists of a battery, LED and current-limiting resistor. The resistor controls the current flowing through the LED and prevents excessive current.

### Prompt 2 – Detailed Prompt

**Input Prompt:**

"Act as an electronics tutor. Explain how to design a simple LED circuit using a 9V battery, a red LED with a forward voltage of 2V and a desired current of 10mA. Calculate the required resistor value and explain the circuit operation step by step."

**AI Output:**

Given:

- Supply Voltage = 9V
- LED Forward Voltage = 2V
- Desired Current = 10mA

Resistor calculation:

R = (Vs - Vf) / I

R = (9 - 2) / 0.01

R = 700 Ω

A suitable standard resistor value is 750 Ω.

The resistor is connected in series with the LED to limit the current.

### Prompt 3 – Component Selection Prompt

**Input Prompt:**

"Suggest suitable electronic components for a basic LED indicator circuit. Explain the function of each component and present the information in a table."

**AI Output:**

| Component | Function |
|---|---|
| Battery | Provides DC supply |
| LED | Produces light |
| Resistor | Limits current |
| Connecting wires | Complete the circuit |

### Prompt 4 – Troubleshooting Prompt

**Input Prompt:**

"Act as an electronics troubleshooting assistant. Explain possible reasons why an LED circuit is not glowing. Present the causes and solutions in a table."

**AI Output:**

| Problem | Possible Solution |
|---|---|
| Wrong LED polarity | Check LED connections |
| Loose connection | Check connecting wires |
| Incorrect resistor | Verify resistor value |
| No power supply | Check battery voltage |

---

## Prompt Iteration:

Prompt iteration means improving the initial prompt by adding more specific instructions and requirements.

### Iteration 1 – General Instruction

**Prompt:** "Explain an LED circuit."

**Result:** The AI provides a basic explanation of an LED circuit.

**Limitation:** The response may not include calculations or component specifications.

### Iteration 2 – Adding Specific Requirements

**Prompt:** "Explain an LED circuit using a 9V battery, 2V LED and 10mA current. Calculate the resistor value."

**Result:** The AI provides the required resistor calculation and component details.

**Improvement:** The response becomes more specific and useful.

### Iteration 3 – Adding Output Structure

**Prompt:** "Explain the LED circuit with its aim, components, circuit operation, resistor calculation, applications and conclusion. Use simple language suitable for ECE students."

**Result:** The AI generates a structured explanation with separate sections.

**Improvement:** The response becomes easier to understand and suitable for academic documentation.

### Iteration 4 – Accuracy Verification

**Prompt:** "Check the resistor calculation, verify the units and explain whether the selected standard resistor value is suitable. Mention any assumptions."

**Result:** The AI reviews the calculation and explains the assumptions.

**Improvement:** The final response becomes more reliable and technically understandable.

---

## Test Case Scenarios for Engineering Applications: (USE ANY 2)

### Test Case 1 – LED Circuit Design

**User Input:**

"Design a simple LED circuit using a 9V battery, 2V LED and 10mA current."

**AI Output:**

Given:

- Supply Voltage = 9V
- LED Forward Voltage = 2V
- Desired Current = 10mA

Using the resistor formula:

R = (Vs - Vf) / I

R = (9 - 2) / 0.01

R = 700 Ω

Selected standard resistor = 750 Ω.

**Result:**

The AI successfully calculates the required current-limiting resistor and explains the circuit operation.

### Test Case 2 – Voltage Divider Circuit

**User Input:**

"Explain a voltage divider circuit using two resistors of 1kΩ and 2kΩ connected to a 12V DC supply. Calculate the output voltage across the 2kΩ resistor."

**AI Output:**

Given:

- Input Voltage = 12V
- R1 = 1kΩ
- R2 = 2kΩ

Voltage divider formula:

Vout = Vin × R2 / (R1 + R2)

Vout = 12 × 2 / (1 + 2)

Vout = 8V

**Result:**

The AI correctly calculates the output voltage as 8V and explains the voltage divider principle.

---

## AI Output Evaluation:

AI-generated responses are evaluated using the following parameters:

1. **Accuracy:** Check whether the circuit calculations and component information are correct.
2. **Relevance:** Verify whether the response addresses the given circuit requirement.
3. **Clarity:** Ensure that the explanation is easy to understand.
4. **Completeness:** Check whether all requested sections are included.
5. **Consistency:** Verify that the component values and calculations remain consistent throughout the response.

### Evaluation of Prompt Iterations:

| Prompt | Output Quality |
|---|---|
| Basic Prompt | Basic explanation |
| Detailed Prompt | Better technical information |
| Structured Prompt | Organized response |
| Refined Prompt | Improved clarity and verification |

The evaluation shows that detailed and structured prompts produce more useful responses than general prompts.

---

## Ethical Considerations:

Ethical considerations are important when using AI for engineering applications.

1. **Accuracy:** AI-generated circuit calculations must be verified before practical implementation.
2. **Safety:** Circuit suggestions must consider voltage, current and power ratings.
3. **Privacy:** Personal information and confidential project details should not be entered unnecessarily.
4. **Bias:** Component recommendations should be evaluated objectively.
5. **Transparency:** Users should understand that AI-generated suggestions may contain errors.
6. **Human Verification:** Final circuit designs must be reviewed by qualified individuals before practical use.

---

## Applications:

1. Engineering education and laboratory learning.
2. Basic electronic circuit design.
3. Component selection and identification.
4. Circuit troubleshooting.
5. Understanding electrical and electronic concepts.
6. Student mini-project development.
7. Embedded system learning.
8. Electronics self-learning applications.

## Advantages:

1. Provides quick explanations of electronic circuits.
2. Helps students understand difficult concepts.
3. Reduces the time required to find basic circuit information.
4. Provides step-by-step calculations.
5. Supports interactive learning.
6. Improves understanding of component functions.

## Limitations and Future Scope:

**Limitations:**

1. AI may generate incorrect technical information.
2. It cannot replace physical circuit testing.
3. Complex circuit designs require additional engineering tools.
4. Generated suggestions require human verification.

**Future Scope:**

1. Integration with circuit simulation software.
2. Automatic circuit diagram generation.
3. Integration with component databases.
4. PCB design assistance.
5. Support for advanced analog and digital circuits.
6. Integration with IoT and embedded system applications.

---

## Final Presentation and Demonstration:

The project can be demonstrated using ChatGPT.

**Demonstration Steps:**

1. Open ChatGPT.
2. Enter a basic electronic circuit requirement.
3. Observe the initial AI-generated response.
4. Improve the prompt by adding component values and calculation requirements.
5. Generate the refined response.
6. Compare the initial and improved outputs.
7. Verify the calculations using standard engineering formulas.
8. Present the final result.

**Demonstration Example:**

Input: "Calculate the resistor required for a 2V LED connected to a 9V battery with a current of 10mA."

Output: The AI calculates 700 Ω and suggests a suitable standard resistor value of 750 Ω.

The demonstration highlights how prompt refinement improves the quality and usefulness of AI-generated engineering information.

---

## Deliverables:

1. **Complete Project Report:** Documentation of the problem, solution, prompt design, evaluation and ethical considerations.
2. **Prompt Repository:** Collection of basic, detailed and refined prompts.
3. **Presentation:** Slides explaining the project objectives, working process and results.
4. **Demonstration:** Live demonstration of the AI Circuit Design Assistant using ChatGPT.

## Conclusion:

By applying various Prompt Engineering techniques, an AI Circuit Design Assistant can be developed to support electronics students in understanding circuit concepts, selecting components, performing basic calculations and troubleshooting electronic circuits.

This experiment demonstrates how prompt design, prompt iteration and output evaluation improve the quality, clarity and relevance of AI-generated engineering solutions. It also highlights the importance of ethical AI usage and human verification in engineering applications.
