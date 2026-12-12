# INDULGENCE | Fine Dining

A single-page restaurant ordering website built with plain HTML, CSS and JavaScript. Guests can browse the menu, apply deals, track their spending against a budget and confirm an order for their table.

## Features

- **Menu:** 41 dishes and drinks, filterable by category, diet (veg / non-veg) and course (starters / main course), plus a featured chef's recommendation
- **Cart:** slide-out panel with quantity controls, subtotal, discount and total
- **Deals:** three code-based offers with live countdown timers

  | Deal | Discount | Changes |
  |---|---|---|
  | Golden | 25% | Monthly |
  | Silver | 20% | Weekly |
  | Bronze | 10% | Daily |

  Each discount applies only to the items that qualify for the offer. Separate messages are shown for an empty code, an incorrect code and an order that doesn't yet qualify.
- **Budget tracker:** set a spending limit and get warned at 85% and when you reach it
- **Checkout:** order review, table number and table code check, and an on-screen receipt
- **Visuals:** looping hero videos and an animated gold-dust background

## Getting started

No installation or build step is needed.

1. Clone or download the repository.
2. Open `index.html` in a modern browser.

To use a local server instead:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

An internet connection is needed for the fonts, images and videos, which load from external sites.

## Project structure

```
.
├── index.html   # Page structure
├── style.css    # Styling
├── script.js    # Menu data, cart, deals, budget, checkout and animations
└── .gitignore
```

## Customising

All of these are in `script.js`:

| To change | Edit |
|---|---|
| Dishes and prices | `menuItems` |
| Deal codes and discounts | `deals` |
| Offer requirements | `monthlyOffers`, `weeklyOffers`, `dailyOffers` |
| Table codes | `codes` |

Table numbers are also listed in the dropdown in `index.html`, so update both when adding a table.

## Limitations

This is a front-end only project:

- Orders are not sent to a server, and no payment is taken.
- The cart and budget reset when the page is reloaded.
- Deal codes and table codes are visible in `script.js`, so they offer no real security. A production version should check them on a server.
