# cardea-public-assets

Public static assets for the Cardea cardiology fellowship platform — currently
home to the brand-mark logo referenced by the Cloudflare Access login page on
the `bamc-fellows` tenant.

## brand-mark.svg

128×128 SVG of the EKG-trace-through-rounded-square brand mark. Stroke is the
Cardea accent red (`#FF3355`), fill is a dark indigo gradient. Renders cleanly
at any size CF Access scales it to.

Referenced by `login_design.logo_path` via the Cloudflare API:

```
https://raw.githubusercontent.com/Heartdok/cardea-public-assets/main/brand-mark.svg
```

This repo is **public** so Cloudflare's edge can fetch the SVG without
authentication. No source code lives here.
