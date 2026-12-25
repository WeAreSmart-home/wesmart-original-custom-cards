# Changelog — WeSmart Card

[Italiano](#italiano) · [English](#english)

<a name="italiano"></a>
## Italiano

### v1.9.5-exp — Stile Mixer

Lo stile **Console Vintage** è stato rimosso e sostituito dal nuovo stile **Mixer** (`card_style: mixer`). Le configurazioni con `card_style: console` o con il vecchio `climate_style` passano automaticamente allo stile Mixer.

**Stile Mixer**
- Tasti piatti con LED a trattino, fader con scala graduata e meter LED tratteggiato, manopole classiche (cappuccio con indicatore).
- LED, meter e tasti attivi usano il **Colore Accento** della card (anche con il colore dinamico della luce). Superfici neutre per i temi chiaro e scuro.
- Disponibile per `light` (tutti i layout), `climate`, `climate-compact`, `media-player`, `garbage`, `chart` e `history`.

**Manopole**
- Climate: temperatura target su manopola (trascinamento o frecce da tastiera), con i tasti − e + ai lati. In `heat_cool` restano i tasti.
- Media player: volume su manopola.
- Luce singola: temperatura colore su manopola.

**Strip da mixer (luce singola, verticale, Mixer)**
- In alto le manopole, un solo fader, sotto il tasto di accensione. Card stretta (3 colonne nella griglia).
- `fader_control`: sceglie il controllo sul fader (`brightness`, `color_temp`, `hue`); gli altri diventano manopole. Per più fader della stessa luce duplica la card.
- `strip_header`: in alto solo il nome (`name`, predefinito) o solo l'icona (`icon`).

**Chart, History, Garbage**
- Chart e History in stile Mixer; nello storico ogni riga senza colore riceve un colore automatico.
- Garbage: riquadri Oggi/Domani colorati in base allo stato e righe con la tinta del tipo di rifiuto.

**Correzioni**
- Lo slider del colore inviava una saturazione errata (`hs_color` con 1 invece di 100).
- Il sottotitolo di Chart e History non aveva stile.

**Aggiornamento**: copia il nuovo `wesmart-card.js` in `/config/www/wesmart-cards/` e cambia la risorsa in `/local/wesmart-cards/wesmart-card.js?v=1.9.5-exp`.

---

<a name="english"></a>
## English

### v1.9.5-exp — Mixer style

The **Vintage Console** style has been removed and replaced by the new **Mixer** style (`card_style: mixer`). Configurations with `card_style: console` or the legacy `climate_style` switch to the Mixer style automatically.

**Mixer style**
- Flat keys with dash LEDs, faders with scale ticks and a dashed LED meter, classic knobs (cap with pointer).
- LEDs, meters and active keys use the card **Accent Color** (dynamic light color too). Neutral surfaces for light and dark themes.
- Available for `light` (all layouts), `climate`, `climate-compact`, `media-player`, `garbage`, `chart` and `history`.

**Knobs**
- Climate: target temperature on a knob (drag or keyboard arrows), with − and + keys at the sides. In `heat_cool` the keys remain.
- Media player: volume on a knob.
- Single light: color temperature on a knob.

**Mixer channel strip (single light, vertical, Mixer)**
- Knobs on top, a single fader, the power key below. Narrow card (3 grid columns).
- `fader_control`: chooses the control on the fader (`brightness`, `color_temp`, `hue`); the others become knobs. For several faders of the same light, duplicate the card.
- `strip_header`: name only (`name`, default) or icon only (`icon`) at the top.

**Chart, History, Garbage**
- Chart and History in Mixer style; in history every row without a color gets an automatic one.
- Garbage: Today/Tomorrow boxes colored by status and rows tinted with the waste type color.

**Fixes**
- The color slider sent a wrong saturation (`hs_color` with 1 instead of 100).
- The Chart and History subtitle had no style.

**Upgrade**: copy the new `wesmart-card.js` to `/config/www/wesmart-cards/` and change the resource to `/local/wesmart-cards/wesmart-card.js?v=1.9.5-exp`.
