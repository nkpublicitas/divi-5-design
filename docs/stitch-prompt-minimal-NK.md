# Stitch Prompt: Minimal (nur Arzt-Wuensche + Prozess-Regeln)

*Generiert aus: LP-Ordination-Dr.-Thomas-Muster.json*
*Zur Verwendung in Google Stitch (stitch.withgoogle.com)*
*Stand: 2026-03-25*

---

## Anleitung

Einen Screen generieren:
- Gesamte Landingpage, Desktop (1440px breit)

---

## Screen 1: DESKTOP (Copy-Paste in Stitch)

```
Design a complete single-page landing page for a plastic surgeon's rhinoplasty practice in Vienna, Austria.

Show the FULL page from header to footer as one long scrollable design.

---

DESIGN WISHES FROM THE CLIENT

Character: Precise, competent, evidence-based. Modern, innovative. Aesthetic, elegant, premium.
Color world: Dark and noble.
- Primary color: #2C2C2C (Anthracite)
- Accent color: #C9A84C (Gold)
- Description: "Anthracite with gold accent, noble and premium"
Shape language: Geometric and precise.
Typography: Serif-accented and classical. Large and expressive.
Animations: Subtle scroll animations.
Imagery: Premium and reduced. Photo-realistic and close-up style.S
Max 2 fonts. No Inter, Roboto, Arial, or Open Sans.


---

PAGE CONTENT (11 sections, top to bottom)

You decide the layout, spacing, columns, and visual hierarchy for each section.
I only describe WHAT content belongs in each section:

1. MINI-HEADER (sticky)
   - Practice name
   - Phone number
   - CTA button: "[Placeholder: Termin buchen]"
   - No full navigation menu, this is a standalone landing page

2. HERO
   - Specialty tagline
   - Main headline about rhinoplasty
   - Subline
   - Two buttons: "[Placeholder: Ueber Doctolib buchen]" + "[Placeholder: Mehr erfahren]"
   - Portrait image placeholder of the surgeon
   - Short statement/philosophy quote

3. TRUST BAR
   - 5 proof points: board certification, Google rating, years of experience, Wahlarzt (private practice), DocFinder rating

4. PATIENT CONCERNS
   - Section title about why patients come
   - 6 items in patient language: nose correction, breathing problems, lid surgery, liposuction, scar correction, wrinkle treatment
   - Each with an icon and short description

5. PHYSICIAN PROFILE
   - Portrait image placeholder
   - Number highlight: "[Placeholder: 1.200+ Eingriffe]"
   - Label: "[Placeholder: Ihr Chirurg]"
   - Full name with academic title
   - Personal philosophy quote (italic)
   - Credentials: specialization years, international training
   - Memberships: OEGPAERC, ISAPS, EURAPS
   - Button: "[Placeholder: Lebenslauf ansehen]"

6. PROCEDURE STEPS
   - Section title about the patient journey
   - Note: "[Placeholder: 12 Monate bis zum Endergebnis]"
   - 4 steps: Consultation with 3D simulation, Surgery, Healing phase, Final result

7. PATIENT TESTIMONIALS
   - 3 quotes with patient initials only (no full names, no photos)
   - Rating stars per quote
   - Overall rating summary (Google + DocFinder)

8. LOCATION
   - Map placeholder
   - Address
   - Public transport connection
   - Parking info
   - Barrier-free access (elevator)
   - Partner clinic for inpatient procedures

9. FAQ
   - 6 expandable questions with answers
   - One item open as example
   - Topics: procedure types, preparation, aftercare, alternatives, insurance coverage

10. FINAL CTA
    - Dark background section
    - Headline asking if patient is ready
    - Large CTA button for booking
    - Phone number

11. FOOTER
    - Practice name, legal links (Datenschutz, Impressum), copyright

---

RULES

Content:
- Use ONLY placeholder content. Every text: "[Placeholder: description]"
- Placeholder images: grey rectangles with subtle icons
- This is a LANDING PAGE with one conversion goal, not a website

Design (strict):
- Page background always light (white or warm off-white). Dark backgrounds only for accent sections like Final CTA.
- No cookie banners, chat widgets, social media icons, breadcrumbs
- No full site navigation
- Add hover states, transitions, scroll animations and interactive elements wherever you see fit. Choose what matches the design character.
```

---

## JSON-Felder-Mapping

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
| Design | `charakter`, `farbwelt`, `farbe_primaer_hex`, `farbe_sekundaer_hex`, `farbe_beschreibung`, `formensprache`, `schriftart`, `schriftgroesse`, `animationen`, `bildwirkung`, `bildstil_typ` |
