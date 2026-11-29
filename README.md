# VaultAuth SSO — Demo Day Deck

A 13-slide presentation covering the VaultAuth SSO landing site: the problem, the identity model, the interactive product demo, the four-layer architecture, the truth pass on claims, the developer surface, and the roadmap.

**Live:** https://abhardwaj28.github.io/vaultauth-demo-day/

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Root entry point; redirects to the deck on GitHub Pages. |
| `demo-day.html` | The presentation. Self-contained, browser-based, works offline. |
| `demo-day.pdf` | The same 13 slides exported for proofreading and handout printing (16:9 pages). |

GitHub Pages is configured in repository settings to deploy from the `main` branch, at the root directory.

## Presenting

Open `demo-day.html` in a browser, preferably in fullscreen.

| Key | Action |
| --- | --- |
| `→`, `Space`, `PageDown` | Next slide |
| `←`, `PageUp` | Previous slide |
| `Home` / `End` | First / last slide |
| `O` | Slide overview grid (click a tile to jump) |
| `F` | Toggle fullscreen |
| `Esc` | Close overview |

Touch swipe left/right also works. The on-screen controls at the bottom provide the same actions.

## Design notes

- Uses the landing site's tokens: Obsidian Canvas `#080C14`, Surface Slate `#0E1420`, Border Steel `#1E2838`, Signal Amber `#F6821F`, Verified Emerald `#10B981`.
- Plus Jakarta Sans and JetBrains Mono are embedded in the HTML, so layout does not depend on network access.
- All graphics are CSS/SVG drawn in code — no image assets.
- Each slide has an auto-fit pass that scales its content to the frame, so text cannot overflow into the footer at different window sizes or with fallback fonts.

## Regenerating the PDF

After editing `demo-day.html`, re-export from macOS with Chrome:

```bash
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --disable-gpu --no-pdf-header-footer \
  --virtual-time-budget=3000 \
  --print-to-pdf="$PWD/demo-day.pdf" "file://$PWD/demo-day.html"
```

The PDF should contain exactly 13 pages. Check it before sharing.
