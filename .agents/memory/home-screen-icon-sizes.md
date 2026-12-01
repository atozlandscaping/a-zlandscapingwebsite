---
name: Home-screen icon sizes
description: Accepted icon sizing approach for the A–Z Landscaping website.
---

Use a solid 180×180 RGB PNG at `/apple-touch-icon.png`, linked with a cache-busting query value. Keep 192px and 512px icons in the web manifest, and keep the logo free of the phone number and email.

**Why:** The iPhone showed a generic icon despite the root-path link; use the user's suggested query-string version to force a fresh icon request while keeping the standard root file.

**How to apply:** When updating the site's home-screen branding, update the root Apple icon and manifest icons together, bump the query string, verify the PNG loads, and have the user republish before re-adding the shortcut.
