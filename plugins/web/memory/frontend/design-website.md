---
kind: knowledge
when-and-why-to-read: "When choosing a direction from a thin website or product brief, or asked for a full design system, read this to separate a rough first example from the spec and component reference."
short-form: Infer the design direction from the brief and existing system; ask only blocking questions and show one rough example first. For an explicit full design system, map the direction to tokens, decide what can flex, get the spec approved, and build the interactive HTML reference.
rationale: >-
  The discovery sections (protocol, commit to words, question bank, sliders, personality-to-token translation, questions by artifact type, system governance, reference transposition) are adapted from frontend-design-deslop by samber (github.com/samber/cc-skills, MIT) references/discovery.md and SKILL.md Phase 0, wording kept, with its question-tool wording replaced by `crtr human send --inbox`. The product-experience interview (how a product should feel) lives in [[design-discovery/product-design-interview]]; the visual-direction process in [[web/frontend/art-direction]] and [[web/frontend/anti-default-direction]]; named looks in [[web/frontend/style-presets]].
---

# Product Design Workflow

## Start with the work, not an interview

Read the existing design document, tokens and screens. Honor the established system and locked decisions; extend them instead of redesigning them. Infer what you can from the brief, repo, brand and current product. Ask through `crtr human send --inbox` only when a real decision blocks the work: explain what the person would see and recommend an answer. Batch related blockers rather than scheduling rounds.

For ordinary UI work, name the audience, the action that matters and the intended visual direction. Build and show one narrow, rough example of the most important interaction as described in [[web/frontend/first-look]]. Get the direction accepted before building more screens or variants, asking for independent review, or polishing. A thin brief alone does not call for a design spec or a component library.

## When originating a design direction

Ground the direction in what the artifact needs to do. A landing page needs a primary conversion and its strongest proof; a SaaS app needs the daily task and its working density; a dashboard needs the decision it supports and the metrics that inform it. Treat distinct regions separately if, for example, a landing page embeds a working app.

For a bespoke visual system, take the defining traits from the brief and translate each into a visible choice. For example, "precise" → a tight grid, monospace numerals and hairline rules; "warm" → a humanist sans, a soft saturated accent and generous spacing; "bold" → oversized display type, high contrast and one loud accent. Keep a short essence (such as "quiet, technical, exact") and one impression the UI should leave. Carry forward references the person admires or wants to avoid, and an archetype if the brief gives you one; none of these is a question to ask by default. See [[web/frontend/style-presets]] for a worked example and [[web/frontend/art-direction]] for developing the concept.

### Reference transposition

When the user names a site to emulate, or you find one by search: extract its color relationships, type contrast and pairing, density, and one signature move. Borrow those into the token set; do not copy its layout. If the category produces only look-alikes, look outside it for a reference that solves a similar design problem; see [[web/frontend/anti-default-direction]]. State what you are borrowing before coding.

## When the person explicitly requests a full design system

Use the design direction above as the basis for a specification and working reference. Where a choice is genuinely open, propose a direction grounded in the subject. If alternatives help resolve it, make them distinguishable by what would actually change on screen; include an unconventional direction when it fits the subject. In each direction, name the one typeface, object, image, motif or motion idea that carries the story. Choose a display font that embodies the site, then choose the body, UI and monospace fonts to support it. If the system sets the direction for a new visual experience, follow [[web/frontend/first-look]]: show one rough representative example and get the direction accepted before building out the library.

### System governance (constant vs variable)

Before building the full reference, decide what is fixed and what can flex, so the system scales without drifting:

- Constant: the type families, the core palette and accent, the spacing base unit, the radius and shadow approach, the signature move.
- Variable: layout per page/section, imagery, accent intensity within range, density per context.
- Hierarchy of elements: which tokens dominate (usually type and the accent), which support.
- Application priorities: where the system must be strongest first (hero, primary CTA, key screen).

### Design spec proposal

Capture existing brand requirements, required components and any agreed accessibility, browser/device and performance constraints. Resolve only the unknowns that affect the system; don't run a second interview.

Before generating the final HTML, create a comprehensive markdown design specification and present it to the user for feedback.

````markdown
# [Product Name] Design Specification

## Design Philosophy
[2–3 paragraphs synthesizing user choices into a cohesive vision]

