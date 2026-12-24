# Portfolio page checklist

images/ has placeholder pictures you can use until you have your own: three project images (1200 x 800) and a profile
picture placeholder (600 x 600). Replace them with screenshots of your real work when you can.

Structure
```
<header> your name and <nav> links to #about #skills #projects #contact
<main>
  <section id="about"> ... <h1> exactly once on the page (usually your name or role)
  <section id="skills">
  <section id="projects"> 3+ cards: image, <h3> title, one line, links (live demo, code)
  <section id="contact">
<footer>
```

Checks
- [ ] Exactly one h1; then h2 for each section, h3 inside cards.
- [ ] Mobile first: the default CSS is for phones; add @media (min-width: 768px) for wider screens.
- [ ] Nav links scroll to the sections (href="#projects"); optional: html { scroll-behavior: smooth; }.
- [ ] Every img has alt text that says what is in the picture (alt="" only for decoration).
- [ ] Images have width and height attributes (stops the page jumping while it loads).
- [ ] Text contrast at least 4.5:1.
- [ ] Contact: an email link (mailto:) or a form; never put your phone number on a public page unless you want calls.
- [ ] Published with GitHub Pages: repository > Settings > Pages > Deploy from a branch > main / root.
