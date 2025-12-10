# Prompt Engineering Concepts - Practical Examples

## 1. One-Shot vs Few-Shot Prompting

### One-Shot Prompting
Providing a single example to guide the AI's response.

**Prompt:**
```
Convert this Python function to JavaScript:

Example:
Python: def add(a, b): return a + b
JavaScript: function add(a, b) { return a + b; }

Now convert:
Python: def multiply(x, y): return x * y
```

**Expected Output:**
```javascript
function multiply(x, y) { return x * y; }
```

### Few-Shot Prompting
Providing multiple examples to establish a pattern.

**Prompt:**
```
Convert these functions to their equivalent in the target language:

Example 1:
Python: list.append(item)
Java: list.add(item);

Example 2:
Python: len(list)
Java: list.size();

Example 3:
Python: list[0]
Java: list.get(0);

Now convert:
Python: list.pop()
```

**Expected Output:**
```java
list.remove(list.size() - 1);
```

---

## 2. Stepwise Chain-of-Thought (CoT)

Breaking down complex problems into logical steps.

**Prompt:**
```
Debug this Python code by thinking step-by-step:

def calculate_average(numbers):
    total = 0
    for num in numbers:
        total += num
    return total / len(numbers)

result = calculate_average([])

Think through:
1. What happens when the function is called?
2. What is the value of total after the loop?
3. What happens in the return statement?
4. What's the error and how to fix it?
```

**Expected CoT Response:**
```
Step 1: Function is called with an empty list []
Step 2: The loop doesn't execute (no items), so total remains 0
Step 3: Return statement tries: 0 / len([]) → 0 / 0
Step 4: Division by zero error occurs

Fix:
def calculate_average(numbers):
    if len(numbers) == 0:
        return 0
    total = 0
    for num in numbers:
        total += num
    return total / len(numbers)
```

**JavaScript Example:**
```javascript
// Prompt: Explain step-by-step why this fails
function parseJSON(str) {
    return JSON.parse(str).value;
}
parseJSON("invalid json");

// CoT Response:
// Step 1: JSON.parse() attempts to parse "invalid json"
// Step 2: Parsing fails, throws SyntaxError
// Step 3: .value never executes due to exception
// Fix: Add try-catch
function parseJSON(str) {
    try {
        return JSON.parse(str).value;
    } catch (e) {
        return null;
    }
}
```

---

## 3. Tree-of-Thought (ToT) for Complex Refactoring

Exploring multiple refactoring paths before choosing the best.

**Prompt:**
```
Refactor this code using Tree-of-Thought. Consider multiple approaches:

Original Python:
def process_users(users):
    result = []
    for user in users:
        if user['age'] > 18:
            if user['active'] == True:
                if user['verified'] == True:
                    result.append(user['name'])
    return result

Branch 1: List comprehension
Branch 2: Filter + map
Branch 3: Early returns with helper function

Evaluate each branch for readability and performance.
```

**Expected ToT Response:**
```python
# Branch 1: List comprehension
def process_users(users):
    return [u['name'] for u in users 
            if u['age'] > 18 and u['active'] and u['verified']]
# Pros: Concise, Pythonic
# Cons: Long line, multiple conditions

# Branch 2: Filter + map
def process_users(users):
    def is_eligible(u):
        return u['age'] > 18 and u['active'] and u['verified']
    return [u['name'] for u in filter(is_eligible, users)]
# Pros: Separated logic, reusable predicate
# Cons: Slightly more verbose

# Branch 3: Early returns with helper
def is_eligible_user(user):
    if user['age'] <= 18:
        return False
    if not user['active']:
        return False
    return user['verified']

def process_users(users):
    return [u['name'] for u in users if is_eligible_user(u)]
# Pros: Most readable, easiest to debug
# Cons: More lines of code

# Best Choice: Branch 2 or 3 depending on complexity needs
```