## Signature Visual Seed
- Star of the show: [typeface/object/image/motif/etc.] — [why it embodies the brand story]
- Visual rhymes: [repeated shapes, colors, textures, border treatments, shadows, motion cues, or other details across logo/buttons/backgrounds/images/etc.]
- Depth & physicality: [3D forms, texture, glass, scroll motion, layering, or other tangible-digital treatments that support the star without competing with it]
- Opacity hierarchy: [how opacity signals importance, with high-opacity primary content/actions and lower-opacity supporting context]

## Color System
- Primary: [color] (#hex) — [usage description]
- Secondary: [color] (#hex) — [usage description]
- Accent: [color] (#hex) — [usage description]
- Neutral Scale: [list all grays with hex codes]
- Semantic Colors:
  - Success: #[hex]
  - Warning: #[hex]
  - Error: #[hex]
  - Info: #[hex]

## Typography
- Heading/Display Anchor: [font name] — [why it embodies the site, where to use it, sizing scale]
- Body Font: [font name] — [how it supports the heading anchor, where to use it, sizing scale]
- UI/Monospace Fonts: [font names] — [how they support the anchor, where to use them]
- Type Scale: [xs, sm, base, lg, xl, 2xl, etc.]
- Line Heights: [heading vs body]
- Font Weights: [which weights for what purpose]

## Spacing System
- Scale: [4px, 8px, 12px, 16px, 24px, 32px, 48px, 64px, etc.]
- Usage guidelines: [when to use which spacing]

## Layout
- Container widths: [max-width values]
- Breakpoints: [mobile, tablet, desktop values]
- Grid system: [columns, gaps]
- Navigation approach: [detailed description]
- Content hierarchy: [how sections are organized]

## Components to Include
- Buttons: [variants described]
- Forms: [which input types]
- Cards: [card styles]
- Navigation: [nav components]
- [etc.]

## Interactions & Animations
- Hover effects: [description]
- Transitions: [timing, easing]
- Loading states: [approach]
- Micro-interactions: [specific examples]

## Accessibility
- Color contrast targets: [WCAG level]
- Focus indicators: [style]
- Keyboard navigation: [approach]
- Screen reader considerations: [notes]

## Open Questions / Decisions Needed
[List any remaining ambiguities or choices needing user input]
````

Present the spec for explicit approval. Incorporate the feedback and generate the final HTML reference only after the person approves the spec. Acceptance of the rough example is not approval of the full spec.

### Generate `design-document.html`

Create a single self-contained HTML file.

**Required sections:**

1. **Design system overview** — color palette (hex codes), typography scale (families, sizes, weights), spacing system, border radius values, shadow system, signature visual seed, visual rhymes, depth/physicality rules, and opacity hierarchy.

2. **Core components** — fully styled, interactive examples of buttons (all variants + states), forms (text, email, textarea, select, checkbox, radio), cards (basic, with image, with actions), navigation (header, mobile menu, breadcrumbs), alerts (success, error, warning, info), modals/dialogs, tables, lists, badges/tags, loading states, empty states. Skip components that won't apply to the product.

3. **Interactive examples** — all components with hover/active/focus states, disabled states, responsive behavior, smooth transitions.

**Technical requirements:**

- Single HTML file
- Embedded CSS in a `<style>` tag
- Vanilla JS for interactivity
- Mobile-responsive (Grid/Flexbox)
- CSS custom properties for theming
- Organized sections with clear headings
- Live, clickable examples

**Structure:**

```html
<!-- A brief table of contents as a multi-line comment, so LLMs can read the first few lines and know where things are located -->
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Product Name] Design System</title>
    <style>
        /* CSS Variables */
        /* Base styles */
        /* Component styles */
        /* Page templates */
        /* Responsive */
    </style>
</head>
<body>
    <!-- Design System Overview -->
    <!-- Components Library -->
    <script>
        // Interactive behaviors
    </script>
</body>
</html>
```

### Apply the direction consistently

- No emojis; use icons.
- On a landing page, make one typeface, object, image, motif or motion idea carry the story and make the other choices support it.
- Repeat small shapes, border details, textures, image treatments or motion cues across elements to tie them together. Use depth (3D forms, physical texture, glass, scroll motion or layered shadows) only when it supports the main idea. Use higher opacity for primary content and actions and lower opacity for supporting material without sacrificing contrast.
- Carry the approved choices into actual component implementations. Comment how they map to the reusable patterns so the HTML works as a developer reference.
