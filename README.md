<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/banner.svg?title=litho-vscode&amp;tagline=VS%20Code%20extension%20for%20Litho&amp;kicker=EXTENSION&amp;theme=dark">
    <source media="(prefers-color-scheme: light)" srcset="https://lithomd.tech/api/svg/banner.svg?title=litho-vscode&amp;tagline=VS%20Code%20extension%20for%20Litho&amp;kicker=EXTENSION">
    <img src="https://lithomd.tech/api/svg/banner.svg?title=litho-vscode&amp;tagline=VS%20Code%20extension%20for%20Litho&amp;kicker=EXTENSION" alt="litho-vscode — VS Code extension for Litho">
  </picture>
</p>

<p align="center">
  <a href="https://lithomd.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/button.svg?label=Website&amp;num=01&amp;theme=dark"><img src="https://lithomd.tech/api/svg/button.svg?label=Website&amp;num=01" alt="Litho Website"></picture></a>
  <a href="https://docs.lithomd.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/button.svg?label=Docs&amp;num=02&amp;theme=dark"><img src="https://lithomd.tech/api/svg/button.svg?label=Docs&amp;num=02" alt="Litho Docs"></picture></a>
  <a href="https://editor.lithomd.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/button.svg?label=Editor&amp;num=03&amp;theme=dark"><img src="https://lithomd.tech/api/svg/button.svg?label=Editor&amp;num=03" alt="Litho Editor"></picture></a>
  <a href="https://download.lithomd.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/button.svg?label=Download&amp;num=04&amp;theme=dark"><img src="https://lithomd.tech/api/svg/button.svg?label=Download&amp;num=04" alt="Litho Download"></picture></a>
  <a href="https://marketplace.lithomd.tech"><picture><source media="(prefers-color-scheme: dark)" srcset="https://lithomd.tech/api/svg/button.svg?label=Marketplace&amp;num=05&amp;theme=dark"><img src="https://lithomd.tech/api/svg/button.svg?label=Marketplace&amp;num=05" alt="Litho Marketplace"></picture></a>
</p>

`litho-vscode` is the VS Code extension for Litho. It brings the three-tier Markdown dialect into the editor with syntax highlighting, authoring snippets, and template-aware assistance driven by each template's manifest and schema.

## Features

- Syntax highlighting for CommonMark, Litho technical extensions, YAML frontmatter, and template-defined shortcodes.
- Authoring snippets for headings, math, tables, figures, callouts, references, and page breaks.
- Template-scoped IntelliSense for frontmatter fields and shortcode arguments.
- Diagnostics from the same schema validation used by the Litho CLI and editor.
- Commands for validating a document, generating LaTeX, building a PDF, and recovering Markdown source from Litho PDFs.

## Language support

The extension follows the formal Litho dialect in [`litho`](https://github.com/Litho-MD/litho):

- **Tier 1** — CommonMark-style headings, lists, prose, code fences, and inline formatting.
- **Tier 2** — math blocks, Mermaid fences, tables, references, and built-in shortcodes.
- **Tier 3** — frontmatter fields and shortcodes declared by a template's `schema.json`.

Templates are discovered from the public [`litho-registry`](https://github.com/Litho-MD/litho-registry).

## Related repositories

- [`litho`](https://github.com/Litho-MD/litho) — Python library, CLI, and MCP server
- [`litho-api`](https://github.com/Litho-MD/litho-api) — hosted FastAPI conversion service
- [`litho-web`](https://github.com/Litho-MD/litho-web) — docs, editor, downloads, and marketplace
- [`litho-registry`](https://github.com/Litho-MD/litho-registry) — public JSON template registry
