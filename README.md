# Print in Switzerland

A skill for coding assistants such as Claude Code and Codex: it gets a real price and date for 3D printing a model at [prototipo.ch](https://prototipo.ch), a print shop in Zürich that sends within Switzerland.

It fills a cart and names the price. It never orders and never pays: you do that on prototipo.ch.

## Install

```bash
npx skills add prototipo-ch/print-in-switzerland
```

Or copy the folder `print-in-switzerland/` to where your assistant looks for skills.

## Use

In a folder with your model, ask:

> What does it cost to print corner.stl, five pieces in PETG?

Your model is sent to prototipo.ch to work out the price. What happens to it: <https://prototipo.ch/privacy>.

A real answer from 30 December 2026, for a 40 × 40 × 20 mm corner:

| Line | CHF |
| --- | ---: |
| Printing: plastic and time | 3.40 |
| Quantity discount | −0.15 |
| Setup and finishing | 3.10 |
| By letter with tracking | 4.20 |
| **Total** | **10.55** |

With it come the day it would be sent and a link to look at the part in 3D, order and pay. Prices can change: the shop's answer is what counts.

Files: STL, 3MF, STEP, OBJ or PLY, up to 250 mm on each side. Printed in PLA or PETG.

## Without a skill

- Connector (MCP): `https://prototipo.ch/mcp`, no sign-in
- Web API: <https://prototipo.ch/developers>
