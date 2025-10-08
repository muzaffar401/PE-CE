# 🧠 Prompt Engineering aur Context Engineering - Complete Guide

## Roman Urdu Mein AI Development ke Core Concepts

### 🎯 Beginners ke Liye Simple Guide

Agar aap AI development mein naye hain, to ye guide aapke liye perfect hai! Main har concept ko step-by-step explain karunga with simple examples.

### Table of Contents
1. [Introduction - Taaruf](#introduction)
2. [Prompt Engineering - Prompt Engineering](#prompt-engineering)
3. [Context Engineering - Context Engineering](#context-engineering)
4. [Key Differences - Key Differences](#key-differences)
5. [Advanced Techniques - Advanced Techniques](#advanced-techniques)
6. [Practical Examples - Practical Examples](#practical-examples)
7. [Best Practices - Best Practices](#best-practices)
8. [Real-World Implementation - Real-World Implementation](#real-world-implementation)

---

## Introduction - Taaruf {#introduction}

### 🤔 Kya Hai Ye Dono Concepts?

**Simple Explanation:**
- **Prompt Engineering** = AI ko batana "Kya karna hai"
- **Context Engineering** = AI ko batana "Kaise karna hai"

### 🏠 Real Life Example - Ghar ka Example

**Prompt Engineering:**
- Aap cook ko kehte hain: "Dal banao" (Kya karna hai)
- Lekin cook ko pata nahi ke aapko kitni spicy chahiye, kitni quantity chahiye

**Context Engineering:**
- Aap cook ko kehte hain: "Dal banao, medium spicy, 4 logon ke liye, ghee use karna" (Kaise karna hai)
- Ab cook perfect dal bana sakta hai!

### 🎯 AI ke Saath Same Concept

| Concept | Simple Meaning | Example |
|---------|----------------|---------|
| **Prompt Engineering** | AI ko task batana | "Write a story" |
| **Context Engineering** | AI ko details batana | "Write a funny story for kids about a cat" |

---

## Prompt Engineering - Prompt Engineering {#prompt-engineering}

### 🔹 Definition - Definition

**Prompt Engineering** ka matlab hai AI ko clear aur detailed instructions dena.

### 🎯 Simple Example

**❌ Bad Prompt (Confusing):**
"Write something about food"

**✅ Good Prompt (Clear):**
"Write a recipe for biryani with step-by-step instructions"

### 🔹 Why Important? - Kyon Zaroori Hai?

**Problem without good prompts:**
- AI confused ho jata hai
- Galat answers deta hai
- Inconsistent responses

**Solution with good prompts:**
- AI exactly samajh jata hai
- Correct answers deta hai
- Consistent responses

### 🔹 Prompt Engineering ke Main Elements - 5 Important Parts

**Think of it like ordering food:**

| Element | Simple Meaning | Food Example | AI Example |
|---------|----------------|--------------|------------|
| **Role** | AI ka job batana | "You are a chef" | "You are a teacher" |
| **Task** | Kya karna hai | "Make pasta" | "Explain math" |
| **Context** | Background info | "For 4 people" | "For a 10-year-old" |
| **Constraints** | Rules/limits | "No spicy food" | "Use simple words" |
| **Output format** | Kis form me chahiye | "In a bowl" | "In bullet points" |

### 🎯 Complete Example

**Role:** "You are a friendly teacher"
**Task:** "Explain what is rain"
**Context:** "For a 5-year-old child"
**Constraints:** "Use very simple words, no big terms"
**Output format:** "In 3 short sentences"

**Final Prompt:**
"You are a friendly teacher. Explain what is rain for a 5-year-old child. Use very simple words, no big terms. Answer in 3 short sentences."

### 🔹 Prompt Engineering Techniques - 8 Easy Methods

#### 1. **Role Prompting - Role Prompting**

AI ko ek specific job/role dena.

**Simple Example:**
- ❌ "Write about health"
- ✅ "You are a doctor. Write about health tips for patients"

**Real Example:**
"You are a friendly math teacher. Explain multiplication to a 8-year-old student."

**Benefits:**
- AI uss role mein sochta hai
- More focused answers
- Professional responses

#### 2. **Chain-of-Thought Prompting - Step-by-Step Thinking**

AI se step-by-step sochne ko kehna.

**Simple Example:**
- ❌ "Calculate 15 + 25"
- ✅ "Let's solve 15 + 25 step by step. First add 5 + 5 = 10, then 1 + 2 = 3, so answer is 30"

**Real Example:**
"Let's solve this math problem step by step:
Problem: If 1 apple costs 10 rupees, how much do 5 apples cost?
Step 1: 1 apple = 10 rupees
Step 2: 5 apples = 5 × 10 = 50 rupees
Step 3: So 5 apples cost 50 rupees"

**Benefits:**
- AI ka thinking process clear hota hai
- Complex problems easy solve hote hain
- Mistakes kam hote hain

#### 3. **Few-Shot Prompting - Examples Dena**

AI ko examples de kar pattern samjhana.

**Simple Example:**
- ❌ "Make sentences polite"
- ✅ "Convert to polite tone:
1. Shut the door → Please close the door
2. Give me water → Could you please give me water
3. Move your car → ?"

**Real Example:**
"Convert these sentences to polite tone:
1. 'Shut the door' → 'Please close the door'
2. 'Give me water' → 'Could you please give me water'
3. 'Move your car' → ?"

**Benefits:**
- AI pattern samajh jata hai
- Same style mein answers deta hai
- Examples se fast learning

#### 4. **Zero-Shot Prompting - Direct Task**

Bina examples diye AI se direct kaam karwana.

**Simple Example:**
- ❌ "Do something with this text"
- ✅ "Summarize this paragraph in simple English"

**Real Example:**
"Summarize this paragraph in simple English:
[Your paragraph here]"

**Benefits:**
- Fast aur easy
- Examples ki zaroorat nahi
- Direct task complete hota hai

#### 5. **ReAct Prompting - Think + Act**

AI se pehle sochna, phir action lena.

**Simple Example:**
- ❌ "Find weather"
- ✅ "First think what information you need, then search for current weather in Karachi"

**Real Example:**
"Think about what information you need to answer this question, then use the search tool to find it and summarize the result.

Question: What is the current weather in Karachi?"

**Benefits:**
- AI pehle sochta hai, phir kaam karta hai
- Better problem solving
- More intelligent responses

#### 6. **Self-Consistency Prompting - Multiple Options**

AI se multiple solutions mang kar best choose karwana.

**Simple Example:**
- ❌ "How to save money?"
- ✅ "Give me 3 different ways to save money, then tell me which one is best and why"

**Real Example:**
"Generate 3 possible solutions for this problem and then choose the most logical one with explanation.

Problem: How to save money on groceries?"

**Benefits:**
- Multiple ideas milte hain
- Best option choose hota hai
- Better decisions

#### 7. **Instruction Chaining - Step-by-Step Tasks**

Bade task ko chote steps mein todna.

**Simple Example:**
- ❌ "Clean this messy data"
- ✅ "1. Remove extra spaces, 2. Fix spelling errors, 3. Sort alphabetically"

**Real Example:**
"1. Extract all product names from this text
2. Clean the names (remove extra spaces, special characters)
3. Sort them alphabetically
4. Count how many products you found"

**Benefits:**
- Complex tasks easy ho jate hain
- Step-by-step execution
- Better results

#### 8. **Style or Tone Prompting - Communication Style**

AI ke response ka style/tone fix karna.

**Simple Example:**
- ❌ "Explain gravity"
- ✅ "Explain gravity in a friendly way, like talking to a child"

**Real Example:**
"Explain this concept in a friendly, teacher-like tone using simple English. Avoid technical jargon and use analogies where possible."

**Benefits:**
- Consistent communication style
- Audience ke hisab se responses
- Better user experience

---

## Context Engineering - Context Engineering {#context-engineering}

### 🔹 Definition - Definition

**Context Engineering** ka matlab hai AI ko background information dena taake wo better responses de.

### 🎯 Simple Example

**❌ Without Context:**
"Suggest a meal plan"

**✅ With Context:**
"You are a nutrition expert. The user is vegetarian and allergic to peanuts. Suggest a meal plan."

**Result:** Context ke bina AI galti karega (peanut suggest karega), context ke saath accurate response milega.

### 🔹 Key Concept - Key Concept

> **Prompt** = "Kya karna hai"
> **Context** = "Kis situation mein karna hai"

### 🏠 Real Life Example

**Restaurant mein:**
- **Prompt:** "Food order karo"
- **Context:** "Customer vegetarian hai, spicy nahi khata, 2 logon ke liye"

**AI ke saath:**
- **Prompt:** "Write a story"
- **Context:** "For kids, about friendship, happy ending"

### 🔹 Types of Context - 4 Types of Context

**Think of it like different types of information:**

| Type | Simple Meaning | Real Example |
|------|----------------|--------------|
| **Static Context** | Fixed information | "You are a math teacher" |
| **Dynamic Context** | Changing information | "User just asked about multiplication" |
| **External Context** | Outside data | "Today's weather is sunny" |
| **User Context** | User's preferences | "User likes simple explanations" |

### 🎯 Complete Example

**Static Context:** "You are a friendly teacher"
**Dynamic Context:** "Student just learned addition"
**External Context:** "It's exam week"
**User Context:** "Student prefers visual examples"

**Combined:**
"You are a friendly teacher. The student just learned addition and it's exam week. The student prefers visual examples. Explain subtraction."

### 🔹 Context Engineering Techniques

#### 1. **Contextual Prompt Injection - Contextual Prompt Injection**

AI ke prompt me related data dynamically inject karna.

```python
# Example
user_history = "User ne pehle kaha tha 'I'm allergic to dairy.'"
current_prompt = "Suggest a meal plan."

# Combined
full_prompt = f"""
{user_history}
{current_prompt}
Avoid dairy-based meals.
"""
```

**Benefits:**
- Personalized responses
- Memory of past interactions
- Consistent user experience

#### 2. **Memory Buffering - Memory Buffering**

Past conversation ya user data save karna.

```python
# Example
conversation_memory = {
    "user_project": "FastAPI",
    "user_level": "intermediate",
    "preferred_language": "Python"
}

prompt = f"""
User's project: {conversation_memory['user_project']}
User's level: {conversation_memory['user_level']}
Write authentication code.
"""
```

**Benefits:**
- No repetition of information
- Contextual responses
- Better user experience

#### 3. **Long-term Context Linking - Long-term Context Linking**

Project ya user history (months old) ko recall karna.

```python
# Example
user_profile = {
    "name": "Muzaffar Ahmed",
    "tech_stack": ["OpenAI Agent SDK", "Next.js", "FastAPI"],
    "projects": ["Chatbot", "E-commerce", "Analytics Dashboard"]
}

prompt = f"""
User: {user_profile['name']}
Tech Stack: {', '.join(user_profile['tech_stack'])}
Previous Projects: {', '.join(user_profile['projects'])}

Suggest a new project idea.
"""
```

**Benefits:**
- Personalized suggestions
- Relevant examples
- Better project recommendations

#### 4. **Vector Context Retrieval - Vector Context Retrieval**

Semantic search se related past info nikal kar inject karna.

```python
# Example (RAG System)
def get_relevant_context(query: str, knowledge_base: list) -> str:
    # Semantic search implementation
    relevant_docs = semantic_search(query, knowledge_base)
    return "\n".join(relevant_docs)

prompt = f"""
Context from knowledge base:
{get_relevant_context("Python authentication", knowledge_base)}

Answer the user's question about authentication.
"""
```

**Benefits:**
- Relevant information retrieval
- Up-to-date responses
- Better accuracy

---

## Key Differences - Key Differences {#key-differences}

### 🔹 Comparison Table - Comparison Table

| Aspect | Prompt Engineering | Context Engineering |
|--------|-------------------|-------------------|
| **Focus** | Instruction design | Information design |
| **Goal** | Get precise responses | Maintain relevance and memory |
| **Problem solved** | Vague or unclear prompts | Inconsistent or out-of-context replies |
| **Example** | "Explain Python loops with code." | "User is beginner in Python; use simple examples." |
| **When to use** | Task definition | Background information |
| **Scope** | Single interaction | Multiple interactions |
| **Complexity** | Immediate | Long-term |

### 🔹 Visual Representation - Visual Representation

```
Prompt Engineering:
┌─────────────────┐
│   AI Agent      │
│                 │
│  Instructions   │ ← What to do
│  (Role, Task)   │
└─────────────────┘

Context Engineering:
┌─────────────────┐
│   AI Agent      │
│                 │
│  Background     │ ← What to consider
│  (Memory, Info) │
└─────────────────┘
```

### 🔹 Combined Approach - Combined Approach

```python
# Best Practice: Combine Both
def create_enhanced_prompt(task: str, context: dict) -> str:
    return f"""
    Role: {context.get('role', 'Helpful Assistant')}
    Context: {context.get('background', '')}
    User Level: {context.get('user_level', 'intermediate')}
    Previous Interactions: {context.get('history', '')}
    
    Task: {task}
    
    Constraints: {context.get('constraints', '')}
    Output Format: {context.get('output_format', '')}
    """
```

---

## Advanced Techniques - Advanced Techniques {#advanced-techniques}

### 🔹 1. Multi-Agent Context Sharing

```python
class ContextManager:
    def __init__(self):
        self.shared_context = {}
        self.agent_memories = {}
    
    def update_context(self, agent_id: str, context: dict):
        self.agent_memories[agent_id] = context
        self.shared_context.update(context)
    
    def get_context_for_agent(self, agent_id: str) -> dict:
        return {
            **self.shared_context,
            **self.agent_memories.get(agent_id, {})
        }

# Usage
context_manager = ContextManager()
context_manager.update_context("agent1", {"user_preference": "detailed_explanations"})
context_manager.update_context("agent2", {"current_task": "code_review"})
```

### 🔹 2. Dynamic Context Adaptation

```python
def adapt_context_based_on_response(response_quality: float, current_context: dict) -> dict:
    if response_quality < 0.7:
        # Add more context
        current_context["detail_level"] = "high"
        current_context["examples_required"] = True
    elif response_quality > 0.9:
        # Reduce context for efficiency
        current_context["detail_level"] = "medium"
        current_context["examples_required"] = False
    
    return current_context
```

### 🔹 3. Context Compression

```python
def compress_context(context: dict, max_tokens: int = 1000) -> dict:
    # Priority-based context compression
    priority_order = ["user_preferences", "current_task", "history", "examples"]
    compressed = {}
    
    for key in priority_order:
        if key in context:
            compressed[key] = context[key]
            if estimate_tokens(compressed) > max_tokens:
                break
    
    return compressed
```

---

## Practical Examples - Practical Examples {#practical-examples}

### 🔹 Example 1: Chatbot with Context

```python
class ChatbotWithContext:
    def __init__(self):
        self.conversation_history = []
        self.user_profile = {}
    
    def add_context(self, user_id: str, context: dict):
        self.user_profile[user_id] = context
    
    def generate_response(self, user_id: str, message: str) -> str:
        context = self.user_profile.get(user_id, {})
        history = self.conversation_history[-5:]  # Last 5 messages
        
        prompt = f"""
        Role: You are a helpful assistant for {context.get('user_name', 'User')}.
        
        User Context:
        - Level: {context.get('level', 'beginner')}
        - Interests: {context.get('interests', 'general')}
        - Language: {context.get('language', 'English')}
        
        Recent Conversation:
        {self.format_history(history)}
        
        Current Message: {message}
        
        Provide a helpful response considering the user's context and history.
        """
        
        # Generate response using AI
        response = self.call_ai(prompt)
        self.conversation_history.append({"user": message, "assistant": response})
        return response
    
    def format_history(self, history: list) -> str:
        return "\n".join([f"User: {h['user']}\nAssistant: {h['assistant']}" for h in history])
```

### 🔹 Example 2: Code Review Agent

```python
class CodeReviewAgent:
    def __init__(self):
        self.project_context = {}
        self.coding_standards = {}
    
    def set_project_context(self, project_info: dict):
        self.project_context = project_info
    
    def review_code(self, code: str, file_type: str) -> dict:
        prompt = f"""
        Role: You are a senior code reviewer.
        
        Project Context:
        - Framework: {self.project_context.get('framework', 'Unknown')}
        - Language: {self.project_context.get('language', 'Python')}
        - Team Size: {self.project_context.get('team_size', 'Small')}
        - Code Standards: {self.project_context.get('standards', 'PEP8')}
        
        File Type: {file_type}
        
        Code to Review:
        ```{file_type}
        {code}
        ```
        
        Provide:
        1. Code quality score (1-10)
        2. Issues found
        3. Suggestions for improvement
        4. Best practices recommendations
        """
        
        return self.call_ai(prompt)
```

### 🔹 Example 3: Learning Assistant

```python
class LearningAssistant:
    def __init__(self):
        self.student_progress = {}
        self.learning_paths = {}
    
    def track_progress(self, student_id: str, topic: str, score: float):
        if student_id not in self.student_progress:
            self.student_progress[student_id] = {}
        
        self.student_progress[student_id][topic] = score
    
    def generate_lesson(self, student_id: str, topic: str) -> str:
        progress = self.student_progress.get(student_id, {})
        overall_level = self.calculate_level(progress)
        
        prompt = f"""
        Role: You are a personalized learning assistant.
        
        Student Context:
        - Current Level: {overall_level}
        - Completed Topics: {list(progress.keys())}
        - Strengths: {self.identify_strengths(progress)}
        - Weaknesses: {self.identify_weaknesses(progress)}
        
        Requested Topic: {topic}
        
        Create a lesson plan that:
        1. Builds on previous knowledge
        2. Addresses learning gaps
        3. Uses appropriate difficulty level
        4. Includes practical examples
        5. Provides assessment questions
        """
        
        return self.call_ai(prompt)
    
    def calculate_level(self, progress: dict) -> str:
        if not progress:
            return "beginner"
        
        avg_score = sum(progress.values()) / len(progress)
        if avg_score >= 8:
            return "advanced"
        elif avg_score >= 6:
            return "intermediate"
        else:
            return "beginner"
```

---

## Best Practices - Best Practices {#best-practices}

### 🔹 Prompt Engineering Best Practices

#### 1. **Clear Role Definition**
```python
# ❌ Bad
prompt = "Help me with Python."

# ✅ Good
prompt = "You are a senior Python developer with 10+ years experience. Help me with Python."
```

#### 2. **Specific Instructions**
```python
# ❌ Bad
prompt = "Write some code."

# ✅ Good
prompt = "Write a Python function that calculates the factorial of a number using recursion, with proper error handling and docstring."
```

#### 3. **Output Format Specification**
```python
# ❌ Bad
prompt = "Analyze this data."

# ✅ Good
prompt = """
Analyze this data and provide results in the following JSON format:
{
    "summary": "Brief analysis summary",
    "insights": ["insight1", "insight2"],
    "recommendations": ["rec1", "rec2"]
}
"""
```

#### 4. **Context and Constraints**
```python
# ❌ Bad
prompt = "Create a website."

# ✅ Good
prompt = """
Create a responsive website for a small business.
Constraints:
- Use HTML5 and CSS3
- Mobile-first design
- Include contact form
- SEO optimized
- Load time under 3 seconds
"""
```

### 🔹 Context Engineering Best Practices

#### 1. **Relevant Context Only**
```python
# ❌ Bad - Too much irrelevant context
context = {
    "user_name": "John",
    "favorite_color": "blue",
    "birth_year": 1990,
    "current_task": "debugging_python_code"
}

# ✅ Good - Relevant context only
context = {
    "user_level": "intermediate",
    "current_task": "debugging_python_code",
    "error_type": "syntax_error",
    "previous_attempts": ["checked_indentation", "verified_imports"]
}
```

#### 2. **Context Freshness**
```python
# ❌ Bad - Stale context
context = {
    "last_login": "2023-01-01",
    "current_project": "old_project"
}

# ✅ Good - Fresh context
context = {
    "last_login": "2024-01-15",
    "current_project": "current_project",
    "recent_activity": "working_on_authentication"
}
```

#### 3. **Context Hierarchy**
```python
# ✅ Good - Prioritized context
context = {
    "immediate": {
        "current_task": "debugging",
        "error_message": "SyntaxError: invalid syntax"
    },
    "session": {
        "user_level": "intermediate",
        "session_duration": "30_minutes"
    },
    "long_term": {
        "user_preferences": "detailed_explanations",
        "tech_stack": ["Python", "FastAPI"]
    }
}
```

### 🔹 Combined Best Practices

#### 1. **Structured Prompt Template**
```python
def create_structured_prompt(role: str, task: str, context: dict, constraints: list) -> str:
    return f"""
    ROLE: {role}
    
    CONTEXT:
    {format_context(context)}
    
    TASK: {task}
    
    CONSTRAINTS:
    {format_constraints(constraints)}
    
    OUTPUT FORMAT: JSON with clear structure
    """
```

#### 2. **Context Validation**
```python
def validate_context(context: dict) -> bool:
    required_fields = ["user_level", "current_task"]
    return all(field in context for field in required_fields)
```

#### 3. **Prompt Optimization**
```python
def optimize_prompt(prompt: str, max_tokens: int = 2000) -> str:
    if estimate_tokens(prompt) > max_tokens:
        # Compress or prioritize content
        return compress_prompt(prompt, max_tokens)
    return prompt
```

---

## Real-World Implementation - حقیقی دنیا میں استعمال {#real-world-implementation}

### 🔹 FastAPI + OpenAI Agent Pipeline

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from typing import Dict, List, Optional
import openai
from contextlib import asynccontextmanager

class UserContext(BaseModel):
    user_id: str
    level: str
    preferences: Dict[str, str]
    history: List[str]
    current_task: str

class PromptRequest(BaseModel):
    message: str
    context: UserContext
    prompt_type: str = "general"

class ContextManager:
    def __init__(self):
        self.user_contexts: Dict[str, UserContext] = {}
        self.conversation_histories: Dict[str, List[Dict]] = {}
    
    def update_context(self, user_id: str, context: UserContext):
        self.user_contexts[user_id] = context
    
    def add_conversation(self, user_id: str, user_msg: str, ai_response: str):
        if user_id not in self.conversation_histories:
            self.conversation_histories[user_id] = []
        
        self.conversation_histories[user_id].append({
            "user": user_msg,
            "assistant": ai_response
        })
        
        # Keep only last 10 conversations
        if len(self.conversation_histories[user_id]) > 10:
            self.conversation_histories[user_id] = self.conversation_histories[user_id][-10:]

class PromptEngineer:
    def __init__(self):
        self.prompt_templates = {
            "general": self._general_template,
            "coding": self._coding_template,
            "learning": self._learning_template,
            "debugging": self._debugging_template
        }
    
    def _general_template(self, message: str, context: UserContext, history: List[Dict]) -> str:
        return f"""
        Role: You are a helpful assistant for {context.user_id}.
        
        User Context:
        - Level: {context.level}
        - Preferences: {context.preferences}
        - Current Task: {context.current_task}
        
        Recent Conversation:
        {self._format_history(history)}
        
        Current Message: {message}
        
        Provide a helpful response considering the user's context and history.
        """
    
    def _coding_template(self, message: str, context: UserContext, history: List[Dict]) -> str:
        return f"""
        Role: You are a senior software engineer helping {context.user_id}.
        
        User Context:
        - Skill Level: {context.level}
        - Tech Stack: {context.preferences.get('tech_stack', 'Python')}
        - Current Project: {context.current_task}
        
        Recent Coding Discussions:
        {self._format_history(history)}
        
        Coding Question: {message}
        
        Provide:
        1. Clear explanation
        2. Code examples
        3. Best practices
        4. Potential improvements
        """
    
    def _learning_template(self, message: str, context: UserContext, history: List[Dict]) -> str:
        return f"""
        Role: You are a personalized learning assistant for {context.user_id}.
        
        Learning Context:
        - Current Level: {context.level}
        - Learning Style: {context.preferences.get('learning_style', 'visual')}
        - Topics Covered: {context.history}
        
        Learning Question: {message}
        
        Create a lesson that:
        1. Builds on previous knowledge
        2. Uses appropriate examples
        3. Includes practice exercises
        4. Provides clear explanations
        """
    
    def _debugging_template(self, message: str, context: UserContext, history: List[Dict]) -> str:
        return f"""
        Role: You are a debugging expert helping {context.user_id}.
        
        Debugging Context:
        - User Level: {context.level}
        - Programming Language: {context.preferences.get('language', 'Python')}
        - Previous Issues: {context.history}
        
        Debugging Request: {message}
        
        Provide:
        1. Error analysis
        2. Step-by-step solution
        3. Prevention tips
        4. Related concepts
        """
    
    def _format_history(self, history: List[Dict]) -> str:
        if not history:
            return "No previous conversation."
        
        formatted = []
        for i, conv in enumerate(history[-5:], 1):  # Last 5 conversations
            formatted.append(f"{i}. User: {conv['user']}")
            formatted.append(f"   Assistant: {conv['assistant']}")
        
        return "\n".join(formatted)
    
    def create_prompt(self, message: str, context: UserContext, history: List[Dict], prompt_type: str) -> str:
        template = self.prompt_templates.get(prompt_type, self._general_template)
        return template(message, context, history)

# FastAPI Application
app = FastAPI(title="AI Agent with Context Engineering")

context_manager = ContextManager()
prompt_engineer = PromptEngineer()

@app.post("/chat")
async def chat(request: PromptRequest):
    try:
        # Get user context
        user_context = context_manager.user_contexts.get(request.context.user_id, request.context)
        history = context_manager.conversation_histories.get(request.context.user_id, [])
        
        # Create optimized prompt
        prompt = prompt_engineer.create_prompt(
            request.message,
            user_context,
            history,
            request.prompt_type
        )
        
        # Call OpenAI API
        response = await call_openai_api(prompt)
        
        # Update conversation history
        context_manager.add_conversation(
            request.context.user_id,
            request.message,
            response
        )
        
        return {
            "response": response,
            "context_used": {
                "user_level": user_context.level,
                "current_task": user_context.current_task,
                "history_length": len(history)
            }
        }
    
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

@app.post("/update-context")
async def update_context(user_id: str, context: UserContext):
    context_manager.update_context(user_id, context)
    return {"message": "Context updated successfully"}

async def call_openai_api(prompt: str) -> str:
    # OpenAI API call implementation
    # This is a placeholder - implement with actual OpenAI client
    return "AI response based on prompt and context"

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

### 🔹 Usage Example

```python
# Client-side usage
import requests

# Update user context
context_data = {
    "user_id": "user123",
    "level": "intermediate",
    "preferences": {
        "tech_stack": "Python",
        "learning_style": "hands-on"
    },
    "history": ["Python basics", "FastAPI introduction"],
    "current_task": "building a chatbot"
}

# Update context
requests.post("http://localhost:8000/update-context", json=context_data)

# Chat with context
chat_request = {
    "message": "How do I implement authentication in FastAPI?",
    "context": context_data,
    "prompt_type": "coding"
}

response = requests.post("http://localhost:8000/chat", json=chat_request)
print(response.json())
```

---

## Summary - Summary

### 🔹 Key Takeaways - Main Points

1. **Prompt Engineering** = AI ko batana "Kya karna hai"
2. **Context Engineering** = AI ko batana "Kaise karna hai"
3. Dono important hain effective AI interactions ke liye
4. Combined approach best results deta hai
5. Context relevant, fresh, aur prioritized hona chahiye
6. Prompts clear, specific, aur well-structured hone chahiye

### 🎯 Beginners ke Liye Quick Tips

**Prompt Engineering:**
- Always define AI's role first
- Be specific about what you want
- Give clear instructions
- Specify output format

**Context Engineering:**
- Add relevant background information
- Include user preferences
- Remember past conversations
- Keep context updated

### 🔹 Best Practices Summary

| Practice | Prompt Engineering | Context Engineering |
|----------|-------------------|-------------------|
| **Clarity** | Clear role and task definition | Relevant and fresh context |
| **Specificity** | Specific instructions and constraints | Targeted background information |
| **Structure** | Well-organized prompt format | Hierarchical context organization |
| **Optimization** | Token-efficient prompts | Context compression when needed |
| **Validation** | Prompt testing and refinement | Context relevance checking |

### 🔹 Next Steps

1. **Practice** with different prompt engineering techniques
2. **Implement** context management in your projects
3. **Experiment** with combined approaches
4. **Measure** effectiveness and optimize
5. **Scale** to production environments

---

## Resources - وسائل

- [OpenAI Prompt Engineering Guide](https://platform.openai.com/docs/guides/prompt-engineering)
- [Context Engineering Best Practices](https://docs.anthropic.com/claude/docs/context-window)
- [AI Agent Development Patterns](https://docs.anthropic.com/claude/docs/ai-agent-patterns)

---

### 🎉 Congratulations!

Aap ne Prompt Engineering aur Context Engineering ke basics learn kar liye hain! 

### 🚀 Next Steps

1. **Practice** with simple prompts first
2. **Experiment** with different techniques
3. **Start small** and gradually improve
4. **Test** your prompts with real AI
5. **Learn** from mistakes and improve

### 💡 Remember

- **Prompt Engineering** = Clear instructions
- **Context Engineering** = Background information
- **Combined** = Best results
- **Practice** = Perfect prompts

*Ye guide Roman Urdu mein likhi gayi hai takay aap easily samajh sakain. Agar koi sawal ho to puch sakte hain!*

**Happy AI Development! 🚀**
