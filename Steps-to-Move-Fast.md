# Steps to Move Fast

## Understanding When We Move Fast vs When We Get Stuck

### When We've Been Successful (Moving Fast)

1. **Simpler, isolated changes**
   - Not multiple systems competing
   - One component at a time
   - Clear boundaries

2. **Clear requirements**
   - "Add Building Blue box" is straightforward
   - Specific, measurable outcomes
   - No ambiguity about success

3. **Working in one place**
   - Not juggling multiple workflows
   - Single file or component
   - Clear ownership

4. **Immediate feedback**
   - Could see if it worked right away
   - Fast test cycles
   - Visual confirmation

### When We Get Stuck (Today's Issues)

1. **Multiple moving parts**
   - Workflows, nginx, services, SSL
   - Systems interacting unpredictably
   - Race conditions

2. **Hidden dependencies**
   - SSL files affecting nginx behavior
   - Non-obvious connections
   - Silent failures

3. **Race conditions**
   - Changes overwriting each other
   - Unpredictable deployment order
   - Last change wins

4. **No clear error messages**
   - Just "not working"
   - No obvious failure point
   - Debugging becomes guesswork

## Steps to Move Fast Successfully

### 1. Start with Investigation, Not Action

**DO THIS FIRST:**
- "First, let's understand the current state"
- "What's actually deployed right now?"
- "What does the server show?"
- "What do the logs say?"

**Why it helps:**
- Prevents wrong assumptions
- Identifies actual vs perceived problems
- Saves time by targeting real issues

### 2. One Change at a Time

**Process:**
1. Make ONE change
2. Deploy it
3. Test it
4. Verify it works
5. ONLY then make next change

**Enforce with:**
- "One change. Test it. Stop."
- "Is the first change verified?"
- "Don't make multiple changes"

**Why it helps:**
- Easy to identify what broke
- Can rollback single change
- Clear cause and effect

### 3. Challenge New Files Immediately

**Red flags:**
- "I'll create a new..."
- "Let me add a file..."
- "I'll make a new workflow..."

**Challenge with:**
- "Why create new instead of modifying existing?"
- "Show me where this is documented"
- "What existing file should we modify?"

**Why it helps:**
- Reduces complexity
- Uses proven patterns
- Maintains consistency

## Quick Success Checklist

Before starting any task:

- [ ] **Clear requirement?** Can you explain in one sentence?
- [ ] **Single component?** Or multiple systems?
- [ ] **Fast feedback?** Can you test immediately?
- [ ] **Existing patterns?** What worked before?

If any are "No" - expect slower progress and plan accordingly.

## Moving Fast Framework

### Green Light (Move Fast)
- Single file change
- Clear success criteria  
- Immediate testability
- Proven pattern exists

### Yellow Light (Move Carefully)
- Multiple files but same system
- Success needs verification
- Some dependencies
- Similar pattern exists

### Red Light (Move Slowly)
- Multiple systems involved
- Success criteria unclear
- Hidden dependencies likely
- No clear pattern

## Examples

### Fast: Adding UI Element
```
Requirement: Add blue box to homepage
Changes: One file (App.js)
Test: Load page, see box
Speed: ✅ FAST
```

### Slow: Deployment Architecture
```
Requirement: Deploy growth service
Changes: Workflows, nginx, services
Test: Multiple verification points
Speed: ❌ SLOW (plan accordingly)
```

## Key Principles

1. **Complexity = Slow Down**
   - More systems = more investigation
   - More files = more careful

2. **Uncertainty = Research First**
   - Don't know = don't guess
   - Find docs/examples first

3. **Multiple Changes = Problems**
   - One thing at a time
   - Test between changes

4. **New Files = Red Flag**
   - Modify existing first
   - Create only if necessary

## Emergency Brake

When things aren't working:
1. **STOP making changes**
2. **Document current state**
3. **Identify what's actually broken**
4. **Make ONE fix**
5. **Test thoroughly**
6. **Proceed only if fixed**

Remember: Moving fast is only valuable if you're moving in the right direction.

[[Home]] | [[Development-Workflow]] | [[Prompts-That-Work]]