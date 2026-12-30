# Belal Nasser Saadawi — Solar Energy Portfolio

A responsive, bilingual single-page portfolio for a Renewable Energy Engineering student focused on Solar PV and power systems.

## Run locally

Open `index.html` with a modern browser while connected to the internet or serve this folder with a local static web server. The entry page loads the compressed portfolio source from `source/` and expands it in the browser. No build tools, package manager, or backend are required.

## Deploy to Vercel

Import this GitHub repository as a static site. Keep the Root Directory at the repository root and leave the Build Command and Install Command empty. Vercel serves `index.html` as the entry point.

## Source layout

- `index.html` is a small loader that retrieves and decompresses the original page.
- `source/part-*.txt` are ordered Base64 chunks of the original gzip-compressed HTML source. They are plain text files so GitHub can store them directly.
- The original page contains its CSS and JavaScript inline. Google Fonts are loaded remotely; fallback fonts are used when they are unavailable.

To reconstruct the editable original HTML with Python:

```python
from pathlib import Path
import base64, gzip
parts = sorted(Path("source").glob("part-*.txt"))
encoded = "".join(p.read_text(encoding="ascii") for p in parts)
Path("portfolio-source.html").write_bytes(gzip.decompress(base64.b64decode(encoded)))
```

## Review before public release

The portfolio includes contact details and project/experience statements supplied in the source. Confirm that the portfolio owner approves publishing them.
