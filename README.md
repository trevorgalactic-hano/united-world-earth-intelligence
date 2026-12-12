# United World Earth — Intelligence Desk Site

The standalone members' intelligence site for **intelligence.unitedworldearth.com**,
a sibling of the main United World Earth site (the fleet pattern: one GitHub
Pages custom domain per repo). Trevor's order, Dec 11, 2026: a door "for those
who get past sign in barrier."

**Its home page IS the desk:** the sign-in gate (Supabase Auth on the same
project as the main site, `ybfqhbbpntfsvzkixrmd` — email + password), then the
member's intelligence desk: the newest gated stories from the newsroom, the
Superintelligence Processor's method, and the doors to every desk of the house.
It runs the same `assets/member.js` as the main and coin sites.

## Deploy (parent step)

1. Create repo **trevorgalactic-hano/united-world-earth-intelligence** (public).
2. Upload this folder's contents to the repo root, preserving paths
   (the `CNAME` file already contains exactly `intelligence.unitedworldearth.com`).
3. GitHub Pages: source = main branch, root.
4. GoDaddy DNS (Trevor's step): CNAME · host `intelligence` · value
   `trevorgalactic-hano.github.io` · TTL 1 Hour.
