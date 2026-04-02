# Reframe shadcn-vue Preset

This is a dark-first `shadcn-vue` preset for demo work.

Intent:

- Make stock `shadcn-vue` components feel visually closer to the Reframe system.
- Do this without rewriting component source files.
- Optimize for demo speed, not 1:1 design reconstruction.

What this preset does:

- installs a Reframe-oriented semantic theme for `shadcn-vue`
- sets a Reframe-friendly font stack
- shifts default surfaces, borders, and accents toward the Reframe token system
- adds a few extra semantic CSS variables and utility classes for composition
- nudges common built-in components like button, input, menu surfaces, tabs, badge, alert, and popover toward the Reframe mood through CSS

What this preset does not do:

- it does not rebuild shadcn-vue components
- it does not recreate business-layer components
- it does not guarantee exact design parity

Files:

- `registry.json`: the flat registry index
- `reframe-demo.json`: the actual `registry:style` preset item

## How To Use

You do not need to manually modify component source to use this preset.

The normal flow is:

1. Put this folder on any static URL.
2. In your Vue project, configure a registry alias in `components.json`:

```json
{
  "registries": {
    "@reframe": "https://your-domain.example/{name}.json"
  }
}
```

3. Add the preset:

```bash
pnpm dlx shadcn-vue@latest add @reframe/reframe-demo
```

If you prefer, you can also add the item directly by URL:

```bash
pnpm dlx shadcn-vue@latest add https://your-domain.example/reframe-demo.json
```

Official references:

- [Vite Installation](https://www.shadcn-vue.com/docs/installation/vite)
- [Registry Getting Started](https://www.shadcn-vue.com/docs/registry/getting-started)
- [Registry Examples](https://www.shadcn-vue.com/docs/registry/examples)
- [MCP](https://www.shadcn-vue.com/docs/mcp)

## Practical Notes

- For the most authentic result, use dark mode in your demo.
- The font stack prefers `Alibaba PuHuiTi 3.0`, but includes fallbacks for environments where that font is not installed.
- If you later want stronger fidelity, the next step is not "more theme variables". It is selectively overriding a handful of primitives. For demo work, this preset should be enough.
