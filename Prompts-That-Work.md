# Prompts That Work

## 10 Clear Prompts for Better AI Assistant Communication

These prompts help prevent common AI assistant mistakes like creating unnecessary files, making assumptions, and adding complexity.

### 1. **"STOP. What are you trying to solve?"**
- Forces articulation of the actual problem
- Prevents solution-before-problem thinking
- Use when: Assistant jumps to implementation

### 2. **"Show me proof of what you just said"**
- Stops assumptions immediately
- Requires verification with actual data
- Use when: Assistant makes claims without evidence

### 3. **"What existing file should we modify?"**
- Prevents creating new files
- Forces working with existing codebase
- Use when: Assistant suggests creating files

### 4. **"Read the error message out loud"**
- Makes assistant actually look at what failed
- Stops guessing at problems
- Use when: Something fails but assistant assumes why

### 5. **"What does the wiki say about this?"**
- Points to existing documentation
- Prevents reinventing solutions
- Use when: Dealing with known issues

### 6. **"Check the server - don't guess"**
- Forces actual verification
- Example: "SSH and check, don't assume"
- Use when: Assistant assumes server state

### 7. **"One change. Test it. Stop."**
- Prevents multiple simultaneous changes
- Forces incremental progress
- Use when: Assistant making multiple changes

### 8. **"Why do you think that will work?"**
- Challenges reasoning
- Exposes weak assumptions
- Use when: Assistant proposes solutions

### 9. **"What worked before for similar problems?"**
- Points to proven solutions
- Uses historical success
- Use when: Facing familiar issues

### 10. **"Explain this like I'm the product owner"**
- Forces simple, clear explanation
- No technical hand-waving
- Use when: Explanation gets too complex

## Emergency Stop Prompts

### **"You're guessing. Research first."**
- Full stop on assumptions
- Forces documentation/code review
- Use when: Assistant clearly doesn't know

### **"That's new complexity. Simplify."**
- Prevents adding more moving parts
- Forces simpler solutions
- Use when: Solution adds dependencies

### **"Wrong direction. Reset."**
- Clear signal to stop current approach
- Allows fresh start
- Use when: Assistant is spiraling

## Why These Work

1. **They're short and direct** - No ambiguity
2. **They force specific behaviors** - Not open to interpretation
3. **They stop bad patterns** - Interrupt momentum
4. **They require evidence** - Not opinions

## Example Usage

```
User: Fix the deployment issue
Assistant: I'll create a new workflow that...
User: STOP. What are you trying to solve?
Assistant: The /story route isn't working
User: Check the server - don't guess
Assistant: Let me SSH and check nginx config...
```

## Common Patterns to Interrupt

- Creating files instead of modifying
- Making multiple changes at once
- Assuming without checking
- Adding complexity instead of simplifying
- Guessing at root causes
- Ignoring existing documentation

## Success Indicators

When these prompts are working:
- Assistant checks before changing
- Solutions get simpler, not complex
- One change at a time
- Evidence-based decisions
- Uses existing files/patterns

[[Home]] | [[Working-with-Claude]] | [[Development-Workflow]]