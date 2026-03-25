# Divi 5 fuer Publicitas – Technisches Wissensdokument

*Relevante Divi 5 Funktionen fuer Arztpraxis-Landingpages*
*Stand: Maerz 2026*

---

## 1. Architektur-Ueberblick

### Das 3-Schichten-Design-System

```
Layer 3: Element Presets
         (gespeicherte Styles pro Modul-Typ: Button, Card, etc.)
         |
Layer 2: Option Group Presets
         (Cross-Element: Typography, Spacing, Borders, Shadows)
         |
Layer 1: Design Variables
         (Farben, Fonts, Zahlen, Bilder, URLs, Text)
```

**Empfohlene Reihenfolge beim Einrichten:**
1. Theme Customizer (Fonts global setzen)
2. Design Variables anlegen
3. Option Group Presets definieren
4. Element Presets erstellen
5. Theme Builder Templates aufbauen
6. Divi Library aufbauen

---

## 2. Design Variables

### Was sind Design Variables?

No-Code Design Tokens. Aenderungen an einer Variable propagieren sich automatisch
auf alle Elemente, die diese Variable verwenden.

### 6 Variable-Typen

| Typ | Verwendung fuer uns |
|---|---|
| **Color** | Primaer-, Sekundaer- und Neutralfarben |
| **Font** | Heading-Font, Body-Font |
| **Number** | Section-Padding (80px/60px), Button-Hoehe (48px), Radien |
| **Text** | Praxisname, Telefonnummer (wiederverwendbar) |
| **Image** | Arztfoto, Logo |
| **URL** | Telefon-Link (tel:+43...), externe Links |

Zusaetzlich: **Relative Colors** (automatisch hellere/dunklere Varianten einer Farbe)
und **Advanced Units** (Nummer + Einheit kombiniert, z.B. `80px`).

### Variable anlegen

`Divi > Theme Options > Design Variables > + Variable`

Oder direkt im Element: Auf das dynamische Content-Icon klicken.

### Variable zuweisen

In jedem Feld mit Farb-/Schrift-/Zahlen-Input: Icon "Dynamic Content" anklicken,
dann gewuenschte Variable auswaehlen.

### Unsere Publicitas-Standard-Variables

```
-- Farben --
color-primary         Color    (praxisspezifisch)
color-secondary       Color    (praxisspezifisch)
color-neutral-50      Color    #F9FAFB
color-neutral-100     Color    #F3F4F6
color-neutral-200     Color    #E5E7EB
color-neutral-500     Color    #6B7280
color-neutral-900     Color    #111827
color-text            Color    #111827
color-text-muted      Color    #6B7280
color-bg              Color    #FFFFFF
color-bg-alt          Color    #F9FAFB
color-error           Color    #C53030
color-success         Color    #2F855A

-- Typografie --
font-heading          Font     DM Serif Display
font-body             Font     Source Sans 3

-- Abstände --
space-section-desktop Number  80
space-section-mobile  Number  60
space-container-max   Number  1200

-- Komponenten --
button-height         Number  48
button-radius         Number  4
card-radius           Number  8
transition-normal     Text    300ms ease

-- Praxisdaten (pro Auftrag) --
praxis-name           Text    [Name der Praxis]
praxis-telefon        Text    +43 1 XXX XX XX
praxis-telefon-link   URL     tel:+431XXXXXXX
praxis-adresse        Text    [Adresse]
```

---

## 3. Option Group Presets

### Was sind Option Group Presets?

Gespeicherte Stilgruppen, die **quer ueber alle Modul-Typen** wiederverwendet werden
koennen. Einmal aendern = ueberall aktualisiert.

### 5 Option Group Preset-Typen

- **Typography** (Font, Groesse, Gewicht, Zeilenhoehe, Abstand)
- **Spacing** (Padding, Margin)
- **Borders** (Breite, Farbe, Radius, Stil)
- **Shadows** (Box Shadow, Text Shadow)
- **Transforms** (Scale, Rotate, Translate)

### Unsere Standard-Typography-Presets

