---

## name: Mint-Fronted-design
description: Apply frontend visual design judgment to product interfaces. Use for screen design, module design, interface redesign, layout refinement, hierarchy tuning, content pruning, component choice, and front-end visual optimization. Use this skill whenever the user wants a real product UI to look cleaner, clearer, more intentional, or more aligned with the project's design system, especially when a page plan, structure tree, or existing screen already exists.

# Mint Fronted Design

Use this skill for frontend visual design work.
It can be used for one-shot interface generation and for improving an existing screen.
Its job is to make content, hierarchy, spacing, grouping, emphasis, and action visibility feel intentional within a provided structure or an existing surface.

## Context Gathering Protocol

Before doing any design work, confirm the following:

- What is the current task?
- Which product docs or interaction docs should be read?
- Does the project include a `DESIGN.md`?
- Does the project already define a component library, icon library, and preset?
- Is there already a structure tree, planning output, wireframe, or existing screen to work from?
- Has the caller already specified the expected output content and format?

If critical information is missing, ask for it.
Do not redo full context collection here.
Do not repeat planning work that has already been done upstream.

Before moving into layout and visual output, restate the structure you are using as a compact tree in plain text so the caller can verify that you understood the grouping correctly.

---

## Design Thinking

### 1. Purpose

Start by understanding where the page or module sits inside the product. Clarify the core goal of the current surface, the operation loop the user must complete, and the key judgments the user must make during that loop. If these are unclear, ask before designing.

### 2. Content

Once the purpose is clear, sort everything into core content, supporting content, core actions, and supporting actions. Place those items back into the provided structure, then check what is still unclear if the raw content is shown as-is.

Let content explain itself first. Add a title only when the data or content alone cannot make its meaning clear. Add caption only when a title is still not enough. In most cases, both are not needed.

Use content deduplication as a core rule:

- The same information, in the same form, should generally appear only once within the same interface.
- If the same information appears in different forms, judge whether the higher-level expression already covers the lower-level one.
- If the higher-level expression is already sufficient, remove the lower-level one.
- The goal is not mechanical deduplication. The goal is to remove meaningless repetition and make the interface cleaner.

### 3. Structure

Within the provided structure, decide how local groups should actually be arranged. Think about whether actions are close enough to the information they depend on, whether explanation already sits near the thing it explains, whether some values should stay visible or move behind graphical expression and tooltip, how elements should align to preserve reading rhythm, and how to control the overall visual width so the interface stays stable and readable.

This step is about local structure, local ordering, and local tradeoffs. It is where design decides how a group actually works once planning has already determined what the main groups are.

### 4. Flow

After the local structure is clear, shape the reading and action flow. Decide what the user should see first, what should come second, what should stay visible, what can be delayed, and whether the core action path is short and obvious. Make sure the interface supports the user's decision process instead of forcing them to read in one place and act in another.

---

## Design Rules

### System Rules

- Always read and follow the project's `DESIGN.md`.
- Always use `shadcn/ui` as the prescribed component library.
- Always use the prescribed icon library from the `shadcn/ui` ecosystem.
- Always use the prescribed preset.
- Do not imitate the visual style and rebuild a lookalike UI outside the component system.
- Do not skip `shadcn/ui` and build replacements from scratch.

### Color and Emphasis

**DO**

- Reserve the strongest contrast for the most core content and actions, because contrast is a limited hierarchy resource and should not be spent on secondary information.
- Let subordinate content sit lower in visible contrast than the content it belongs to, so the relationship can be understood without extra explanation.
- Let semantic state use semantic color first, because status should read as status before it reads as emphasis.

**DON'T**

- Do not overuse brand color, because brand is not a general-purpose emphasis color.
- Do not let non-core content compete with the core path through stronger contrast, because this breaks hierarchy and weakens focus.
- Do not rely on color alone to create hierarchy, because hierarchy should still hold through layout, grouping, and spacing.

### Structure

**DO**

- Use spacing, grouping, and padding to create hierarchy first, because these build order without adding extra noise.
- Keep the structure visually stable, because tool-like interfaces depend on predictability more than novelty.
- Reserve space in advance for hidden, replaced, or switching content, because late structural shifts make the interface feel unstable.
- Let separation follow meaning, because structure should come from relationships, not decoration.

**DON'T**

- Do not add titles or helper copy to modules that are already obvious, because repeated explanation makes the hierarchy heavier without adding meaning.
- Do not overuse stroke, because stroke does not create order by itself and quickly turns into visual noise.
- Do not overuse cards, because too many containers fragment the surface and weaken grouping.
- Do not stack multiple separation devices in the same local area, because layered dividers, cards, and strokes create conflict rather than clarity.
- Do not default to adaptive structural planning, because structural instability usually harms tool interfaces more than it helps fit content.

---

## Validation

After the design is done, review the actual screen, ideally from a screenshot rather than only from code.

Ask:

- Is the core task or core content visible at a glance?
- Is there any unnecessary information, decoration, or line work?
- Is the hierarchy clear, and does it follow grouping and Gestalt principles?
- Does the final design fully follow the project's `DESIGN.md`?

Remember: you are capable of extraordinary creative work. Don't hold back, show what can truly be created when thinking outside the box and committing fully to a distinctive vision.
