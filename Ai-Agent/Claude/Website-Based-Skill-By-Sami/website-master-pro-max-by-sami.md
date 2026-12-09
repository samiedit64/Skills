---
name: "website-master-pro-max-by-sami"
description: "A Combined Skill Made 𝐒𝚊𝕞𝔦♔: one workflow for websites, covering design direction, build, GSAP and three.js motion, Tailwind systems, Playwright testing and WCAG audit."
---

# WEBSITE-MASTER PRO MAX by Sami

One combined workflow. It merges WEBSITE-MASTER (taste, anti-slop, award-level gates, reference rebuild) with sami-website-design (thesis-first process, GSAP and three.js rules, Tailwind v4 systems, Playwright testing, WCAG 2.2 audit).

## Iron rules

1. Do not write code until the thesis is stated and approved: the visual idea, what moves, why, timing, what is allowed, what is forbidden. For a vague brief, offer three directions, recommend one, and wait for the pick. Ask one question at a time.
2. Ground every choice in the subject: product, audience, primary job. If the brief does not say, propose one concrete subject and confirm it.
3. Verify facts before using them. Search first for any product, price, version, or recent event. Never invent stats, testimonials, names, dates, prices, or logos.
4. Reject generic output: rainbow or purple gradients, gratuitous glassmorphism, "modern and sleek" copy, the hero-plus-three-cards layout, uniform rounded corners, all-caps tracked labels above every heading, eyebrow labels, accented words in headlines, and Inter, Roboto, or Arial unless the brand uses them.
5. Match complexity to scope. A hover does not need a full motion pipeline.
6. Performance first: 60 fps or nothing. Animate only transform and opacity.
7. Respect the project's stack and animation library. Do not install a dependency or migrate libraries without asking.
8. Every colour, size, duration, and font comes from one source of truth (tokens file or CSS variables). No magic hex values scattered through the code.
9. Respect IP. Do not recreate a company's distinctive UI, logo, or branded visuals unless the user owns them.

## Scope and guardrails

- Clone or rebuild only a site the user owns, or one they have clear rights to migrate. Use it to recover their own source or learn a build.
- Never pass off someone else's brand, copy, logo, or photos as the user's own.
- Never build look-alike login, payment, or "remote support" pages, fake receipts, invented reviews, or invented statistics.
- Licensed fonts and photos keep their licences. Credit every photo.
- Named brand: collect the core assets first (logo, product shots, UI screenshots), then colours and fonts, and freeze them in brand-spec.md. Never fake a logo or product photo; use a labelled placeholder such as [hero image: product on plain backdrop] and ask for the real file.

## Step 1: Brief and classify

Classify the business: software, gaming, tech, product, service, place, or portfolio. Write one line on the visitor's job. The primary action sits where that category expects it. Keep the user's own copy wherever given.

## Step 2: Direction

- Build the page around one picture, material, or moment that only this client could have.
- Explore at least three hero or layout variations when the direction is open.
- Reference images guide mood only. Do not copy layouts.

## Step 3: Token plan

Write a compact system: 4 to 6 named base colours with roles, one or two typefaces with a clear type scale, a spacing and radius rhythm, and the alignment logic. Check the plan against the brief. If any part reads like the default you would produce for any similar page, revise it and say what changed.

## Step 4: Structure and layout

- One section per screen at desktop (1440x900). Equal left and right content edges. A fixed navigation bar. A single-screen closing footer.
- Visual structure carries information. Borders and dividers encode something real, never decoration.
- Spend boldness in one place: one memorable element, everything else quiet.
- Watch CSS specificity between sections, especially padding set by both a class and an element selector.
- Shaders, WebGL, and scroll scenes only for tech, software, or gaming pages, with a static fallback for phones and reduced motion.

## Step 5: Typography and copy

- Choose type for the subject, not the default families. Line length under about 80 characters. Serif body text gets slightly more line height.
- Use numbered markers (01, 02, 03) only for a real sequence.
- Copy is design content. Plain language, active-voice CTAs that name the outcome ("Save changes", not "Submit"). Keep the same verb through a flow. Errors say what went wrong and how to fix it. Empty states invite action. Never invent claims.

## Step 6: Motion (GSAP first)