```
heading-h1    DM Serif Display, clamp(1.75rem, 1.25rem + 2vw, 3rem), 1.2 line-height
heading-h2    DM Serif Display, clamp(1.4rem, 1rem + 1.5vw, 2.2rem), 1.25 line-height
heading-h3    Source Sans 3, clamp(1.1rem, 0.9rem + 0.8vw, 1.5rem), 1.3 line-height
body-base     Source Sans 3, 16px mobile / 18px desktop, 1.65 line-height
body-small    Source Sans 3, 14px, 1.5 line-height
```

### Unsere Standard-Spacing-Presets

```
section-padding     80px top/bottom desktop, 60px mobile
content-padding     40px top/bottom desktop, 32px mobile
card-padding        24px alle Seiten
button-padding      0px top/bottom (Hoehe via height), 24px links/rechts
```

---

## 4. Element Presets

### Was sind Element Presets?

Gespeicherte komplette Styles fuer einen Modul-Typ (z.B. "alle primaeren Buttons").
Aenderungen am Preset aktualisieren alle verlinkten Instanzen seitenuebergreifend.

### 3 Preset-Typen

- **Default Preset** – wird automatisch auf alle neuen Elemente dieses Typs angewandt
- **Element Preset** – benannte Variante, manuell auswaehlen
- **Option Group Preset** – s.o., cross-element

### Unsere Standard-Presets

| Preset-Name | Modul-Typ | Beschreibung |
|---|---|---|
| btn-primary | Button | 48px, Primaerfarbe, Hover -1px + Shadow |
| btn-secondary | Button | 48px, Outline 2px Primaerfarbe, transparent BG |
| btn-phone | Button | 48px, Gruentoene, Tel-Icon |
| card-service | Blurb | Service-Kachel, 8px Radius, Border |
| card-testimonial | Testimonial | Sternbewertung, kein Foto, Anonym |
| proof-chip | Blurb | Kompaktes Info-Chip, Icon + Zahl + Label |
| section-hero | Section | Padding 80px, Hintergrundbild-Optionen |
| section-standard | Section | Padding 80px desktop / 60px mobile |
| section-alt | Section | Wie standard, aber BG-Alt Farbe |
| trust-bar | Row | Kompakt, 64px Hoehe, flex-wrap |
| step-item | Blurb | Nummeriertes Schritt-Element |
| faq-item | Toggle | Accordion-Style |

---

## 5. Responsive System

### 7 Breakpoints (min-width System)

| Breakpoint | Standard-Wert | Publicitas-Mapping |
|---|---|---|
| Phone | 0px | 320px+ (unser Mobile default) |
| Phone Wide | 480px | Zwischenstufe |
| Tablet | 768px | unser Tablet |
| Tablet Wide | 980px | Zwischenstufe |
| Desktop | 1024px | unser Desktop |
| Widescreen | 1280px | Zwischenstufe |
| Ultra Wide | 1440px | unser Wide |

**Tipp:** Die 4 Zwischenstufen koennen auf unsere 4 Standard-Breakpoints gesetzt werden.
Das ergibt: 320, 768, 1024, 1440 – exakt unser System.

### Responsive Editor

- Alle Geraete-spezifischen und Hover-Settings in einem Panel
- Flexbox-Reihenfolge pro Breakpoint aenderbar (z.B. Bild/Text Reihenfolge tauschen)
- Global (siteweite Breakpoints) einstellbar unter `Divi > Theme Options > Responsive`

---

## 6. Custom CSS in Divi 5

### Wo wird Custom CSS eingefuegt?

**Modul-Level** (Hauptmethode):
`Modul-Einstellungen > Advanced Tab > Custom CSS`

Zwei Methoden:

**Methode 1 – Free-Form CSS** (vollstaendige CSS-Bloecke):
```css
selector h1 { color: red; }
selector { display: grid; grid-template-columns: repeat(2, 1fr); }
```
Das `selector` Keyword = das aktuelle Element.

**Methode 2 – Module Elements** (nur CSS-Properties, kein Selektor):
```css
color: red;
line-height: 2em;
opacity: 80%;
```
Universelle Bereiche: `Before`, `Main Element`, `After`.

