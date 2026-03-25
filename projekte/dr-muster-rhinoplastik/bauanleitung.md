# Bauanleitung: Dr. Thomas Muster LP in DIVI 5

*Section-fuer-Section Nachbau des Stitch-Exports*
*Referenz: stitch(1).zip / code.html*

---

## Vorbereitung

1. Design Variables einrichten (siehe `design-variables.md`)
2. Custom CSS einfuegen (siehe `custom-css.css`)
3. Fonts laden: Noto Serif + Manrope (Google Fonts, via Divi Theme Options)
4. Material Symbols Outlined Font einbinden (fuer Icons)

---

## Section 1: MINI-HEADER

**Divi-Aufbau:** Theme Builder Header Template

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-header` |
| Layout | Row, 2 Spalten (auto / auto) |
| Spalte 1 | Text-Modul: Praxisname, uppercase, tracking 0.05em, Noto Serif 700 |
| Spalte 2 | Row (Flex, align center, gap 32px): Telefon-Link + Button-Modul |

**Button "Termin buchen":**
- CSS-Klasse: `btn-header-cta`
- Text: `[Placeholder: Termin buchen]`

**Stitch-Hover:** Button bg-gold → hover:bg-anthracite (im CSS als `btn-header-cta`)

**Divi-Animation:** Keine (Header ist immer sichtbar)

---

## Section 2: HERO

**Divi-Aufbau:** Section + Row, 2 Spalten (7/12 + 5/12)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-hero` |
| Section BG | Weiss |
| Section Padding | 128px top (pt-32), 96px bottom |
| Row | max-width 1280px, gap 48px |

**Spalte 1 (Links, 60%):**

| Modul | Einstellung |
|---|---|
| Text-Modul 1 | Gold Label: `[Placeholder: Fachgebiet]`, Klasse `gold-label` |
| Text-Modul 2 (H1) | Noto Serif, 700, text-5xl/text-7xl responsive, Anthrazit |
| Text-Modul 3 | Body-Text, Manrope, text-lg, color secondary, max-width 512px |
| Button 1 | Klasse `btn-primary`, `[Placeholder: Ueber Doctolib buchen]` |
| Button 2 | Klasse `btn-secondary`, `[Placeholder: Mehr erfahren]` |
| Text-Modul 4 | Italic Zitat, border-left 2px gold, padding-left 24px, Noto Serif italic |

**Spalte 2 (Rechts, 40%):**

| Modul | Einstellung |
|---|---|
| Bild-Modul | Aspect-ratio 4:5, Platzhalter grau, grayscale filter, contrast 125% |
| Code-Modul (optional) | Statement-Box als absolute overlay (siehe `hero-statement-box` in CSS) |

**Stitch-Hover:**
- Button 1: bg-anthracite → hover:bg-gold
- Button 2: transparent → hover:bg-surface-container
- Bild: grayscale + contrast (statisch, kein Hover im Stitch)

**Divi-Animation (ergaenzt):**
- H1: Fade In, 800ms, on scroll
- Body-Text: Fade In, 600ms, 200ms delay
- Buttons: Fade In, 600ms, 400ms delay
- Bild: Fade In Right, 1000ms

---

## Section 3: TRUST BAR

**Divi-Aufbau:** Section + Row, 5 Spalten (equal)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-trust-bar` |
| Section BG | `color-surface-container` (#F1EDEC) |
| Section Padding | 48px top/bottom |
| Row | 5 Spalten, zentriert |

**Pro Spalte:** Blurb-Modul

| Feld | Wert |
|---|---|
| Icon | Material Symbol (verified_user, star, history_edu, medical_services, thumb_up), Farbe Gold |
| Text | 10px uppercase, tracking 0.2em, bold, Anthrazit |
| Preset | `proof-chip` |

**Stitch-Hover:** Keine Hover-Effekte auf Trust Bar

**Divi-Animation (ergaenzt):**
- Gesamte Row: Fade In Up, 600ms, on scroll

---

## Section 4: COMMON CONCERNS (Anliegen)

**Divi-Aufbau:** Section + Row mit Code-Modul (fuer Bento-Grid)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-anliegen` |
| Section BG | Weiss |
| Section Padding | 96px top/bottom |

