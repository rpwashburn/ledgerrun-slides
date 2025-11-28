# LedgerRun Slidev Theme

A custom dark theme for LedgerRun presentations, designed for high-impact clinical trial and healthcare AI presentations.

## Features

- **Dark, Professional Color System**: Near-black backgrounds with high-contrast text (WCAG AA compliant)
- **Modern Typography**: Uses Inter/Inter Tight and SF Pro Display fonts
- **Custom Layouts**:
  - `split-title`: Split layout with image on left, content on right
  - `dark-content`: Full dark background content slides
- **Reusable Components**: Cards, callouts, pills, badges, buttons
- **Healthcare-focused Design**: Clean, clinical, trustworthy aesthetic

## Color System

- **Primary Accent**: `#3A8DFF` (blue)
- **Secondary Accent**: `#22D3EE` (cyan) for data/metrics
- **Success**: `#34D399` (green)
- **Warning**: `#F59E0B` (orange)
- **Danger**: `#F87171` (red)

## Usage

The theme is automatically loaded via `setup/main.ts`.

### Custom Layouts

#### split-title
Perfect for title slides with image backgrounds:

```markdown
---
layout: split-title
subtitle: Your subtitle here
background: /path/to/image.jpg
---

# Your Title Here
```

#### dark-content
For content slides with dark background:

```markdown
---
layout: dark-content
---

# Your Content

<div class="grid-2">
  <!-- Your content here -->
</div>
```

### Utility Classes

- **Layout**: `.grid-2`, `.grid-3`, `.grid-4`, `.split`, `.stack`
- **Components**: `.card`, `.callout`, `.pill`, `.badge`, `.btn`
- **Typography**: `.title`, `.subtitle`, `.h1`, `.h2`, `.p`, `.caption`, `.kicker`
- **Elements**: `.icon`, `.figure`, `.chart`, `.table`

### Example Card

```html
<div class="card">
  <h3>Card Title</h3>
  <p>Card content goes here</p>
</div>
```

### Example Callout

```html
<div class="callout">
  <h3>Important Note</h3>
  <p>Highlighted information</p>
</div>
```

## Typography Scale

- **XXL**: 40-84px (title slides)
- **XL**: 28-48px (h1)
- **LG**: 20-28px (h2, stats)
- **MD**: 16-20px (body)
- **SM**: 13-16px (captions)

## Spacing

- `--space-1`: 6px
- `--space-2`: 10px
- `--space-3`: 16px
- `--space-4`: 24px
- `--space-5`: 32px
- `--space-6`: 48px
- `--space-7`: 72px

