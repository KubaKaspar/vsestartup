# VŠE Startup Club — vsestartup.club

## Project

Static landing page for VŠE Startup Club.
Stack: single `index.html` + `style.css` + `script.js` (no build step — plain hosting via cPanel `public_html/`).

## Design Direction

- **Theme:** Dark (`#09090f`), electric violet accent (`#7C3AED`), white text
- **Font:** Inter (Google Fonts) — 900 for hero H1, 700 headings, 400 body
- **Vibe:** Ambitious, authentic, slightly rebellious. Not corporate. Not startup-cliché either.
- **Language:** Czech primary, English terms OK (mastermind, main-quest, network)
- **3D Rocket:** Animated CSS/SVG rocket on hero right side — floating + subtle rotation, purple glow
- **Mobile-first, fully responsive**

## Sections

### 1. Hero

Split layout: left = text, right = 3D rocket graphic.

```
H1:  "Nezáleží na tom, co děláš ve škole,
      ale co děláš mimo školu."

H2:  "Komunita vysokoškoláků, které nebavilo plnit jen main-questy."

CTA primary:   "Spoj se se zakladatelem"  → mailto:kuba.kasparu@gmail.com
CTA secondary: "Zjisti více"              → smooth scroll to #co-delame
```

Right side: large 3D CSS rocket with engine glow, floating animation, stars in background.

### 2. Co děláme?

Three cards, icon + title + description:

| Icon | Title | Description |
|------|-------|-------------|
| 🧠 | Mastermind každý měsíc | Uzavřená skupina max. 5 lidí. Sdílíš výzvy, dostáváš zpětnou vazbu od lidí, kteří to myslí vážně. |
| 🔗 | Sdílení sítě | Znáš někoho, kdo by pomohl ostatním? Propojíme tě. |
| 💡 | Sdílení znalostí | Co ses naučil mimo školu? Sdílíme tipy, zdroje, zkušenosti. |

### 3. Jak vypadá mastermind? (Osnova)

Show the 5-step agenda as a numbered visual list — each item is a "speaking card":

1. **"Dělám tohle a tohle"** — Krátké update, co se u tebe děje.
2. **"Teď se nejvíce soustředím na XY, protože Z"** — Tvůj hlavní focus a proč.
3. **"Nejvíc mě brzdí..."** — Kde se zasekáváš. Co blokuje progres.
4. **"Váhám nad tímhle"** — Rozhodnutí, kde chceš pohled zvenku.
5. **"Bylo by skvělý kdyby..."** — Konkrétní pomoc, kterou hledáš od skupiny.

Tagline under: *"Každý dostane prostor. Každý přijde připravený."*

### 4. Členové

Section title: "Kdo už je v klubu?"

3–4 placeholder member cards. Each card: avatar circle (initials), name, one-liner about what they do.
Use realistic-sounding Czech placeholder data — make it feel real, not "Lorem ipsum".

Example placeholders:
- **Jakub K.** — "Stavím edtech app pro středoškoláky"
- **Tereza M.** — "Rozjíždím e-shop s udržitelnou módou"
- **Ondřej P.** — "Freelance developer, hledám první B2B klienty"

End with a subtle "+" card: *"Jedno místo volné"* with a pulsing dot.

### 5. Jak to funguje? (Proces přijetí)

Step-by-step horizontal timeline (desktop) / vertical (mobile):

1. **Napiš mi** — Pošli e-mail a řekni mi v pár větách, na čem pracuješ.
2. **Krátký call** — 15–20 minut. Zjistíme, jestli si sedíme.
3. **Zkušební mastermind** — Přijdeš jednou jako host. Bez závazku.
4. **Přijetí** — Pokud to funguje oběma stranám, vítej v klubu.

### 6. FAQ

Accordion-style. Questions + answers:

**Q: Pro koho je klub?**
A: Pro vysokoškoláky, kteří vedle školy aktivně budují — startup, freelance, projekt. Není to pro lidi, kteří teprve zvažují začít.

**Q: Kolik to stojí?**
A: Nic. Klub není monetizovaný. Jedinou "cenou" je kvalita toho, co přinášíš.

**Q: Jak často se potkáváte?**
A: Jednou měsíčně, cca 90 minut. Online nebo v Praze.

**Q: Kolik vás je?**
A: Maximálně 5 lidí. Záměrně malá skupina — aby byl prostor pro každého.

**Q: Co když to nebude fungovat?**
A: Kdykoli můžeš odejít. Bez dramat.

### 7. Footer

```
VŠE Startup Club
kuba.kasparu@gmail.com
© 2026
```

Minimal. Dark. No social links unless added later.

---

## File Structure

```
/
├── index.html
├── style.css
└── script.js
```

## Deployment

Files go to `public_html/` on vsestartup.club via SCP/SFTP.
SSH: `vsestartup@vsestartup.club`

## Rules

- No frameworks, no npm, no build step — pure HTML/CSS/JS
- All text exactly as specified (Czech copy is final)
- Rocket must be CSS/SVG — no external 3D library dependencies
- Accordion FAQ: JS only, no jQuery
- Smooth scroll on "Zjisti více"
- mailto link: `mailto:kuba.kasparu@gmail.com`
