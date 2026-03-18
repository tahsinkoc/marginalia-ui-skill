# Marginalia Codex Skill

Marginalia Codex Skill teaches Codex how to build with the Marginalia design system instead of drifting into generic AI-generated UI patterns.

It is designed for React and Next.js work that should feel warm, academic, editorial, and restrained. The skill keeps Codex focused on `marginalia-ui`, Marginalia theme tokens, and the existing component system so pages stay visually coherent as they grow.

## What This Skill Does

- Guides Codex toward `marginalia-ui` before custom UI
- Teaches the full component surface and usage patterns
- Explains theme tokens, density controls, dark mode, and warm presets
- Helps Codex compose full pages from Marginalia primitives
- Reduces drift into unrelated UI libraries or generic SaaS styling

This is especially useful for:

- editorial websites
- blogs and essay-driven products
- documentation portals
- academic or research-adjacent interfaces
- content-heavy products that should feel authored instead of templated

## Why This Exists

AI coding tools can build interfaces quickly, but they often default to the same visual language:

- cold neutral palettes
- interchangeable SaaS cards
- generic dashboards
- inconsistent component choices across pages

Marginalia is meant to push in a different direction. The UI library already gives the system a warm, paper-like, editorial visual language. This skill gives Codex the procedural knowledge needed to actually use that library well.

That means even smaller models or lighter agents can still produce UI with:

- stronger consistency
- better taste boundaries
- warmer themes
- more original page composition
- a higher quality floor

## Requirements

Install the UI library first:

```bash
npm install marginalia-ui
```

Package:

- [marginalia-ui on npm](https://www.npmjs.com/package/marginalia-ui)

Main project:

- [Marginalia UI on GitHub](https://github.com/tahsinkoc/marginalia-ui)

## Install the Skill

This skill is best distributed as a GitHub repo, not as an npm package.

Place the `marginalia-ui` skill folder inside your local Codex skills directory:

```txt
~/.codex/skills/marginalia-ui
```

Recommended repo structure:

```txt
repo-root/
  README.md
  skills/
    marginalia-ui/
      SKILL.md
      agents/
        openai.yaml
      references/
        component-index.md
        foundations-forms.md
        overlays-navigation.md
        data-editorial.md
        theme-system.md
        page-recipes.md
```

If you keep this repo in a different location, point Codex to the skill path explicitly in your prompt.

## How to Use It With Codex

After installing the skill, tell Codex to use it and keep the work inside the Marginalia system.

Example prompt:

```txt
Use $marginalia-ui at ./skills/marginalia-ui to build a warm editorial landing page with marginalia-ui.
Prefer existing Marginalia components and theme tokens over custom styling or another UI kit.
```

Another example:

```txt
Use $marginalia-ui at ~/.codex/skills/marginalia-ui to build a documentation page in Next.js.
Use marginalia-ui components, keep the layout warm and academic, and avoid introducing another UI library.
```

## What Codex Learns From the Skill

The skill includes structured references for:

- complete component inventory and export map
- forms and foundations
- overlays and navigation patterns
- data-heavy and editorial surfaces
- theme tokens, light and dark mode, and density tuning
- page recipes for building full websites with the kit

It also teaches practical decision rules such as:

- prefer Marginalia primitives over custom component styling
- use token overrides instead of raw hex colors
- keep surfaces calm, warm, and editorial
- compose pages from the existing system before inventing new patterns

## Best Use Cases

This skill is a strong fit when you want Codex to help build:

- personal websites with a writing-first tone
- blogs and journals
- premium documentation sites
- academic landing pages
- essay and newsletter products
- calm product marketing pages

## Philosophy

Marginalia is not trying to help AI generate more websites that all look the same.

It is trying to make AI-assisted web building more authored.

The combination of:

- a warm React and Next.js UI library
- a token-based theme system
- built-in dark mode and density controls
- and a dedicated Codex skill

helps agents produce interfaces that feel more intentional, more literary, and less disposable.

## License

MIT
