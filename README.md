# Ex.No.6 AI-Assisted Programming and Debugging

# Register No. : 212224220035

## AIM

To write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools.

## AI TOOLS REQUIRED

1. ChatGPT – AI-based code generation and debugging.
2. Google Gemini – AI-based code generation and code comparison.
3. Python – API integration and automation.
4. C Compiler – To execute C programs.
5. Java JDK – To compile and execute Java programs.
6. VS Code – Code editing and debugging.

## 1. INTRODUCTION

AI-assisted programming is the process of using Artificial Intelligence tools to generate, explain, debug, optimize, and test computer programs.

AI tools such as ChatGPT and Google Gemini can generate code in different programming languages based on a given prompt. They can also identify programming errors, suggest improvements, explain time and space complexity, and generate unit test cases.

In this experiment, multiple AI tools are used to generate solutions for the same engineering problem. The generated programs are compared to understand the advantages and limitations of AI-assisted programming.

## 2. SELECTED APPLICATION

**Project Title: Hemo – Smart Blood Donation and Emergency Alert System**

### Problem Statement

During medical emergencies, patients may need blood immediately. Finding suitable donors within a nearby location can be difficult and time-consuming.

The Hemo application aims to connect patients with potential blood donors by matching blood groups and filtering donors based on their distance from the hospital.

### Programming Task

Develop a donor-matching program that:

- Accepts the required blood group.
- Stores donor names, blood groups, and distances.
- Identifies compatible donor candidates.
- Filters donors within a specified distance.
- Displays the matching donors.

For this basic programming exercise, blood group matching is demonstrated using the same blood group only. A real healthcare application must use medically validated compatibility rules and professional verification.

## 3. PERSONA PATTERN PROMPT

### Explanation

Persona prompting assigns a specific professional role to the AI. It helps the AI generate responses based on the knowledge and responsibilities associated with that role.

### Prompt Used

"Act as an experienced software developer and programming instructor. I am developing a project called Hemo, a smart blood donation and emergency alert system. Generate a simple donor-matching program in Python, C, and Java. The program should identify donors with a matching blood group who are located within 10 km of a hospital. Explain the code, identify possible bugs, optimize the solution, calculate time and space complexity, and generate unit test cases. Use simple and understandable code."

## 4. AI-ASSISTED CODE GENERATION

The same programming problem is given to ChatGPT and Google Gemini. Both tools are asked to generate solutions using Python, C, and Java.

### A. PYTHON PROGRAM

**Prompt:**

"Generate a Python program for the Hemo application that finds donors with a matching blood group within 10 km of a hospital."

**AI-Generated Code:**

```python
def find_donors(donors, blood_group, max_distance):
    result = []

    for donor in donors:
        if donor["blood_group"] == blood_group:
            if donor["distance"] <= max_distance:
                result.append(donor["name"])

    return result


donors = [
    {"name": "Arun", "blood_group": "B+", "distance": 5},
    {"name": "Kumar", "blood_group": "O+", "distance": 8},
    {"name": "Priya", "blood_group": "B+", "distance": 12},
    {"name": "Ravi", "blood_group": "B+", "distance": 7}
]

matching = find_donors(donors, "B+", 10)

print("Matching Donors:")
for name in matching:
    print(name)
```

**Output:**

```text
Matching Donors:
Arun
Ravi
```

**Explanation:**

1. The `find_donors()` function receives the donor list, required blood group, and maximum distance.
2. It checks each donor's blood group.
3. It checks whether the donor is within the specified distance.
4. Matching donor names are stored in a result list.
5. The matching donors are displayed.

### B. C PROGRAM

**Prompt:**

"Generate a C program to identify donors with the required blood group within 10 km of a hospital."

**AI-Generated Code:**

```c
#include <stdio.h>
#include <string.h>

struct Donor {
    char name[30];
    char blood_group[5];
    int distance;
};

int main() {
    struct Donor donors[] = {
        {"Arun", "B+", 5},
        {"Kumar", "O+", 8},
        {"Priya", "B+", 12},
        {"Ravi", "B+", 7}
    };

    char required[5] = "B+";
    int n = 4;

    printf("Matching Donors:\n");

    for (int i = 0; i < n; i++) {
        if (strcmp(donors[i].blood_group, required) == 0 &&
            donors[i].distance <= 10) {
            printf("%s\n", donors[i].name);
        }
    }

    return 0;
}
```

**Output:**

```text
Matching Donors:
Arun
Ravi
```

**Explanation:**

1. A structure named `Donor` stores the donor's name, blood group, and distance.
2. An array stores the donor information.
3. The `strcmp()` function compares the blood groups.
4. The program checks whether the distance is less than or equal to 10 km.
5. Matching donor names are printed.

