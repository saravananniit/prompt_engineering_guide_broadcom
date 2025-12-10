# Prompt Engineering Frameworks 

## General Purpose Frameworks

### 1. **CRISPE Framework**
**Definition:** A structured approach with Capacity, Role, Insight, Statement, Personality, and Experiment components.

**Structure:**
- **C**apacity: What the model should act as
- **R**ole: Specific role/persona
- **I**nsight: Context and background
- **S**tatement: The task to perform
- **P**ersonality: Tone and style
- **E**xperiment: Iteration and refinement

**Example:**
```
CAPACITY: Act as a senior software architect
ROLE: You are a Python expert with 15 years of experience
INSIGHT: The codebase uses Django 4.0 and follows RESTful principles
STATEMENT: Review this API endpoint and suggest improvements for scalability
PERSONALITY: Professional, constructive, and detailed
EXPERIMENT: Provide 3 alternative approaches ranked by effectiveness
```

---

### 2. **CLEAR Framework**
**Definition:** Context, Language, Examples, Actions, and Refinement structure.

**Structure:**
- **C**ontext: Background information
- **L**anguage: Specific terminology and style
- **E**xamples: Sample inputs/outputs
- **A**ctions: Specific tasks to perform
- **R**efinement: Iteration instructions

**Example:**
```
CONTEXT: We're building a microservices architecture for an e-commerce platform
LANGUAGE: Use technical terms like "service mesh", "API gateway", "circuit breaker"
EXAMPLES: 
  Input: "User authentication service"
  Output: "Service design with JWT tokens, rate limiting, and OAuth2 integration"
ACTIONS:
  1. Design the service architecture
  2. Define API contracts
  3. Specify error handling
  4. Document deployment strategy
REFINEMENT: If the design is too complex, simplify while maintaining core functionality
```

---

### 3. **BART Framework**
**Definition:** Background, Action, Result, and Tone framework.

**Structure:**
- **B**ackground: Context and situation
- **A**ction: What needs to be done
- **R**esult: Expected outcome
- **T**one: Communication style

**Example:**
```
BACKGROUND: Our application is experiencing slow response times during peak hours
ACTION: Analyze the codebase, identify bottlenecks, and propose optimization strategies
RESULT: A prioritized list of optimizations with expected performance improvements
TONE: Technical but accessible, with clear explanations for non-technical stakeholders
```

---

### 4. **RACE Framework**
**Definition:** Role, Audience, Context, and Execution framework.

**Structure:**
- **R**ole: Who the model is acting as
- **A**udience: Who will read/use the output
- **C**ontext: Background and constraints
- **E**xecution: How to perform the task

**Example:**
```
ROLE: Act as a cybersecurity consultant
AUDIENCE: Technical team members with intermediate security knowledge
CONTEXT: We're implementing a new authentication system and need security review
EXECUTION: 
  1. Review authentication flow
  2. Identify vulnerabilities
  3. Rate severity (Critical/High/Medium/Low)
  4. Provide specific remediation steps
  5. Include code examples for fixes
```

---

### 5. **STAR Framework**
**Definition:** Situation, Task, Action, and Result framework (adapted for prompts).

**Structure:**
- **S**ituation: Current state or problem
- **T**ask: What needs to be accomplished
- **A**ction: Steps to take
- **R**esult: Expected outcome

**Example:**
```
SITUATION: Our database queries are taking 5+ seconds, affecting user experience
TASK: Optimize database performance without changing the data model
ACTION:
  1. Analyze slow queries
  2. Identify missing indexes
  3. Suggest query optimizations
  4. Provide migration scripts
RESULT: Queries should complete in under 500ms with 90% improvement
```

---


