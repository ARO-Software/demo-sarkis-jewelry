# Sarkis Jewelry — Demo Site

**Business:** Sarkis Jewelry (مجوهرات سركيس)
**Category:** Jewelry store
**Pitch type:** site
**Build date:** 2026-06-25
**Demo URL:** https://aro-software.github.io/demo-sarkis-jewelry/

---

A static, single-page, Arabic-first (RTL) demo website for Sarkis Jewelry — a heritage
Armenian-Levantine fine jeweller in Amman specialising in 18k white gold and diamonds.

## Highlights
- `<html lang="ar" dir="rtl">` — fluent MSA copy throughout; Latin "Sarkis" wordmark kept as logotype.
- Art direction: midnight-blue jewel-box + antique gold; El Messiri (Arabic) + Playfair Display / Cormorant Garamond (Latin display).
- Mobile-first (designed at 375px), fluid `clamp()` type, tap targets ≥ 44px, no horizontal scroll.
- Tasteful 60fps motion (transform/opacity only): hero entrance, sticky condensing header, IntersectionObserver scroll-reveal, gentle hero parallax, image zoom on hover, smooth-scroll nav. Full `prefers-reduced-motion` support.
- Sections: hero · about (نبذة) · collections (المجموعات) · gallery (المعرض) · hours + map (ساعات العمل والموقع) · contact (تواصل معنا).
- WhatsApp CTA → https://wa.me/962778855991 · phone → tel:+962778855991 · Instagram → @sarkisjewelry_.
- Google Maps embed via `map_embed`; directions button → `maps_url`.
- Real store photos used locally from `/assets/` (no hotlinking).
- Credibility: «صُمّم بواسطة ARO Solutions» → https://aro.solutions; portfolio proof references Khalili Jewellery (https://khalilijewellery.com).

## Files
- `index.html` — the complete single-page site (inline CSS + vanilla JS, no build step).
- `assets/photo-1.jpg … photo-4.jpg` — real store photography.

## Deploy
Static files at repo root; commit to `main`; enable GitHub Pages (main / root).

---
Demo by ARO Solutions
