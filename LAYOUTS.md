# LedgerRun Slidev Layouts Guide

This guide explains how to use the custom layouts and components for the LedgerRun presentation deck.

## Component-Based Slides (Recommended)

The presentation uses individual Vue components for each slide. This approach provides:

- **Better organization**: Each slide is a self-contained file
- **Full Vue power**: Use reactive state, computed properties, TypeScript
- **Better IDE support**: Full intellisense and type checking
- **Easier maintenance**: Clear separation of concerns
- **Reusability**: Easy to duplicate and modify slides

### Current Slide Components

- `TitleSlide.vue` - Opening title slide with image/content split
- `AgendaSlide.vue` - Centered agenda with numbered list
- `AssessingLandscape.vue` - Complex multi-section analysis slide
- `EndSlide.vue` - Closing thank you slide

### Using Components in slides.md

```markdown
---
theme: default
canvasWidth: 980
canvasHeight: 551
---

<TitleSlide />

---

<AgendaSlide />

---

<AssessingLandscape />
```

### Creating New Slide Components

1. Create a new file in `components/` directory (e.g., `MyNewSlide.vue`)
2. Use the full slide canvas:
```vue
<template>
  <div class="h-full w-full relative overflow-hidden">
    <!-- Your slide content -->
  </div>
</template>
```
3. Reference it in `slides.md`:
```markdown
---

<MyNewSlide />
```

---

## When to Use Components vs Layouts

### Use Components When:
- ✅ Slide has complex structure or logic
- ✅ You need reactive state or computed properties
- ✅ Slide has multiple sections with specific styling
- ✅ You want maximum control over the design
- ✅ Slide is unique and won't be reused with different content

**Example**: `AssessingLandscape.vue` - Complex multi-card layout with specific content

### Use Layouts When:
- ✅ Creating a reusable slide template
- ✅ Content varies but structure stays the same
- ✅ Simple slides that benefit from markdown simplicity
- ✅ You want to quickly create similar slides with different content

**Example**: Using `two-cols` layout for multiple comparison slides

### Hybrid Approach:
You can also use layouts with custom components inside:
```markdown
---
layout: two-cols
---

::left::
<MyCustomChart />

::right::
<MyAnalysisComponent />
```

## Canvas Configuration

The presentation uses a standard 16:9 aspect ratio:
- **Width**: 980px
- **Height**: 551px

This is configured in the frontmatter of `slides.md`:

```yaml
---
canvasWidth: 980
canvasHeight: 551
---
```

## Available Layouts

### 1. `split-title` - Title Slide

**Use for**: Opening/title slides with an image on one side

**Features**:
- Image on left, content on right
- Dark gradient background on content side
- Supports kicker text, title, and subtitle

**Frontmatter Options**:
```yaml
---
layout: split-title
background: https://your-image-url.com/image.jpg
subtitle: Your subtitle text
kicker: Optional kicker text (optional)
---
```

**Example**:
```markdown
---
layout: split-title
subtitle: An introduction to LedgerRun's strategic approach
background: https://images.unsplash.com/photo-1582719471384?w=1200&q=80
---

# Embracing AI to Elevate Clinical Trials
```

---

### 2. `center` - Centered Content

**Use for**: Agenda slides, quotes, simple centered content, ending slides

**Features**:
- Full-screen dark gradient background
- Subtle background pattern with colored blurs
- Centered content with proper spacing
- Perfect for lists, quotes, or short text

**Example**:
```markdown
---
layout: center
---

# Agenda

<ol class="text-2xl leading-relaxed space-y-4">
  <li>AI in Healthcare</li>
  <li>AI for LedgerRun</li>
  <li>Building a New Engineering Function</li>
  <li>Ensuring Success for LedgerRun</li>
</ol>
```

---

### 3. `two-cols` - Two Column Layout

**Use for**: Comparing concepts, pros/cons, before/after, side-by-side content

**Features**:
- Dark gradient background with subtle pattern
- Two equal-width columns with card styling
- Optional header and column titles
- Supports named slots for flexible content

**Frontmatter Options**:
```yaml
---
layout: two-cols
title: Main slide title (optional)
leftTitle: Left column title (optional)
rightTitle: Right column title (optional)
---
```

**Example with named slots**:
```markdown
---
layout: two-cols
title: Comparison
leftTitle: Traditional Approach
rightTitle: AI-Enhanced Approach
---

::left::

- Manual data entry
- Time-consuming reviews
- Higher error rates

::right::

- Automated workflows
- Instant validation
- 99% accuracy
```

**Example without slots** (content goes to left by default):
```markdown
---
layout: two-cols
---

Both columns will get card styling automatically.
Default slot content goes to the left column.
```

