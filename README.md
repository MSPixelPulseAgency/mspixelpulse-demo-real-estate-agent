# MS PixelPulse Realty Group

A fictional React + Vite real estate website demonstration by MSPixelPulse.

Listings, prices and contact details are illustrative placeholders; no real MLS/IDX data is provided.

## Website and demo management

- **Live Website:** [https://realestate.mspixelpulse.com](https://realestate.mspixelpulse.com)
- **Original Vercel URL:** `https://mspixelpulse-demo-real-estate-agent.vercel.app` (redirects to the live website)
- **MSPixelPulse Projects:** [MSPixelPulse Projects](https://mspixelpulse.com/projects)
- **Aurelion Demo Library:** [Private Demo Management — Owner Access Required](https://mahakpatel.com/play/ai?view=demo-library)

The category subdomain is the primary public demo link; the original Vercel address redirects to it (`vercel.json`).

The demo is public but not indexed: `vercel.json` sends `X-Robots-Tag: noindex, follow` on every route, `index.html` has the matching robots meta tag, and `public/robots.txt` allows crawling so the noindex can be seen. There is no sitemap. Testimonial cards are labelled as sample content. The Aurelion link is an owner-only management interface and does not grant access.
