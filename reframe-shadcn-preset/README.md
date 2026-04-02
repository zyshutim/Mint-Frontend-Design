# Reframe shadcn Preset

This is a dark-first `shadcn` preset for demo work.

Intent:

- Make stock `shadcn/ui` components feel visually closer to Reframe.
- Do this without rewriting the component source.
- Optimize for demo speed, not 1:1 Figma reconstruction.

What this preset does:

- installs a Reframe-oriented semantic theme
- sets a Reframe-friendly font stack
- shifts default surfaces, borders, and accents toward the Reframe system
- adds a few extra semantic CSS variables and utility classes for composition
- nudges common built-in components like button, input, menu surfaces, tabs, badge, alert, and popover toward the Reframe mood through CSS

What this preset does not do:

- it does not rebuild shadcn components
- it does not recreate business-layer components
- it does not guarantee exact Figma parity

Files:

- `registry.json`: the flat registry index
- `reframe-demo.json`: the actual `registry:style` preset item

## How To Use

You do not need to manually modify shadcn components to use this preset.

The normal flow is:

1. Put this folder on any static URL.
2. Initialize a new app with:

```bash
pnpm dlx shadcn@latest init --preset https://your-domain.example/reframe-demo.json
```

Or apply it to an existing shadcn project with:

```bash
pnpm dlx shadcn@latest add https://your-domain.example/reframe-demo.json
```

Official references:

- [CLI](https://ui.shadcn.com/docs/cli)
- [Theming](https://ui.shadcn.com/docs/theming)
- [Registry Getting Started](https://ui.shadcn.com/docs/registry/getting-started)
- [Registry Examples](https://ui.shadcn.com/docs/registry/examples)

## Practical Notes

- For the most authentic result, use dark mode in your demo.
- The font stack prefers `Alibaba PuHuiTi 3.0`, but includes fallbacks for environments where that font is not installed.
- If you later want stronger fidelity, the next step is not "more theme variables". It is selectively overriding a handful of primitives. For demo work, this preset should be enough.
