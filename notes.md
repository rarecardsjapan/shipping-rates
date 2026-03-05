# Shipping Rate Lookup — Build Notes

## What we built

A web version of the CLI rate lookup tool (`~/scripts/rate_lookup.py`) so partners can check shipping rates via a shareable link.

## How it works

- Added `--html` flag to `rate_lookup.py` that generates a self-contained HTML file
- Embeds the full rate cache (~155 KB) as inline JSON — no server needed
- JS port of the Python fuzzy country search (exact code → exact name → prefix → substring)
- Displays results in a table: weight tiers as rows, services as columns
- Cheapest column highlighted in green, cheapest/fastest badges shown
- Editable exchange rate input (default 7.82) recalculates USD on the fly
- 188 destinations, collapsible at the bottom
- Responsive — works on mobile

## Files

- `~/scripts/rate_lookup.py` — added `--html` flag + `generate_html()` function
- `~/scripts/rates.html` — generated output (not manually maintained)
- GitHub repo `shipping-rates` → `index.html` (copy of rates.html for hosting)

## Live URL

https://rarecardsjapan.github.io/shipping-rates/

## Usage

```bash
# Generate the HTML
python3 ~/scripts/rate_lookup.py --html

# Regenerate after cache refresh
python3 ~/scripts/rate_lookup.py --refresh --html

# Update the live site
cp ~/scripts/rates.html /tmp/shipping-rates/index.html
cd /tmp/shipping-rates && git add . && git commit -m "Update rates" && git push
```

## Design iterations

1. v1: Side-by-side service columns with "224 HKD / $29 USD" per row — cramped with 4 services, repetitive labels
2. v2: Unified table layout — weight as rows, services as columns, compact "224 / $29" format, zebra stripes, green highlight on cheapest column
3. Hidden the 188 country chips behind a toggle to reduce clutter

## Hosting

- GitHub Pages (free, public repo)
- Static file only — no server, no database, no auth
- Anyone with the link can view, but not discoverable via search
