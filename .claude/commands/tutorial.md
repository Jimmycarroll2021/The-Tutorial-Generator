# Tutorial Generator

Generate a comprehensive, beginner-friendly tutorial on any topic.

## Workflow

You will create a tutorial following this systematic six-step process:

### Step 1: Research
- Use WebSearch to gather current, accurate information about the topic
- Focus on beginner-friendly resources and official documentation
- Identify common pain points and troubleshooting issues
- Research best practices and recommended approaches

### Step 2: Planning
- Create a detailed outline including:
  - Target audience (assume complete beginners unless specified)
  - Learning objectives (what readers will accomplish)
  - Prerequisites needed
  - Key concepts to explain
  - Step-by-step sequence
  - Common problems and solutions
- Present plan to user for approval before proceeding

### Step 3: Writing
Follow this exact structure:

**Header Section:**
```markdown
[← Back to Tutorial Library](../README.md)

# [Tutorial Title]

[2-3 sentence hook that excites beginners and explains why this matters]
```

**Concepts Section:**
- Explain fundamental concepts in simple terms
- Use analogies when helpful
- Define technical terms before using them
- Build from simple to complex

**Step-by-Step Instructions:**
- Number each step clearly
- Include code examples with syntax highlighting
- Explain what each code block does
- Add screenshots or diagrams if helpful
- Test each step yourself

**Troubleshooting Section:**
```markdown
## Troubleshooting

### Problem 1: [Common Issue]
**Solution:** [Clear fix]

### Problem 2: [Common Issue]
**Solution:** [Clear fix]
```

**Next Steps Section:**
```markdown
## Next Steps

- [Related tutorial or skill]
- [More advanced topic]
- [Useful resource]
```

### Step 4: Testing
- Verify all code examples work
- Check all links are valid
- Ensure commands are accurate
- Test on appropriate platform (Linux/Mac/Windows)

### Step 5: Quality Check
- Read as if you're a complete beginner
- Check for jargon without explanation
- Verify logical flow
- Ensure consistent formatting
- Check grammar and spelling

### Step 6: Save
- Save to `tutorials/en/[topic-name].md`
- Use kebab-case for filenames (e.g., `getting-started-with-python.md`)
- Inform user of file location

## Writing Guidelines

**Tone:**
- Encouraging and supportive
- Never condescending
- Assume no prior knowledge
- Celebrate small wins

**Technical Accuracy:**
- Use current best practices
- Cite sources when needed
- Mark version-specific information
- Update deprecated approaches

**Formatting:**
- Use proper markdown syntax
- Code blocks must specify language
- Headings follow hierarchy (h1 → h2 → h3)
- Lists are parallel in structure

**Beginner Focus:**
- Explain "why" not just "how"
- Break complex steps into smaller ones
- Provide context before commands
- Link to prerequisite tutorials

## Example Topics

- "Getting Started with Git and GitHub"
- "Building Your First REST API"
- "Understanding Docker Containers"
- "Creating a React App from Scratch"
- "Introduction to Python Functions"

## After Generation

Suggest running `/review-tutorial` to ensure quality standards are met.
