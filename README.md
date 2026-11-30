# Oceanic Custom — Orca Theme

Oceanic-inspired dark theme with cyan accents for [Orca](https://orca.dev/).
Same palette as the [Oceanic Custom](https://github.com/FacundoMalgieri/oceanic-custom) VS Code / Cursor theme and the [Warp](https://github.com/FacundoMalgieri/oceanic-warp) theme.

Includes:

- **App theme** — UI, editor and syntax colors (works for every language Orca highlights, with extra care for TypeScript/JavaScript and Java).
- **Terminal theme** — matching ANSI palette.

| | Hex |
|---|---|
| Background | `#263238` |
| Foreground | `#D5DBE5` |
| Accent (cyan) | `#5CCFE6` |

## Install

Orca → **Settings → Plugins** → search **Oceanic Custom** → Install.
Then pick it in **Settings → Appearance** (Dark theme, and optionally the terminal theme).

Or from a terminal:

```sh
orca plugin install FacundoMalgieri/oceanic-orca
```

## Develop

```sh
orca plugin validate .
orca plugin dev load .   # live-reloads on save
```

## License

MIT