**Globales CSS:**
`Divi > Theme Options > Custom CSS` oder `Divi > Theme Customizer > Additional CSS`

### CSS Custom Properties (CSS Variables)

Divi 5 unterstuetzt CSS Custom Properties neben Design Variables.

Globale Custom Properties definieren in:
`Divi > Theme Options > Custom CSS` oder via Code-Block-Modul

```css
:root {
  --color-primary: #2E6B7E;
  --space-section: 80px;
  --font-heading: 'DM Serif Display', Georgia, serif;
}
```

**Wichtig:** Design Variables und CSS Custom Properties koennen kombiniert werden.
Design Variables fuer den visuellen Builder, CSS Custom Properties fuer
komplexere Styles (Animationen, Pseudo-Elemente, etc.).

### Klassen und IDs

Im Advanced Tab > CSS ID und CSS Class:
- ID: eindeutig, fuer Anchor-Links (#section-termin)
- Klasse: wiederverwendbar, fuer gemeinsames Styling

---

## 7. Module Groups

### Was sind Module Groups?

Leichtgewichtige div-Container zum Gruppieren von Modulen.
Erstellt einen wiederverwendbaren Composite-Block.

### Erstellen

- `Ctrl/Cmd + G` auf ausgewaehlten Modulen
- Oder: "Group Module" aus dem Modul-Menu
- Layout-Optionen: Block, Flex, Grid
- In Divi Library oder Divi Cloud speicherbar

### Verwendung fuer uns

| Group-Name | Inhalt | Einsatz |
|---|---|---|
| proof-chips | 3x Blurb (Icon + Zahl + Label) | Hero Section |
| trust-bar | 5x Blurb (Logo/Icon + Text) | Trust Bar Section |
| step-prozess | 3x Blurb (Nummer + Titel + Text) | Ablauf Section |
| arzt-card | Bild + Text + Qualifikationen | Arzt Section |
| cta-block | Testimonial + Button + Telefon | Final CTA |
| sticky-bottom | 2x Button (Anrufen + Termin) | Mobile Bottom Bar |

---

## 8. Theme Builder Templates

### Template-Typen

- Global Header / Global Footer
- Posts (einzelne Beitraege)
- Categories / Tags / Authors
- Search / 404
- WooCommerce-Seiten
- **Custom Templates** (unsere Landingpages)

### Workflow: Template erstellen und speichern

1. `Divi > Theme Builder > Add New Template`
2. Seite aufbauen
3. `Save Template`-Icon klicken
4. Optional: `Save to Divi Cloud` aktivieren
5. Kategorien und Tags vergeben (z.B. "Landingpage", "Generisch")

### Export/Import (JSON)

**Export:**
`Theme Builder > Portability-Icon > Export Tab`
- "Export All Templates" oder Einzelauswahl
- Ergebnis: `.json` Datei (enthaelt alle Assets)

**Import:**
`Theme Builder > Portability-Icon > Import Tab`
- JSON-Datei auswaehlen
- Import-Optionen konfigurieren

### Divi Cloud

- Verknuepft mit Elegant Themes-Lizenz
- Zugriff von jeder lizenzierten WordPress-Installation
- Kein manuelles Export/Import zwischen Sites noetig
- Templates, Sections, Rows, Modules speicherbar

---

## 9. Performance

### Dynamic Framework

Laedt nur JS/CSS fuer Module, die auf der jeweiligen Seite vorhanden sind.
Baseline JS: 45 KB (statt 276 KB in Divi 4).

### Critical CSS

- Automatische Above-the-Fold CSS-Priorisierung
- Aktivieren: `Divi > Theme Options > General > Performance > Dynamic CSS`
- Non-critical CSS wird verzooegert geladen
- **Bekanntes Problem:** Kann Blog-Module in Grid-Layout brechen

### Performance-Einstellungen empfehlen

`Divi > Theme Options > General > Performance`:
- Dynamic CSS: **Ein**
- Dynamic JS Libraries: **Ein**
- Critical CSS: **Ein** (testen ob Blog-Modul nicht betroffen)
- Lazy Loading: **Ein**

### Fuer LCP-Optimierung

- Hero-Bild: `fetchpriority="high"` via Custom HTML wrapper setzen
- Bildgroesse: max. 150 KB WebP
- Srcset: ueber Divi responsive Bilder oder Custom Code

---

## 10. Accessibility (Manuelle Massnahmen)

Divi 5 hat kaum native WCAG-Features. Alles muss manuell umgesetzt werden.

### Skip-Link (Pflicht)

Im Global Header Template, Custom HTML Before der ersten Section:
```html
<a href="#main-content" class="skip-link">Zum Hauptinhalt springen</a>
```

CSS dazu (in Global Custom CSS):
```css
.skip-link {
  position: absolute;
  top: -100%;
  left: 0;
  padding: 8px 16px;
  background: var(--color-primary);
  color: #fff;
  z-index: 9999;
  transition: top 200ms ease;
}
.skip-link:focus {
  top: 0;
}
```

### Focus-Styles

```css
:focus-visible {
  outline: 3px solid var(--color-primary);
  outline-offset: 2px;
}
```

### prefers-reduced-motion

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

### ARIA via Custom HTML

Im Advanced Tab "Before HTML" oder "After HTML" fuer ARIA-Attribute.

Beispiel Trust Bar mit ARIA:
```html
<section aria-label="Vertrauenssignale und Zertifizierungen">
```

### Bildalt-Texte

Jedes Bild-Modul in Divi hat ein "Alt Text"-Feld.
**Pflicht:** Beschreibender Alt-Text bei allen informativen Bildern.
**Decorativ:** Alt-Feld leer lassen (Divi setzt dann kein alt-Attribut).

---

## 11. Section-zu-Modul Mapping (Generische LP)

| Section | Divi 5 Umsetzung |
|---|---|
| Mini-Header | Theme Builder Header: Row (2 Spalten): Logo-Modul + Row(Tel-Button + CTA-Button) |
| Hero | Fullwidth Section > Row 2 Spalten: Text-Modul (H1 + Sub + Proof Chips) + Bild-Modul |
| Trust Bar | Section > Row: 5x Blurb-Modul (horizontal) |
| Haeufige Anliegen | Section > Row: 4-6x Blurb-Modul (Grid, 2er-Spalten) |
| Arzt-Vorstellung | Section > Row 2 Spalten: Bild-Modul + (Text-Modul + Testimonial-Modul) |
| Ablauf Ersttermin | Section > Row: 3x Blurb-Modul (Nummer + Titel + Text) |
| Patientenstimmen | Section: 2-3x Testimonial-Modul + Counter-Modul (Google Score) |
| Standort | Section > Row 2 Spalten: Text-Modul + Map-Modul |
| FAQ | Section: Toggle-Modul (Accordion) |
| Final CTA | Section > Row 2 Spalten: Testimonial-Modul + (Button + Tel-Text) |
| Sticky Bottom Bar | Code-Modul mit Fixed CSS (Position fixed, bottom 0) |
| Mini-Footer | Theme Builder Footer: Row: Text "Datenschutz / Impressum" |

---

## 12. Gotchas und Einschraenkungen

- **Third-Party Plugins im Compatibility-Mode** laden Divi 4 UND 5 Framework = doppelte Ladezeit. Nur Divi-5-native Plugins verwenden.
- **Accessibility** muss komplett manuell implementiert werden.
- **WPML** hat bekannte Probleme mit Dynamic Content und Loop Builder.
- **Critical CSS** kann Blog-Modul im Grid-Layout brechen – testen.
- **Divi 5.1** (Maerz 2026) ist aktuell; weitere Bugfixes laufen.
- **Custom CSS `selector`-Keyword** funktioniert nur in Free-Form CSS (nicht in Module Elements).
- **Preset-Aenderungen** aktualisieren alle verlinkten Instanzen – immer pruefe wer gelinkt ist bevor Aenderungen gemacht werden.

---

*Quellen: elegantthemes.com/documentation, help.elegantthemes.com, 16wells.github.io/divi-docs*
*Stand: Maerz 2026 (Divi 5.1)*
