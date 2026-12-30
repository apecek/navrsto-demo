# navrsto-demo

Demo website of an invented hair salon, "Pemi Hairstyle (demo)", with the Na VRSTO booking form:
https://apecek.github.io/navrsto-demo/

- Static HTML and CSS, no build. Published by GitHub Pages from `main` (root).
- Everything is invented: names, prices, address and phone number. No real personal data here, also not in commits.
- Look: light: ivory, black and dark gold, Sora and Manrope from `fonts/` (SIL Open Font License, latin and latin-ext); nothing from other servers except `v1.js`.
- Motion is CSS only. The finished state is the default, so nothing is hidden without `animation-timeline` or animations. With reduced motion things only fade (the strands of hair "breathe"), nothing moves.
- `index.html` and `rezervacija.html` hold the embed code. `rezervacija.html?preizkus=1` adds a second form after loading (test of the script).
- Services, prices and working hours match the demo salon in the system; change both together.
