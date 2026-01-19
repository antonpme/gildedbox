# GildedBox Nav Restructure v2
## Design Decisions Presentation
### For Russell — January 16, 2026

---

## Overview: What Changed

| Before | After |
|--------|-------|
| About | **Who We Are** |
| How It Works | **How We Work** |
| Feature-focused | Story-focused |
| Multiple CTAs | Integrated flow |

**Goal:** Create a logical user journey from "who we are" → "how to work with us"

---

# Page 1: Who We Are

## Key Decisions

### 1. Renamed from "About"
- "About" is generic, expected
- "Who We Are" is personal, inviting
- Matches the story-telling approach

### 2. Statement Layout (Not Feature Grid)
We chose numbered editorial sections over feature cards because:
- Premium brands tell stories, not sell features
- Creates reading rhythm (01, 02, 03)
- Each section builds on the previous

### 3. Content Structure
```
Hero Statement (emotional hook)
    ↓
01 Born from Craft (origin story)
    ↓
02 What We Believe (philosophy)
    ↓
03 How We Work (bridge to next page)
```

### 4. Integrated CTA
- NO separate CTA section at bottom
- Button lives inside section 03 naturally
- "See How We Work Together" → flows to How We Work page
- Outline button (not blue) — secondary, not pushy

### 5. Typography from Figma
- **Headings:** Noto Serif, 32-40px, weight 400
- **Body:** Inter, 16px, weight 300, line-height 1.8
- **Numbers:** Noto Serif, 72px, zinc-200 color

---

# Page 2: How We Work

## Key Decisions

### 1. Renamed from "How It Works"
- "How It Works" = mechanical, impersonal
- "How We Work" = collaborative, partnership

### 2. Journey Bar (Minimal Style)
**Before:** Blue numbers in gray circles, arrows between
**After:** Simple numbers + labels + thin connecting line

```
1              2              3              4
Your Vision — Our Design — Your Brand — Their Wow
```

Why minimal:
- Matches Figma design system
- No decorative elements that don't serve purpose
- Clean, premium feel

### 3. Two Paths Section
Shows both customer segments equally:

| Self-Service | Full Service |
|--------------|--------------|
| 5+ days | 10+ days |
| Choose from designs | Custom from scratch |
| No calls needed | Personal advisor |
| Any quantity | Scale & impact |

**Equal visual weight** — no path looks "better" or "cheaper"

### 4. "Not Sure?" Section
- Reassures: "Start self-service, switch anytime"
- Low-pressure: "10-minute call"
- Two buttons: Browse Gifts (primary) / Quick Chat (outline)

### 5. Consistent Typography
Now matches Who We Are:
- Same Noto Serif + Inter fonts
- Same sizing scale
- Same spacing system (128px sections, 64px gaps)

---

# Design System Notes

## Typography
```css
--font-heading: 'Noto Serif'
--font-body: 'Inter'
```

## Spacing
```css
--section-padding: 128px
--element-gap: 64px
```

## Button Hierarchy
| Type | Use Case |
|------|----------|
| Blue filled | Primary action (Start Gifting, Book Meeting) |
| Outline | Secondary/navigation (See How We Work) |
| White on dark | CTA on dark backgrounds |

## Colors
- Primary: `#3B5BDB` (GildedBox Blue)
- Text: `#131313` primary, `#666` secondary
- Backgrounds: white, `#f8f8f8`, `#18181b` (dark)

---

# User Flow

```
[Who We Are]
    │
    │ "We exist to help companies tell
    │  that story in a way that's
    │  impossible to forget."
    │
    ↓ "See How We Work Together"

[How We Work]
    │
    │ Journey: Vision → Design → Brand → Wow
    │
    ├── Self-Service → Start Gifting
    │
    └── Full Service → Book a Meeting
```

---

# What's NOT Changing

- **Customer Stories** — no updates this phase
- **Contact Us** — no updates this phase

These pages work as-is. Focus was on the storytelling pages.

---

# Summary

| Decision | Rationale |
|----------|-----------|
| About → Who We Are | Personal, story-focused |
| How It Works → How We Work | Collaborative tone |
| Statement layout | Premium editorial feel |
| Integrated CTA | Natural flow, not pushy |
| Minimal journey bar | Clean, matches Figma |
| Equal path weights | No bias toward either segment |
| Unified typography | Consistent brand experience |

**Bottom line:** These pages now tell a story instead of listing features, and guide users naturally toward the right path for them.
