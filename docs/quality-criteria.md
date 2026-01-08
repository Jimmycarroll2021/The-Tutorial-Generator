# Tutorial Quality Criteria

This document defines the quality standards for all tutorials in this library. Use these criteria when creating or reviewing tutorials.

## Overview

Every tutorial is evaluated across five major categories with 30+ specific criteria. Issues are classified by severity:

- **Critical** - Must be fixed before publication (affects accuracy or usability)
- **Important** - Should be fixed (affects quality or consistency)
- **Minor** - Nice to fix (polish and optimization)

---

## Category 1: Content Accuracy (Critical)

Technical information must be current, accurate, and functional.

### 1.1 Technical Correctness
- [ ] All technical information is factually accurate
- [ ] Code follows current best practices for the language/framework
- [ ] No deprecated methods or outdated approaches
- [ ] Security best practices followed (no hardcoded secrets, proper input validation)

### 1.2 Functional Code
- [ ] All code examples are syntactically correct
- [ ] Code has been tested and works as described
- [ ] Commands include all necessary flags and options
- [ ] File paths are appropriate for the target OS
- [ ] Error handling demonstrated where critical

### 1.3 External References
- [ ] All URLs are valid and active
- [ ] Links point to authoritative sources
- [ ] Version numbers are current or marked as version-specific
- [ ] Documentation links go to stable versions (not "latest" if version-specific)

### 1.4 Completeness
- [ ] Prerequisites are complete and accurate
- [ ] All necessary setup steps included
- [ ] Learning objectives match actual tutorial content
- [ ] No missing steps in the process

**Severity:** All items in this category are **Critical**

---

## Category 2: Formatting Standards (Important)

Consistent formatting ensures professional appearance and readability.

