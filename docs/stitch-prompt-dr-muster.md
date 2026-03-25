# Stitch Prompt: Landingpage Dr. Thomas Muster – Rhinoplastik

*Generiert aus: LP-Ordination-Dr.-Thomas-Muster.json*
*Zur Verwendung in Google Stitch (stitch.withgoogle.com)*
*Stand: 2026-03-25*

---

## Anleitung

Zwei Screens generieren:
- **Screen 1:** Gesamte Landingpage, Desktop (1440px breit)
- **Screen 2:** Gesamte Landingpage, Mobile (375px breit)


---

## Screen 1: DESKTOP (Copy-Paste in Stitch)

```
Design a complete single-page landing page for a plastic surgeon's rhinoplasty practice in Vienna, Austria.

Viewport: Desktop, 1440px wide. Show the FULL page from header to footer as one long scrollable design.
Language: German.
Use ONLY placeholder content. Every text element: "[Placeholder: description]". No real content, no stock photos.

---

DESIGN DIRECTION

Visual character: Precise, competent, evidence-based. Modern, innovative. Aesthetic, elegant, premium.

Color palette:
- Primary: #2C2C2C (Anthracite)
- Secondary/Accent: #C9A84C (Gold)
- Background: #F9F9F9 (warm off-white)
- Text: #1A1A1A
- Muted text: #737373
- Alternating section backgrounds: #FFFFFF and #F9F9F9

Typography:
- Headings: Serif, classical, authoritative (e.g. Noto Serif or similar). Large and expressive.
- Body: Geometric sans-serif for clarity (e.g. Manrope or similar).
- Max 2 fonts total. No Inter, Roboto, Arial, or Open Sans.

Shape language: Geometric and precise. Sharp corners (0px border-radius). No rounded elements.
Imagery: Premium and reduced. Grey rectangles with subtle icons as placeholders.

---

PAGE STRUCTURE (top to bottom, all sections in one screen)

1. MINI-HEADER (sticky, glassmorphism)
   - Left: "[Placeholder: Dr. Titel Name]" in uppercase letter-spacing
   - Right: "[Placeholder: +43 1 XXX XX XX]" + CTA button "[Placeholder: Termin buchen]"
   - Translucent background with backdrop-blur
   - No full navigation menu, this is a standalone landing page

2. HERO SECTION
   - Two columns, asymmetric layout
   - Left (60%):
     - Small gold label: "[Placeholder: Fachgebiet-Tagline]"
     - Large serif H1: "[Placeholder: Hauptueberschrift zur Behandlung]"
     - Decorative gold line + italic subline
     - Two buttons: Primary dark "[Placeholder: Ueber Doctolib buchen]" + Secondary outline "[Placeholder: Mehr erfahren]"
   - Right (40%):
     - Portrait image placeholder (aspect-ratio 4:5)
     - Overlapping dark box at bottom-left corner with "[Placeholder: Kurzes Statement]"
   - Generous whitespace, premium feel

3. TRUST BAR
   - Horizontal row of 5 proof points with outline icons:
     "[Placeholder: Facharzt-Zertifizierung]", "[Placeholder: Google 4.9]", "[Placeholder: 18 Jahre Erfahrung]", "[Placeholder: Wahlarzt]", "[Placeholder: DocFinder]"
   - Subtle background differentiation

4. COMMON CONCERNS (Patient language)
   - Section title: "[Placeholder: Warum Patienten zu uns kommen]"
   - Grid of 6 cards (3x2), each with icon + "[Placeholder: Anliegen]" + description
   - Tonal layering (surface color shifts) instead of borders
   - Topics: nose correction, breathing, lid surgery, liposuction, scars, wrinkles

5. PHYSICIAN PROFILE
   - Two-column layout
   - Left: Square portrait placeholder (1:1) with overlapping gold accent box "[Placeholder: 1.200+ Eingriffe]"
   - Right: Gold label "[Placeholder: Ihr Chirurg]", name with title, italic philosophy quote, credentials grid, memberships, CV button

6. PROCEDURE STEPS / TIMELINE
   - Section title: "[Placeholder: Ihr Weg zum Ergebnis]"
   - Right-aligned: "[Placeholder: 12 Monate bis zum Endergebnis]"
   - Horizontal timeline, 4 steps connected by subtle line:
     01 Beratung, 02 Eingriff, 03 Heilung, 04 Endergebnis
   - Gold square markers, uppercase labels

7. PATIENT TESTIMONIALS
   - 3 quote cards in a row
   - Each: Gold quotation mark, quote placeholder, patient initials (no names), rating stars
   - Overall: "[Placeholder: 4.9 Google, 98% DocFinder]"
   - No patient photos

8. LOCATION + ACCESSIBILITY
   - Two columns
   - Left: Map placeholder (grey rectangle, map pin icon, 4:3)
   - Right: Address, public transport, parking, barrier-free, partner clinic placeholders
   - Clean outline icons

9. FAQ ACCORDION
   - Section title: "[Placeholder: Haeufige Fragen]"
   - 6 expandable items, serif question + gold chevron
   - One item open as example, rest collapsed
   - No borders, spacing only

10. FINAL CTA
    - Dark background (#2C2C2C), centered
    - "[Placeholder: Bereit fuer ein Beratungsgespraech?]"
    - Large gold CTA button + phone number link

11. MINI-FOOTER
    - Minimal: Practice name left, legal links center (Datenschutz, Impressum), copyright right

---

DESIGN RULES (STRICT)

- ALL text: German, "[Placeholder: description]" format
- Images: Grey rectangles, no stock photos
- Colors: Max 3 (Anthracite, Gold, Neutral greys). Gold sparingly.
- No visible borders. Tonal layering to separate sections.
- 0px border-radius everywhere. Sharp, architectural.
- Generous whitespace. Section padding min 80px top/bottom.
- Headlines serif, body sans-serif. Clear H1 > H2 > H3 hierarchy.
- Buttons: Dark rectangles, uppercase, wide letter-spacing.
- Do NOT include: cookie banners, chat widgets, social media icons, breadcrumbs, full navigation
- Do NOT use: rounded corners, drop shadows, bright colors, medical blue/green
- This is a LANDING PAGE with a single conversion goal, not a website.
- Add hover states, transitions, scroll animations and other interactive elements wherever you see fit. Choose what matches the overall design character.
```

