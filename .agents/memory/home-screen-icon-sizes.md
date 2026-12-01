---
name: Home-screen icon sizes
description: Accepted icon sizing approach for the A–Z Landscaping website.
---

Use a solid 180×180 RGB PNG at `/apple-touch-icon.png`, linked without a query string. Keep 192px and 512px icons in the web manifest, and keep the logo free of the phone number and email.

**Why:** The iPhone showed a generic icon while the versioned link was in place. The user pointed out the exact standard root-path link, so remove query strings and alpha-channel ambiguity from the Apple icon.

**How to apply:** When updating the site's home-screen branding, update the root Apple icon and manifest icons together, verify the unversioned root URL returns the PNG, and have the user republish before re-adding the shortcut.
