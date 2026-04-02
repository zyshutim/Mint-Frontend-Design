# Mint Fronted Design

This repository packages a reusable frontend design bundle for internal product demo work.

It includes:

- `SKILL.md`: the frontend design skill
- `DESIGN.md`: the visual design contract
- `reframe-shadcn-preset/`: the React `shadcn/ui` preset
- `reframe-shadcn-vue-preset/`: the Vue `shadcn-vue` preset

## What This Is For

Use this bundle when you want to generate or refine real product interfaces with a consistent design language.

The intended workflow is:

1. use the design skill
2. follow `DESIGN.md`
3. build from the prescribed component system
4. apply the matching preset for the target stack

## Contents

### `SKILL.md`

The design skill is responsible for:

- content pruning
- hierarchy judgment
- grouping and spacing decisions
- visual emphasis decisions
- screenshot-based validation

It assumes page architecture or an existing screen is already available.

### `DESIGN.md`

The design contract defines:

- color tokens and color rules
- typography system
- density and spacing rules
- shape, border, elevation, and state
- button system rules

### Presets

Two presets are included:

- `reframe-shadcn-preset/` for React projects using `shadcn/ui`
- `reframe-shadcn-vue-preset/` for Vue projects using `shadcn-vue`

Each preset is distributed as a registry-style package with its own `README.md`, `registry.json`, and `reframe-demo.json`.

## Notes

- This repository does not include product interaction docs.
- This repository does not include business-specific components.
- This repository is intended to be versioned and updated over time rather than shared as a static zip.