---

## Screen 2: MOBILE (Copy-Paste in Stitch)

```
Design the MOBILE version (375px wide) of the same landing page you just created.

Show the FULL page from header to footer as one long scrollable design at 375px width.

CRITICAL: This is the same page, just at mobile width. Everything must be identical to the Desktop version:
- Same design system, colors, typography, and visual style
- Same placeholder texts (word for word)
- Same placeholder images (same aspect ratios, same grey rectangles)
- Same number of sections, cards, timeline steps, FAQ items
- Same icons, same gold accents, same tonal layering
The ONLY difference is the layout adapting to 375px width.

Adapt all layouts to fit 375px width. You decide how each section best translates to mobile.
All touch targets min 44px.
```

---

## Nach dem Generieren

1. Beide Screens in Stitch pruefen und iterieren
2. ZIP exportieren
3. Code an Claude Code uebergeben fuer DIVI 5 Nachbau

---

## JSON-Felder-Mapping

Welche JSON-Felder in welche Section fliessen:

| Section | JSON-Felder |
|---|---|
| Mini-Header | `arzt_titel_name`, `telefon`, `buchung_url`, `cta_primaer` |
| Hero | `lp_usp_kurz`, `behandlung_1_name`, `usp3`, `buchung_name` |
| Trust Bar | `zertifizierungen`, `bewertungsquellen`, `arzt_erfahrung_jahre`, `kassentyp` |
| Anliegen | `anliegen_patientensprache` |
| Arzt-Profil | `arzt_titel_name`, `arzt_berufsbezeichnung`, `arzt_statement`, `arzt_schwerpunkte`, `arzt_ausbildung`, `arzt_erfahrung`, `arzt_mitgliedschaften`, `behandlung_1_anzahl_eingriffe` |
| Ablauf | `ersttermin_besonderheiten`, `behandlung_1_ablauf`, `behandlung_1_erholungszeiten` |
| Patientenstimmen | `bewertungsquellen` (Quellen), Inhalte extern |
| Standort | `strasse`, `plz`, `ort`, `oeffis`, `parkplaetze`, `barrierefrei`, `belegspitaeler` |
| FAQ | `behandlung_1_krankheitsbilder`, `behandlung_1_vorbereitung`, `behandlung_1_nachbehandlung`, `behandlung_1_alternativen`, `behandlung_1_kasse` |
| Final CTA | `buchung_url`, `buchung_name`, `telefon` |
| Design | `farbe_primaer_hex`, `farbe_sekundaer_hex`, `farbe_beschreibung`, `charakter`, `farbwelt`, `formensprache`, `schriftart`, `schriftgroesse`, `bildwirkung` |
