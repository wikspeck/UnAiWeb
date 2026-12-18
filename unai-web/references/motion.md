# Motion and transitions

Read when designing a new public-facing website, making a substantial visual redesign, or adding motion. Match the intensity to the product, audience, and available time. An expressive campaign site and a fast operational dashboard require different approaches.

## Direct motion around the experience

Before choosing effects, identify what the visitor should see, understand, and do at each point. Design a short motion sequence for the opening, one or more meaningful transitions in the page, and feedback from interactive elements when appropriate. Keep the principal content and action immediately usable.

For every major effect, specify the trigger, moving element, starting and ending state, duration or scroll range, and reduced-motion behavior. Choose effects that support the same visual identity as the static design.

| Purpose | Examples | When useful |
| --- | --- | --- |
| Introduce a campaign | Line-masked headline, image crop expanding into the frame, staggered supporting details | Editorial, fashion, sports, product launches |
| Connect sections | Persistent background changes, an image that expands into the next composition, coordinated foreground/background transitions | Sequential storytelling |
| Explain a product | Exploded view, scroll-linked detail comparison, interactive before/after, synchronized annotation and visual | Products with visible features or a process |
| Help orientation | Active section indicator, smooth shared-element transition, coordinated disclosure | Navigation, catalogs, cases |
| Confirm an action | Add-to-cart animation, expanding selection indicator, progress or validation state | Applications and commerce |
| Give the page character | One signature motion motif derived from the brand's geometry, material, or imagery | Brand-driven sites |

Example directions:

- Sportswear: sharp directional text masks, a short photograph tracking movement, and a product detail that changes as the user selects a performance feature.
- Architecture: imagery that uncovers itself along grid lines, deliberate slower transitions, and gallery navigation that keeps the image visually continuous.
- Analytics: quick filter transitions, meaningful changes to chart marks, and stable labels so a user can track changing data.
- E-commerce: persistent image or selected product context, clear visual feedback for saved items, and a cart update synchronized with the quantity.

Repeated generic fade-up reveals across an entire page rarely create a distinctive experience. Use them sparingly. Design transitions between compositions and states, and use coordinated timing, contrast, and a focal point. Keep animation subordinate to the content and the user's pace.

## Implement reliably

- Use CSS transitions and keyframes or the Web Animations API for straightforward interactions. Adopt a motion library when complex sequences, scroll timelines, spring physics, or existing project conventions justify it. Reuse an existing library first.
- Useful starting durations are 120–240 ms for control feedback, 250–500 ms for component transitions, and 500–900 ms for larger editorial sequences. Use a shared easing family; entrances can decelerate and exits can accelerate. Tune timing against the actual content.
- Prefer transforms and opacity when possible. Use clipping/masking intentionally, testing the actual text and image bounds, especially oversized typography crossing columns, mobile wraps, and focus indicators.
- For scroll-based effects, use native scroll behavior and progressive enhancement. If a sequence needs sticky positioning, give it a meaningful narrative range and ensure natural scrolling resumes. Avoid forced scrolling, unnecessary pinned sections, and long introductory delays.
- Use IntersectionObserver, an available motion library, or suitable native scroll-driven animation support. When managing scroll manually, avoid repeated layout reads and writes in scroll handlers. Pause costly work off-screen and clean up listeners, timers, and animation instances.
- Deliver visible static content by default. Only enable initial hidden states when the animation can actually run. Handle reduced-motion preferences and changes, early exits, direct anchor links, back/forward navigation, rapid interaction, resizing, and keyboard focus.
- Provide meaningful static equivalents for motion and interactive details on small screens and reduced-motion configurations. Keep click targets in place, avoid hover-only functionality, and avoid animations that shift layout while users read or press controls.
- Avoid fake loading screens, decorative cursors that impede interaction, excessive parallax, unrequested autoplay sound, and motion without a clear ending.

## Review motion in a browser

When possible, observe the transition in action through playback, stepped screenshots, or a recording. Inspect its starting state, mid-transition, final state and interruption behavior. In desktop and mobile layouts, check that text remains intact, controls are usable promptly, scrolling feels natural, and focus stays visible.

Exercise direct links into a section, rapid repeated actions, and reduced-motion mode when relevant. Compare the intended visual effect to the observed result. Fix clipping, layout shifts, lost input, hidden content, distracting repeated movement, or any mismatch between the animation and the page's message. A static screenshot can verify final composition only. Report which dynamic behavior was actually tested.