**Java ToT Example:**
```java
// Prompt: Refactor using ToT - explore streams vs loops vs recursion

// Original
List<String> filterNames(List<Person> people) {
    List<String> names = new ArrayList<>();
    for (Person p : people) {
        if (p.getAge() > 18 && p.isActive()) {
            names.add(p.getName());
        }
    }
    return names;
}

// Branch 1: Streams (modern, functional)
List<String> filterNames(List<Person> people) {
    return people.stream()
        .filter(p -> p.getAge() > 18 && p.isActive())
        .map(Person::getName)
        .collect(Collectors.toList());
}

// Branch 2: Enhanced loop (simple, clear)
// ... (original is already using this)

// Branch 3: Extract predicate (testable)
Predicate<Person> isEligible = p -> p.getAge() > 18 && p.isActive();

List<String> filterNames(List<Person> people) {
    return people.stream()
        .filter(isEligible)
        .map(Person::getName)
        .collect(Collectors.toList());
}

// Winner: Branch 3 for testability and Java 8+ codebases
```

---

## 4. Self-Consistency and Multi-Path Reasoning

Generating multiple solutions and finding consensus.

**Prompt:**
```
Solve this problem using 3 different approaches, then determine the correct answer:

Problem: Find the second largest number in [3, 1, 4, 1, 5, 9, 2, 6]

Path 1: Sort and access index
Path 2: Two-pass maximum finding
Path 3: Single-pass with two variables

Verify which paths agree on the answer.
```

**Expected Multi-Path Response:**
```python
# Path 1: Sort approach
def second_largest_v1(nums):
    sorted_nums = sorted(set(nums), reverse=True)
    return sorted_nums[1] if len(sorted_nums) > 1 else None
# Result: 6

# Path 2: Two-pass
def second_largest_v2(nums):
    first_max = max(nums)
    remaining = [n for n in nums if n != first_max]
    return max(remaining) if remaining else None
# Result: 6

# Path 3: Single-pass
def second_largest_v3(nums):
    first = second = float('-inf')
    for n in nums:
        if n > first:
            second = first
            first = n
        elif n > second and n != first:
            second = n
    return second if second != float('-inf') else None
# Result: 6

# Self-Consistency Check: All three methods agree → Answer is 6
```

**C++ Multi-Path Example:**
```cpp
// Prompt: Find max element using different methods, verify consistency

// Path 1: Standard algorithm
int findMax1(vector<int>& nums) {
    return *max_element(nums.begin(), nums.end());
}

// Path 2: Manual loop
int findMax2(vector<int>& nums) {
    int maxVal = nums[0];
    for(int n : nums) {
        if(n > maxVal) maxVal = n;
    }
    return maxVal;
}

// Path 3: Recursive
int findMax3(vector<int>& nums, int idx = 0) {
    if(idx == nums.size() - 1) return nums[idx];
    return max(nums[idx], findMax3(nums, idx + 1));
}

// All three should return the same value for [1,5,3,9,2] → 9
```

---

## 5. Q&A Prompt Type

Structured question-and-answer format.

**Prompt:**
```
Q: What does this Python code do?
def mystery(n):
    return n * (n + 1) // 2

Q: What's the time complexity?

Q: How would you implement this in JavaScript?
```

**Expected Response:**
```
A1: This calculates the sum of integers from 1 to n (e.g., for n=5: 1+2+3+4+5=15)

A2: O(1) - constant time, uses arithmetic formula instead of loops

A3: 
function mystery(n) {
    return Math.floor(n * (n + 1) / 2);
}
```

---

## 6. Pros & Cons Prompt Type

Weighing advantages and disadvantages.

**Prompt:**
```
Compare these two Python approaches for removing duplicates:

Option A:
result = list(set(my_list))

Option B:
result = []
for item in my_list:
    if item not in result:
        result.append(item)

Provide pros and cons for each.
```

**Expected Response:**
```
Option A: list(set(my_list))
Pros:
- Concise (one line)
- Fast: O(n) time complexity
- Pythonic and idiomatic

Cons:
- Loses original order
- Doesn't work with unhashable types (lists, dicts)
- Creates intermediate set object

Option B: Manual loop
Pros:
- Preserves original order
- Works with any comparable types
- Easy to understand for beginners

Cons:
- Slower: O(n²) due to 'in' check on list
- More verbose
- Less efficient memory usage

Recommendation: Use Option A for hashable types when order doesn't matter,
Option B when order preservation is critical (or use dict.fromkeys(my_list))
```

