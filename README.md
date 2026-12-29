# .SH Studio — Offline Shell Script Viewer & Modifier

A lightweight, open-source, **100% offline** single-file HTML tool to inspect, edit, preview, and safely export Bash (`.sh`) scripts—including embedded SVGs, Base64 PNG/JPG/WebP images, Markdown/HTML templates, and shell variables.

🔗 **Live Demo:** https://shaiksalmankhan.github.io/sh-studio/

## Features

- **100% Offline & Private:** Runs completely inside your browser with zero external dependencies, no servers, and no file uploads.
- **Smart `.sh` Parser:** Detects common heredoc file blocks (`cat > file <<'EOF'`, `cat <<'EOF' > file`, `tee`) plus Base64-encoded binary assets (`base64 -d/-D/--decode` heredocs and single-line `echo`/`printf | base64 -d`).
- **Images & SVG Editor:** Preview SVGs and embedded binary images with zoom (`Fit`–`200%`), backdrop toggles (**Checker**, **Dark**, **Light**), dimensions, and size info. Edit SVG code live, recolor hex values with the extracted color palette, or swap in a replacement image (auto Base64-encoded).
- **Starter Templates & Live Docs:** Add files from a built-in template library (Hero Banner SVG, Project Card SVG, Badge Strip SVG, `README.md`, `index.html`, MIT `LICENSE`, `.gitignore`, GitHub Pages workflow YAML, and Git push snippet). Preview Markdown and HTML files in a sandboxed iframe with embedded `./assets/...` references automatically resolved.
- **Variables, Find/Replace & Diff:** Edit top-level `NAME="value"` Bash variables, edit individual shell blocks or the raw `.sh` script, run global Find & Replace, undo/redo edits, and inspect line-by-line diffs against the original script.
- **Safe `.sh` Export:** Enforces Unix LF (`\n`) line endings, prevents heredoc delimiter collisions (auto-upgrading `EOF` to `EOF_1`, etc.), optionally inserts `#!/usr/bin/env bash`, section headers, automatic `mkdir -p` commands, and cross-platform macOS + Linux `base64` decoding, with checks for missing local asset references.

## How to Use

### Online (GitHub Pages)
Visit https://shaiksalmankhan.github.io/sh-studio/, drop your `.sh` file (or click **Load Demo**), make edits, and export your updated `.sh` file.

### Completely Offline
1. Download `index.html` from this repository.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. No internet connection or installation required.

## Running Exported `.sh` Scripts

```bash
chmod +x "your-updated-script.sh" && bash "your-updated-script.sh"
```

## License

This project is open source and available under the [MIT License](LICENSE).
