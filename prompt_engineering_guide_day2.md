# Prompt Engineering Techniques 

## Basic Techniques

### 1. **Zero-Shot Prompting**
**Definition:** Asking the model to perform a task without providing any examples.

**Example:**
```
Bad: "Translate this"
Good: "Translate the following English text to French: 'Hello, how are you?'"
```

### 2. **One-Shot Prompting**
**Definition:** Providing a single example before asking the model to perform the task.

**Example:**
```
Example: Translate "Hello" to Spanish → "Hola"
Now translate "Good morning" to Spanish:
```

### 3. **Few-Shot Prompting**
**Definition:** Providing multiple examples (typically 2-5) to guide the model's behavior.

**Example:**
```
Example 1: "happy" → positive
Example 2: "sad" → negative
Example 3: "excited" → positive
Now classify: "disappointed" →
```

### 4. **Explicit Instructions**
**Definition:** Clearly stating what you want the model to do, step by step.

**Example:**
```
Bad: "Fix this code"
Good: "Review the following Python function, identify any bugs, explain what's wrong, and provide a corrected version with comments explaining the fix."
```

### 5. **Role Assignment**
**Definition:** Assigning a specific role or persona to the model to guide its responses.

**Example:**
```
"You are a senior software engineer with 10 years of experience in Python. Review this code and provide professional feedback."
```

---

## Advanced Techniques

### 6. **Chain-of-Thought (CoT)**
**Definition:** Encouraging the model to show its reasoning process step by step.

**Example:**
```
Question: A store has 15 apples. They sell 3 in the morning and 5 in the afternoon. How many are left?
Answer: Let me think step by step:
1. Start with 15 apples
2. Subtract 3 sold in morning: 15 - 3 = 12
3. Subtract 5 sold in afternoon: 12 - 5 = 7
4. Final answer: 7 apples remain
```

### 7. **Self-Consistency**
**Definition:** Asking the model to generate multiple responses and then select the most consistent one.

**Example:**
```
"Solve this problem three times, showing your work each time. Then identify which solution is most consistent and explain why."
```

### 8. **Tree of Thoughts**
**Definition:** Exploring multiple reasoning paths simultaneously and evaluating them.

**Example:**
```
"Consider three different approaches to solve this problem:
Approach 1: [method]
Approach 2: [method]
Approach 3: [method]
Evaluate each and choose the best one."
```

### 9. **ReAct (Reasoning + Acting)**
**Definition:** Combining reasoning with action-taking in a structured format.

**Example:**
```
Thought: I need to find the capital of France.
Action: Search for "capital of France"
Observation: Paris is the capital of France.
Thought: I have the answer.
Final Answer: Paris
```

