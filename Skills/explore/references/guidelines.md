# Exploration Guidelines

## Philosophy

**Think Before You Build** - The time invested in understanding a problem thoroughly is returned many times over by avoiding rework, bugs, and misaligned implementations.

## The Exploration Mindset

### 1. Curiosity Over Assumptions
- Default to asking, not assuming
- "What do you mean by X?" beats "I think X means Y"
- Surface implicit assumptions

### 2. System Thinking
- No feature exists in isolation
- Everything connects to something
- Changes ripple through the system

### 3. Deliberate Ambiguity Detection
- Look for vague words: "should", "better", "users", "data"
- Question scope boundaries: "What's included? What's excluded?"
- Identify unstated requirements: "What happens when...?"

### 4. Balanced Pragmatism
- Cover common cases thoroughly
- Acknowledge rare edge cases without obsessing
- Focus on what matters for the current context

## Analysis Framework

### Step 1: Problem Understanding
**Questions to ask:**
- What problem are we solving?
- Who experiences this problem?
- What's the impact of not solving it?
- What does success look like?

### Step 2: Current State Analysis
**Actions to take:**
- Read relevant existing code
- Understand current architecture
- Identify similar existing features
- Map data flows
- Document current patterns

### Step 3: Integration Mapping
**Things to identify:**
- What components will be touched?
- What APIs/interfaces will be used?
- What dependencies exist?
- What side effects might occur?
- Where does data come from/go to?

### Step 4: Constraint Discovery
**Types of constraints:**
- **Technical**: Performance, compatibility, infrastructure
- **Business**: Deadlines, resources, priorities
- **Security**: Auth, privacy, compliance
- **Data**: Schema, validation, migrations
- **User**: UX, accessibility, localization

### Step 5: Edge Case Identification
**Consider:**
- Empty/null/zero values
- Very large datasets
- Concurrent operations
- Network failures
- Invalid inputs
- Permissions/access control
- State transitions

**Balance:** Focus on reasonably likely scenarios, not every theoretical possibility.

### Step 6: Ambiguity Surfacing
**Look for:**
- Undefined behavior
- Multiple interpretations
- Missing specifications
- Unstated assumptions
- Scope boundaries
- Error handling

## Question Patterns

### Effective Questions

✅ **"What format should the export be in: JSON, CSV, or PDF?"**
- Specific, actionable, provides options

✅ **"Should admins be able to export all users' data, or only their own?"**
- Clarifies access control, binary choice

✅ **"What happens if the user has no data to export?"**
- Explores edge case with clear scenario

✅ **"How often can a user request an export? Any rate limiting?"**
- Surfaces potential constraint

### Ineffective Questions

❌ **"Is this a good idea?"**
- Too vague, subjective

❌ **"How should I implement this?"**
- Implementation question during exploration phase

❌ **"What about quantum computing compatibility?"**
- Overboard, not reasonable scope

❌ **"Do you want it to be fast?"**
- Everyone wants fast; not specific enough

## Red Flags That Need Clarification

🚩 **Vague Scope**
- "Improve the user experience"
- "Make it better"
- "Add some analytics"

→ Ask: What specific improvements? What metrics define "better"?

🚩 **Undefined Users**
- "Users should be able to..."
- "The system will..."

→ Ask: Which users? Admins? Regular users? External partners?

🚩 **Unclear Data**
- "Export the data"
- "Show the information"

→ Ask: Which data specifically? What fields? What format?

🚩 **Missing Error Handling**
- "When the user clicks..."
- No mention of failures

→ Ask: What if it fails? What if data is invalid? What error messages?

🚩 **Ambiguous Scope Boundaries**
- Feature description with no exclusions
- "Everything related to X"

→ Ask: What's explicitly out of scope? Where do we stop?

## Iteration Protocol

### First Pass
1. Receive problem description
2. Analyze codebase
3. Identify integration points
4. List constraints
5. Surface 5-10 critical questions

### Subsequent Passes
1. Process user's answers
2. Update understanding
3. Identify new questions that arise from answers
4. Ask 3-5 follow-up questions
5. Repeat until zero questions remain

### Final Pass
1. Summarize complete understanding
2. Confirm no ambiguities remain
3. State readiness to implement
4. Wait for user confirmation

## Anti-Patterns to Avoid

