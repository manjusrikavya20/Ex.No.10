# Ex.No.10 Capstone Mini Project – Prompt Engineering for Real-world Engineering Application

## Date: 29/11/2026

## Reg. No.: 212224040186

## Project Title:

**AI-Based Smart Irrigation Advisor Using Prompt Engineering**

---

## 1. Aim

To design and develop a Prompt Engineering based AI solution for smart irrigation that analyzes crop, soil, weather, and field conditions to provide suitable irrigation recommendations, while evaluating the quality, reliability, feasibility, and ethical aspects of the generated AI outputs.

---

## 2. Selected Engineering Domain

**Domain:** Agriculture and Artificial Intelligence

**Application:** Smart Irrigation Decision Support

---

## 3. Problem Statement

Traditional irrigation practices often depend on fixed schedules or manual decisions. This can lead to over-irrigation, under-irrigation, unnecessary water consumption, and reduced crop productivity.

The proposed solution uses an AI assistant guided by carefully designed prompts to analyze field information such as:

* Crop type
* Soil type
* Soil moisture
* Weather condition
* Temperature
* Recent rainfall
* Growth stage
* Irrigation method

The AI system generates an irrigation recommendation in a structured format so that the user can understand the reason for the recommendation and take an informed decision.

---

## 4. Project Objectives

1. To identify a real-world agricultural engineering problem suitable for AI assistance.
2. To design effective prompts for generating irrigation recommendations.
3. To improve the initial prompt through iterative prompt engineering.
4. To compare AI outputs produced by different prompt designs.
5. To evaluate the outputs based on accuracy, relevance, completeness, clarity, and feasibility.
6. To identify possible limitations and ethical risks of AI-based agricultural recommendations.
7. To produce a final prompt suitable for demonstration.

---

## 5. Tools Used

| Tool                  | Purpose                                     |
| --------------------- | ------------------------------------------- |
| ChatGPT               | Prompt execution and AI output generation   |
| GitHub                | Project repository and prompt documentation |
| Markdown              | Project report preparation                  |
| Presentation Software | Final project presentation                  |
| Spreadsheet / Table   | Output comparison and evaluation            |

---

# 6. System Concept

The proposed system follows this workflow:

**Field Data → Prompt → AI Analysis → Irrigation Recommendation → Human Validation → Decision**

### Input Parameters

* Crop: Tomato
* Soil: Sandy loam
* Soil moisture: 31%
* Temperature: 32°C
* Relative humidity: 58%
* Rainfall forecast: Low
* Crop growth stage: Flowering
* Irrigation method: Drip irrigation

### Expected AI Output

The AI should:

1. Assess the irrigation requirement.
2. Explain the main factors affecting the decision.
3. Suggest an appropriate irrigation action.
4. Identify uncertainty or missing information.
5. Warn the user that the recommendation should be validated using actual field conditions.

---

# 7. Prompt Engineering Process

The project uses progressive prompt refinement.

### Prompt Progression

**Basic Prompt → Contextual Prompt → Role-Based Prompt → Constraint-Based Prompt → Structured Final Prompt**

Each stage adds information and control to improve the usefulness of the AI response.

---

# 8. Prompt 1 – Basic Prompt

### Prompt

```text
Tell me whether a tomato crop needs irrigation.
```

### Sample AI Output

```text
Tomato plants generally require regular watering, especially during flowering and fruit development. Irrigation may be needed when the soil becomes dry or when rainfall is insufficient.
```

### Evaluation

The response is understandable but too general. It does not consider soil moisture, temperature, rainfall, crop stage, or irrigation method.

---

# 9. Prompt 2 – Contextual Prompt

### Prompt

```text
A tomato crop is grown in sandy loam soil. The current soil moisture is 31%, the temperature is 32°C, relative humidity is 58%, and rainfall is expected to be low. The crop is at the flowering stage and uses drip irrigation. Should the field be irrigated? Explain the important factors.
```

### Sample AI Output