---

### 4. `image-right` - Content with Right Image

**Use for**: Feature descriptions, concept explanations with supporting imagery

**Features**:
- Content on left (60% width)
- Image on right (40% width)
- Dark gradient on content side
- Image with subtle overlay

**Frontmatter Options**:
```yaml
---
layout: image-right
image: https://your-image-url.com/image.jpg
kicker: Optional category/section label (optional)
description: Optional description text (optional)
---
```

**Example**:
```markdown
---
layout: image-right
image: https://images.unsplash.com/photo-1576091160399-112ba8d25d1d
kicker: Innovation
description: Streamlining clinical trial payments with intelligent automation
---

# AI-Powered Contracting
```

---

### 5. `image-left` - Content with Left Image

**Use for**: Same as image-right, but with reversed layout

**Features**:
- Image on left (40% width)
- Content on right (60% width)
- Dark gradient on content side
- Image with subtle overlay

**Frontmatter Options**: Same as `image-right`

**Example**:
```markdown
---
layout: image-left
image: https://images.unsplash.com/photo-1576091160399-112ba8d25d1d
kicker: Efficiency
---

# Automated Payments
```

---

### 6. `section` - Section Divider

**Use for**: Major topic transitions, act breaks, section markers

**Features**:
- Full-screen dark background (darker than other layouts)
- Large centered title with gradient text
- Optional section number and subtitle
- Minimal decorative elements

**Frontmatter Options**:
```yaml
---
layout: section
sectionNumber: Part 01 (optional)
subtitle: Optional descriptive subtitle (optional)
---
```

**Example**:
```markdown
---
layout: section
sectionNumber: Part 02
subtitle: Transforming clinical trial operations with artificial intelligence
---

# AI for LedgerRun
```

---

### 7. `dark-content` - Basic Dark Slide

**Use for**: Custom components, flexible content that needs full control

**Features**:
- Simple dark background
- No automatic structure
- Good for embedding custom Vue components

**Example**:
```markdown
---
layout: dark-content
---

<AssessingLandscape />
```

---

## Theme Utilities

The theme includes utility classes you can use in your slides:

### Gradient Classes

```css
.gradient-text          /* White to slate gradient text */
.gradient-text-accent   /* Blue to cyan gradient text */
.gradient-bg-primary    /* Slate gradient background */
.gradient-bg-surface    /* Surface gradient background */
.gradient-bg-subtle     /* Subtle background with blur pattern */
```

### Component Classes

```css
.info-card              /* Card with backdrop blur and hover effect */
.icon-container-blue    /* Blue gradient icon container */
.icon-container-emerald /* Emerald gradient icon container */
.icon-container-amber   /* Amber gradient icon container */
.accent-underline       /* Adds colored underline after text */
```

### Usage Example

```markdown
---
layout: center
---

# <span class="gradient-text-accent">AI-Powered</span> Solutions

<div class="info-card mt-8">
  This is a card with backdrop blur and hover effects.
</div>
```

---

## Design System

All layouts follow consistent design principles:

### Colors
- **Background**: Dark slate gradients (#0f172a → #1e293b)
- **Primary Text**: White (#ffffff)
- **Secondary Text**: Slate-300 (#cbd5e1)
- **Accent Blue**: #3b82f6
- **Accent Emerald**: #10b981
- **Accent Amber**: #f59e0b

### Typography
- **Display Font**: Inter Tight, SF Pro Display
- **Body Font**: Inter, Roboto
- **Heading Sizes**: 2xl to 6xl
- **Body Size**: text-base to text-xl

### Spacing
- **Padding**: 8px to 64px (using Tailwind scale)
- **Gaps**: 8px to 32px
- **Card Padding**: 20-24px standard

### Effects
- **Border Radius**: 12-24px (rounded-lg to rounded-2xl)
- **Backdrop Blur**: 12px on cards
- **Shadows**: Soft glows on icons and cards
- **Transitions**: 300ms ease for hover states

---

## Tips

1. **Keep it simple**: Use center layout for straightforward content
2. **Visual hierarchy**: Use section layout to mark major transitions
3. **Consistency**: Stick to the provided layouts for cohesive design
4. **Imagery**: Use high-quality, professional images (Unsplash is great)
5. **Spacing**: Don't overcrowd slides - embrace whitespace
6. **Testing**: Always preview at actual presentation resolution

---

## Example Slide Deck Structure

```markdown
---
layout: split-title
---
# Title Slide

---
layout: center
---
# Agenda

---
layout: section
sectionNumber: Part 01
---
# Major Section

---
layout: image-right
---
# Feature Detail

---
layout: two-cols
---
# Comparison

---
layout: center
---
# Thank You
```