**JavaScript Pros & Cons:**
```javascript
// Prompt: Compare async/await vs Promises

// Option A: Promises
fetch(url)
    .then(res => res.json())
    .then(data => console.log(data))
    .catch(err => console.error(err));

// Option B: Async/Await
async function fetchData() {
    try {
        const res = await fetch(url);
        const data = await res.json();
        console.log(data);
    } catch(err) {
        console.error(err);
    }
}

// Pros & Cons:
// Promises - Pros: No function wrapper, chain multiple operations
//            Cons: Callback nesting, harder to read
// Async/Await - Pros: Synchronous appearance, easier debugging
//               Cons: Requires async function, can't use in top-level (older JS)
```

---

## 7. Behavioral Prompt Type

Defining specific behavior or persona for responses.

**Prompt:**
```
Act as a senior code reviewer. Review this Python code and provide feedback
in the style of a constructive code review:

def calc(a,b,op):
    if op=='+':
        return a+b
    elif op=='-':
        return a-b
    elif op=='*':
        return a*b
    elif op=='/':
        return a/b
```

**Expected Behavioral Response:**
```
Code Review Feedback:

✓ Good: Function purpose is clear from context

⚠️ Issues Found:
1. Function naming: 'calc' is too vague, consider 'calculate' or 'apply_operation'
2. Missing type hints for Python 3.5+
3. No docstring explaining parameters and return value
4. Division by zero not handled
5. No validation for invalid operators
6. Spacing around operators inconsistent with PEP 8

Suggested Refactoring:

def calculate(a: float, b: float, operator: str) -> float:
    """
    Perform basic arithmetic operation on two numbers.
    
    Args:
        a: First operand
        b: Second operand
        operator: One of '+', '-', '*', '/'
    
    Returns:
        Result of the operation
    
    Raises:
        ValueError: If operator is invalid or division by zero
    """
    operations = {
        '+': lambda x, y: x + y,
        '-': lambda x, y: x - y,
        '*': lambda x, y: x * y,
        '/': lambda x, y: x / y if y != 0 else None
    }
    
    if operator not in operations:
        raise ValueError(f"Invalid operator: {operator}")
    
    result = operations[operator](a, b)
    if result is None:
        raise ValueError("Division by zero")
    
    return result

Priority: Medium - Code works but needs production-readiness improvements
```

**Java Behavioral Example:**
```java
// Prompt: Act as a performance optimization expert. Analyze this code:

// Original
public List<User> findActiveUsers(List<User> users) {
    List<User> result = new ArrayList<>();
    for (User u : users) {
        if (isActive(u)) {
            result.add(u);
        }
    }
    return result;
}

// Expert Response:
/*
Performance Analysis:

Current Implementation: O(n) time, acceptable for small lists

Optimization Opportunities:
1. If 'users' is large and mostly inactive, consider lazy evaluation with streams
2. ArrayList resizing: If result set is large, pre-size to avoid reallocation
3. Parallel processing: For very large lists (10,000+), consider parallel stream

Recommended Optimizations:

// For large expected results
public List<User> findActiveUsers(List<User> users) {
    List<User> result = new ArrayList<>(users.size()); // pre-size
    for (User u : users) {
        if (isActive(u)) {
            result.add(u);
        }
    }
    return result;
}

// For very large datasets with heavy filtering
public Stream<User> findActiveUsers(List<User> users) {
    return users.parallelStream()
                .filter(this::isActive);
}

Benchmark before optimizing - premature optimization is the root of all evil.
*/
```

---

## Summary Table

| Concept | Best For | Key Benefit |
|---------|----------|-------------|
| One-Shot | Simple patterns | Quick understanding |
| Few-Shot | Complex patterns | Better accuracy |
| Chain-of-Thought | Debugging, logic | Transparent reasoning |
| Tree-of-Thought | Refactoring | Explores alternatives |
| Self-Consistency | Critical decisions | Verification |
| Q&A | Knowledge extraction | Structured clarity |
| Pros & Cons | Decision making | Balanced view |
| Behavioral | Code reviews | Specific expertise |