# pcfg-brand-assets

Public PCFG (Peter Cunningham Family Group) brand assets: the logo suite in
runtime PNG form plus the vector and print sources.

This repo exists so the PCFG branding skills (in the private `claude-brain`
repo) can fetch logos at runtime over plain HTTPS without authentication.
Centralising assets here means a logo update in one place propagates
everywhere.

## Layout

| Folder | Contents | Use |
|---|---|---|
| `logos/` | 35 PNGs, transparent background | **Runtime.** Fetched by `pcfgv2_core.get_logo()`. Do not rename or remove anything here |
| `master/svg/` | 35 SVGs | Web and any use needing a scalable mark |
| `master/eps/` | 35 CMYK EPS | Send to printers |
| `master/pdf/` | 35 CMYK PDF | Send to printers and designers |

Every variant exists in all four formats under the same base name, so
`pcfg-horizontal-dark` is available as `.png`, `.svg`, `.eps` and `.pdf`.

`logos/` is load-bearing. The branding skills fetch by exact filename, so a
rename there breaks document generation everywhere.

## Fetching a logo

```
https://raw.githubusercontent.com/git-jasonc/pcfg-brand-assets/main/logos/<filename>
```

Example:

```
https://raw.githubusercontent.com/git-jasonc/pcfg-brand-assets/main/logos/pcfg-horizontal-dark.png
```

## Catalogue

Seven families, five treatments each, 35 variants in total.

### Families

| Family | Aspect (w/h) | What it is |
|---|---|---|
| `primary` | 3.08 to 3.24 | Icon, wordmark and full name, wide |
| `horizontal` | 3.37 to 5.52 | Icon, wordmark and full name. **Letterhead default** |
| `stacked` | 0.98 | Icon above the wordmark, square |
| `submark` | 1.29 | Icon only |
| `no-icon` | 3.22 | Wordmark only |
| `horizontal-no-icon` | 2.85 to 3.71 | Wordmark only, wide |
| `stacked-no-icon` | 1.65 | Wordmark only, stacked over two lines |

Aspect ratios differ between treatments of the same family. Size by height
only and derive width from the file's real aspect ratio. Never set both
dimensions independently.

### Treatments

| Suffix | Wordmark | Icon | Use on |
|---|---|---|---|
| `dark` | Deep Teal `#133F3B` | Full colour | **Light backgrounds (default)** |
| `full-colour` | Cream `#FCF8EA` | Full colour | Dark backgrounds |
| `light` | Cream | Darker variant | Dark backgrounds (refined) |
| `white` | All white | All white | Dark backgrounds, single colour |
| `black` | Off-black `#231F20` | Single ink | Black and white print |

### File names

`pcfg-<family>-<treatment>.<ext>`, kebab-case throughout, for each of the
seven families above crossed with the five treatments.

## Rules of use

- Size by height only; derive width from the file's real aspect ratio
- Never recolour, stretch, rotate, crop, or apply effects
- Maintain clear space equal to the inside height of the "P" in the wordmark
- Prefer the full lockup over the submark
- Minimum heights: primary 6.6 mm, horizontal 11.4 mm, stacked 26 mm,
  submark 12.3 mm
- The colours inside the artwork (`#388480`, `#FCF8EA`, `#231F20`) exist only
  in the logos. Never use them for typesetting, fills or charts

## Licence

These assets belong to Peter Cunningham Family Group. They are made publicly
accessible so that automated tooling can fetch them without authentication,
but they remain subject to PCFG's brand usage policy: not for redistribution
outside PCFG-related use.

## Updating

To add or replace a logo:

1. Drop the file in the right folder, kebab-case, matching the naming above.
   A PNG replacement goes in `logos/`; sources go in the matching `master/`
   subfolder
2. Update this README's catalogue
3. If the variant is new, add it to `LOGO_ASPECTS` in
   `skills/pcfg-brand-core-v2/scripts/pcfgv2_core.py` in the `claude-brain`
   repo, or `get_logo()` will reject the name
4. Commit and push
5. On each device that runs the PCFG skills, clear the cache so the next
   fetch picks up the new version:

   ```
   python ~/.claude/skills/pcfg-brand-core-v2/scripts/pcfgv2_core.py prefetch
   ```
