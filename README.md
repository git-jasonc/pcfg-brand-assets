# pcfg-brand-assets

Public PCFG (Peter Cunningham Family Group) brand assets — primarily logos, in PNG format with transparent backgrounds.

This repo exists so the PCFG branding skills (in the private `claude-brain` repo) can fetch logos at runtime over plain HTTPS without authentication. Centralising assets here means a logo update in one place propagates everywhere.

## Fetching a logo

```
https://raw.githubusercontent.com/git-jasonc/pcfg-brand-assets/main/logos/<filename>
```

Example:
```
https://raw.githubusercontent.com/git-jasonc/pcfg-brand-assets/main/logos/pcfg-horizontal-dark.png
```

## Logo catalogue

All filenames are kebab-case PNG with transparent backgrounds.

### Variant types

| Variant | What it is |
|---|---|
| `primary` | Square-ish lockup: icon + small "PCFG" wordmark and tagline below |
| `horizontal` | Wide lockup: icon + "PCFG" wordmark + tagline beside (default for letterhead) |
| `stacked` | Vertical lockup: icon above the wordmark |
| `submark` | Icon only |
| `no-icon` | Wordmark only (no icon) — primary layout |
| `horizontal-no-icon` | Wordmark only — wide layout |

### Colour treatments

| Suffix | Wordmark colour | Icon | Use on |
|---|---|---|---|
| `dark` | Deep Teal `#133F3B` | Full-colour | **Light backgrounds (default)** |
| `full-colour` | Eggshell `#F7F9EE` | Full-colour | Dark backgrounds |
| `light` | Eggshell `#F7F9EE` | Darker variant | Dark backgrounds (refined) |
| `white` | All white | All white | Dark backgrounds, single-colour |
| `black` | All black | All black single-ink | B&W prints |

### Complete file list

**Primary** (icon + wordmark + tagline, square-ish):
- `pcfg-primary-dark.png`
- `pcfg-primary-full-colour.png`
- `pcfg-primary-white.png`
- `pcfg-primary-black.png`

**Horizontal** (icon + wordmark + tagline, wide):
- `pcfg-horizontal-dark.png` ← **letterhead default**
- `pcfg-horizontal-full-colour.png`
- `pcfg-horizontal-light.png`
- `pcfg-horizontal-white.png`
- `pcfg-horizontal-black.png`

**Stacked** (icon above wordmark):
- `pcfg-stacked-dark.png`
- `pcfg-stacked-full-colour.png`
- `pcfg-stacked-light.png`
- `pcfg-stacked-black.png`

**Submark** (icon only):
- `pcfg-submark-dark.png`
- `pcfg-submark-white.png`
- `pcfg-submark-black.png`

**No-icon** (wordmark only, primary layout):
- `pcfg-no-icon-dark.png`
- `pcfg-no-icon-full-colour.png`
- `pcfg-no-icon-white.png`

**Horizontal no-icon** (wordmark only, wide layout):
- `pcfg-horizontal-no-icon-dark.png`
- `pcfg-horizontal-no-icon-full-colour.png`
- `pcfg-horizontal-no-icon-light.png`
- `pcfg-horizontal-no-icon-black.png`

## Rules of use

- Never recolour, stretch, rotate, crop, or apply effects (shadows, glows, outlines)
- Maintain clear space equal to the inside height of the "P" in the wordmark
- Honour minimum sizes — see the PCFG Branding Guidelines (kept privately)

## License

These assets belong to Peter Cunningham Family Group. They are made publicly accessible so that automated tooling can fetch them without authentication, but they remain subject to PCFG's brand usage policy — not for redistribution outside PCFG-related use.

## Updating

To add a new logo or replace an existing one:

1. Drop the file in `logos/` (kebab-case, PNG, transparent background)
2. Update this README's catalogue
3. Commit + push
4. On each device that runs the PCFG skills, clear the cache:
   ```
   python ~/.claude/skills/pcfg-brand-core/scripts/logo_fetcher.py clear
   ```
   Next fetch picks up the new version.
