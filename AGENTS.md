# LedgerRun Slidev Presentation - Agent Instructions

## Quick Reference

### When Creating Slides

1. **Always use shared components** - Never recreate backgrounds, headers, or footers from scratch
2. **Start with SlideContainer** - Handles all background gradients and blur circles
3. **Use SlideHeader and SlideFooter** - Standardized headers and footers for consistency
4. **Reference _SlideTemplate.vue** - Copy this as your starting point for new slides

### Component Structure

Every slide follows this pattern:

```vue
<template>
  <SlideContainer variant="subtle">
    <SlideHeader title="..." />
    <div class="flex-1 overflow-y-auto px-8 pb-4">
      <!-- Content -->
    </div>
    <SlideFooter>Footer text</SlideFooter>
  </SlideContainer>
</template>

<script setup lang="ts">
import SlideContainer from './shared/SlideContainer.vue'
import SlideHeader from './shared/SlideHeader.vue'
import SlideFooter from './shared/SlideFooter.vue'
</script>
```

### Available Shared Components

- **SlideContainer** - Base wrapper (handles backgrounds)
- **SlideHeader** - Standardized headers with gradient text
- **SlideFooter** - Reusable footers with colored overlays
- **IconContainer** - Gradient icon boxes (blue/emerald/amber/red)
- **ContentCard** - Flexible cards with variants and borders

### Templates

- **SectionOverviewTemplate** - For section overview slides (pass title, headline, sections)

### File Organization

```
components/
├── shared/           # Reusable components
├── _templates/       # Slide templates
└── [Name]Slide.vue   # Individual slides
```

### Key Rules

- Component names end with `Slide.vue`
- Use Composition API with TypeScript
- Use CSS variables and theme tokens
- Never hardcode gradients or backgrounds
- Focus on unique content, not boilerplate

### Design System

- Colors: Use Tailwind classes (`from-blue-500`, etc.)
- Spacing: Use Tailwind spacing scale
- Typography: Use CSS variables (`var(--font-display)`, `var(--clr-text-primary)`)
- See `theme/tokens.css` for design tokens

