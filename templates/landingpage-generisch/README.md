# Template: Generische Landingpage

*Google Ads Landingpage fuer breite Keywords (z.B. "Augenarzt Wien")*
*Divi 5.1 | Publicitas | Stand: Maerz 2026*

---

## Ueberblick

Standalone Conversion-Seite. Kein Menue, keine Navigation. Ein Ziel: Termin oder Anruf.

**9 Sections:**
1. Hero (H1 + Proof Chips + Arztfoto + CTA)
2. Trust Bar (Aerztekammer, Google Score, Erfahrung, Kassentyp)
3. Haeufige Anliegen (4-6 Kacheln)
4. Arzt-Vorstellung (Foto + Bio + Qualifikationen + Testimonial)
5. Ablauf Ersttermin (3 Schritte)
6. Patientenstimmen (2-3 Zitate + Google Score)
7. Standort + Erreichbarkeit (Map + Anfahrt)
8. FAQ (4-6 Fragen als Accordion)
9. Final CTA (Testimonial + Button + Telefon)

**Zusaetzlich:**
- Mini-Header (Logo + Telefon + CTA-Button) – optional, case by case
- Sticky Mobile Bottom Bar (Anrufen + Termin anfragen)
- Mini-Footer (Datenschutz + Impressum)

---

## Dateien in diesem Ordner

| Datei | Inhalt |
|---|---|
| `README.md` | Diese Anleitung |
| `custom-css.css` | Sticky Bar, Accessibility, Button-Styles, Layout-Fixes |
| `schema-markup.json` | JSON-LD Templates (MedicalClinic, Physician, FAQPage) |

---

## Setup-Reihenfolge

### Schritt 1: Design Variables einrichten

`Divi > Theme Options > Design Variables`

Folgende Variables anlegen (Werte aus Briefing):

