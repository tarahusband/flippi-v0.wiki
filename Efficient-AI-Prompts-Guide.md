# Efficient AI Prompts Guide

*How to get the most out of Claude/Cursor with less usage and better results*

## 🎯 **Core Principles**

### **1. Be Specific, Not Broad**
❌ **Bad**: "Research all the logs and figure out why everything is broken"
✅ **Good**: "The growth service deployment failed with this error: `Error: Cannot find module 'openai'`. How do I fix this?"

### **2. One Focused Task Per Session**
❌ **Bad**: "Fix the deployment, update the docs, and clean up the code"
✅ **Good**: "Fix the OpenAI module error in the growth service deployment"

### **3. Provide Context Upfront**
❌ **Bad**: "Fix this error" (with no context)
✅ **Good**: "I'm deploying the growth service to blue.flippi.ai and getting this error: [specific error]. The service works locally but fails on the server."

## 📝 **Prompt Templates That Work**

### **For Debugging**
```
Context: [What you're working on]
Problem: [Specific error or issue]
Environment: [Local/Server/Which environment]
Expected: [What should happen]
Actual: [What actually happens]
```

**Example:**
```
Context: Deploying growth service to blue.flippi.ai
Problem: Error: Cannot find module 'openai'
Environment: Blue server (137.184.24.201)
Expected: Growth service should start on port 3003
Actual: Service crashes with module not found error
```

### **For Code Changes**
```
Task: [What you want to change]
File: [Specific file path]
Current: [What it does now]
Desired: [What you want it to do]
Constraints: [Any limitations]
```

**Example:**
```
Task: Add error handling to the growth service startup
File: growth.js
Current: Service crashes if OpenAI API key is missing
Desired: Graceful error message and fallback behavior
Constraints: Must work with PM2 process manager
```

### **For File Analysis**
```
Analyze: [Specific file or directory]
Focus: [What you're looking for]
Context: [Why you need this analysis]
Output: [What format you want]
```

**Example:**
```
Analyze: /scripts/ directory
Focus: Find scripts that configure nginx for growth service
Context: Growth service deployment is failing due to nginx conflicts
Output: List specific scripts and their purposes
```

## 🚀 **Advanced Prompting Techniques**

### **1. Chain of Thought**
```
Think through this step by step:
1. What is the root cause?
2. What are the possible solutions?
3. What are the pros/cons of each?
4. What's the recommended approach?
```

### **2. Role-Based Prompts**
```
Act as a DevOps engineer and analyze this deployment failure:
[Your specific issue]

Consider: Server configuration, environment variables, process management, and networking.
```

### **3. Constraint-Based Prompts**
```
Solve this problem with these constraints:
- Must work with existing GitHub Actions workflow
- Cannot modify server files directly
- Must maintain zero-downtime deployment
- Budget: No additional infrastructure

Problem: [Your issue]
```

## 📊 **Usage Optimization Strategies**

### **Batch Similar Requests**
❌ **Bad**: 
- "What's in backend/server.js?"
- "What's in backend/routes/auth.js?"
- "What's in backend/services/openai.js?"

✅ **Good**:
"Analyze these backend files and summarize their purposes:
- backend/server.js
- backend/routes/auth.js  
- backend/services/openai.js"

### **Use Specific Tools**
❌ **Bad**: "Research everything about nginx configuration"
✅ **Good**: "Use grep to find all nginx configuration files, then analyze the conflicts between them"

### **Provide Examples**
❌ **Bad**: "Create a deployment script"
✅ **Good**: "Create a deployment script similar to deploy-to-blue.sh but for the growth service, including PM2 startup and nginx configuration"

## 🎯 **Prompt Categories for Flippi.ai**

### **Development Prompts**
```
Context: Flippi.ai price scanner app
Task: [Specific development task]
Environment: Local development in FlippiMaster
Constraints: Must work with existing GitHub Actions deployment
```

### **Deployment Prompts**
```
Context: Deploying to blue.flippi.ai (clean server)
Service: [Which service]
Issue: [Specific deployment problem]
Current setup: [What's already configured]
Goal: [What should work]
```

### **Debugging Prompts**
```
Environment: [Local/Blue/Green/Production]
Service: [Backend/Growth/Mobile App]
Error: [Exact error message]
Steps to reproduce: [What you did]
Expected behavior: [What should happen]
```

## ⚡ **Quick Win Prompts**

### **File Operations**
- "Read [specific file] and summarize its purpose"
- "Find all files containing [specific text]"
- "List all files in [directory] with their purposes"

### **Code Analysis**
- "What does this function do: [paste code]"
- "Find the error in this code: [paste code]"
- "Optimize this code for better performance: [paste code]"

### **Documentation**
- "Create a summary of [topic] for the wiki"
- "Update the [specific wiki page] with [new information]"
- "Generate documentation for [specific feature]"

## 🚨 **Anti-Patterns to Avoid**

### **Vague Requests**
❌ "Fix everything"
❌ "Make it better"
❌ "Research all the issues"

### **Too Many Tasks**
❌ "Fix the deployment, update docs, clean code, and test everything"

### **Missing Context**
❌ "This doesn't work" (with no details)
❌ "Fix this error" (with no error message)

### **Broad Research**
❌ "Research all deployment issues"
❌ "Find everything wrong with the system"

## 📋 **Prompt Checklist**

Before sending a prompt, ask yourself:

- [ ] **Is it specific?** (One clear task)
- [ ] **Do I have context?** (Environment, file, error details)
- [ ] **Is it actionable?** (Can I implement the solution?)
- [ ] **Is it focused?** (Not trying to do 5 things at once)
- [ ] **Do I have examples?** (If asking for new code)

## 💡 **Pro Tips**

1. **Start with the end goal** - "I want the growth service to start successfully"
2. **Provide the error first** - Always include exact error messages
3. **Use file paths** - Be specific about which files to modify
4. **Set constraints** - "Must work with PM2" or "Cannot change server config"
5. **Ask for explanations** - "Explain why this approach works"

## 🎯 **Example Efficient Session**

```
Session Goal: Fix growth service deployment error

Prompt 1: "The growth service fails to start on blue.flippi.ai with 'Error: Cannot find module openai'. 
The service works locally. What's the difference between local and server environments?"

Prompt 2: "Based on your analysis, update the GitHub Actions workflow to install the missing dependency. 
The workflow file is .github/workflows/deploy-develop-oauth.yml and should install openai in the growth service."

Prompt 3: "Test the fix by running the growth service locally with the same environment as the server. 
Use NODE_PATH=./backend/node_modules like the deployment does."
```

---

*These techniques will help you get faster, more accurate results while using less of your session capacity.*
