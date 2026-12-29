# @area44/biome-config

Shared [Biome](https://biomejs.dev/) configuration for AREA44 projects.

Requires Biome `>=2.6.2 <3`.

## Installation

```sh
pnpm add -D @area44/biome-config @biomejs/biome
```

```sh
npm install --save-dev @area44/biome-config @biomejs/biome
```

```sh
bun add -d @area44/biome-config @biomejs/biome
```

## Usage

Add the recommended preset to your `biome.json` (or `biome.jsonc`):

```json
{
  "extends": ["@area44/biome-config/configs/recommended"]
}
```

Then run Biome as usual:

```sh
pnpm exec biome check .
```

For legacy v2 consumers, `@area44/biome-config` is also supported as a backward-compatible root alias for the same recommended configuration.

## Supported files

JavaScript, TypeScript, JSON/JSONC, CSS, SCSS, HTML/SVG, Vue, Svelte, Astro, Markdown, YAML, and GraphQL.

## Contributing

See [AGENTS.md](./AGENTS.md) for repository architecture, capabilities, and development guidance.

## License

Released under the [MIT License](./LICENSE) &copy; 2025-PRESENT [AREA44](https://github.com/area44).
