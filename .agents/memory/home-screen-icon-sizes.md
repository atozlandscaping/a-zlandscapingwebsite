---
name: Home-screen icon sizes
description: Accepted icon sizing approach for the A–Z Landscaping website.
---

Use a solid 180×180 RGB PNG at `/apple-touch-icon.png`, linked with a cache-busting query value. Keep 192px and 512px icons in the web manifest, and keep the logo free of the phone number and email.

**Why:** The iPhone showed a generic icon despite the root-path link; the user was checking the Landscaping Pro Suite link while editing this Replit project. Keep the root icon compatible and verify the exact address the user is testing.

**How to apply:** When troubleshooting the site's home-screen branding, confirm the exact public URL the user has saved before changing code. For this Replit site, update the root Apple icon and manifest icons together, bump the query string, and verify the icon at the target URL.
