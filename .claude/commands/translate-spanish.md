# Translate to Spanish (Español)

Translate an English tutorial to Spanish while preserving technical accuracy.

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
2. **Section headings** - "Introduction" → "Introducción"
3. **Step descriptions** - "First, install..." → "Primero, instala..."
4. **Comments in explanations** - But NOT comments in code blocks
5. **Troubleshooting descriptions** - Problem and solution text
6. **Conceptual explanations** - Theory and background

## Spanish Language Conventions

### Formality:
- Use "tú" form (informal, more engaging for tutorials)
- Direct, encouraging tone
- "Puedes hacer...", "Debes instalar...", "Vas a crear..."

### Punctuation:
- Use Spanish punctuation: ¡!, ¿?, standard English periods and commas
- Inverted question marks and exclamation points at the beginning
- Quotation marks: Use "comillas" or «guillemets» (prefer standard quotes for consistency)

### Technical Style:
- Keep technical terms in English but with Spanish articles
- "el API", "la función", "el framework"
- Natural flow: "Vamos a usar React" (not "Vamos a usar el React")

### Common Translations:
- "Step" → "Paso"
- "Note" → "Nota"
- "Warning" → "Advertencia"
- "Tip" → "Consejo"
- "Prerequisites" → "Requisitos previos"
- "Troubleshooting" → "Solución de problemas"
- "Next Steps" → "Próximos pasos"
- "Tutorial Library" → "Biblioteca de tutoriales"

### Verb Usage:
- Use imperative for instructions: "Instala", "Crea", "Ejecuta"
- Present tense for explanations: "Este comando instala...", "La función devuelve..."
- Future/going to for outcomes: "Vas a crear", "Esto va a instalar..."

## Translation Process

### Step 1: Read Source
Read the entire English tutorial to understand context and technical level

### Step 2: Initial Translation
Translate section by section:
- Keep home link format: `[← Volver a la biblioteca de tutoriales](../README.md)`
- Translate title and hook
- Translate body text while preserving all code
- Translate headings and lists
- Keep troubleshooting section structure

### Step 3: Polish
- Read through as a native Spanish speaker
- Ensure natural flow and phrasing
- Check technical terms are handled consistently
- Verify code blocks are unchanged
- Use appropriate verb forms (tú commands)

### Step 4: Quality Check
- [ ] All code blocks preserved exactly
- [ ] Technical terms in English
- [ ] URLs and paths unchanged
- [ ] Natural Spanish phrasing (no English grammar patterns)
- [ ] Consistent use of tú form
- [ ] Proper Spanish punctuation (¡! ¿?)
- [ ] Articles agree with gender of technical terms
- [ ] Inline code elements preserved

### Step 5: Save
Save to `tutorials/es/[same-filename-as-english].md`

## Example Translation Pattern

**English:**
```markdown
First, install Node.js from the official website. Run `npm install` to install dependencies.
```

**Spanish:**
```markdown
Primero, instala Node.js desde el sitio web oficial. Ejecuta `npm install` para instalar las dependencias.
```

**NOT like this (wrong):**
```markdown
Primero, instale Nodo.js del sitio web oficial. Corra `npm instalar` para instalar dependencias.
```

## Special Cases

### Mixed Code and Text:
"The `useState` hook manages state" → "El hook `useState` gestiona el estado"

### Technical Explanations:
Keep technical accuracy paramount. Balance natural Spanish with preserving English technical terms.

### Questions in Text:
Use inverted question marks: "¿Qué es un API?"

### Exclamations:
Use inverted exclamation marks: "¡Importante!"

### Lists with Code:
- Translate list descriptions
- Keep code items in English
- Maintain list structure
- Use Spanish list punctuation

## Regional Considerations

Use neutral Latin American Spanish when possible:
- "Computadora" or "ordenador" → prefer "computadora" (more universal)
- "Aplicación" over "app" when translating
- Avoid regional slang
- Use internationally understood terminology

## After Translation

Suggest running `/review-translation` to verify quality and synchronization with the English version.
