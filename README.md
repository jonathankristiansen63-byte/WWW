# Ladokolla — The Greek Lamb House 🔥

Official website for **Ladokolla**, the charcoal grill house in Pigadia, Karpathos (Greece).

- ⭐ 4.5 on Google (478 reviews) · 4.5 on Tripadvisor · 96% recommend on Facebook
- 📍 Apodimon Karpathion, Karpathos 857 00
- 📞 698 859 1719
- 🕗 Open daily until 11 PM

## Tech

Single static page — `index.html` + `img/`. No build step, no dependencies.
Fully responsive, animated (scroll reveals, parallax, 3D tilt cards, lightbox gallery,
auto-playing review slider, animated counters), and respects `prefers-reduced-motion`.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Deploy anywhere that serves static files (GitHub Pages, Netlify, etc.).