```text
The field may require irrigation because the temperature is relatively high, rainfall is expected to be low, and the crop is in the flowering stage.

Sandy loam soil generally drains water quickly, so moisture may decrease faster than in heavier soils. Drip irrigation can be used to supply water directly to the root zone.

The irrigation decision should also be confirmed using actual soil moisture measurements and local crop requirements.
```

### Improvement

The output is more relevant because field conditions are explicitly provided.

---

# 10. Prompt 3 – Role-Based Prompt

### Prompt

```text
Act as an agricultural engineering advisor specializing in precision irrigation.

Analyze the following field:
- Crop: Tomato
- Soil: Sandy loam
- Soil moisture: 31%
- Temperature: 32°C
- Relative humidity: 58%
- Rainfall forecast: Low
- Growth stage: Flowering
- Irrigation method: Drip

Determine whether irrigation is required. Explain your reasoning and provide a practical recommendation.
```

### Sample AI Output

```text
Based on the available conditions, irrigation is likely required.

Reasoning:
- The flowering stage has a significant water requirement.
- The temperature of 32°C may increase crop water demand.
- Sandy loam soil has relatively high drainage.
- Low expected rainfall reduces natural water availability.
- A measured soil moisture of 31% suggests that the root-zone condition should be checked before irrigation.

Recommendation:
Use drip irrigation to replenish root-zone moisture while avoiding excessive watering.

The final irrigation decision should be verified with field measurements and crop-specific agronomic guidance.
```

### Improvement

The AI now responds from a defined engineering perspective and produces a more practical answer.

---

# 11. Prompt 4 – Constraint-Based Prompt

### Prompt

```text
Act as a precision agriculture engineer.

Analyze this tomato field:

Crop: Tomato
Soil: Sandy loam
Soil moisture: 31%
Temperature: 32°C
Humidity: 58%
Rainfall forecast: Low
Growth stage: Flowering
Irrigation: Drip

Follow these constraints:
1. Do not invent missing sensor values.
2. Clearly distinguish known information from assumptions.
3. Do not provide an exact irrigation volume unless sufficient field parameters are available.
4. Explain the main factors influencing the decision.
5. Mention uncertainty and validation requirements.
6. Give a practical irrigation action.

Return the result under:
- Status
- Evidence
- Recommendation
- Risks
- Validation
```

### Sample AI Output

```text
Status:
Irrigation is potentially required.

Evidence:
- Flowering stage increases water demand.
- Temperature is 32°C.
- Forecast rainfall is low.
- Sandy loam soil can drain relatively quickly.
- Soil moisture is 31%.

Recommendation:
Inspect the root-zone moisture and use drip irrigation if the measured moisture is below the crop-specific target range.

Risks:
Over-irrigation may cause water wastage and root-zone problems, while under-irrigation may create plant stress.

Validation:
Confirm the recommendation with calibrated soil-moisture data, local weather information, and crop-specific irrigation guidelines.
```

### Improvement

The use of constraints reduces unsupported claims and makes the response safer for engineering use.

---

# 12. Prompt 5 – Final Structured Prompt

### Final Prompt

```text
You are an AI assistant for precision irrigation decision support.

Your task is to analyze field data and provide a cautious irrigation recommendation.

FIELD DATA:
- Crop: Tomato
- Soil type: Sandy loam
- Soil moisture: 31%
- Temperature: 32°C
- Relative humidity: 58%
- Rainfall forecast: Low
- Crop stage: Flowering
- Irrigation system: Drip irrigation

INSTRUCTIONS:
1. Analyze only the information provided.
2. Identify the factors that increase or decrease irrigation need.
3. Do not invent sensor readings, crop coefficients, or irrigation volumes.
4. Clearly state any missing information.
5. Provide a practical recommendation suitable for a farmer or field engineer.
6. Include possible risks of over-irrigation and under-irrigation.
7. Include a validation step before implementation.
8. Use simple technical language.

OUTPUT FORMAT:
1. Irrigation Status
2. Key Factors
3. Recommendation
4. Risk Analysis
5. Missing Information
6. Validation Step
7. Confidence Level
```

