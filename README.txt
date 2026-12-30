STILL & EMBER / STATIC FRONTEND PREVIEW

HOST: Upload all contents of this folder to a static host with index.html at the root. No Next.js, React, npm, database, environment variables or build step required. For a local preview in Cursor on Windows, run py -m http.server 8000 (or python -m http.server 8000), then open http://localhost:8000/. On Mac/Linux use python3 -m http.server 8000. Do not open via file:// because fetch and storage can fail.

SOURCE: This package uses the complete v3.4 HTML visual reference preserved inside the v4.1 repository, not an exact static export of the newer React port. This retains richer original graphics and interactions. CSS and JS were extracted, deduplicated by content and loaded in original order. A preview notice and sample-checkout autofill were added.

EDIT: index.html is the homepage. css/index-1.css and js/index-1.js contain original styles and interactions. source-map.json lists each page's extracted files. Some pages share scripts/styles intentionally. shared.js holds sample catalog, inventory and order logic; tokens.css contains brand tokens; visual/integrated-viewer.js controls 3D previews. Keep assets/ and visual/ intact.

DEMO ONLY: All prices, orders, inventory, payments, tracking and contact forms are illustrative. Use invented data only. No payments or support requests are sent. Browser storage is local to the browser/origin, not shared with your team. Audio may restart/stop across HTML pages; persistent React layout is not included. Public preview excludes admin and asset studio; the separate local tools add-on restores them for local use only. This is not a secure store or production release.
