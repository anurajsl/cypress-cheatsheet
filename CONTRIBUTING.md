# Contributing to Cypress Master Cheatsheet

Thanks for your interest in contributing! This is a single-file interactive cheatsheet — contributions that improve content quality, coverage, and usability are all welcome.

## How to Contribute

### 1. Fork & Clone

```bash
git clone https://github.com/<your-username>/cypress-cheatsheet.git
cd cypress-cheatsheet
open index.html  # Preview in browser
```

### 2. Make Your Changes

The entire cheatsheet is in `index.html`. It's a self-contained file with:
- **HTML** — section content, code examples
- **CSS** — all styles in a `<style>` block
- **JavaScript** — all interactivity in a `<script>` block

### 3. Test Your Changes

- Open `index.html` in a browser
- Verify the section renders correctly in both dark and light themes
- Test on mobile viewport (responsive)
- Verify copy-to-clipboard works on your code blocks
- Run through the command palette (⌘K) to ensure your section appears
- Check the Quiz tab still works

### 4. Submit a PR

- Create a feature branch: `git checkout -b add-cypress-studio-section`
- Commit with a clear message: `git commit -m "Add Cypress Studio section"`
- Push and open a PR against `main`

## What to Contribute

### High-Impact Contributions

- **New sections**: Cypress Studio, visual testing, custom reporters, Cypress Cloud features
- **Updated code**: Cypress releases new APIs frequently — updating examples to use latest patterns
- **More code examples**: Some sections could use additional practical examples
- **Bug fixes**: Broken code examples, incorrect API usage, typos

### Code Example Guidelines

When adding or editing code examples:

1. **Use the existing HTML structure** for code blocks:
```html
<div class="code-block">
    <div class="code-header">
        <span class="code-label">Description</span>
        <button class="copy-btn" onclick="copyCode(this)">Copy</button>
    </div>
    <pre><code>// Your code here</code></pre>
</div>
```

2. **Use syntax highlighting spans**:
   - `<span class="keyword">` — `const`, `let`, `var`, `return`, `if`, `else`
   - `<span class="string">` — string values
   - `<span class="function">` — function/method names
   - `<span class="comment">` — comments
   - `<span class="number">` — numeric values
   - `<span class="property">` — object properties

3. **Test that your code actually works** with Cypress v15+

4. **Use modern Cypress APIs** — no deprecated `cy.route()`, `cy.server()`, or `Cypress.Server.defaults()`

### Section Structure

Each section follows this accordion pattern:

```html
<div class="sec" id="section-N" data-category="category" data-difficulty="beginner|intermediate|advanced">
    <div class="sec-hd" role="button" tabindex="0" aria-expanded="false">
        <!-- Header with title, difficulty tag, bookmark, progress check -->
    </div>
    <div class="sec-body" id="section-N-body">
        <div class="subsection">
            <h3 class="subsection-title">Topic</h3>
            <p class="description">Explanation</p>
            <!-- Code blocks -->
        </div>
    </div>
</div>
```

**Categories**: `setup`, `selectors`, `actions`, `assertions`, `framework`, `network`, `auth`, `debugging`, `cicd`, `best-practices`

**Difficulty**: `beginner`, `intermediate`, `advanced`

### Adding Quiz Questions

Quiz questions live in the `QUIZ` array in the `<script>` block:

```javascript
{q:"Your question?", opts:["Wrong","Correct","Wrong","Wrong"], a:"Correct"}
```

The `a` field is the answer **text** (not an index). Options are shuffled at runtime.

## Style Guidelines

- Keep explanations concise — this is a cheatsheet, not a tutorial
- Use `<div class="tip">` for pro tips
- Use `<div class="warning">` for common pitfalls and deprecated APIs
- Prefer practical, copy-paste-ready examples over abstract ones
- Always note which Cypress version introduced a feature if it's recent

## Questions?

Open an issue with the `question` label and we'll help out.