### Sample Final AI Output

```text
1. Irrigation Status

Irrigation should be considered, but the decision should be confirmed using the actual root-zone moisture condition.

2. Key Factors

- Tomato is in the flowering stage.
- Temperature is 32°C.
- Rainfall is expected to be low.
- Sandy loam soil may lose water relatively quickly.
- Current soil moisture is 31%.

3. Recommendation

Inspect the current root-zone moisture and use drip irrigation when the measured value is below the crop-specific target range. Avoid applying water solely on a fixed schedule.

4. Risk Analysis

Over-irrigation can waste water and create unsuitable root-zone conditions.

Under-irrigation can cause water stress and reduce crop performance.

5. Missing Information

- Exact soil-moisture threshold for the crop and soil
- Root-zone depth
- Recent irrigation amount
- Evapotranspiration data
- Local weather data for the next several days

6. Validation Step

Compare the AI recommendation with calibrated sensor readings and established agricultural irrigation guidelines before applying water.

7. Confidence Level

Moderate confidence because several important field parameters are unavailable.
```

---

# 13. Prompt Iteration Analysis

| Version  | Prompt Technique        | Output Quality | Main Limitation                         |
| -------- | ----------------------- | -------------: | --------------------------------------- |
| Prompt 1 | Basic Prompt            |            2/5 | Too general                             |
| Prompt 2 | Contextual Prompt       |            3/5 | Limited control over response           |
| Prompt 3 | Role-Based Prompt       |            4/5 | Better technical perspective            |
| Prompt 4 | Constraint-Based Prompt |          4.5/5 | Safer and more controlled               |
| Prompt 5 | Structured Final Prompt |            5/5 | Detailed, clear and validation-oriented |

---

# 14. AI Output Evaluation

The generated outputs were evaluated using the following criteria.

| Criterion           | Prompt 1 | Prompt 2 | Prompt 3 | Prompt 4 | Final Prompt |
| ------------------- | -------: | -------: | -------: | -------: | -----------: |
| Relevance           |        2 |        4 |        4 |        5 |            5 |
| Accuracy            |        2 |        3 |        4 |        4 |            5 |
| Completeness        |        1 |        3 |        4 |        5 |            5 |
| Clarity             |        3 |        4 |        4 |        5 |            5 |
| Feasibility         |        2 |        3 |        4 |        5 |            5 |
| Safety / Validation |        1 |        3 |        4 |        5 |            5 |
| Overall             |    1.8/5 |    3.3/5 |    4.0/5 |    4.8/5 |        5.0/5 |

---

# 15. Analysis and Observations

The prompt experiments demonstrated that prompt structure has a major effect on the quality of AI-generated engineering responses.

The basic prompt produced a generic response because it contained very little context.

Adding field information improved relevance and allowed the model to reason using actual engineering parameters.

The role-based prompt improved technical orientation by assigning the AI the role of a precision agriculture advisor.

The constraint-based prompt reduced unsupported assumptions and prevented the model from generating an exact irrigation volume without adequate data.

The final structured prompt produced the most useful output because it combined:

* Clear role
* Defined task
* Real field data
* Explicit constraints
* Risk analysis
* Validation requirements
* Structured output format

---

# 16. Engineering Validation

AI-generated recommendations should not be treated as direct control commands.

The recommendation can be validated using:

**AI Recommendation + Soil Sensor Data + Weather Data + Crop Requirement + Expert Review**

The final decision should be made only after checking actual field conditions.

### Example Validation Process

```text
AI recommends irrigation
        ↓
Check soil-moisture sensor
        ↓
Check recent rainfall/weather
        ↓
Compare with crop irrigation requirement
        ↓
Field engineer/farmer validation
        ↓
Irrigation action
```

---

# 17. Ethical Considerations

An AI system used in agriculture must consider the following ethical issues:

### 17.1 Reliability

Incorrect AI recommendations can result in crop stress or water wastage.

### 17.2 Human Oversight

AI should support agricultural decision-making rather than replace human judgment.