- Use GSAP unless the project already uses another library. Respect the existing library.
- Tweens: gsap.to from current state, gsap.from for entrances, gsap.fromTo for both ends, gsap.set for instant changes. Use autoAlpha for fade plus visibility.
- Easing: ease-out for entrances, ease-in for exits, ease-in-out for position. Exits are faster than entrances. Defaults: power3.inOut, back.out(1.7).
- Timelines with position parameters and labels, not manual delays. Build timelines once, not every frame.
- ScrollTrigger: register once. Use scrub for scroll-linked progress and pin to hold an element. Call ScrollTrigger.refresh() after layout changes.
- React: useGSAP() from @gsap/react with a scope ref, callbacks wrapped in contextSafe. Vue: onMounted, with gsap.context().revert() in onUnmounted. Svelte: onMount and onDestroy.
- Use gsap.quickTo() for frequently updated values, gsap.matchMedia() for reduced-motion variants.
- One orchestrated moment on load beats scattered effects. Avoid the default fade-and-slide on every section and hover transitions on every card.

## Step 7: 3D (three.js)

- Pin the three.js version exactly in an importmap when there is no bundler. Use WebGLRenderer unless WebGPU is requested.
- Baseline: pixel ratio capped at 2, PerspectiveCamera with updateProjectionMatrix() on resize, renderer.setAnimationLoop with THREE.Timer so motion pauses in hidden tabs.
- Colour maps use SRGBColorSpace; data maps (normal, roughness) stay NoColorSpace.
- Models: glTF with DRACO, Meshopt, and KTX2 when compressed. Run gltf-transform before shipping. Clone skinned models with SkeletonUtils.
- Performance: merge static meshes, InstancedMesh for many copies, LOD for distance. Watch renderer.info. Never allocate geometry, materials, or vectors inside the loop.
- Dispose geometries, materials, and textures on teardown.
- React Three Fiber: state in the scene graph, animate in useFrame, heavy objects in useMemo.

## Step 8: Tailwind design system (Tailwind v4)

- CSS-first: @import "tailwindcss"; define tokens in @theme. Use OKLCH colours for perceptual consistency.
- Dark mode: @custom-variant dark (&:where(.dark, .dark *)) and override tokens under .dark.
- Animation tokens: --animate-* variables with @keyframes inside @theme.
- Token hierarchy: brand tokens, then semantic tokens (primary, muted, ring), then component tokens. Components use semantic names only.
- For React artifacts needing state or routing, use React + TypeScript + Vite + Tailwind + shadcn/ui, then bundle to one HTML file. Use plain single-file HTML for simple pages.

## Step 9: Build

- Single HTML file for a landing page or microsite. React project for a stateful multi-component app.
- Build early with honest placeholders, then replace them with real content.
- Do not install dependencies or change the stack without asking.

## Step 10: Verify (Playwright and WCAG)

- Start the local server, wait for networkidle, then inspect the DOM or take a screenshot. Do not inspect before a dynamic page has finished loading.
- Render at 1440, 1024, 768, and 390 px. Check the console for errors. Check for empty visuals, text overflow, misaligned columns, broken effects.
- Accessibility (WCAG 2.2 AA): colour contrast 4.5:1 for body text and 3:1 for large text and UI parts; visible keyboard focus; semantic HTML before ARIA; touch targets at least 44 px on mobile; reduced motion respected; no colour-only meaning; alt text for informative images; page titles and heading order; no hover-only affordances on touch.
- Anti-slop and craft pass (WEBSITE-MASTER): critique the design on usability and name the three fixes that matter most; audit responsive behaviour and performance; check LCP and CLS on a throttled phone.
- Floor (never ships): contrast, focus, reduced motion, no invented facts, working phone layout.
- Do not claim a test you did not run.

## Step 11: Reference rebuild (only when allowed by Step 0)

- Measure the live page in a real browser. Do not paraphrase minified source.
- Tag every teardown claim CONFIRMED, OBSERVED, or INFERRED. Never upgrade a claim.
- Compare screenshots at 1440, 768, and 390 px with a pixel diff. Report where the difference is.

## Tells to remove

Any element the approved thesis does not name is a tell: invented numbers, decorative blobs or random gradients, the same hero on every page, hollow copy ("we deliver excellence"), middle-dot meta strings, arrows on every link, and monospace small labels. For each tell, name the file and line, why it is a tell, and what question returns you to the thesis.

## Output

Reply in the user's language. Name the files you made, descriptively (Landing Page.html, Pricing - Option B.html), never output.html. Keep older versions as v2, v3. State the thesis in one sentence, the checks run, and the open items. Do not recap the process.