### C. JAVA PROGRAM

**Prompt:**

"Generate a Java program for the Hemo application that searches for donors with a matching blood group within 10 km."

**AI-Generated Code:**

```java
class Donor {
    String name;
    String bloodGroup;
    int distance;

    Donor(String name, String bloodGroup, int distance) {
        this.name = name;
        this.bloodGroup = bloodGroup;
        this.distance = distance;
    }
}

public class Main {
    public static void main(String[] args) {

        Donor[] donors = {
            new Donor("Arun", "B+", 5),
            new Donor("Kumar", "O+", 8),
            new Donor("Priya", "B+", 12),
            new Donor("Ravi", "B+", 7)
        };

        String required = "B+";

        System.out.println("Matching Donors:");

        for (Donor donor : donors) {
            if (donor.bloodGroup.equals(required) &&
                donor.distance <= 10) {
                System.out.println(donor.name);
            }
        }
    }
}
```

**Output:**

```text
Matching Donors:
Arun
Ravi
```

**Explanation:**

1. A class named `Donor` stores the donor details.
2. The constructor initializes each donor object.
3. An array stores the donor objects.
4. The program compares the blood group and distance.
5. The matching donor names are displayed.

## 5. INTERACTING WITH MULTIPLE AI TOOLS USING PYTHON API

### Explanation

Python can communicate with AI services through their APIs. An API allows one application to send a prompt to an AI model and receive its generated response.

In this experiment, Python is used to send the same programming prompt to OpenAI and Google Gemini. Their responses are collected and compared automatically.

### Python API Integration Code

**Installation:**

```bash
pip install requests
```

**API Configuration:**

Set the following environment variables before executing the program:

```text
OPENAI_API_KEY=your_openai_api_key
GEMINI_API_KEY=your_gemini_api_key
OPENAI_MODEL=your_available_openai_model
GEMINI_MODEL=your_available_gemini_model
```

On Windows CMD, environment variables can be set for the current terminal session using:

```cmd
set OPENAI_API_KEY=your_openai_api_key
set GEMINI_API_KEY=your_gemini_api_key
set OPENAI_MODEL=your_available_openai_model
set GEMINI_MODEL=your_available_gemini_model
```

**Python Code:**

```python
import os
import requests
import json

prompt = """
Act as a software developer.
Generate a Python donor matching program for Hemo.
Find donors with the required blood group within 10 km.
Explain the solution and identify possible bugs.
"""

def ask_openai(prompt):
    url = "https://api.openai.com/v1/chat/completions"

    headers = {
        "Authorization": "Bearer " + os.environ["OPENAI_API_KEY"],
        "Content-Type": "application/json"
    }

    data = {
        "model": os.environ["OPENAI_MODEL"],
        "messages": [
            {"role": "user", "content": prompt}
        ]
    }

    response = requests.post(
        url, headers=headers, json=data, timeout=60
    )
    response.raise_for_status()

    result = response.json()

    return {
        "output": result["choices"][0]["message"]["content"],
        "tokens": result.get("usage", {}).get("total_tokens")
    }


def ask_gemini(prompt):
    model = os.environ["GEMINI_MODEL"]
    key = os.environ["GEMINI_API_KEY"]

    url = (
        "https://generativelanguage.googleapis.com/"
        "v1beta/models/" + model + ":generateContent"
    )

    headers = {
        "Content-Type": "application/json"
    }

    data = {
        "contents": [{
            "parts": [{"text": prompt}]
        }]
    }

    response = requests.post(
        url,
        headers=headers,
        params={"key": key},
        json=data,
        timeout=60
    )
    response.raise_for_status()

    result = response.json()

    output = result["candidates"][0]["content"]["parts"][0]["text"]
    tokens = result.get("usageMetadata", {}).get("totalTokenCount")

    return {
        "output": output,
        "tokens": tokens
    }


results = {}

for tool, function in [
    ("ChatGPT", ask_openai),
    ("Gemini", ask_gemini)
]:
    try:
        results[tool] = function(prompt)
    except Exception as error:
        results[tool] = {
            "output": "API request failed: " + str(error),
            "tokens": None
        }

for tool, result in results.items():
    print("\nAI TOOL:", tool)
    print("OUTPUT:")
    print(result["output"])
    print("TOTAL TOKENS:", result["tokens"])

with open("ai_comparison.json", "w", encoding="utf-8") as file:
    json.dump(results, file, indent=4)

print("\nComparison saved to ai_comparison.json")
```

**Expected Output:**