### 2.1 Header Structure
- [ ] Home link present at top: `[← Back to Tutorial Library](../README.md)`
- [ ] Exactly one H1 title (# heading)
- [ ] Title is clear and descriptive
- [ ] Hook present (2-3 engaging sentences after title)

### 2.2 Heading Hierarchy
- [ ] Proper heading sequence (H1 → H2 → H3, no skipping levels)
- [ ] Headings describe section content clearly
- [ ] No heading followed immediately by another heading without text
- [ ] Consistent heading style (sentence case or title case, pick one)

### 2.3 Code Formatting
- [ ] All code blocks specify language for syntax highlighting
- [ ] Inline code uses backticks for commands, variables, file names
- [ ] Code blocks are properly indented
- [ ] Long code lines broken appropriately (under 80-100 chars when possible)

### 2.4 Lists and Structure
- [ ] Lists use consistent formatting (all bullets or all numbers)
- [ ] List items have parallel structure
- [ ] Proper spacing between sections (consistent blank lines)
- [ ] Tables formatted correctly with proper headers and alignment

### 2.5 File Naming
- [ ] Filename uses kebab-case (lowercase with hyphens)
- [ ] Filename descriptive and matches content
- [ ] File extension is .md

**Severity:** Most items are **Important**, structural issues may be **Critical**

---

## Category 3: Beginner Accessibility (Critical)

Tutorials must be accessible and encouraging to complete beginners.

### 3.1 Engaging Introduction
- [ ] Hook explains why topic matters
- [ ] Hook is motivating and encouraging
- [ ] No intimidating language or assumptions
- [ ] Clear learning objectives stated upfront

### 3.2 Clear Explanations
- [ ] Technical terms defined before or when first used
- [ ] No unexplained jargon
- [ ] Complex concepts broken into simpler parts
- [ ] Analogies used where helpful
- [ ] "Why" explained, not just "how"

### 3.3 Step Size and Clarity
- [ ] Steps are small and manageable
- [ ] Each step has one clear objective
- [ ] Context provided before commands
- [ ] Each step explains what will happen
- [ ] Examples build progressively from simple to complex

### 3.4 Assumptions and Prerequisites
- [ ] No unstated assumptions about prior knowledge
- [ ] Prerequisites explicitly listed
- [ ] Links to prerequisite tutorials when available
- [ ] Platform/OS requirements stated clearly

### 3.5 Tone and Voice
- [ ] Encouraging and supportive tone throughout
- [ ] No condescending language ("simply", "just", "obviously")
- [ ] Active and direct ("you will create" not "one might create")
- [ ] Celebrates progress and learning

**Severity:** All items in this category are **Critical** for beginner tutorials

---

## Category 4: Technical Accuracy (Critical)

Code and commands must work correctly and safely.

### 4.1 Syntax and Semantics
- [ ] All code is syntactically valid
- [ ] Code uses idiomatic patterns for the language
- [ ] Variables and functions named clearly
- [ ] Comments explain complex logic

### 4.2 Command Accuracy
- [ ] Shell commands tested and working
- [ ] Platform-specific commands noted (Linux/Mac/Windows)
- [ ] File paths use correct separators for OS
- [ ] Environment variables handled correctly

### 4.3 Error Handling
- [ ] Edge cases mentioned where relevant
- [ ] Error messages explained
- [ ] Validation shown where appropriate
- [ ] Failure modes documented

### 4.4 Security and Best Practices
- [ ] No security vulnerabilities (SQL injection, XSS, etc.)
- [ ] Secrets/credentials never hardcoded
- [ ] Secure practices recommended (HTTPS, input validation)
- [ ] Warnings for potentially dangerous operations

### 4.5 Performance
- [ ] Performance considerations noted if relevant
- [ ] No obviously inefficient approaches without explanation
- [ ] Scalability mentioned for production use cases

**Severity:** All items in this category are **Critical**

---

## Category 5: Writing Quality (Important)

Clear, professional writing enhances learning.

### 5.1 Clarity and Conciseness
- [ ] Sentences are clear and direct
- [ ] No unnecessary words or redundancy
- [ ] Each paragraph has one main idea
- [ ] Paragraph length appropriate (3-7 sentences typically)

### 5.2 Grammar and Mechanics
- [ ] No spelling errors
- [ ] No grammar errors
- [ ] Consistent verb tense (present or imperative for instructions)
- [ ] Proper punctuation
- [ ] Complete sentences (no fragments except for stylistic effect)

### 5.3 Style and Voice
- [ ] Active voice preferred over passive
- [ ] Consistent point of view (usually second person "you")
- [ ] Parallel structure in lists and series
- [ ] Appropriate formality (professional but approachable)

### 5.4 Flow and Transitions
- [ ] Logical progression of ideas
- [ ] Smooth transitions between sections
- [ ] Each section connects to the next
- [ ] No abrupt topic changes

### 5.5 Readability
- [ ] Appropriate reading level for beginners
- [ ] Varied sentence structure (not all short or all long)
- [ ] Good use of white space
- [ ] Scannable with headings, lists, and formatting

**Severity:** Most items are **Important**, readability issues may be **Critical** if they block understanding

---

## Required Sections

Every tutorial must include:

### 1. Home Link
```markdown
[← Back to Tutorial Library](../README.md)
```

### 2. Title (H1)
Single top-level heading

### 3. Hook
2-3 sentences that motivate and engage

### 4. What You'll Learn
Clear learning objectives

### 5. Prerequisites
What's needed before starting

### 6. Understanding the Concepts
Explanations of key concepts

### 7. Step-by-Step Instructions
Numbered, actionable steps

### 8. Troubleshooting
At least 3 common problems with solutions

Format:
```markdown
### Problem: [Issue]
**Symptoms:** [How to identify]
**Solution:** [How to fix]
```

### 9. Next Steps
At least 2 suggestions for further learning

---

## Review Checklist

Use this quick checklist when reviewing any tutorial:

**Content**
- [ ] Technically accurate
- [ ] Code tested and working
- [ ] Links valid
- [ ] Complete (no missing steps)

**Formatting**
- [ ] Home link present
- [ ] One H1, proper hierarchy
- [ ] Code blocks have language tags
- [ ] Consistent list formatting
- [ ] Kebab-case filename

**Beginner Focus**
- [ ] Engaging hook
- [ ] No unexplained jargon
- [ ] Small, clear steps
- [ ] Encouraging tone
- [ ] Prerequisites listed

**Technical Quality**
- [ ] Valid syntax
- [ ] Secure code
- [ ] Error handling shown
- [ ] Best practices followed

**Writing**
- [ ] Clear and concise
- [ ] No grammar/spelling errors
- [ ] Good flow
- [ ] Active voice

**Required Sections**
- [ ] All 9 required sections present
- [ ] At least 3 troubleshooting items
- [ ] At least 2 next steps

---

## Common Issues and Fixes

### Issue: Condescending Language
❌ "Simply run this command"
❌ "Just install the package"
❌ "Obviously, you need to..."

✅ "Run this command"
✅ "Install the package"
✅ "First, you'll need to..."

### Issue: Unexplained Jargon
❌ "Use the API to fetch data"
✅ "Use the API (Application Programming Interface - a way for programs to talk to each other) to fetch data"

### Issue: Unclear Steps
❌ "Set up your environment"
✅ "Step 1: Install Node.js from nodejs.org"

### Issue: Missing Context
❌ "Run `npm install`"
✅ "Run `npm install` to download all the dependencies listed in package.json"

### Issue: Code Without Language
```
❌ ```
    code here
   ```

✅ ```javascript
    code here
   ```
```

---

## Severity Guidelines

### Critical Issues
- Incorrect code that doesn't work
- Missing essential steps
- Security vulnerabilities
- Broken links to required resources
- Unexplained technical terms for beginners
- Condescending or discouraging tone

### Important Issues
- Formatting inconsistencies
- Missing home link
- Unclear explanations
- Grammar errors
- Insufficient troubleshooting section

### Minor Issues
- Stylistic preferences
- Minor wording improvements
- Optional optimizations
- Enhanced explanations

---

## Translation Quality Criteria

For translated tutorials, also check:

### Code Preservation
- [ ] All code blocks identical to English
- [ ] Inline code unchanged
- [ ] URLs unchanged
- [ ] Technical terms in English
- [ ] File paths unchanged

### Language Quality
- [ ] Natural phrasing in target language
- [ ] Proper punctuation for language
- [ ] Consistent formality level
- [ ] No English grammar patterns
- [ ] Cultural appropriateness

### Content Sync
- [ ] All sections present
- [ ] No missing or extra content
- [ ] Same step order
- [ ] All troubleshooting items included

See `/review-translation` command for detailed translation review process.

---

## Resources

- **Tutorial Template:** `templates/tutorial-template.md`
- **Slash Commands:** `.claude/commands/`
- **Style Guide:** Follow this document
- **Markdown Reference:** [CommonMark Spec](https://commonmark.org/)

---

**Last Updated:** 2026-01-08
