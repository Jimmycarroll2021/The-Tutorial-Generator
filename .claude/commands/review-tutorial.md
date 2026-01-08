# Tutorial Review

Perform comprehensive quality assurance on a tutorial file.

## Usage

Provide the tutorial file path (e.g., `tutorials/en/getting-started-with-git.md`)

## Review Process

Conduct a thorough review across five categories with 30+ specific criteria. For each issue found, provide:
- Category
- Specific problem
- Location (line number or section)
- Suggested fix
- Severity (Critical, Important, Minor)

### Category 1: Content Accuracy (Critical)

**Check for:**
- [ ] Technical information is current and accurate
- [ ] Code examples follow current best practices
- [ ] Commands work on specified platforms
- [ ] Version numbers are up-to-date or marked as version-specific
- [ ] External links are valid and active
- [ ] Prerequisites are complete and accurate
- [ ] Learning objectives match actual content
- [ ] No deprecated methods or outdated approaches

### Category 2: Formatting Standards (Important)

**Check for:**
- [ ] Home link present at top: `[← Back to Tutorial Library](../README.md)`
- [ ] Single H1 title (only one # heading)
- [ ] Proper heading hierarchy (no skipped levels)
- [ ] Code blocks specify language for syntax highlighting
- [ ] Consistent list formatting (all bullets or all numbers)
- [ ] Proper markdown syntax (no broken formatting)
- [ ] Tables formatted correctly if used
- [ ] Images have alt text if present
- [ ] Consistent spacing between sections
- [ ] Filename uses kebab-case

### Category 3: Beginner Accessibility (Critical)

**Check for:**
- [ ] Hook engages and motivates beginners
- [ ] Technical terms defined before use
- [ ] No unexplained jargon
- [ ] Concepts explained in simple language
- [ ] Steps are small and manageable
- [ ] Each step explains what and why
- [ ] Context provided before commands
- [ ] Examples build progressively
- [ ] Assumptions about knowledge are explicit
- [ ] Encouraging tone throughout
- [ ] No condescending language

### Category 4: Technical Accuracy (Critical)

**Check for:**
- [ ] All code examples are syntactically correct
- [ ] Commands include necessary flags/options
- [ ] File paths are appropriate for the OS
- [ ] Security best practices followed
- [ ] No hardcoded secrets or credentials
- [ ] Error handling demonstrated where appropriate
- [ ] Edge cases mentioned
- [ ] Performance considerations noted if relevant

### Category 5: Writing Quality (Important)

**Check for:**
- [ ] Clear and concise sentences
- [ ] Active voice preferred over passive
- [ ] Consistent verb tense
- [ ] Parallel structure in lists
- [ ] No spelling errors
- [ ] No grammar errors
- [ ] Transitions between sections
- [ ] Logical flow of information
- [ ] Complete sentences (no fragments)
- [ ] Appropriate paragraph length

## Troubleshooting Section Requirements

**Must include:**
- [ ] At least 3 common problems
- [ ] Clear problem descriptions
- [ ] Specific, actionable solutions
- [ ] Consistent formatting

## Next Steps Section Requirements

**Must include:**
- [ ] At least 2 suggestions for further learning
- [ ] Relevant and progressive topics
- [ ] Links to resources or related tutorials

## Output Format

Provide a structured review report:

```markdown
# Tutorial Review: [Tutorial Name]

## Summary
- Total Issues Found: [number]
- Critical: [number]
- Important: [number]
- Minor: [number]

## Issues by Category

### Content Accuracy
[List issues with line numbers and suggested fixes]

### Formatting Standards
[List issues with line numbers and suggested fixes]

### Beginner Accessibility
[List issues with line numbers and suggested fixes]

### Technical Accuracy
[List issues with line numbers and suggested fixes]

### Writing Quality
[List issues with line numbers and suggested fixes]

## Strengths
[List what the tutorial does well]

## Overall Assessment
[Pass/Needs Revision/Needs Major Revision]

## Recommendations
[Prioritized list of fixes needed]
```

## After Review

If issues are found, offer to make the corrections or guide the user through fixes.
