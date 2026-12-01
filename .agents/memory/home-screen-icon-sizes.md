---
name: Home-screen icon sizes
description: Accepted icon sizing approach for the A–Z Landscaping website.
---

Use a conventional 180px Apple touch icon at the site root, plus 192px and 512px icons in the web manifest. Keep the logo free of the phone number and email.

**Why:** The user reported a generic letter icon, and the published site returned 404 for `/apple-touch-icon.png`; the prior icon existed only under `/assets/`.

**How to apply:** When updating the site's home-screen branding, keep the root Apple icon and manifest icons synchronized, change the link URL when replacing artwork to avoid stale caches, and ask the user to republish before re-adding the shortcut.
