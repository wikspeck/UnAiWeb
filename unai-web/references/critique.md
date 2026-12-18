# Visual critique and revision

Use this review after implementation or during an explicit design critique. Base findings on rendered evidence and actual interaction wherever possible.

## Inspect representative states

- Desktop: first viewport, full-page composition, navigation and critical content.
- Mobile: narrow layout, text wrapping, media cropping, controls, navigation, and horizontal overflow.
- Relevant functional states: focus, hover, loading, empty, error, and success states if part of the task.
- Motion: opening and section transitions, intermediate and final states, rapid or interrupted interactions, and reduced-motion behavior.
- Primary user journey: check that the user can complete the main action and that the visual hierarchy supports it.

Example viewport widths are 1440 and 390 CSS pixels. Adapt widths and states to the project's actual breakpoints and target devices.

Use screenshots and browser measurements when possible. Inspect the implementation for semantics, responsive rules, and accessibility details that screenshots cannot expose.

## Evaluate against explicit criteria

Use evidence to classify issues as severe, moderate, or minor. A severe issue prevents use or seriously compromises the brief. A moderate issue weakens hierarchy, distinctiveness, clarity, or interaction. A minor issue is localized polish.

| Criterion | Questions to ask |
| --- | --- |
| Creative impact | Is the opening distinctive at thumbnail size? Can we identify a specific visual or interactive moment worth remembering? Does the page build on that idea? |
| Identity | Is there a visual idea identifiable from the composition? Would changing the logo and copy make this look like an interchangeable template? |
| Hierarchy | Can a visitor quickly identify the site, its purpose, and the main next action? Are secondary elements appropriately weighted? |
| Composition | Does reading order feel intentional? Does spacing group related content, and do sections have meaningful visual rhythm? |
| Typography | Do scale, weight, line length, line height, and alignment support the content? Do fonts fit the subject and remain legible? |
| Visual and verbal content | Do imagery, copy, colors, and iconography feel specific to this project? Are any elements filler or duplicate information? |
| Responsive design | Do mobile layouts retain the main idea and reading order while fitting narrow screens? |
| Usability | Do primary interactions work? Are navigation, labels, focus, contrast, and controls usable? |
| Purpose | Does each section support a specific visitor question or action? Does any content exist mainly to make the page longer? |
| Motion | Are transitions coordinated with the subject, readable and responsive? Does anything delay interaction, clip content, or move without adding value? |
| Craft | Are alignments, image crops, edge treatments, spacing, and animation consistent and deliberate? |

Consider the reference principles selected during research. Identify where the implementation succeeds, where it diverges unintentionally, and which choices are better suited to the brief.

## Challenge the design

Review the page as a first-time visitor and as a critical designer. Look at the first viewport at a reduced scale to assess overall composition, then at normal scale for details.

Search specifically for the clustered defaults described in SKILL.md and design.md. Test whether the site would still look appropriate if the subject changed to a completely unrelated industry. Inspect the whole page for repeated layouts, generic imagery, and repeated entrance effects. Name the visible issue and its impact. For instance:

- Weak feedback: "The hero looks generic."
- Actionable feedback: "In the desktop hero, the centered badge and two buttons have nearly equal visual emphasis to the title. The identical trio of cards beneath continues the template-like composition. Make the core product image the focal point, simplify the copy, and present benefits as a typographic list."

For expressive briefs, identify what the page offers beyond a cleaned-up template. Describe the signature composition or interaction and its relationship to the subject. If you can identify only colors, generic effects, animation, or different corner radii, revisit the underlying art direction.

Prioritize changes that transform the overall visual impression: first-viewport composition, distinctive media, type hierarchy, or the progression of sections. Compare before and after at a small scale and in context. Preserve useful design choices and proven interaction conventions.

## Revise and re-evaluate

1. Prioritize severe issues and the few moderate issues with the greatest design impact. Keep each finding tied to an observed state.
2. Choose concrete corrections and implement them within the user's scope. For critique-only requests, provide those corrections as recommendations with their rationale.
3. Reopen or refresh the rendered page, capture relevant states, and compare them against the earlier observations. Exercise interactions affected by the changes. If a motion sequence was revised, recheck both the intermediate and resting states at relevant sizes. Use motion.md for detailed checks.
4. Continue while substantial problems remain that can reasonably be improved in scope. Stop when the brief is satisfied, material issues are resolved, or a real blocker prevents further checking.

A compact working record can be useful:

| Observed issue | Evidence | Impact | Correction | Rechecked |
| --- | --- | --- | --- | --- |
| Hero competes with feature cards | Desktop screenshot, first viewport | Moderate | Increase product-image presence, reduce repeated surfaces | Yes, updated screenshot |

Record actual observations and fixes. Never invent browser results, accessibility scores, screenshots, human feedback, or external review. A self-review does not replace independent user evaluation.
