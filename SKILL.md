---
name: shadcn-ui
description: Build, compose, style, and refine interfaces in projects using shadcn/ui. Use when creating or changing shadcn/ui components, forms, dashboards, navigation, dialogs, chat interfaces, or a design system based on shadcn/ui.
---

# shadcn/ui

Use the project's existing shadcn/ui components and conventions to build accessible, consistent interfaces. This skill provides design and implementation guidance only; it does not provide or invoke a CLI, scripts, or other tools.

## Understand the project first

Before editing, inspect the relevant source files and identify:

- The framework, routing conventions, and whether the file is a server or client component.
- `components.json`, when present, for the primitive base, style, aliases, icon library, and configured paths.
- The installed components, their actual exports, and local composition patterns.
- The Tailwind version and existing semantic CSS variables.
- The project's established package manager and validation practices.

Treat the checked-in project as the source of truth. Do not assume a component, prop, variant, import alias, icon package, or API exists. Read the local implementation and nearby usage before composing it. For current upstream APIs, use the project's available documentation sources; do not guess.

Do not install components, dependencies, or tooling as part of this skill. If a requested component is missing, explain that and ask before adding packages or changing project setup. When appropriate, compose the requested experience from components already present.

## Build with the component system

1. Prefer existing shadcn/ui components over custom controls or styled generic elements.
2. Compose primitives for complete experiences: use the project's navigation, cards, tables, tabs, menus, forms, and overlay components rather than recreating their behavior.
3. Use a component's existing variants and sizes before adding custom visual treatments.
4. Keep component APIs consistent with the project's primitive base. Radix, Base UI, React Aria, and UI SDK implementations can differ; follow the installed implementation rather than mixing their APIs.
5. Keep changes focused. Do not rewrite generated component source or unrelated design tokens unless the request requires it.

## Composition rules

- Keep menu, command, and select items inside their corresponding group components when those groups are part of the installed API.
- Place tab triggers inside the tabs list.
- Give dialogs, sheets, and drawers an accessible title; use a visually hidden title when the design does not call for a visible one.
- Use the full card structure available in the project, such as header, title, description, content, and footer, to preserve meaningful hierarchy.
- Provide avatar fallbacks for missing or unloaded images.
- Use the project's alert, empty-state, separator, skeleton, badge, and toast components instead of building lookalikes.
- For pending button actions, compose the installed spinner and button APIs; do not assume buttons accept an `isLoading` or `isPending` prop.
- For icon props, follow the installed component's expected type and the project's chosen icon library. Do not pass string keys or assume a default icon package.
- For custom triggers, use the trigger composition API supported by the installed base. Do not mix `asChild`, `render`, or other base-specific patterns.

## Forms and input behavior

- Use the project's field and form components to group controls, labels, descriptions, and validation messages.
- Associate each label with its control and preserve useful descriptions and error text.
- Reflect invalid and disabled states using the component's supported attributes and accessible control state.
- Use input-group components and their dedicated input/addon children when the project provides them.
- For a small mutually exclusive option set, prefer an installed toggle-group component over hand-built active-button state.
- Group related checkboxes and radio controls with the project's field-set and legend patterns when available.
- Keep keyboard behavior, focus order, and form submission semantics intact.

## Styling

- Prefer semantic theme tokens such as background, foreground, primary, muted, destructive, border, and ring over hard-coded color values.
- Use `className` primarily for layout and spacing; prefer component variants or theme tokens for component appearance.
- Use flex or grid `gap-*` utilities for spacing instead of `space-x-*` or `space-y-*`.
- Use `size-*` when width and height are equal, and `truncate` for single-line truncation.
- Use the project's class-merging helper (often `cn()`) for conditional class composition.
- Avoid ad hoc dark-mode color overrides when semantic tokens already adapt to the active theme.
- Do not add manual stacking values to dialogs, sheets, popovers, and other overlays whose components already manage layering.
- Make responsive behavior intentional and verify that layouts do not overflow at narrow widths.

## Carry the product's design direction through

- Treat shadcn/ui primitives as an interaction foundation, not a substitute for the product's visual identity. Follow the user's stated direction and the established design system.
- For refinement, preserve current behavior, copy, and identity outside the requested scope. For redesign, keep product truth and function while changing the visual treatment; ask before altering facts or making new claims.
- Give each screen hierarchy and a first view that makes its purpose clear. Use layout, color, type, and motion because they serve the task, not as defaults.
- Check the finished interface at its intended sizes for contrast, readable type, spacing, responsive behavior, keyboard focus, and meaningful loading, empty, error, and disabled states.

Source basis: summarized and adapted from [Impeccable's core principles](https://github.com/pbakaus/impeccable/blob/main/.claude/skills/impeccable/SKILL.md), [craft floor](https://github.com/pbakaus/impeccable/blob/main/.claude/skills/impeccable/reference/craft-floor.md), and [new-work guidance](https://github.com/pbakaus/impeccable/blob/main/.claude/skills/impeccable/reference/new-work.md).

## Common interface patterns

| Need | Prefer |
| --- | --- |
| Actions | Button with an existing variant and size |
| Data display | Table, Card, Badge, Avatar |
| Navigation | Sidebar, Breadcrumb, Tabs, Navigation Menu |
| Overlays | Dialog, Sheet, Drawer, Alert Dialog |
| Feedback | Alert, Progress, Skeleton, Spinner, and the project's toast system |
| Option sets | Toggle Group |
| Command palette | Command inside Dialog |
| Empty state | Empty |
| Menus | Dropdown Menu, Context Menu, or Menubar |
| Loading placeholder | Skeleton |
| Chat interface | Installed message, bubble, attachment, marker, and trace primitives |

Use only components that actually exist in the project. This table is a guide to choose patterns, not a promise that every project has every component.

## Chat and streaming interfaces

When chat primitives are installed, use them instead of custom message bubbles and scroll containers. Let the message scroller own its documented scrolling, anchoring, and streaming-follow behavior. Use attachment components for files, markers for system notes or dividers, and trace components for assistant activity when those APIs exist. Do not add a competing scroll-management hook without a clear project-specific need.

## Design systems

When adapting a `DESIGN.md` or brand specification:

1. Read the complete brief, including constraints, accessibility requirements, and known gaps.
2. Map its color, type, radius, shadow, and control-size decisions to the project's existing theme tokens.
3. Update the existing global theme file rather than creating a parallel token source.
4. Keep component variants, controls, and showcase examples consistent with the token system.
5. Check contrast, focus, disabled, invalid, loading, empty, and responsive states.
6. Preserve explicit brand direction; do not replace it with generic component-library defaults.

## Accessibility and verification

- Preserve semantic HTML and accessible names.
- Ensure all interactive controls work with a keyboard and show visible focus.
- Keep dialog titles, form labels, descriptions, and validation states available to assistive technology.
- Respect reduced-motion preferences and avoid motion that obscures state changes.
- Before finishing, inspect the changed components for correct imports and composition, then use the project's existing checks. Report anything you could not verify.