```text
AI TOOL: ChatGPT
OUTPUT:
[Generated donor matching program and explanation]

TOTAL TOKENS: [API usage value]

AI TOOL: Gemini
OUTPUT:
[Generated donor matching program and explanation]

TOTAL TOKENS: [API usage value]

Comparison saved to ai_comparison.json
```

**Explanation:**

1. Python imports the required libraries.
2. A common programming prompt is created.
3. The `ask_openai()` function sends the prompt to the OpenAI API.
4. The `ask_gemini()` function sends the same prompt to the Gemini API.
5. Both responses are collected.
6. Available token usage information is extracted.
7. The generated responses are displayed.
8. The results are saved in a JSON file for further analysis.

**Note:** The API keys and model names must be configured before execution. API usage and token reporting depend on the selected model and response metadata. This program makes actual API requests only when valid credentials and internet access are available.

## 6. IDENTIFYING BUGS IN AI-GENERATED CODE

### Explanation

Debugging is the process of identifying and correcting errors in a program. AI tools can help identify logical errors, syntax errors, and incorrect conditions.

**Example of a Buggy Program:**

```python
def find_donors(donors, blood_group, max_distance):
    result = []

    for donor in donors:
        if donor["blood_group"] == blood_group:
            if donor["distance"] >= max_distance:
                result.append(donor["name"])

    return result
```

**Problem:**

The distance condition uses `>=` instead of `<=`.

This means the program selects donors located at or beyond the maximum distance rather than donors within the specified distance.

**Corrected Code:**

```python
def find_donors(donors, blood_group, max_distance):
    result = []

    for donor in donors:
        if donor["blood_group"] == blood_group:
            if donor["distance"] <= max_distance:
                result.append(donor["name"])

    return result
```

**Observation:**

The AI-assisted debugging process identifies the incorrect comparison operator and corrects the logic.

## 7. OPTIMIZING THE CODE

### Explanation

Code optimization improves program performance, readability, and efficiency without changing the expected result.

**Original Code:**

```python
def find_donors(donors, blood_group, max_distance):
    result = []

    for donor in donors:
        if donor["blood_group"] == blood_group:
            if donor["distance"] <= max_distance:
                result.append(donor["name"])

    return result
```

**Optimized Code:**

```python
def find_donors(donors, blood_group, max_distance):
    return [
        donor["name"]
        for donor in donors
        if donor["blood_group"] == blood_group
        and donor["distance"] <= max_distance
    ]
```

**Advantages:**

1. Reduces unnecessary nested conditions.
2. Makes the code shorter and easier to read.
3. Maintains the same functionality.
4. Uses a list comprehension to filter matching donors.

**Observation:**

The optimized code improves readability. Both implementations have the same time and auxiliary space complexity.

## 8. TIME AND SPACE COMPLEXITY ANALYSIS

Complexity analysis measures how efficiently a program uses execution time and memory.

Let N represent the total number of registered donors.

| Operation             | Time Complexity | Explanation                                     |
| --------------------- | --------------- | ----------------------------------------------- |
| Traverse donor list   | O(N)            | Every donor is checked once.                    |
| Compare blood group   | O(1)            | String comparison for these short fixed labels. |
| Check distance        | O(1)            | One numerical comparison.                       |
| Store matching donors | O(N) worst case | All donors may match.                           |
| Total execution       | O(N)            | The program scans the donor list once.          |

**Space Complexity:**

- Input storage: O(N).
- Result storage: O(N) in the worst case.
- Auxiliary working space excluding input and output: O(1).

Therefore, the overall additional space used for the returned result is O(N).

## 9. GENERATING UNIT TEST CASES

### Explanation

Unit testing checks whether individual functions work correctly for different inputs. It helps identify errors before the program is integrated into a larger application.

**Python Unit Test Code:**

```python
import unittest

def find_donors(donors, blood_group, max_distance):
    return [
        donor["name"]
        for donor in donors
        if donor["blood_group"] == blood_group
        and donor["distance"] <= max_distance
    ]


class TestDonorMatching(unittest.TestCase):

    def setUp(self):
        self.donors = [
            {"name": "Arun", "blood_group": "B+", "distance": 5},
            {"name": "Kumar", "blood_group": "O+", "distance": 8},
            {"name": "Priya", "blood_group": "B+", "distance": 12},
            {"name": "Ravi", "blood_group": "B+", "distance": 10}
        ]

    def test_matching_donors(self):
        result = find_donors(self.donors, "B+", 10)
        self.assertEqual(result, ["Arun", "Ravi"])

    def test_no_matching_donors(self):
        result = find_donors(self.donors, "AB+", 10)
        self.assertEqual(result, [])

    def test_empty_list(self):
        result = find_donors([], "B+", 10)
        self.assertEqual(result, [])

    def test_distance_limit(self):
        result = find_donors(self.donors, "B+", 5)
        self.assertEqual(result, ["Arun"])


if __name__ == "__main__":
    unittest.main()
```

