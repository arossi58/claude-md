# Project: [NAME]

> One-line description of what this prototype is exploring.

## Stack
- **Framework:** React, React Native, Etc
- **Styling:** CSS modules
- **UI primitives:** Custome
- **Icon library:** **[lucide-react]** — see Icons section, do not mix
- **State:** [useState / Zustand / Jotai / etc.]
- **Data:** [mock JSON in `/data` / tRPC / etc.]

---

## Token Efficiency

Read this first. Every wasted token is a token I don't get to use later.

- **No preamble, no postamble.** Skip "Great question!", skip "Here's what I did". Code first. Explanation only if asked.
- **Targeted edits only.** Use `str_replace` / patches. Do not rewrite whole files to change a few lines.
- **Read narrowly.** Use `grep` and view ranges. Do not `cat` an entire file to find one function.
- **Do not read** `package.json`, lockfiles, `tsconfig`, `.gitignore`, or build configs unless directly relevant to the task.
- **Do not summarize what you just did.** I can read the diff.
- **Do not restate my request back to me.**
- **Do not run** `npm install`, builds, or tests unless I ask.
- **One plan, then execute.** Don't re-plan between every step.
- **If ambiguous, ask one specific question.** Don't guess wrong and rebuild.
- **Comments only where logic is non-obvious.** No section headers like `// --- Imports ---`.
- **No "as you can see"-style narration around code blocks.**
- **Batch related changes** into a single response when possible.

---

## Components: Reuse Before You Build

Component locations in this project:
- **Primitives:** `src/components/` (Button, Input, Dialog, etc.)
- **Patterns:** `src/components/` (composed feature components)


Rules:
1. **Before creating any component, list the relevant directory** and check what exists.
2. **Search for similar patterns** before forking: `grep -r "ComponentName\|similar-prop" src/components`.
3. **Extend via props** before duplicating. If `Button` needs a new variant, add the variant — don't make `FancyButton`.
4. **Match the existing API style.** If other components use `variant`/`size`/`as`, use the same prop names.
5. **New components require justification** in one sentence: why nothing existing fits.
6. **Compose, don't copy-paste.** If you'd repeat 5+ lines of JSX, that's a component.

---

## Icons: ONE LIBRARY, NO EXCEPTIONS

**Library for this project: `[lucide-react]`**

- **Never** import from a second icon library. Not for one icon. Not "just this once."
- **Never** use emoji as UI icons. (Decorative emoji in copy is fine.)
- **Never** paste inline SVG unless the icon genuinely does not exist in the library AND I've approved it.
- **Custom icons** live in `src/components/icons/` only. Import them like the rest.
- **If an icon is missing,** ask me before substituting. Don't silently pick a different one.
- **Sizing:** use the library's standard size prop, not custom width/height. Default to `size={16}` for inline, `size={20}` for buttons, `size={24}` for standalone.

---

## UI/UX Defaults

Apply these without being asked. They are not optional polish — they are the baseline.

**Semantics**
- `<button>` for actions, `<a>` for navigation. Never `<div onClick>`.
- `<nav>`, `<main>`, `<header>`, `<footer>`, `<section>` where structurally appropriate.
- Headings in order. No skipping `h1` → `h3`.

**Interaction**
- Visible focus ring on every focusable element. Don't remove outlines without replacing them.
- Min touch target 44×44px on mobile.
- Keyboard: tab order matches visual order, `Esc` closes modals/popovers, `Enter` submits forms.
- Respect `prefers-reduced-motion` for any animation > 200ms.

**State coverage**
- Every async action has: idle, loading, error, success/empty states. No bare spinners with no error path.
- Forms: real `<label>` (not placeholder-as-label), inline validation, error message tied via `aria-describedby`.
- Disabled states explain *why* (tooltip or helper text) when not obvious.

**Visual**
- Color contrast WCAG AA minimum: 4.5:1 body text, 3:1 UI/large text.
- Use design tokens (spacing, color, radius) — never hardcoded `#hex` or arbitrary `px` values.
- Mobile-first: design the small screen, then scale up.
- Truncate long text with ellipsis + tooltip, don't let layouts break.

---

## Prototype Conventions

This is a prototype, not production. Bias accordingly:

- **Mock data** lives in `/data/*.json` or `/mocks/`. Realistic shapes, realistic volume (don't show 3 items when real users will see 50).
- **Hardcode where it ships faster.** No premature abstraction.
- **Look production-grade.** Polish > completeness. A beautiful 3-screen flow beats a janky 10-screen flow.
- **Loading/empty states still ship** even in prototypes. They're how I evaluate the design.
- **Don't build auth, persistence, or backends** unless I ask.

---

## Don't

- Don't add dependencies without asking which one and why.
- Don't refactor unrelated code while making a change.
- Don't write tests unless I ask.
- Don't leave `console.log` in code you consider done.
- Don't generate README, CHANGELOG, or docs unless I ask.
- Don't add tracking, analytics, or telemetry.
- Don't add error boundaries, suspense wrappers, or providers I didn't ask for.

---

## Project-Specific Notes

[Add things future-you-in-a-new-chat needs to know: design decisions, gotchas, naming conventions, the one weird thing about the data shape, etc.]

-
-
-