**Farben:**
- `color-primary` (Hauptfarbe der Praxis)
- `color-secondary` (Akzentfarbe)
- `color-neutral-50` bis `color-neutral-900` (Graustufen)
- `color-bg` (#ffffff)
- `color-bg-alt` (#F9FAFB)

**Typografie:**
- `font-heading` (DM Serif Display oder Briefing-Font)
- `font-body` (Source Sans 3 oder Briefing-Font)

**Abstände:**
- `space-section` (80)
- `space-section-mobile` (60)

**Praxisdaten:**
- `praxis-name`
- `praxis-telefon` (z.B. +43 1 XXX XX XX)
- `praxis-telefon-link` (z.B. tel:+431XXXXXXX)

### Schritt 2: Breakpoints konfigurieren

`Divi > Theme Options > Responsive`

Werte setzen:
- Phone: 320px
- Phone Wide: 480px
- Tablet: 768px
- Tablet Wide: 980px
- Desktop: 1024px
- Widescreen: 1280px
- Ultra Wide: 1440px

### Schritt 3: Option Group Presets anlegen

In einem beliebigen Modul > Advanced > Presets > Neues Preset.
Oder: Divi Preset Manager.

**Typography Presets:**
- `heading-h1`: DM Serif Display, clamp(1.75rem, 1.25rem + 2vw, 3rem), line-height 1.2
- `heading-h2`: DM Serif Display, clamp(1.4rem, 1rem + 1.5vw, 2.2rem), line-height 1.25
- `body-base`: Source Sans 3, 16px (mobile) / 18px (desktop), line-height 1.65

**Spacing Presets:**
- `section-padding`: 80px top/bottom (Desktop), 60px (Mobile)

### Schritt 4: Element Presets anlegen

**Button:**
- `btn-primary`: 48px Hoehe, Primaerfarbe, Hover -1px + Shadow
- `btn-secondary`: 48px, Outline 2px, transparentes BG

**Blurb:**
- `proof-chip`: kompakt, Hintergrund neutral-100, Border-Radius 100px
- `card-service`: Border 1px neutral-200, Radius 8px, Padding 20px
- `step-item`: zentriert, Nummer als Kreis

**Toggle:**
- `faq-item`: Accordion-Stil, kein Standard-Arrow

### Schritt 5: Custom CSS einfuegen

Inhalt von `custom-css.css` kopieren nach:
`Divi > Theme Options > Custom CSS`

Oder: nur auf der LP-Seite via Code-Modul einfuegen (sauberer fuer isolierte LPs).

### Schritt 6: Seite aufbauen (Section fuer Section)

Reihenfolge der Modules pro Section: siehe `../../../docs/divi5-fuer-publicitas.md`, Kapitel 11.

### Schritt 7: Schema Markup einfuegen

1. `schema-markup.json` oeffnen
2. `_kombiniertes_beispiel._code` Block nehmen
3. Platzhalter `[IN ECKIGEN KLAMMERN]` mit echten Daten fuellen
4. In `<script type="application/ld+json">` einwickeln
5. In Seiteneinstellungen einfuegen: Seite oeffnen > Zahnrad-Icon > Advanced > Code in `<head>`

### Schritt 8: Sticky Bottom Bar einbauen

Am Seitenende (vor Mini-Footer) ein **Code-Modul** einfuegen:

```html
<div class="sticky-bottom-bar" role="navigation" aria-label="Schnellkontakt">
  <a href="tel:[TELEFONNUMMER]" class="btn-phone" aria-label="Jetzt anrufen: [TELEFONNUMMER]">
    <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor" aria-hidden="true">
      <path d="M6.62 10.79c1.44 2.83 3.76 5.14 6.59 6.59l2.2-2.2c.27-.27.67-.36 1.02-.24 1.12.37 2.33.57 3.57.57.55 0 1 .45 1 1V20c0 .55-.45 1-1 1-9.39 0-17-7.61-17-17 0-.55.45-1 1-1h3.5c.55 0 1 .45 1 1 0 1.25.2 2.45.57 3.57.11.35.03.74-.25 1.02l-2.2 2.2z"/>
    </svg>
    Anrufen
  </a>
  <a href="#section-termin" class="btn-termin">
    Termin anfragen
  </a>
</div>
```

**JavaScript** (am Ende des Code-Moduls oder in main.js):

```html
<script>
  document.body.classList.add('has-sticky-bar');
</script>
```

### Schritt 9: Skip-Link einbauen

Im Global Header Template, **erstes Element** auf der Seite:

```html
<a href="#main-content" class="skip-link">Zum Hauptinhalt springen</a>
```

Und dem `<main>` Element (oder erster Inhalts-Section) die ID `main-content` geben:
In Divi: Section > Advanced > CSS ID > `main-content`

### Schritt 10: Template speichern

`Theme Builder > Template auswaehlen > Save Template`
- Name: `LP Generisch - [Fachrichtung]` (z.B. "LP Generisch - Augenarzt")
- Kategorie: `Landingpage`
- Tag: `Generisch`
- Divi Cloud: **ein** (fuer Wiederverwendung auf anderen Sites)

---

## CTA-Texte (nach Publicitas-Standard)

| Position | Text |
|---|---|
| Hero | Termin zur Abklaerung anfragen |
| Nach Anliegen-Section | Termin zur Abklaerung anfragen |
| Nach Arzt-Section | Beratungstermin vereinbaren |
| Nach Patientenstimmen | Termin anfragen |
| Final CTA | Termin anfragen |
| Sticky Mobile Bar links | Anrufen |
| Sticky Mobile Bar rechts | Termin anfragen |

---

## Accessibility-Checkliste

- [ ] Skip-Link vorhanden und funktioniert (Tab-Taste)
- [ ] Alle Bilder: Alt-Text gesetzt (oder leer bei dekorativen)
- [ ] Focus-Styles sichtbar (alle interaktiven Elemente)
- [ ] Kontrast WCAG AA: 4.5:1 normal, 3:1 gross (>= 18px)
- [ ] Body-Text: min. 16px Mobile, 18px Desktop
- [ ] Sticky Bottom Bar: min. 44px Tap-Target
- [ ] FAQ: Keyboard-navigierbar (Tab + Enter/Space)
- [ ] prefers-reduced-motion: in custom-css.css enthalten
- [ ] Telefon-Link: `href="tel:+43..."` Format
- [ ] ARIA-Label auf Sticky Bottom Bar: `aria-label="Schnellkontakt"`

---

## Performance-Checkliste

- [ ] Dynamic CSS aktiviert: `Divi > Theme Options > Performance`
- [ ] Critical CSS aktiviert (Blog-Modul testen falls vorhanden)
- [ ] Hero-Bild: max. 150 KB WebP
- [ ] Lazy Loading: alle Bilder unterhalb des Folds
- [ ] Hero-Bild: `fetchpriority="high"` gesetzt
- [ ] PageSpeed Mobile: >= 85 (Google PageSpeed Insights)
- [ ] LCP <= 2.5s, CLS <= 0.1

---

## Qualitaetscheck vor Abgabe

- [ ] Mobile-View geprueft (375px)
- [ ] Tablet-View geprueft (768px)
- [ ] Alle CTAs funktionieren
- [ ] Telefon-Links funktionieren (tel:-Protokoll)
- [ ] Google Maps Embed laedt
- [ ] FAQ Accordion oeffnet und schliesst
- [ ] Sticky Bottom Bar auf Mobile sichtbar, auf Desktop versteckt
- [ ] Schema Markup validiert: search.google.com/test/rich-results
- [ ] HTML validiert: validator.w3.org

---

*Abhaengige Dokumente:*
- `../../docs/divi5-fuer-publicitas.md` – Divi 5 Technisches Wissen
- `publicitas-design/docs/plans/2026-03-25-landingpage-generisch-design.md` – Design-Specs