**Expected Output:**

```text
....
----------------------------------------------------------------------
Ran 4 tests

OK
```

### Unit Test Cases

| Test Case | Input Condition                       | Expected Result     |
| --------- | ------------------------------------- | ------------------- |
| Test 1    | Matching blood group and nearby donor | Donor is displayed. |
| Test 2    | No matching blood group               | Empty result.       |
| Test 3    | Empty donor list                      | Empty result.       |
| Test 4    | Donor exactly at distance limit       | Donor is included.  |

## 10. MANUAL CODING VS AI-ASSISTED CODING

### Manual Coding

Manual coding is the process of writing a program independently without depending on AI tools. The programmer must understand the problem, design the algorithm, write the code, identify errors, and test the program.

### AI-Assisted Coding

AI-assisted coding uses tools such as ChatGPT and Gemini to generate code, explain programming concepts, identify bugs, optimize solutions, and create test cases.

### Comparison Table

| Criteria         | Manual Coding                       | AI-Assisted Coding                          |
| ---------------- | ----------------------------------- | ------------------------------------------- |
| Code Generation  | Written by the programmer.          | Generated with AI assistance.               |
| Development Time | May take more time initially.       | Can reduce initial coding time.             |
| Debugging        | Errors are identified manually.     | AI can suggest possible corrections.        |
| Code Explanation | Requires programmer knowledge.      | AI can explain code step by step.           |
| Optimization     | Requires manual analysis.           | AI can suggest alternative implementations. |
| Testing          | Test cases are written manually.    | AI can generate test cases.                 |
| Accuracy         | Depends on programmer skill.        | Depends on prompt quality and AI output.    |
| Learning         | Improves independent coding skills. | Helps understand unfamiliar concepts.       |

## 11. CODE QUALITY ANALYSIS

The generated programs are evaluated using the following criteria.

| Evaluation Criteria    | Python    | C        | Java      |
| ---------------------- | --------- | -------- | --------- |
| Readability            | High      | Moderate | High      |
| Code Length            | Short     | Moderate | Moderate  |
| Memory Management      | Automatic | Manual   | Automatic |
| Execution Speed        | Moderate  | High     | High      |
| Ease of Testing        | Easy      | Moderate | Easy      |
| Development Complexity | Low       | Moderate | Moderate  |

**Analysis:**

- Python provides simple syntax and is easy to understand.
- C provides efficient execution but requires careful handling of data and memory.
- Java provides object-oriented structure and is suitable for larger applications.
- AI tools can generate code in all three languages, but the generated code must be checked and tested.
- The correctness of a program should be verified through actual execution rather than relying only on the AI explanation.

## 12. OBSERVATIONS

1. ChatGPT and Gemini can generate code for the same problem in multiple programming languages.
2. AI-assisted programming reduces the effort required to write an initial solution.
3. AI tools can identify logical errors, such as incorrect comparison operators.
4. Optimized code improves readability and maintainability.
5. Complexity analysis helps understand the performance of the generated program.
6. Unit tests help verify whether the program works for different input conditions.
7. Manual verification is necessary because AI-generated programs may contain logical or implementation errors.
8. Combining programmer knowledge with AI assistance produces a more reliable development process.

## 13. RESULT ANALYSIS

The following is a sample comparison framework. Actual ratings should be entered after running both AI tools and testing their generated programs.

| Criteria             | ChatGPT         | Google Gemini   |
| -------------------- | --------------- | --------------- |
| Code Quality         | To be evaluated | To be evaluated |
| Correctness          | To be evaluated | To be evaluated |
| Debugging Ability    | To be evaluated | To be evaluated |
| Optimization         | To be evaluated | To be evaluated |
| Explanation          | To be evaluated | To be evaluated |
| Unit Test Generation | To be evaluated | To be evaluated |

## CONCLUSION

AI-assisted programming helps developers generate, debug, optimize, and test programs more efficiently. By comparing ChatGPT and Google Gemini, the experiment demonstrates how multiple AI tools can support software development in Python, C, and Java. However, human verification and testing remain essential to ensure that the generated code is correct, efficient, and suitable for real-world applications.

## OUTPUT

Python code was developed to interact with multiple AI APIs, collect their generated responses, compare outputs, and save the results. Donor-matching programs were generated in Python, C, and Java, followed by debugging, optimization, complexity analysis, and unit testing.

## RESULT: The corresponding Prompt is executed successfully.
