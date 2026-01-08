# Translate to Chinese (简体中文)

Translate an English tutorial to Simplified Chinese while preserving technical accuracy.

## Usage

Provide the English tutorial file path (e.g., `tutorials/en/getting-started-with-git.md`)

## Translation Principles

### What to PRESERVE in English:
1. **All code blocks** - Keep code completely unchanged
2. **Technical terms** - Keep in English (git, API, function, variable, etc.)
3. **Commands** - Keep shell commands, file paths, URLs in English
4. **Code elements in text** - Inline code like `npm install`, `function()`, `variable_name`
5. **URLs and links** - Keep all URLs in English
6. **File names and paths** - Keep in English
7. **Brand names** - GitHub, React, Python, etc.
8. **Environment variables** - `PATH`, `HOME`, etc.

### What to TRANSLATE:
1. **Instructional text** - All explanations and descriptions
2. **Section headings** - "Introduction" → "简介"
3. **Step descriptions** - "First, install..." → "首先，安装..."
4. **Comments in explanations** - But NOT comments in code blocks
5. **Troubleshooting descriptions** - Problem and solution text
6. **Conceptual explanations** - Theory and background

## Chinese Language Conventions

### Punctuation:
- Use Chinese punctuation: 。，！？；：「」『』
- Exception: Keep English punctuation in code and technical contexts
- Proper spacing: No spaces between Chinese characters, add space before/after English words

### Formality:
- Use formal, educational tone (书面语)
- Avoid overly casual expressions
- Use 您 for reader address when appropriate (or implicit second person)

### Technical Style:
- First mention: "React（一个JavaScript库）"
- Subsequent mentions: Just "React"
- Actions: Use clear verbs - 创建、配置、运行、测试

### Common Translations:
- "Step" → "步骤"
- "Note" → "注意"
- "Warning" → "警告"
- "Tip" → "提示"
- "Prerequisites" → "前提条件"
- "Troubleshooting" → "故障排除"
- "Next Steps" → "下一步"
- "Tutorial Library" → "教程库"

## Translation Process

### Step 1: Read Source
Read the entire English tutorial to understand context and technical level

### Step 2: Initial Translation
Translate section by section:
- Keep home link format: `[← 返回教程库](../README.md)`
- Translate title and hook
- Translate body text while preserving all code
- Translate headings and lists
- Keep troubleshooting section structure

### Step 3: Polish
- Read through as a native Chinese speaker
- Ensure natural flow and phrasing
- Check technical terms are handled consistently
- Verify code blocks are unchanged
- Confirm punctuation follows Chinese conventions

### Step 4: Quality Check
- [ ] All code blocks preserved exactly
- [ ] Technical terms in English
- [ ] URLs and paths unchanged
- [ ] Natural Chinese phrasing
- [ ] Proper Chinese punctuation
- [ ] Consistent terminology
- [ ] No English grammar patterns in Chinese text
- [ ] Inline code elements preserved

### Step 5: Save
Save to `tutorials/zh/[same-filename-as-english].md`

## Example Translation Pattern

**English:**
```markdown
First, install Node.js from the official website. Run `npm install` to install dependencies.
```

**Chinese:**
```markdown
首先，从官方网站安装Node.js。运行`npm install`命令来安装依赖项。
```

**NOT like this (wrong):**
```markdown
首先，从官方网站安装节点.js。运行`npm 安装`命令来安装依赖项。
```

## Special Cases

### Mixed Code and Text:
"The `useState` hook manages state" → "`useState` Hook用于管理状态"

### Technical Explanations:
Keep technical accuracy paramount. If a concept is clearer in English, use: "中文解释 (English term)"

### Lists with Code:
- Translate list descriptions
- Keep code items in English
- Maintain list structure

## After Translation

Suggest running `/review-translation` to verify quality and synchronization with the English version.
