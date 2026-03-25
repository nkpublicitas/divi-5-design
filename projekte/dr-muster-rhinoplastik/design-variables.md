# Design Variables: Dr. Thomas Muster – Rhinoplastik LP

*Aus Stitch-Export extrahiert. In Divi einrichten unter: Divi > Theme Options > Design Variables*

---

## Farben

| Variable | Typ | Wert | Verwendung |
|---|---|---|---|
| `color-primary` | Color | `#2C2C2C` | Anthrazit, Buttons, Header, Text |
| `color-accent` | Color | `#C9A84C` | Gold, Akzente, Icons, Hover |
| `color-bg` | Color | `#FFFFFF` | Standard-Hintergrund |
| `color-bg-alt` | Color | `#F9F9F9` | Alternierende Sections |
| `color-surface` | Color | `#FDF8F8` | Subtle warm surface |
| `color-surface-container` | Color | `#F1EDEC` | Trust Bar, Testimonials BG |
| `color-surface-container-low` | Color | `#F7F2F2` | Arzt-Profil BG, Hover-States |
| `color-text` | Color | `#1C1B1B` | Haupttext |
| `color-text-muted` | Color | `#5F5E5E` | Sekundaertext, Beschreibungen |
| `color-border` | Color | `rgba(116, 120, 118, 0.2)` | Subtile Trennlinien (outline-variant/20) |

### Relative Colors (in Divi anlegen)

| Variable | Basis | Anpassung |
|---|---|---|
| `color-primary-hover` | `color-accent` | Gold als Hover fuer Primary Buttons |
| `color-accent-hover` | `color-primary` | Anthrazit als Hover fuer Gold Buttons |

---

## Typografie

| Variable | Typ | Wert |
|---|---|---|
| `font-heading` | Font | Noto Serif |
| `font-body` | Font | Manrope |

### Typography Presets (ueberschreiben die generischen)

```
heading-h1    Noto Serif, 700, clamp(2.5rem, 2rem + 2.5vw, 4.5rem), line-height 1.1
heading-h2    Noto Serif, 700, clamp(1.5rem, 1.2rem + 1.5vw, 2.5rem), line-height 1.2
heading-h3    Noto Serif, 700, clamp(1.1rem, 0.9rem + 0.8vw, 1.25rem), line-height 1.3
body-base     Manrope, 400, 14px-16px, line-height 1.65
body-small    Manrope, 600, 10px, uppercase, tracking 0.2em
label-gold    Manrope, 600, 12px, uppercase, tracking 0.2em, color gold
```

---

## Abstaende

| Variable | Typ | Wert Desktop | Wert Mobile |
|---|---|---|---|
| `space-section` | Number | 96 (py-24 = 6rem) | 64 |
| `space-container-max` | Number | 1280 (max-w-7xl) | - |
| `space-content-gap` | Number | 48 (gap-12) | 32 |

---

## Komponenten

| Variable | Typ | Wert |
|---|---|---|
| `button-radius` | Number | 0 |
| `card-radius` | Number | 0 |
| `transition-speed` | Text | 500ms |
| `transition-buttons` | Text | all 300ms |

---

## Praxisdaten

| Variable | Typ | Wert |
|---|---|---|
| `praxis-name` | Text | Ordination Dr. Thomas Muster |
| `praxis-name-kurz` | Text | Dr. Thomas Muster |
| `praxis-telefon` | Text | +43 1 513 22 33 |
| `praxis-telefon-link` | URL | tel:+4315132233 |
| `praxis-buchung-url` | URL | https://www.doctolib.at/plastischer-chirurg/wien/thomas-muster |
| `praxis-buchung-name` | Text | Doctolib |
| `praxis-adresse` | Text | Wollzeile 33/12, 1010 Wien |
