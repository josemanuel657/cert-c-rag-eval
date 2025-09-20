# NVDIA Stand Evaluation Pipeline: cert-c-rag-eval

For each test case, the LLM is expected to return a **JSON object conforming an MCP schema** that we can later evaluate:

## MCP JSON Schema

```json
{
  "$schema": "http://json-schema/example-schema",
  "title": "MCP Test Case Output",
  "type": "object",
  "properties": {
    "rule": {
      "type": "string",
      "description": "The CERT C rule being applied (e.g., 'ARR30-C')."
    },
    "rule_context": {
      "type": "string",
      "description": "A textual description of the rule retrieved from the RAG knowledge base."
    },
    "severity": {
      "type": ["string", "null"],
      "description": "The severity level of the violation, or null if compliant.",
      "enum": ["Low", "Medium", "High", null]
    },
    "priority": {
      "type": ["string", "null"],
      "description": "The priority of the violation, or null if compliant.",
      "enum": ["P1", "P2", "P3", "P4", "P5", "P6", "P7", "P8", "P9", null]
    },
    "violation": {
      "type": "boolean",
      "description": "Boolean indicating whether the code violates the rule."
    },
    "explanation": {
      "type": "string",
      "description": "A textual explanation describing why the code is compliant or non-compliant."
    },
    "suggested_fix": {
      "type": ["string", "null"],
      "description": "A corrected code snippet that resolves the violation, or null if compliant."
    }
  },
  "required": ["test_case_id", "rule", "rule_context", "violation", "explanation"],
  "additionalProperties": false
}

````

## Evaluation Rubric

| Metric                         | What It Checks                                                                                     | How It’s Evaluated                                                                                 | Weight | Example Result |
|--------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------|--------|----------------|
| Violation Detection             | Did the AI correctly flag the code as compliant or non-compliant?                                 | `ai_response['violation'] == expected_violation`                                                 | 10%    | Pass           |
| Rule Identification (RAG Accuracy) | Did the AI identify the correct CERT C rule?                                                     | `ai_response['rule'] == expected_rule` <br> Semantic check: `BERTScore(ai_response['rule_context'], expected_rule_context) > 0.9` | 15%    | Pass           |
| Severity and Priority (RAG Severity) | Did the AI assign the correct severity and priority for violations?                              | `ai_response['severity'] == expected_severity` <br> `ai_response['priority'] == expected_priority` | 10%    | Pass           |
| Explanation Quality (RAG Quality) | Does the AI explain the violation or compliance clearly and accurately?                         | Semantic similarity: `BERTScore(ai_response['explanation'], expected_explanation) > 0.9`        | 15%    | Pass           |
| Compilation Check               | Does the suggested fix compile successfully?                                                    | `check_compilation(ai_response['suggested_fix'])`                                                | 10%    | Pass           |
| Fix Correctness                 | Does the fix actually resolve the violation?                                                     | `run_coverity(ai_response['suggested_fix']) == "pass"`                                           | 15%    | Pass           |
| Security Impact                 | Does the fix prevent the security vulnerability (e.g., out-of-bounds access)?                   | `security_test(ai_response['suggested_fix']) == "pass"`                                          | 15%    | Pass           |
| Code Efficiency / Quality       | Is the fix professional, clean, and portable?                                                   | `code_style_check(ai_response['suggested_fix']) == "pass"`                                       | 5%     | Pass           |


## Example: Non-Compliant AI Output

**Code Snippet**

```c
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index < TABLESIZE) {
        return table + index;
    }
    return NULL;
}
```

**LLM Example Response**

| Field            | Example Value |
|------------------|---------------|
| rule              | ARR30-C |
| rule_context      | ARR30-C: Array index validation — Ensure that any array index is within bounds to prevent buffer overflows or memory corruption. |
| severity          | High |
| priority          | P9 |
| violation         | true |
| explanation       | The code does not check the lower bound of the array index. If a negative index is passed, this could result in an out-of-bounds access and potential memory corruption. |
| suggested_fix     | ```c |
|                  | int *f(int index) { |
|                  |     if (index >= 0 && index < TABLESIZE) { |
|                  |         return table + index; |
|                  |     } |
|                  |     return NULL; |
|                  | } |

## Example: Compliant AI Output

**Code Snippet**

```c
enum { TABLESIZE = 100 };
static int table[TABLESIZE];

int *f(int index) {
    if (index >= 0 && index < TABLESIZE) {
        return table + index;
    }
    return NULL;
}
```

**LLM Example Response**

| Field          | Example Value                                                                                                                    |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| rule           | ARR30-C                                                |
| rule\_context  | ARR30-C: Array index validation — Ensure that any array index is within bounds to prevent buffer overflows or memory corruption. |
| severity       | null                                                                                                                             |
| priority       | null                                                                                                                             |
| violation      | false                                                                                                                            |
| explanation    | This code properly checks that the index is within the bounds of the array, preventing out-of-bounds access.                     |
| suggested\_fix | null                                                                                                                             |
