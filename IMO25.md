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

## IMO Problem Solver Prompts Reference

| Prompt Name | Purpose | When Used | Key Requirements | Why Needed |
|-------------|---------|-----------|------------------|------------|
| **`step1_prompt`** | Main solution generation | Initial solution & corrections | - Rigor is paramount<br/>- Complete solutions only<br/>- TeX formatting<br/>- Structured output (Summary + Detailed Solution) | Establishes the foundational requirements for mathematical rigor. Ensures solutions aren't just correct answers but properly justified proofs. |
| **`self_improvement_prompt`** | Solution refinement | After initial solution generation | - Review and correct errors<br/>- Fill justification gaps<br/>- Follow system prompt structure | Gives the AI a chance to catch its own mistakes before external verification, improving solution quality. |
| **`verification_system_prompt`** | Solution verification/grading | Every solution verification cycle | - Act as IMO expert grader<br/>- Find all issues<br/>- Classify errors vs gaps<br/>- Step-by-step verification | Creates an independent "judge" to rigorously evaluate solutions, preventing the solver from being overly lenient with itself. |
| **`verification_reminder`** | Verification task context | Appended to verification requests | - Generate summary and verification log<br/>- Justify each step | Ensures the verification AI understands its specific task within the broader context. |
| **`correction_prompt`** | Bug report integration | When verification fails | - Address specific issues from bug report<br/>- Add explanations to avoid misunderstandings<br/>- Maintain system prompt compliance | Provides targeted feedback for improvement, allowing the solver to address specific weaknesses rather than starting over. |
| **`check_verification_prompt`** | Verification review | Post-verification assessment (commented out) | - Review findings for validity<br/>- Distinguish genuine flaws from concise arguments | Would help catch overly strict verification, but currently unused in the implementation. |
| **Completeness Check** | Solution validation | After solution generation | - Determine if solution claims completeness<br/>- Simple yes/no response | Ensures the system only proceeds with solutions that claim to be complete, filtering out partial attempts. |
| **Correctness Check** | Verification interpretation | After each verification | - Interpret verification results<br/>- Simple yes/no on solution correctness | Converts complex verification reports into binary decisions for the main logic loop. |

## Prompt Flow Architecture

### Primary Generation Flow
1. **`step1_prompt`** → AI generates initial solution
2. **`self_improvement_prompt`** → AI refines its own work
3. **Solution enters verification cycle**

### Verification & Correction Cycle
1. **`verification_system_prompt` + `verification_reminder`** → Independent AI evaluates solution
2. **Correctness Check** → Binary interpretation of verification
3. **`correction_prompt`** (if needed) → Targeted improvement using bug report
4. **Repeat until success criteria met**

## Design Philosophy

**Separation of Concerns**: The system uses different prompts for different AI "roles" (solver vs. grader) to avoid conflicts of interest.

**Iterative Refinement**: Multiple prompts support a feedback loop where solutions are continuously improved based on rigorous evaluation.

**Quality Gates**: Various check prompts ensure only high-quality, complete solutions proceed through the pipeline.

**Structured Output**: Prompts enforce consistent formatting, making it easier to parse and process results programmatically.