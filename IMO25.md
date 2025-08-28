https://github.com/lyang36/IMO25

This code implements an automated IMO (International Mathematical Olympiad) problem solver using OpenAI's API. Here's a comprehensive explanation:

```mermaid
graph TD
    A[Start: Read Problem File] --> B[Generate Initial Solution]
    B --> C[Self-Improvement Step]
    C --> D[Verify Solution]
    D --> E{Verification Passes?}
    
    E -->|Yes| F[Increment Correct Count]
    E -->|No| G[Increment Error Count<br/>Reset Correct Count]
    
    F --> H{Correct Count >= 5?}
    G --> I{Error Count >= 10?}
    
    H -->|Yes| J[✅ SUCCESS: Return Solution]
    H -->|No| K[Continue Verification Loop]
    
    I -->|Yes| L[❌ FAILURE: Return None]
    I -->|No| M[Generate Corrected Solution<br/>Using Bug Report]
    
    K --> D
    M --> D
    
    N{Max Iterations<br/>Reached?} --> O[❌ TIMEOUT FAILURE]
    
    style J fill:#90EE90
    style L fill:#FFB6C1
    style O fill:#FFB6C1
    
    subgraph "Verification Process"
        V1[Extract Detailed Solution]
        V2[Send to Verification Prompt]
        V3[Get Verification Response]
        V4[Check if Solution is Correct]
        V5[Generate Bug Report if Needed]
        
        V1 --> V2 --> V3 --> V4 --> V5
    end
    
    subgraph "API Interaction"
        API1[Build Request Payload]
        API2[Send HTTP Request]
        API3[Extract Response Text]
        
        API1 --> API2 --> API3
    end
```
## Overview

The script uses an iterative approach with AI to solve complex mathematical problems by generating solutions, verifying them, and refining them until a correct solution is found.

## Key Components

### 1. **Configuration & Setup**
- Uses OpenAI's o3 model (configured as "gpt-5")
- Custom logging system that writes to both stdout and log files
- API key management through environment variables

### 2. **Core Prompts**
The system uses several specialized prompts:
- **`step1_prompt`**: Instructs the AI to provide rigorous, complete mathematical solutions
- **`verification_system_prompt`**: Acts as an expert grader to verify solutions
- **`self_improvement_prompt`**: Asks the AI to review and improve its solution
- **`correction_prompt`**: Provides bug reports for solution refinement

### 3. **Main Workflow**## Key Functions Explained

### **API Interaction Layer**
```python
def build_request_payload(system_prompt, question_prompt, other_prompts=None)
def send_api_request(api_key, payload)
def extract_text_from_response(response_data)
```
These handle communication with OpenAI's o3 API, formatting requests and parsing responses.

### **Solution Verification System**
```python
def verify_solution(problem_statement, solution, verbose=True)
```
- Extracts the detailed solution portion
- Sends it to a verification prompt that acts as an expert IMO grader
- Returns a bug report if issues are found
- Uses a secondary check to determine if the solution is truly correct

### **Main Agent Function**
```python
def agent(problem_statement, other_prompts=[])
```
This orchestrates the entire solving process:

1. **Initial Exploration**: Generates first solution attempt
2. **Iterative Refinement Loop** (max 30 iterations):
   - If verification fails: Generate corrected solution using bug report
   - If verification passes: Increment success counter
   - Success condition: 5 consecutive successful verifications
   - Failure condition: 10 consecutive errors

### **Success Criteria**
The system requires **5 consecutive successful verifications** to ensure the solution is robust and not just lucky. This helps avoid false positives where a flawed solution might accidentally pass verification once.

### **Usage Example**
```bash
python solver.py problem_statement.txt --log results.log --max_runs 10
```

## Key Features

1. **Rigorous Verification**: Uses a separate AI instance as an "expert grader" to catch errors
2. **Iterative Improvement**: Automatically refines solutions based on feedback
3. **Robust Success Detection**: Requires multiple successful verifications
4. **Comprehensive Logging**: Tracks all interactions and timestamps
5. **Error Handling**: Graceful failure modes and retry mechanisms

The system essentially creates a feedback loop where an AI solver and AI verifier work together to produce mathematically rigorous solutions to complex problems.