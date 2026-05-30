# Pratyusha — Portfolio

A single-page portfolio site with a dark, editorial aesthetic.

## Quick start

Open `index.html` in your browser, or run a local server:

```bash
npx serve .
```

## Customize

| What | Where |
|------|--------|
| Name & bio | `index.html` — hero & about sections |
| Skills & projects | `index.html` — skills & projects sections |
| Email & social links | `index.html` — contact section |
| Colors & fonts | `styles.css` — `:root` variables |

Replace the avatar placeholder (`about` section) with your photo:

```html
<img src="your-photo.jpg" alt="Pratyusha" class="avatar-photo" />
```

Add styles for `.avatar-photo { width: 100%; height: 100%; object-fit: cover; border-radius: var(--radius-lg); }`

## Files

- `index.html` — structure
- `styles.css` — layout & theme
- `script.js` — scroll effects, counters, form, nav
