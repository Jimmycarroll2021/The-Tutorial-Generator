# Review Translation

Verify that a translated tutorial matches the English original and follows language-specific guidelines.

## Usage

Provide both file paths:
- English original (e.g., `tutorials/en/getting-started-with-git.md`)
- Translation to review (e.g., `tutorials/zh/getting-started-with-git.md` or `tutorials/es/getting-started-with-git.md`)

## Review Process

Compare the English original with the translation across multiple dimensions.

### 1. Content Synchronization

**Check that:**
- [ ] All sections from English are present
- [ ] No sections are missing
- [ ] No extra sections were added
- [ ] Section order matches
- [ ] All steps are included
- [ ] Step numbering matches
- [ ] All troubleshooting items present
- [ ] All "Next Steps" items present

### 2. Code Preservation

**Verify that:**
- [ ] All code blocks are identical to English
- [ ] Inline code elements unchanged (e.g., `npm install`)
- [ ] Command syntax preserved exactly
- [ ] File paths kept in English
- [ ] URLs and links unchanged
- [ ] Environment variables unchanged
- [ ] Technical terms kept in English
- [ ] Brand names unchanged

### 3. Language-Specific Quality

**For Chinese (简体中文):**
- [ ] Proper Chinese punctuation (。，！？)
- [ ] No spaces between Chinese characters
- [ ] Spaces around English words in Chinese text
- [ ] Formal, educational tone (书面语)
- [ ] Natural Chinese phrasing (no English grammar patterns)
- [ ] Technical terms appropriately handled
- [ ] First mention includes brief explanation if needed

**For Spanish (Español):**
- [ ] Consistent use of tú form
- [ ] Inverted question marks (¿?) where appropriate
- [ ] Inverted exclamation marks (¡!) where appropriate
- [ ] Natural Spanish phrasing
- [ ] Proper articles with technical terms (el API, la función)
- [ ] Imperative verbs for instructions
- [ ] Neutral Latin American Spanish
- [ ] No overly regional expressions

### 4. Formatting Consistency

**Check that:**
- [ ] Home link properly translated
- [ ] Markdown syntax preserved
- [ ] Heading hierarchy matches
- [ ] List formatting consistent
- [ ] Tables formatted correctly if present
- [ ] Line breaks in same positions
- [ ] Code block language tags present

### 5. Translation Quality

**Evaluate:**
- [ ] Meaning accurately conveyed
- [ ] Natural flow in target language
- [ ] No awkward literal translations
- [ ] Cultural context appropriate
- [ ] Terminology consistent throughout
- [ ] No untranslated English text (except technical terms)
- [ ] Instructions clear and actionable
- [ ] Tone matches English (encouraging, beginner-friendly)

### 6. Technical Accuracy

**Verify:**
- [ ] Instructions make sense in target language
- [ ] No confusion about what to translate vs preserve
- [ ] Steps are actionable
- [ ] Commands correctly described
- [ ] No translation errors that change meaning
- [ ] Technical explanations accurate

## Output Format

Provide a structured review report:

```markdown
# Translation Review

**English:** `[path to English file]`
**Translation:** `[path to translation file]` ([language])

## Summary
- Content Sync Issues: [number]
- Code Preservation Issues: [number]
- Language Quality Issues: [number]
- Formatting Issues: [number]
- Technical Accuracy Issues: [number]

## Detailed Findings

### Content Synchronization
[List any missing/extra/mismatched sections]

### Code Preservation
[List any incorrectly translated code elements]

### Language-Specific Quality
[List phrasing, punctuation, or tone issues]

### Formatting Consistency
[List formatting discrepancies]

### Translation Quality
[List unclear or awkward translations]

### Technical Accuracy
[List any technical errors introduced in translation]

## Strengths
[What the translation does well]

## Overall Assessment
- Synchronization: [Pass/Issues Found]
- Code Integrity: [Pass/Issues Found]
- Language Quality: [Pass/Issues Found]
- Technical Accuracy: [Pass/Issues Found]

## Recommendations
[Prioritized list of fixes needed]

## Verdict
[Ready to Publish / Needs Minor Fixes / Needs Revision]
```

## Common Issues to Watch For

### Code Contamination:
❌ `npm 安装` (Chinese in command)
✅ `npm install`

❌ `función` as code element
✅ `function`

### Missing Sections:
- Troubleshooting section omitted
- Next Steps shortened
- Prerequisites not fully translated

### Over-Translation:
- Brand names translated (GitHubCenter ❌)
- URLs translated (breaks links)
- Technical terms translated incorrectly

### Under-Translation:
- Section headings left in English
- Instructions not translated
- Explanatory text in English

### Language Issues:
- English grammar patterns in Chinese/Spanish
- Inconsistent formality levels
- Wrong verb forms in Spanish
- Missing Chinese punctuation

## After Review

If issues are found, offer to make corrections or guide user through fixes. For minor issues, can fix immediately. For major issues, may need re-translation.
