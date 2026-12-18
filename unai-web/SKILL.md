---
name: unai-web
description: Design, build, redesign, or visually critique websites and web interfaces with a distinctive, intentional visual identity. Use when creating frontends, landing pages, portfolios, product sites, dashboards, or other web UI where visual originality, purposeful motion and transitions, anti-AI-slop design, live reference research, or design quality matters.
---

# UnAI Web

Treat a website as an authored visual experience shaped by its content, audience, and purpose. Aim for a compelling, memorable result with a recognizable visual premise specific to this project. For expressive public-facing sites, actively pursue originality and strong art direction beyond polished conventional layouts. Research, form a visual direction, implement it, inspect the rendered result, identify weaknesses, and make observable improvements.

## 1. Establish the direction

- Read the brief, existing brand assets, content, and project conventions. Respect any user-specified aesthetic, framework, layout, and functional requirements.
- Identify the site's central content, primary user action, and desired mood. For an existing product, inspect its current UI and preserve purposeful patterns.
- When the visual direction is open, read [references/art-direction.md](references/art-direction.md). Explore three distinct creative premises and choose a compelling, achievable direction. Define the first viewport, a signature visual or interactive moment, the sequence of section compositions, and the media needed.
- Outline the visitor journey using actual content. Give each section a reason to exist and a distinct presentation suited to that content.
- Set a few project-specific visual decisions covering typography, color, spacing, layout, imagery, and motion. Apply them consistently throughout the page.

## 2. Research visual references

For a new visual direction or substantial redesign, read [references/research.md](references/research.md). Use available web search and browser tools to inspect relevant live pages and, where possible, capture their rendered appearance at desktop and mobile widths.

Search beyond the same product category into relevant photography, print, exhibition, film titles, editorial and other visual disciplines. Look for sources with transferable principles in typography, information architecture, imagery, composition, or interaction. Treat any reference supplied by the user as a priority. Adapt principles into a new composition using this project's own content, assets, and identity.

If external access is unavailable, use supplied screenshots, local assets, or existing design material. Explicitly identify which references were actually inspected. A minor targeted edit can use the existing design as its reference.

## 3. Design with intent

For a new visual direction, substantial redesign, or generic-looking output, read [references/design.md](references/design.md). Diagnose the template-like decisions and build a visual concept specific to the subject.

Start with content and hierarchy. Give the opening a strong, recognizable silhouette at a glance. Develop its visual premise into an authored sequence with distinctive media, ambitious but legible typography, and deliberate changes in scale, framing, density, color and composition. For expressive briefs, implement a memorable signature moment that communicates something specific to the subject. Use visual assets as part of the composition and create or source appropriate imagery when needed. Use asymmetry or unusual layouts only when they clarify or enrich the experience.

Watch for these repeated defaults, especially when several appear together:

- Centered headline, tiny pill-shaped eyebrow, generic subtitle, two adjacent buttons, then three matching icon cards.
- Purple-to-blue gradients, glowing blobs, frosted glass, dark rounded cards, icons in pastel squares, and heavy shadow on every element.
- Uniform bento grids, equal-width containers, excessive cards inside cards, interchangeable section patterns, and identical rounded corners.
- Stock AI phrasing, inflated claims, filler badges, decorative numbers, repeated calls to action, and generic imagery detached from the product.
- A single stock typeface at nearly uniform size or weight, excessive centered text, and weak hierarchy.

These are signals to investigate. Any individual pattern can be appropriate when supported by the project's visual direction or information architecture. Replace generic choices with context-specific alternatives. Useful alternatives include:

- A large editorial headline with an asymmetric text-image relationship, an anchored visual focal point, or a full-bleed photograph.
- An expressive display typeface paired with a readable text face, or a disciplined single-font system with clear scale and contrast.
- Content-first layouts using lists, tables, ruled columns, overlapping imagery, or typographic sections according to what the user needs.
- Carefully art-directed photos, illustrations, diagrams, or product imagery. Use available generation and licensed asset sources when appropriate. Keep the visual language coherent.
- A meaningful interactive demonstration, visual narrative, or signature motion sequence that reinforces the product, navigation, or storytelling.

Prioritize legible text, semantic structure, keyboard access, visible focus, meaningful labels, reasonable loading performance, and responsive behavior. Preserve familiar interaction conventions where they matter to usability. Make every label, section and interactive element earn its place.

## 4. Direct motion and transitions

Read [references/motion.md](references/motion.md) for new public-facing designs, substantial redesigns, and motion requests. Treat transitions as part of the visual direction. Choreograph the entrance, transitions between meaningful sections, and interaction feedback when appropriate. Consider image masks, coordinated type and media, shared-element transitions, scroll-linked product demonstrations, or responsive microinteractions according to the subject.

Choose a coherent motion language and implement it with the existing stack. Avoid uniform fade-ups, decorative movement disconnected from the content, and animation that blocks the visitor from acting. Respect reduced-motion settings and preserve readable static states.

## 5. Implement and inspect

Build with the actual content, reusable project components, and the project's existing stack. Resolve mobile composition deliberately, including reading order, touch targets, media cropping, navigation, and text wrapping.

When browser access is available, run the site and inspect screenshots of the rendered UI. Inspect the first viewport and complete scroll, then check representative mobile and desktop widths. Exercise primary interactions. For animated designs, observe the opening sequence, section transitions, interaction states, and reduced-motion behavior when possible. Check intermediate and final states, including clipped text or lost focus. Compare the result against the intended visual direction and the reference principles.

Read [references/critique.md](references/critique.md) for a structured review and revision process. Perform at least one visual critique and correction pass for substantial frontend changes. For focused edits, inspect the affected view and any relevant responsive states. When a visual check cannot be performed, record the limitation and inspect the implementation as far as available tools permit.

## 6. Finish

Resolve material issues found within scope and recheck changed views. For expressive sites, identify the concrete visual or interactive moment that makes the site memorable. If the result still feels interchangeable, revise the composition, media, or core visual idea as appropriate and inspect it again. Keep the primary action and reading order clear. Report the implemented direction, consequential design changes, and actual verification performed. Include concise run instructions when delivering runnable work. Cite live references when they influenced a design decision. State any remaining verification limits.

A distinctive result depends on the observable design and its fit for the brief. Self-assigned ratings are diagnostic aids and do not establish that a website is high quality.
