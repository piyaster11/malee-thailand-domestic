# Malee Group PCL — Thailand Domestic & Coconut Supply

Standalone dashboard for **Malee Group PCL (MALEE.BK)**: Thailand domestic strategy, public contacts, and coconut water collection centers (ล้ง).

**Live URL (GitHub Pages, after Pages is enabled on `main`):**  
https://piyaster11.github.io/malee-thailand-domestic/

## What this is

This repository is a self-contained copy of the Thailand domestic briefing. It is meant to be served from the repo root (`/` on `main`) so GitHub Pages can host it at the URL above.

The page is bilingual (**EN / ไทย**) and covers:

- Home-market strategy points drawn from Malee’s public company documents
- Public business contacts
- Named coconut collection centers (ล้ง) on a Leaflet map and in a filterable directory
- Samut Songkhram lhong counts
- FDA and regulatory watch-outs for Malee products sold in Thailand
- Source links for every item

## Public data only

Every figure, contact, map pin, and strategy point is taken from **public sources**. Internal Malee plans are not shown. Nothing on this page is investment, legal, or operational advice.

## Files

| File | Role |
| --- | --- |
| `index.html` | Dashboard (served at `/`) |
| `gate.js` | Client-side access gate |
| `gate.css` | Access-gate styles |
| `README.md` | This file |

Relative asset paths are `./gate.css` and `./gate.js`. Leaflet, fonts, and map tiles load from their public CDNs.

## Access gate

The dashboard stays locked until a password is entered. The page stores only a SHA-256 hex digest. Session unlock state is local to this dashboard and is independent of any other Malee briefing.

## GitHub Pages

Publish from the `main` branch, folder `/` (root). After Pages is enabled, the site is:

https://piyaster11.github.io/malee-thailand-domestic/