**Header-Bereich:** Text-Modul (H2 zentriert) + Divider-Modul (Gold-Linie, 48px breit, zentriert)

**Grid:** 3x2 Raster, 6 Blurb-Module

Da Stitch ein Bento-Grid mit border-r/border-b nutzt, gibt es zwei Wege:
- **Weg A (nativ):** Row mit 3 Spalten, 2 Reihen. Blurb-Module mit CSS-Klasse `lp-anliegen` (Border kommt aus custom-css)
- **Weg B (Code-Modul):** CSS Grid via Custom CSS im Code-Modul

**Pro Blurb:**

| Feld | Wert |
|---|---|
| Icon | Material Symbol, Farbe Gold, 30px |
| Titel | Noto Serif, text-xl, Anthrazit |
| Body | Manrope, text-sm, color secondary, leading-relaxed |
| Padding | 48px |

**Stitch-Hover:** hover:bg-surface-container-low, transition 500ms (im CSS)

**Divi-Animation (ergaenzt):**
- Cards: Fade In Up, 600ms, gestaffelt (100ms Delay pro Card)

---

## Section 5: PHYSICIAN PROFILE (Arzt)

**Divi-Aufbau:** Section + Row, 2 Spalten (1/2 + 1/2)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-arzt` |
| Section BG | `color-surface-container-low` (#F7F2F2) |
| Section Padding | 96px top/bottom |
| Row | max-width 1280px, gap 80px |

**Spalte 1 (Foto):**

| Modul | Einstellung |
|---|---|
| Bild-Modul | Aspect-ratio 3:4, grayscale filter, object-fit cover |
| Code-Modul | Gold Accent Box (absolute positioned), Klasse `arzt-accent-box` |

**Spalte 2 (Info):**

| Modul | Einstellung |
|---|---|
| Text-Modul (H2) | Name, Noto Serif, text-4xl, Anthrazit |
| Text-Modul | Gold Label: Spezialisierung, 10px uppercase tracking |
| Text-Modul | Italic Zitat, Noto Serif italic, text-xl, color secondary |
| Blurb/Text | Credentials mit school-Icon (Gold), Text secondary |
| Text-Modul | "International Memberships" Label + Mitgliedschaften |
| Button | Klasse `btn-primary`, `[Placeholder: Lebenslauf ansehen]` |

**Stitch-Hover:** Button bg-anthracite → hover:bg-gold

**Divi-Animation (ergaenzt):**
- Foto: Fade In Left, 800ms
- Text-Bereich: Fade In Right, 800ms
- Accent Box: Fade In, 600ms, 400ms delay

---

## Section 6: PROCEDURE STEPS (Ablauf)

**Divi-Aufbau:** Section + 2 Rows

| Einstellung | Wert |
|---|---|
| Section BG | Weiss |
| Section Padding | 96px top/bottom |

**Row 1 (Header):** 2 Spalten
- Links: H2 + Gold Subline (12 Monate)
- Rechts: Body-Text, max-width, text-sm

**Row 2 (Steps):** 4 Spalten (equal)

Stitch nutzt ein gap-px Grid mit bg-outline-variant/20. In Divi:
- Row mit 4 Spalten, 1px Gap (oder border-basiert)

**Pro Spalte:**

| Feld | Wert |
|---|---|
| Text-Modul 1 | Grosse Nummer "01"-"04", Noto Serif, text-5xl, Farbe surface-container-high (sehr hell) |
| Text-Modul 2 (H3) | Titel, bold, text-lg, Anthrazit |
| Text-Modul 3 | Body, text-sm, color secondary |
| BG | Weiss |
| Padding | 40px |

**Stitch-Hover:** hover:bg-surface-container-low, transition 500ms

**Divi-Animation (ergaenzt):**
- Steps: Fade In Up, 600ms, gestaffelt (150ms pro Step)

---

## Section 7: PATIENT TESTIMONIALS

**Divi-Aufbau:** Section + Row, 3 Spalten

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-testimonials` |
| Section BG | `color-surface-container` (#F1EDEC) |
| Section Padding | 96px top/bottom |

**Spalte 1+2:** Testimonial-Card (je Code-Modul oder Testimonial-Modul)

| Feld | Wert |
|---|---|
| BG | Weiss |
| Padding | 48px |
| Sterne | 5x Gold Star Icons (Material Symbols, FILL 1) |
| Zitat | Italic, color secondary, leading-relaxed |
| Autor | 10px uppercase, tracking-widest, bold, Anthrazit |
| Shadow | shadow-sm (box-shadow: 0 1px 2px rgba(0,0,0,0.05)) |

**Spalte 3:** Overall Rating
- Zentriert, Noto Serif H3
- Grosse Zahl "4.9", text-5xl, bold
- Gold Sterne
- Label "Google + DocFinder", 10px uppercase

**Stitch-Hover:** Keine expliziten Hover auf Testimonial-Cards

**Divi-Animation (ergaenzt):**
- Cards: Fade In Up, 600ms, gestaffelt

---

## Section 8: LOCATION (Standort)

**Divi-Aufbau:** Section + Row, 2 Spalten (7/12 + 5/12)

| Einstellung | Wert |
|---|---|
| Section BG | Weiss |
| Section Padding | 96px top/bottom |
| Row | max-width 1280px, gap 64px |

**Spalte 1 (Map, 7/12):**
- Map-Modul oder Code-Modul mit Google Maps Embed
- Hoehe 450px
- Grau-Platzhalter mit Map-Icon bis echter Embed vorhanden

**Spalte 2 (Info, 5/12):**

| Modul | Einstellung |
|---|---|
| Text-Modul (H2) | "Vienna Practice", Noto Serif, text-3xl |
| Text-Modul | Gold Label "Address" + Adress-Text |
| Row (2 Spalten) | Transport + Parking, je Gold Label + Text |
| Text-Modul | Gold Label "Accessibility" + Text |
| Divider | 1px border-top, outline-variant/20 |
| Text-Modul | Partner-Klinik, italic, bold, text-xs |

**Divi-Animation (ergaenzt):**
- Map: Fade In Left, 800ms
- Info: Fade In Right, 800ms

---

## Section 9: FAQ ACCORDION

**Divi-Aufbau:** Section + Row (schmal, max-width 768px)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-faq` |
| Section BG | `color-surface-container-low` (#F7F2F2) |
| Section Padding | 96px top/bottom |

**Header:** Text-Modul (H2, zentriert, text-3xl, Anthrazit)

**6x Toggle-Modul:**

| Feld | Wert |
|---|---|
| Titel-Font | Manrope, bold, Anthrazit |
| Content-Font | Manrope, text-sm, color secondary |
| BG | Weiss |
| Padding | 32px |
| Icon | Material Symbol add/remove, Standard Divi Toggle-Arrow |
| Spacing | 16px zwischen Items (space-y-4) |
| Erstes Item | Offen (open state) |

**Divi-Animation (ergaenzt):**
- Gesamte Section: Fade In, 600ms

---

## Section 10: FINAL CTA

**Divi-Aufbau:** Section (Fullwidth)

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-final-cta` |
| Section BG | Anthrazit (#2C2C2C) + subtiler Gradient overlay (from-black/20 to transparent) |
| Section Padding | 128px top/bottom (py-32) |
| Text-Align | Center |

| Modul | Einstellung |
|---|---|
| Text-Modul (H2) | Noto Serif, text-6xl, Weiss |
| Text-Modul | Body, text-lg, tracking-wide, Farbe primary-fixed-dim (#C6C7C5) |
| Button | Klasse `btn-gold`, `[Placeholder: CTA]` |
| Text-Modul | Telefonnummer, text-2xl, font-light, tracking-widest, Farbe primary-fixed-dim |

**Stitch-Hover:** Button bg-gold → hover:bg-white + text-anthracite (im CSS als `btn-gold`)

**Divi-Animation (ergaenzt):**
- H2: Fade In Up, 800ms
- Button: Fade In, 600ms, 400ms delay

---

## Section 11: MINI-FOOTER

**Divi-Aufbau:** Theme Builder Footer Template

| Einstellung | Wert |
|---|---|
| Section CSS-Klasse | `lp-footer` |
| Section BG | Weiss |
| Border-Top | 1px solid outline-variant/20 |
| Padding | 64px top/bottom |

| Modul | Einstellung |
|---|---|
| Row | 3 Spalten (flex, space-between, align center) |
| Spalte 1 | Praxisname, Noto Serif, text-lg, bold, uppercase, tracking-tight |
| Spalte 2 | 2 Links: Datenschutz + Impressum, 10px uppercase, tracking 0.2em, bold, secondary |
| Spalte 3 | Copyright, 10px uppercase, tracking 0.2em, outline-variant Farbe |

**Stitch-Hover:** Links hover:text-gold (im CSS)

---

## Sticky Bottom Bar (Mobile)

Per Code-Modul am Seitenende (vor Footer):

```html
<div class="sticky-bottom-bar" role="navigation" aria-label="Schnellkontakt">
  <a href="tel:+4315132233" class="btn-phone" aria-label="Jetzt anrufen">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
      <path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/>
    </svg>
    Anrufen
  </a>
  <a href="#section-termin" class="btn-termin">
    Termin anfragen
  </a>
</div>
<script>document.body.classList.add('has-sticky-bar');</script>
```

---

## Animations-Uebersicht (DIVI Settings)

Diese Animationen sind NICHT aus Stitch, sondern ergaenzt basierend auf dem Design-Charakter "dezent und edel":

| Element | Animation | Dauer | Delay | Trigger |
|---|---|---|---|---|
| Section-Titel (H2) | Fade In | 600ms | 0 | On Scroll |
| Hero H1 | Fade In | 800ms | 0 | On Scroll |
| Hero Bild | Fade In Right | 1000ms | 0 | On Scroll |
| Cards/Blurbs | Fade In Up | 600ms | gestaffelt | On Scroll |
| Arzt-Foto | Fade In Left | 800ms | 0 | On Scroll |
| Map | Fade In Left | 800ms | 0 | On Scroll |
| Final CTA H2 | Fade In Up | 800ms | 0 | On Scroll |
| Bilder | Scale on Hover | 300ms | - | Hover |
| Bilder | Grayscale → Color | 500ms | - | Hover |

### In DIVI einstellen:

**Scroll-Fade-Ins:**
Modul > Advanced > Animation > Animation Style: Fade / Slide
- Duration: siehe Tabelle
- Delay: siehe Tabelle
- Trigger: On Scroll (Viewport %)

**Image Hover Scale:**
Modul > Design > Transform > Scale: 100%
Modul > Design > Transform > Scale (Hover): 105%

**Grayscale → Color:**
Modul > Design > Filters > Saturation: 0%
Modul > Design > Filters > Saturation (Hover): 100%

**Parallax (optional, fuer Hero):**
Section > Background > Parallax: CSS Method

---

## Stitch-Hover Zusammenfassung

Alle Hover-Effekte direkt aus dem Stitch-Export:

| Element | Normal | Hover | Transition |
|---|---|---|---|
| Header CTA Button | bg-gold | bg-anthracite | transition-all |
| Hero Button Primary | bg-anthracite | bg-gold | transition-all |
| Hero Button Secondary | border outline-variant | bg-surface-container | transition-all |
| Anliegen Cards | bg-white | bg-surface-container-low | 500ms |
| Procedure Steps | bg-white | bg-surface-container-low | 500ms |
| Arzt CV Button | bg-anthracite | bg-gold | transition-all |
| Final CTA Button | bg-gold | bg-white + text-anthracite | transition-all |
| Footer Links | text-secondary | text-gold | transition-colors |
