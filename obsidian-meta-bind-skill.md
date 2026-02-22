---
name: using-meta-bind-plugin
description: Creates interactive input fields, buttons, and view fields in Obsidian notes that bind to frontmatter properties. Use when building dynamic note templates, task tracking systems, interactive checklists, or any workflow requiring in-note editing of metadata.
---

# Meta Bind Plugin

Meta Bind adds interactive elements to Obsidian notes that bind to frontmatter properties.

## Input Fields

Create interactive controls that read/write to frontmatter.

### Syntax

**Inline**: `INPUT[inputType:bindTarget]`
**Block**:
```markdown
```meta-bind
INPUT[inputType:bindTarget]
```
```

### Common Input Types

| Type | Description |
|------|-------------|
| `toggle` | Checkbox (true/false) |
| `number` | Numeric input |
| `text` | Text input |
| `slider` | Range slider |
| `inlineSelect` | Dropdown select |
| `inlineList` | Tag-style multi-select |
| `progressBar` | Progress indicator |
| `date` | Date picker |
| `suggester` | Searchable dropdown |

### Examples

Toggle bound to frontmatter:
```markdown
Completed: `INPUT[toggle:completed]`
```

Number input with min/max:
```markdown
Rating: `INPUT[slider(addLabels, minValue(0), maxValue(10)):rating]`
```

Dropdown with custom options:
```markdown
Priority: `INPUT[inlineSelect(option(low), option(medium), option(high)):priority]`
```

Numeric values in dropdown:
```markdown
Rating: `INPUT[inlineSelect(option(1, bad), option(5, great)):rating]`
```

### Arguments

Arguments customize input behavior:
```markdown
INPUT[slider(addLabels, minValue(0), maxValue(100), step(10)):progress]
```

## View Fields

Display computed values from frontmatter reactively.

### Syntax

`VIEW[expression][viewType]`

### Examples

Reference frontmatter value:
```markdown
Distance: `VIEW[{distance}]` km
```

Math computation:
```markdown
Total: `VIEW[{price} * {quantity}][math]`
```

Unit conversion:
```markdown
In miles: `VIEW[round(number({distance} km, miles), 2)]`
```

Save computed value to frontmatter:
```markdown
`VIEW[{a} * {b}][math:result]`
```

### View Field Types

- `math` (default) - MathJS expressions
- `text` - Plain text, supports `renderMarkdown` argument

### Circular Dependencies

Meta Bind detects and prevents circular dependencies that could crash Obsidian.

## Buttons

Interactive buttons that perform actions.

### Syntax

```markdown
```meta-bind-button
label: Button Label
style: primary
action:
  type: command
  command: obsidian-command-id
```
```

### Button Styles

- `default` - Standard button
- `primary` - Emphasized action
- `destructive` - Danger/warning action
- `plain` - Minimal styling

### Button Actions

**Command** - Run Obsidian command:
```yaml
action:
  type: command
  command: obsidian-meta-bind-plugin:open-faq
```

**Insert Text** - Insert at cursor/line:
```yaml
action:
  type: insertIntoNote
  line: contentStart + 1
  value: Hello World
```

**Open File**:
```yaml
action:
  type: openFile
  filePath: path/to/note.md
```

**Run JavaScript**:
```yaml
action:
  type: javascript
  code: console.log('Hello');
```

### Inline Buttons

Reference buttons defined elsewhere:
```markdown
`BUTTON[button-id]`
```

Button groups:
```markdown
`BUTTON[button-a, button-b]`
```

## Bind Targets

Point input fields to specific frontmatter properties.

### Syntax

```
storageType^storagePath#property
```

### Storage Types

| Type | Description |
|------|-------------|
| `frontmatter` (default) | Read/write to file frontmatter |
| `memory` | In-memory, not saved to file |
| `globalMemory` | Shared across all notes |
| `scope` | Extend another bind target |

### Examples

Current file's frontmatter:
```markdown
INPUT[toggle:completed]
INPUT[toggle:frontmatter^completed]
```

Other note's frontmatter:
```markdown
INPUT[toggle:Task A#completed]
INPUT[toggle:path/to/Task A#completed]
```

In-memory (not saved):
```markdown
INPUT[toggle:memory^tempValue]
```

### Properties with Spaces

Use bracket syntax:
```markdown
INPUT[toggle:["is completed"]]
```

Nested properties:
```markdown
INPUT[toggle:this.is.nested]
```

## Input Field Templates

Reuse input fields across notes.

### Creating Templates

In plugin settings:
| Template Name | Template String |
|--------------|-----------------|
| `ratingSlider` | `INPUT[slider(addLabels, minValue(0), maxValue(10))]` |

### Using Templates

```markdown
INPUT[ratingSlider][:rating]
```

## Meta Bind Embeds

Embed notes that inherit the parent note's context.

```markdown
```meta-bind-embed
[[Note A]]
```
```

Input fields in the embed bind to the parent note's frontmatter, not the embedded note.

## Styling

Customize appearance with CSS snippets.

### Input Field

```css
.mb-input-type-progressBar.red-progress-bar .mb-progress-bar-progress {
    background: var(--color-red);
}
```

```markdown
INPUT[progressBar(class(red-progress-bar)):progress]
```

### Button

```css
.mb-button.green-button > button {
    color: var(--color-green);
}
```

```yaml
class: green-button
```

## JS View Fields

JavaScript-powered view fields (requires JS Engine plugin).

```markdown
```meta-bind-js-view

{frontmatter_field} as var1

{source_note#field} as var2

save to {target_field}

hidden

---

return `${context.bound.var1 * context.bound.var2} km`;
```
```

Requires:
1. JS Engine plugin installed
2. JavaScript enabled in Meta Bind settings

## API Usage

Programmatic access via JavaScript:

```javascript
const mb = app.plugins.getPlugin('obsidian-meta-bind-plugin')?.api;

// Create bind target
const bindTarget = mb.createBindTarget('frontmatter', filePath, ['field']);

// Create button
const button = mb.createButtonMountable(path, config);
mb.wrapInMDRC(button, container, component);
```

## Quick Reference

| Element | Syntax |
|---------|--------|
| Toggle | `INPUT[toggle:property]` |
| Number | `INPUT[number:property]` |
| Text | `INPUT[text:property]` |
| Slider | `INPUT[slider:property]` |
| Select | `INPUT[inlineSelect:property]` |
| View value | `VIEW[{property}]` |
| View compute | `VIEW[{a} * {b}][math]` |
| Button | `BUTTON[id]` |

For advanced features like dynamic bind targets, custom math functions, or API examples, refer to the official documentation.
