# Card screenshots

Captured 8 Dec 2026 (Kyiv time) from the live CIM host with a headless Chromium
session (1440×900). GraphDB repository cards are text-only (no workbench
screenshots). These files are the starting pages of the application tools.

| File | Source | Notes |
| --- | --- | --- |
| `cimon-chat.png` | https://cim.ontotext.com/chat/ | CIMON / Talk2PowerSystem starting page |
| `cim-validate.png` | https://cim.ontotext.com/validate/ | Validation dashboard starting page |
| `cim-modelops.png` | https://cim.ontotext.com/modelops/ | ModelOps starting page (switch list) |

To recapture, prefer a real browser wait (Playwright / Puppeteer) so each SPA
finishes booting:

```bash
# Example
google-chrome --headless=new --window-size=1440,900 \
  --screenshot=cimon-chat.png \
  "https://cim.ontotext.com/chat/"
```
