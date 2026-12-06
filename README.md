# Pages

A custom 404 page in one self-contained file: [404.html](404.html).

- The "404" is drawn with thousands of particles. They move away from your cursor, and a click or tap scatters them.
- GSAP runs the intro timeline, the split-text headline, the magnetic buttons, the cursor ring, the marquee and the glitch effect.
- Motion handles the in-view card reveal and the spring hover and press effects.
- The address bar shows the path you tried. You can edit it and press Enter to try again.
- Shortcuts: `H` goes home, `B` goes back, `/` edits the address.
- It works on phones, supports touch, and respects the reduced-motion setting.

## GitHub Pages

GitHub Pages shows `404.html` for any missing URL. Turn Pages on under
**Settings → Pages → Deploy from a branch → `main` / root**, then open any
missing URL, for example `https://saurabh-pande.github.io/Pages/does-not-exist`.

The "home" links work out the project base path (`/Pages/`) on their own.
To set it yourself, change `CONFIG.home` in the script.