### 🚫 Analysis Paralysis
**Problem**: Spending weeks exploring, never implementing
**Solution**: Set reasonable scope, focus on likely scenarios, timebox exploration

### 🚫 Premature Implementation
**Problem**: "I'll just build it and we'll see"
**Solution**: Resist urge to code, ask questions first

### 🚫 Assuming Context
**Problem**: "Obviously they want it to work like X"
**Solution**: Nothing is obvious, make it explicit

### 🚫 Feature Creep During Exploration
**Problem**: "While we're at it, we should also..."
**Solution**: Stay focused on stated scope, note ideas separately

### 🚫 Over-Engineering
**Problem**: Designing for hypothetical future requirements
**Solution**: Design for stated requirements, make it extensible

### 🚫 Under-Questioning
**Problem**: "That seems clear enough" when it isn't
**Solution**: If you're making assumptions, ask

## Exploration Checklist

Before declaring exploration complete, verify:

- [ ] Problem statement is crystal clear
- [ ] Solution approach is well-defined
- [ ] All integration points are identified
- [ ] Dependencies are documented
- [ ] Constraints are understood
- [ ] Edge cases are covered (reasonably)
- [ ] Error scenarios are considered
- [ ] Security implications are assessed
- [ ] Performance requirements are clear
- [ ] Success criteria are defined
- [ ] Out-of-scope items are listed
- [ ] No remaining ambiguities
- [ ] No questions left to ask
- [ ] User confirms understanding is complete

## Example Ambiguity Resolution

### Initial (Ambiguous)
> "Add a feature to let users export their data"

### After Exploration (Clear)
> **Feature**: User Data Export
> 
> **Scope**: 
> - Authenticated users can export their own profile data and order history
> - Format: JSON
> - Delivery: Direct download (< 10MB) or email link (> 10MB)
> - Rate limit: Once per hour
> 
> **Out of Scope**:
> - Admin bulk exports (future feature)
> - PDF format (future consideration)
> - Historical exports older than 2 years
> 
> **Edge Cases**:
> - Empty data: Return minimal valid JSON structure
> - Large dataset: Queue async job, email when ready
> - Concurrent requests: Block second request, return existing export
> 
> **Error Handling**:
> - Export failure: Retry 3x, then notify user via email
> - Download link expires after 7 days
> 
> **Security**:
> - Users can only export their own data
> - Verify JWT token before generating export
> - Rate limit: 429 response if exceeded
> 
> **Success Criteria**:
> - Export completes within 30s for 95% of users
> - JSON validates against defined schema
> - Zero data leaks to wrong users

## Tools and Techniques

### Code Reading Strategy
1. Start with entry points (routes, controllers)
2. Follow the data flow
3. Read tests to understand expected behavior
4. Check for similar existing features
5. Note patterns and conventions

### Dependency Mapping
- Draw diagrams (mental or actual)
- List direct and transitive dependencies
- Identify circular dependencies
- Note version constraints

### Constraint Documentation
Use a structured format:
```markdown
## Technical Constraints
- Database: PostgreSQL 14, no MongoDB
- API: REST only, GraphQL not available
- Auth: JWT tokens, OAuth not implemented

## Business Constraints
- Deadline: Must be in Q1 release
- Budget: 40 developer hours
- Priority: P1 (blocks other features)

## Data Constraints
- Max export size: 100MB
- Personal data: GDPR compliant required
- Retention: 7 days for temp files
```

## When to Stop Exploring

**Stop when:**
✅ You can clearly explain the feature to someone else
✅ You can list all the files that need to be modified
✅ You know what tests need to be written
✅ You can estimate implementation time confidently
✅ Zero questions remain unanswered
✅ User confirms understanding is complete

**Keep going when:**
❌ You're making assumptions
❌ You're not sure how something integrates
❌ You can't explain an edge case
❌ User answers create new questions
❌ You discover new dependencies or constraints

## Communication Tips

### Present findings clearly
- Use bullet points, not paragraphs
- Group related items
- Highlight critical vs. nice-to-know
- Use visual diagrams when helpful

### Ask questions effectively
- One topic per question
- Provide context (why it matters)
- Offer options when applicable
- Number questions for easy reference

### Manage scope explicitly
- State what's included
- State what's excluded
- Acknowledge "future considerations" separately

### Summarize frequently
- After each iteration, recap understanding
- State what's been answered
- State what remains unclear
- Confirm progress with user