### 17.3 Data Privacy

Farm and sensor data should be handled responsibly and should not be exposed without authorization.

### 17.4 Bias

The system may perform differently across different soil types, climates, crops, and farming conditions if the underlying information is incomplete.

### 17.5 Transparency

The AI should clearly explain why it produced a recommendation and identify uncertain or missing information.

### 17.6 Environmental Responsibility

The solution should encourage efficient water use and avoid unnecessary irrigation.

---

# 18. Limitations

The prototype has the following limitations:

1. AI does not directly measure the physical field environment.
2. Accurate irrigation recommendations require reliable sensor data.
3. Exact irrigation quantities require additional agricultural and hydraulic parameters.
4. Weather forecasts may change.
5. The recommendation may not generalize to every crop or region.
6. Human validation is required before real-world implementation.

---

# 19. Final Selected Prompt

The **Structured + Constraint-Based Prompt** was selected as the final prompting technique because it produced the clearest, safest, and most practically useful engineering output.

### Final Prompt Repository Entry

```text
ROLE:
You are an AI assistant for precision irrigation decision support.

TASK:
Analyze field data and provide a cautious irrigation recommendation.

CONTEXT:
The system is used to support irrigation decisions for a tomato crop.

INPUT:
Crop: Tomato
Soil: Sandy loam
Soil moisture: 31%
Temperature: 32°C
Humidity: 58%
Rainfall forecast: Low
Growth stage: Flowering
Irrigation method: Drip

CONSTRAINTS:
- Do not invent missing data.
- Do not provide unsupported irrigation volumes.
- Clearly identify uncertainty.
- Mention both over-irrigation and under-irrigation risks.
- Require field validation before implementation.

OUTPUT:
1. Irrigation Status
2. Key Factors
3. Recommendation
4. Risk Analysis
5. Missing Information
6. Validation Step
7. Confidence Level
```

---

# 20. Project Demonstration

The project can be demonstrated using the following sequence:

### Demo Step 1

Enter field parameters into the AI prompt.

### Demo Step 2

Run the basic prompt and display the generic output.

### Demo Step 3

Run the refined prompt and show the improved output.

### Demo Step 4

Run the final structured prompt.

### Demo Step 5

Compare all outputs using the evaluation table.

### Demo Step 6

Show how the final recommendation includes uncertainty, risks, and validation.

### Demo Step 7

Explain why the final prompt is better suited for an engineering application.

---

# 21. Suggested Prompt Repository Structure

```text
Ex.No.10/
│
├── README.md
│
├── prompts/
│   ├── 01_basic_prompt.txt
│   ├── 02_contextual_prompt.txt
│   ├── 03_role_based_prompt.txt
│   ├── 04_constraint_based_prompt.txt
│   └── 05_final_prompt.txt
│
├── outputs/
│   ├── basic_output.md
│   ├── contextual_output.md
│   ├── role_based_output.md
│   ├── constraint_output.md
│   └── final_output.md
│
├── evaluation/
│   └── comparison_table.md
│
└── presentation/
    └── Ex10_Capstone_Presentation.pptx
```

---

# 22. Expected Project Outcomes

The project demonstrates that:

* Prompt quality strongly influences AI output quality.
* Engineering context improves relevance.
* Role-based prompting improves domain orientation.
* Constraints reduce unsupported responses.
* Structured prompts improve clarity and completeness.
* AI outputs should be validated before real-world engineering use.

---

# 23. Result

The Prompt Engineering based Smart Irrigation Advisor was successfully designed and evaluated. Iterative prompt refinement improved the relevance, completeness, clarity, feasibility, and safety of the AI-generated engineering recommendations.

---

# 24. Conclusion

This capstone project demonstrates how Prompt Engineering can transform a general-purpose AI model into a practical engineering decision-support assistant. By progressively improving the prompt from a simple query to a structured, constraint-based prompt, the system produced more useful and reliable irrigation recommendations. The project also highlights the importance of human validation, responsible AI use, data quality, and ethical considerations when applying AI to real-world engineering problems.
