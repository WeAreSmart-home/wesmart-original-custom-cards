# WeSmart Card (`wesmart-card.js` v1.9.5-exp) — Technical Documentation & Architecture

**[Italiano](#italiano)** | **[English](#english)**

![WeSmart Card All-in-One Visual Configurator](./assets/wesmart-card-configurator.png)

---

<a name="italiano"></a>
## Italiano

Questa guida documenta nel dettaglio l'architettura modulare di **`WeSmart-Card/wesmart-card.js`** (`type: custom:wesmart-card`), che rappresenta il passo evolutivo successivo rispetto alle card standalone precedenti: un **unico file JavaScript** che espone **un'unica card** nel selettore di Home Assistant e permette di scegliere, ottimizzare e configurare ogni tipologia di card (`card_type`) tramite il **Visual Editor GUI** integrato (`<wesmart-card-editor>`).

> **Obiettivo del Progetto**: Portare progressivamente tutte le card del catalogo WeSmart dentro questa nuova architettura All-in-One con configurazione grafica, migliorandole e aggiungendone di nuove.

---

### 1. Architettura Modulare `CARD_TYPES`

All'interno di `wesmart-card.js`, il registro `CARD_TYPES` definisce le tipologie di card selezionabili in cima alla finestra del configuratore visuale:

```js
const CARD_TYPES = [
  { id: 'light',         mode: 'single',  category: 'Lights',   icon: 'mdi:lightbulb-on',         name: 'Light',         sub: 'Singola · Lista · Espandibile' },
  { id: 'button',        mode: 'button',  category: 'Controls', icon: 'mdi:gesture-tap-button',   name: 'Button Pad',    sub: 'Tasto Mixer 1x1 / 2x2 · LED' },
  { id: 'climate',         mode: 'climate',         category: 'Climate', icon: 'mdi:thermostat',                name: 'Climate',         sub: 'Termostato · Modalità & Fan' },
  { id: 'climate-compact', mode: 'climate-compact', category: 'Climate', icon: 'mdi:home-thermometer-outline', name: 'Climate Compact', sub: 'Multi-zona · Step rapidi' },
  { id: 'media-player',    mode: 'media',           category: 'Media',   icon: 'mdi:play-box-multiple-outline', name: 'Media Player',    sub: 'Copertina · Controlli' },
  { id: 'garbage',         mode: 'garbage',         category: 'Casa',    icon: 'mdi:trash-can-outline',  name: 'Garbage',         sub: 'Raccolta differenziata' },
  { id: 'chart',         mode: 'chart',   category: 'Graphs',   icon: 'mdi:chart-areaspline',     name: 'Chart',         sub: 'Grafico Zoom & Tooltip' },
  { id: 'history',       mode: 'history', category: 'Graphs',   icon: 'mdi:chart-timeline',       name: 'History',       sub: 'Storico per ogni riga' },
];
```

#### Adattamento dinamico dell'Editor Visuale (`WeSmartCardEditor`)
Quando l'utente seleziona un `card_type` nel configuratore:
- **Modalità `light`**: mostra il selettore di layout (`Singola`, `Lista`, `Espandibile`), l'orientamento degli slider (`Orizzontale` / `Verticale`) e lo stile card (`Normale` / `Mixer`). In layout `Singola` mostra il selettore entità singola (`domain: light`) e i toggle dedicati agli slider luce (*Luminosità*, *Kelvin*, *Hue RGB*, *Comprimi da spenta*, *Colore Dinamico RGB*).
- **Modalità `button` (Button Pad Mixer)**:
  - Sblocca il selettore entità singola per **tutti i domini** (`light.*`, `scene.*`, `switch.*`, `script.*`, `input_boolean.*`, `button.*`).
  - Mostra i controlli dedicati al tasto fisico da mixer:
    - **Formato & Dimensione (`button_size`)**: `1x1` (`136x136px`), `2x2` (`220x220px`) o `full` (100% larghezza).
    - **Azioni `tap_action` e `hold_action`**: `toggle`, `more-info`, `turn_on`, `turn_off`, `call-service` (con campo servizio personalizzato `tap_service` / `hold_service`), `none`.
    - **Visibilità elementi**: toggle per mostrare/nascondere `show_icon`, `show_name` e `show_state`.
- **Reset Aspetto**: il pulsante `Reset` nell'intestazione della sezione **2. Aspetto** riporta tema, colore accento, sfondo, opacità, bordi, colore dinamico e stile card (`card_style`) ai valori predefiniti.
- **Modalità `climate`**: mostra il selettore entità singola filtrato su `domain: climate` e, nella sezione **3. Controlli & Comportamento**, il passo di regolazione (`temp_step`) e i toggle `show_hvac_modes`, `show_fan_mode`, `show_preset_mode`, `show_humidity`.
- **Modalità `climate-compact`**: mostra l'elenco multi-entità filtrato su `domain: climate` e il passo di regolazione (`temp_step`). Passando a questa modalità, l'editor mantiene solo le entità `climate.*` già presenti nella lista.
- **Layout `Lista` / `Espandibile`**: mostra l'elenco multi-entità con selettore filtrato su `domain: light`; passando a questi layout l'editor mantiene solo le entità `light.*`.
- **Modalità `chart` / `history`**:
  - Sblocca automaticamente il selettore di aggiunta entità su **tutti i domini** di Home Assistant (`sensor.*`, `binary_sensor.*`, `light.*`, `switch.*`, `climate.*`, ecc.).
  - Nelle impostazioni di ciascuna entità della lista, aggiunge il selettore **Colore Entità** (pulsante `Auto` per la rotazione cromatica automatica, 10 swatch rapidi, color picker nativo e campo HEX `#RRGGBB`).
  - Nella sezione **3. Controlli & Comportamento**, sostituisce le opzioni delle luci con i controlli dedicati ai grafici:
    - **Intervallo Temporale (`hours`)**: `1h`, `6h`, `24h`, `7d`
    - **Calcolo Valori Grafico (`aggregation`)**: `Valori Puntuali` (`raw`, ogni variazione istantanea reale ancorata ai bordi temporali) oppure `Media Aggregata` (`avg`, media ponderata nel tempo su intervalli regolari)
    - **Altezza Area Grafico (`height`, px)**: Slider da `60px` a `220px` (modalità `chart`)
    - **Mostra Griglia Orizzontale (`show_grid`)** (modalità `chart`)
    - **Abilita Drag-to-Zoom (`zoom`)** (modalità `chart`)

---

### 2. Ciclo di Vita del Visual Editor in Home Assistant (`getConfigElement`)

```mermaid
sequenceDiagram
    participant User as Utente (Browser)
    participant HA as Home Assistant Dialog
    participant Card as WeSmartCard (wesmart-card)
    participant Editor as WeSmartCardEditor (wesmart-card-editor)

    User->>HA: Clicca "Aggiungi Card" -> "WeSmart Card (All-in-One)"
    HA->>Card: Chiama static getConfigElement()
    Card-->>HA: Restituisce document.createElement('wesmart-card-editor')
    HA->>Editor: Imposta editor.hass = hass
    HA->>Editor: Chiama editor.setConfig(config)
    Editor-->>User: Mostra griglia CARD_TYPES (Light / Button Pad / Climate / Climate Compact / Media Player / Garbage / Chart / History)
    User->>Editor: Clicca un Tipo di Card, sceglie Entità, Opzioni o Colore
    Editor->>HA: Dispara CustomEvent('config-changed', { detail: { config: newConfig } })
    HA->>Card: Chiama card.setConfig(newConfig) (Anteprima Live immediata)
```

---

### 3. Riferimento Parametri (`custom:wesmart-card`)

#### Opzioni Comuni a tutti i `card_type`

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `type` | `string` | **Obbligatorio** | `custom:wesmart-card` |
| `card_type` | `string` | `'light'` | Tipo di card: `'light'` (accetta anche i vecchi `'lights'` / `'lights-expand'`), `'button'`, `'chart'`, `'history'`, `'climate'`, `'climate-compact'`, `'media-player'`, `'garbage'`. |
| `color` | `string` | `'#D97757'` | Colore base esadecimale (`#RRGGBB`) per il motore **InfiniteColor**. |
| `theme` | `string` | `'dark'` | Tema superficie: `'dark'`, `'light'` oppure `'auto'`. |
| `bg_color` | `string` | `null` *(Auto)* | Colore di sfondo personalizzato (`#RRGGBB`) che sovrascrive lo sfondo predefinito del tema e ricalcola il tono delle superfici interne. |
| `bg_opacity` | `number` | `100` | Opacità dello sfondo della card da `0` a `100` (%). A `0%` la card diventa completamente trasparente e rimuove automaticamente anche bordi e ombra. |
| `show_border` | `boolean` | `true` | Mostra o nasconde il contorno e l'ombra esterna della card (a `bg_opacity: 0` viene disattivato automaticamente). |
| `show_footer` | `boolean` | `true` | Mostra o nasconde il footer WeSmart. |
| `card_style` | `string` | `'normal'` | *(`light`, `climate`, `climate-compact`, `media-player`, `garbage`, `chart`, `history`)* Stile grafico: `'normal'` oppure `'mixer'` (tasti con LED a trattino, manopole classiche, fader con meter LED tratteggiato, valori in carattere monospaziato, superfici neutre). Il colore dei LED e dei meter è il **Colore Accento** della card (`color`, oppure il colore della luce con `dynamic_light_color`). Il vecchio valore `'console'` (stile vintage rimosso) viene letto come `'mixer'`. Il pulsante **Reset** nella sezione Aspetto dell'editor riporta tema, colori, sfondo, opacità, bordi e stile ai valori predefiniti. |

#### Opzioni per `card_type: light` (Luce Unificata)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `light_layout` | `string` | `'single'` | Layout: `'single'` (1 luce con slider completi), `'list'` (multi-luce con interruttori) oppure `'expand'` (multi-luce con slider inline per riga). |
| `slider_orientation` | `string` | `'horizontal'` | *(Layout `single` ed `expand`)* `'horizontal'` oppure `'vertical'` (fader verticali affiancati come canali di un mixer). |
| `fader_control` | `string` | `'brightness'` | *(Layout `single`, `slider_orientation: vertical`, `card_style: mixer`)* La card diventa una **strip da mixer**: in alto le manopole, un solo fader, sotto il tasto di accensione. Scegli quale controllo va sul fader: `'brightness'`, `'color_temp'` oppure `'hue'`; gli altri diventano manopole. Se la luce non supporta il controllo scelto si usa il primo disponibile. Per più fader della stessa luce duplica la card e affiancala con un `fader_control` diverso. |
| `strip_header` | `string` | `'name'` | *(Solo strip da mixer verticale)* Cosa mostrare in alto: `'name'` (solo il nome) oppure `'icon'` (solo l'icona). Nella strip non c'è spazio per entrambi. |
| `card_style` | `string` | `'normal'` | `'normal'` oppure `'mixer'` (fader con binario sottile, cursore con linea colorata, scala graduata e meter LED tratteggiato; temperatura colore su manopola; tasti di accensione con LED al posto degli interruttori). |
| `entity` | `string` | **Obbligatorio** *(layout `single`)* | Entità `light.*` (es. `light.soggiorno`). |
| `entities` | `array` | **Obbligatorio** *(layout `list` / `expand`)* | Array di stringhe (`light.id`) o oggetti `{ entity, name, icon }`. |
| `title` | `string` | `'Lights'` | *(Layout `list` / `expand`)* Titolo del gruppo mostrato nell'header. |
| `name` | `string` | `null` | Nome personalizzato. |
| `icon` | `string` | `null` | Icona MDI personalizzata (es. `mdi:floor-lamp`; nei layout multi-luce è l'icona dell'header). |
| `show_brightness` | `boolean` | `true` | Mostra lo slider Luminosità (1–100%). |
| `show_color_temp` | `boolean` | `true` | Mostra lo slider Temperatura Colore (Kelvin), se supportato. |
| `show_color` | `boolean` | `true` | Mostra lo slider Colore RGB (Hue 0–360°), se supportato. |
| `collapse_when_off` | `boolean` | `false` | Nasconde gli slider quando la luce è spenta. |
| `dynamic_light_color` | `boolean` | `false` | Adatta l'accento della card al colore reale RGB della lampadina accesa. |

Compatibilità: `card_type: lights` equivale a `light` con `light_layout: list`; `card_type: lights-expand` equivale a `light` con `light_layout: expand`. La temperatura colore usa `color_temp_kelvin` (gli attributi in mireds restano letti come ripiego per integrazioni datate).

#### Opzioni per `card_type: button` (Button Pad / Tasto Fisico Mixer)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `entity` | `string` | **Obbligatorio** | Qualsiasi entità (`light.*`, `scene.*`, `switch.*`, `script.*`, `input_boolean.*`, `button.*`). |
| `name` | `string` | `null` | Etichetta personalizzata sul tasto. |
| `icon` | `string` | `null` | Icona MDI personalizzata sul tasto. |
| `button_size` | `string` | `'1x1'` | Formato del tasto: `'1x1'` (`136x136px`), `'2x2'` (`220x220px`) oppure `'full'` (100% larghezza). |
| `show_icon` | `boolean` | `true` | Mostra o nasconde l'icona sul tasto. |
| `show_name` | `boolean` | `true` | Mostra o nasconde il nome/etichetta sul tasto (se nascosto, l'icona si centra e si ingrandisce). |
| `show_state` | `boolean` | `true` | Mostra o nasconde la riga di stato sotto al nome. |
| `tap_action` | `string` | `'toggle'` | Azione al tocco breve: `'toggle'`, `'more-info'`, `'turn_on'`, `'turn_off'`, `'call-service'`, `'none'`. |
| `hold_action` | `string` | `'more-info'` | Azione alla pressione prolungata (500ms): `'more-info'`, `'toggle'`, `'turn_on'`, `'turn_off'`, `'call-service'`, `'none'`. |
| `tap_service` | `string` | `null` | Servizio da eseguire se `tap_action: 'call-service'` (es. `'scene.turn_on'`). |
| `hold_service` | `string` | `null` | Servizio da eseguire se `hold_action: 'call-service'` (es. `'script.buonanotte'`). |
| `dynamic_light_color` | `boolean` | `false` | Adatta il colore del LED angolare e dell'icona al colore reale RGB della lampadina accesa. |

#### Opzioni per `card_type: climate` (Termostato)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `entity` | `string` | **Obbligatorio** | Entità `climate.*` (es. `climate.soggiorno`). |
| `name` | `string` | `null` | Nome personalizzato. |
| `icon` | `string` | `null` | Icona MDI personalizzata (di default segue l'azione HVAC: riscaldamento, raffreddamento, inattivo). |
| `temp_step` | `number` | `null` *(Auto)* | Passo dei pulsanti `+ / −` (`0.1`, `0.5`, `1`). Se omesso usa `target_temp_step` dell'entità, altrimenti `0.5` (°C) o `1` (°F). |
| `show_hvac_modes` | `boolean` | `true` | Mostra le pillole delle modalità HVAC supportate (`off`, `heat`, `cool`, `heat_cool`, `auto`, `dry`, `fan_only`). |
| `show_fan_mode` | `boolean` | `true` | Mostra le pillole della ventola (solo se l'entità espone `fan_modes`). |
| `show_preset_mode` | `boolean` | `true` | Mostra le pillole dei preset (solo se l'entità espone `preset_modes`). |
| `show_humidity` | `boolean` | `true` | Mostra l'umidità attuale (solo se l'entità espone `current_humidity`). |
| `card_style` | `string` | `'normal'` | Stile grafico (accetta anche il vecchio nome `climate_style`): `'normal'` (pillole e stepper classici) oppure `'mixer'` (manopola per la temperatura target, trascinabile o regolabile da tastiera, tasti `− / +` ai lati; tasti con LED d'angolo per modalità, ventola e preset; tasto di accensione al posto del toggle). Vale anche per `climate-compact`. |

Comportamento: i tocchi ripetuti su `+ / −` aggiornano subito il valore a schermo e vengono inviati con un'unica chiamata `climate.set_temperature` dopo una breve pausa (circa 650 ms). In modalità `heat_cool` la card mostra due target separati (*Heat to* / *Cool to*) e impedisce che il minimo superi il massimo. Il toggle di accensione riattiva l'ultima modalità HVAC usata.

#### Opzioni per `card_type: climate-compact` (Multi-zona)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `title` | `string` | `'Climate'` | Titolo mostrato nell'header. |
| `icon` | `string` | `'mdi:home-thermometer-outline'` | Icona mostrata nell'header. |
| `entities` | `array` | **Obbligatorio** | Array di stringhe (`climate.id`) o oggetti `{ entity, name, icon }`. |
| `temp_step` | `number` | `null` *(Auto)* | Passo degli stepper in linea (come per `climate`). |

In modalità `heat_cool` lo stepper della riga sposta l'intero intervallo (minimo e massimo insieme).

#### Opzioni per `card_type: media-player` (Media Player)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `entity` | `string` | **Obbligatorio** | Entità `media_player.*`. |
| `name` | `string` | `null` | Nome personalizzato. |
| `icon` | `string` | `null` | Icona MDI personalizzata (di default `mdi:speaker`, `mdi:television` per le TV). |
| `card_style` | `string` | `'normal'` | `'normal'` oppure `'mixer'` (tasti di trasporto con LED, barra di avanzamento con cursore, volume su manopola). |
| `show_artwork` | `boolean` | `true` | Mostra miniatura e sfondo sfocato della copertina. |
| `show_volume` | `boolean` | `true` | Mostra barra volume e tasto muto. |
| `show_shuffle` | `boolean` | `true` | Mostra il tasto Shuffle. |
| `show_repeat` | `boolean` | `true` | Mostra il tasto Repeat (off / tutti / uno). |
| `show_source` | `boolean` | `true` | Mostra il selettore sorgente. |

Ogni controllo appare solo se il dispositivo lo supporta (`supported_features`). Barra di avanzamento e volume sono trascinabili; in stile `mixer` il volume ha anche i tasti `− / +` (passo 5%).

#### Opzioni per `card_type: garbage` (Raccolta Rifiuti)

Non serve nessuna entità, sensore o integrazione: il calendario è parte della configurazione della card. Dall'Editor Visuale si aggiungono, rimuovono e riordinano i tipi di rifiuto e si scelgono i giorni con i tasti Lun–Dom.

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `title` | `string` | `'Raccolta Rifiuti'` | Titolo della card. |
| `icon` | `string` | `'mdi:trash-can-outline'` | Icona dell'header. |
| `remind_hour` | `number` | `18` | Ora (0–23) da cui il ritiro di domani passa a "Esporre adesso" e quello di oggi viene mostrato come ritirato. |
| `card_style` | `string` | `'normal'` | `'normal'` oppure `'mixer'` (riquadri Oggi e Domani colorati per stato, righe e tasti colorati per tipo di rifiuto, LED verde il giorno del ritiro e ambra quando va esposto). |
| `schedule` | `array` | 4 tipi di esempio | Elenco dei tipi di rifiuto (vedi sotto). |

Campi di ogni elemento di `schedule`:

| Campo | Tipo | Default | Descrizione |
|---|---|---|---|
| `name` | `string` | **Obbligatorio** | Nome del rifiuto (es. `Vetro`). |
| `icon` | `string` | `'mdi:trash-can'` | Icona MDI. |
| `waste_color` | `string` | accento card | Colore esadecimale del rifiuto. |
| `days` | `array` / `number` | `[]` | Giorni della settimana: `1` = lunedì … `7` = domenica. |
| `every_weeks` | `number` | `1` | Frequenza: `1` ogni settimana, `2` settimane alterne, fino a `4`. |
| `start_date` | `string` | — | *(Con `every_weeks` > 1)* Una data `YYYY-MM-DD` in cui il ritiro è avvenuto davvero: da lì si contano le settimane. L'editor la imposta in automatico quando scegli la frequenza. |

Lo YAML della card del catalogo (`cards/Garbage`) funziona così com'è: basta usare `type: custom:wesmart-card` con `card_type: garbage`.

#### Opzioni per `card_type: chart` e `card_type: history` (Grafici & Storico)

| Proprietà | Tipo | Default | Descrizione |
|---|---|---|---|
| `title` | `string` | `'Grafico'` / `'History'` | Titolo mostrato nell'header della card. |
| `icon` | `string` | `'mdi:chart-areaspline'` | Icona mostrata nell'header. |
| `entities` | `array` | **Obbligatorio** | Lista di qualsiasi entità (`sensor.*`, `binary_sensor.*`, `light.*`, ecc.) come stringa o oggetto `{ entity, name, icon, color }`. Se `color` (`#RRGGBB`) non è specificato, viene assegnato un colore automatico armonizzato col tema. |
| `aggregation` | `string` | `'raw'` | Metodo di calcolo dei valori sul grafico: `'raw'` (**Valori puntuali** istantanei reali) oppure `'avg'` (**Media ponderata** nel tempo per intervalli regolari: `5m` su 1h, `15m` su 6h, `30m` su 24h, `3h` su 7d). Commutabile anche dal vivo sulla card. |
| `hours` | `number` | `24` | Intervallo temporale iniziale in ore (`1`, `6`, `24`, `168`). |
| `height` | `number` | `100` | *(Solo `chart`)* Altezza in pixel dell'area del grafico SVG (`60` – `220`). |
| `show_grid` | `boolean` | `false` | *(Solo `chart`)* Mostra le linee guida orizzontali dietro il grafico. |
| `zoom` | `boolean` | `true` | *(Solo `chart`)* Abilita il Drag-to-Zoom interattivo col mouse o touch (doppio clic per resettare). |
| `card_style` | `string` | `'normal'` | `'normal'` oppure `'mixer'` (selettori ore e calcolo come tasti, legenda e righe su fondo incassato, timeline più alte con griglia oraria; in `history` ogni riga senza `color` riceve un colore automatico diverso). |

---

### 4. Esempi YAML

Tutte le opzioni sono configurabili dall'Editor Visuale; gli esempi seguenti mostrano il YAML equivalente.

```yaml
# Luce singola con fader verticali in stile Mixer
type: custom:wesmart-card
card_type: light
light_layout: single
entity: light.soggiorno
slider_orientation: vertical
card_style: mixer
```

```yaml
# Gruppo di luci espandibile
type: custom:wesmart-card
card_type: light
light_layout: expand
title: Piano Terra
entities:
  - light.soggiorno
  - entity: light.cucina
    name: Cucina
```

```yaml
# Termostato in stile Mixer
type: custom:wesmart-card
card_type: climate
entity: climate.soggiorno
card_style: mixer
temp_step: 0.5
```

```yaml
# Clima multi-zona
type: custom:wesmart-card
card_type: climate-compact
title: Clima Casa
entities:
  - climate.soggiorno
  - climate.camera
```

```yaml
# Media Player in stile Mixer
type: custom:wesmart-card
card_type: media-player
entity: media_player.soggiorno
card_style: mixer
show_source: true
```

```yaml
# Tasto mixer 2x2 per una scena
type: custom:wesmart-card
card_type: button
entity: scene.cinema
button_size: 2x2
hold_action: more-info
```

```yaml
# Raccolta rifiuti con vetro a settimane alterne
type: custom:wesmart-card
card_type: garbage
title: Raccolta Rifiuti
remind_hour: 19
card_style: mixer
schedule:
  - name: Umido
    icon: mdi:leaf
    waste_color: "#8B5A2B"
    days: [1, 4]
  - name: Plastica
    icon: mdi:recycle
    waste_color: "#F59E0B"
    days: [2]
  - name: Vetro
    icon: mdi:bottle-wine
    waste_color: "#22A06B"
    days: [4]
    every_weeks: 2
    start_date: "2026-12-10"
```

```yaml
# Grafico con due sensori e colore personalizzato
type: custom:wesmart-card
card_type: chart
title: Temperature
hours: 24
entities:
  - sensor.temperatura_soggiorno
  - entity: sensor.temperatura_esterna
    color: "#3B82F6"
```

---

<a name="english"></a>
## English

This guide documents the modular architecture of **`WeSmart-Card/wesmart-card.js`** (`type: custom:wesmart-card`), which represents the next evolutionary step beyond standalone WeSmart cards: a **single JavaScript file** that registers **a single card** in the Home Assistant card picker and lets users select, optimize, and configure every card type (`card_type`) via the built-in **Visual Editor GUI** (`<wesmart-card-editor>`).

> **Project Goal**: Progressively migrate all cards from the WeSmart catalog into this unified All-in-One architecture with graphical configuration, improving existing cards and introducing new ones.

---

### 1. Modular `CARD_TYPES` Architecture

Inside `wesmart-card.js`, the `CARD_TYPES` registry defines the card types selectable at the top of the visual configurator:

```js
const CARD_TYPES = [
  { id: 'light',         mode: 'single',  category: 'Lights',   icon: 'mdi:lightbulb-on',         name: 'Light',         sub: 'Singola · Lista · Espandibile' },
  { id: 'button',        mode: 'button',  category: 'Controls', icon: 'mdi:gesture-tap-button',   name: 'Button Pad',    sub: 'Tasto Mixer 1x1 / 2x2 · LED' },
  { id: 'climate',         mode: 'climate',         category: 'Climate', icon: 'mdi:thermostat',                name: 'Climate',         sub: 'Termostato · Modalità & Fan' },
  { id: 'climate-compact', mode: 'climate-compact', category: 'Climate', icon: 'mdi:home-thermometer-outline', name: 'Climate Compact', sub: 'Multi-zona · Step rapidi' },
  { id: 'media-player',    mode: 'media',           category: 'Media',   icon: 'mdi:play-box-multiple-outline', name: 'Media Player',    sub: 'Copertina · Controlli' },
  { id: 'garbage',         mode: 'garbage',         category: 'Casa',    icon: 'mdi:trash-can-outline',  name: 'Garbage',         sub: 'Raccolta differenziata' },
  { id: 'chart',         mode: 'chart',   category: 'Graphs',   icon: 'mdi:chart-areaspline',     name: 'Chart',         sub: 'Grafico Zoom & Tooltip' },
  { id: 'history',       mode: 'history', category: 'Graphs',   icon: 'mdi:chart-timeline',       name: 'History',       sub: 'Storico per ogni riga' },
];
```

#### Dynamic Adaptation in the Visual Editor (`WeSmartCardEditor`)
When the user selects a `card_type` in the configurator:
- **`light` mode**: displays the layout selector (`Single`, `List`, `Expandable`), slider orientation (`Horizontal` / `Vertical`) and card style (`Normal` / `Mixer`). In the `Single` layout it displays the single-entity picker (`domain: light`) and dedicated light slider toggles (*Brightness*, *Kelvin*, *Hue RGB*, *Collapse when off*, *Dynamic RGB light color*).
- **`button` mode (Button Pad Mixer)**:
  - Unlocks the single-entity picker across **all domains** (`light.*`, `scene.*`, `switch.*`, `script.*`, `input_boolean.*`, `button.*`).
  - Displays physical mixer button controls:
    - **Button Size (`button_size`)**: `1x1` (`136x136px`), `2x2` (`220x220px`), or `full` (100% width).
    - **Tap (`tap_action`) & Hold (`hold_action`) Actions**: `toggle`, `more-info`, `turn_on`, `turn_off`, `call-service` (with custom `tap_service` / `hold_service` inputs), `none`.
    - **Element Visibility**: toggles for `show_icon`, `show_name`, and `show_state`.
- **Appearance Reset**: the `Reset` button in the header of section **2. Appearance** restores theme, accent color, background, opacity, borders, dynamic color and card style (`card_style`) to their defaults.
- **`climate` mode**: displays the single-entity picker filtered to `domain: climate` and, in section **3. Controls & Behavior**, the temperature step (`temp_step`) plus the `show_hvac_modes`, `show_fan_mode`, `show_preset_mode` and `show_humidity` toggles.
- **`climate-compact` mode**: displays the multi-entity list manager filtered to `domain: climate` and the temperature step (`temp_step`). When switching to this mode, the editor keeps only the `climate.*` entities already in the list.
- **`List` / `Expandable` layouts**: display the multi-entity list manager with the entity picker filtered to `domain: light`; when switching to these layouts the editor keeps only `light.*` entities.
- **`chart` / `history` modes**:
  - Automatically unlocks the entity picker across **all Home Assistant domains** (`sensor.*`, `binary_sensor.*`, `light.*`, `switch.*`, `climate.*`, etc.).
  - In each entity's inline edit panel, adds the **Entity Color** picker (`Auto` button for automatic golden-angle palette, 10 quick swatches, native color input, and `#RRGGBB` HEX field).
  - In section **3. Controls & Behavior**, replaces light-specific toggles with chart controls:
    - **Default Time Range (`hours`)**: `1h`, `6h`, `24h`, `7d`
    - **Chart Value Calculation (`aggregation`)**: `Raw Points` (`raw`, instantaneous state changes anchored across the time window) or `Time-Weighted Average` (`avg`, time-weighted bucket averages)
    - **Chart Area Height (`height`, px)**: Slider from `60px` to `220px` (`chart` mode)
    - **Show Horizontal Grid (`show_grid`)** (`chart` mode)
    - **Enable Drag-to-Zoom (`zoom`)** (`chart` mode)

---

### 2. Visual Editor Lifecycle in Home Assistant (`getConfigElement`)

1. **`static getConfigElement()`**: Called by Home Assistant Lovelace when opening the card configuration dialog; returns `document.createElement('wesmart-card-editor')`.
2. **`static getStubConfig(hass, entities)`**: Provides the initial default configuration (`card_type: 'light'`, `color: '#D97757'`, `theme: 'dark'`).
3. **`config-changed` CustomEvent**: Fired by `WeSmartCardEditor` whenever any option is modified, updating the live card preview in real time.

---

### 3. Configuration Parameters Reference (`custom:wesmart-card`)

#### Global Options (Shared across all `card_type` modes)

| Property | Type | Default | Description |
|---|---|---|---|
| `type` | `string` | **Required** | `custom:wesmart-card` |
| `card_type` | `string` | `'light'` | Card mode: `'light'` (legacy `'lights'` / `'lights-expand'` also accepted), `'button'`, `'chart'`, `'history'`, `'climate'`, `'climate-compact'`, `'media-player'`, `'garbage'`. |
| `color` | `string` | `'#D97757'` | Base HEX color (`#RRGGBB`) for the **InfiniteColor** engine. |
| `theme` | `string` | `'dark'` | Surface theme: `'dark'`, `'light'`, or `'auto'`. |
| `bg_color` | `string` | `null` *(Auto)* | Custom background color (`#RRGGBB`) overriding the default theme background and adapting inner surface tones. |
| `bg_opacity` | `number` | `100` | Background opacity from `0` to `100` (%). At `0%` the card becomes completely transparent and automatically removes borders and shadows. |
| `show_border` | `boolean` | `true` | Shows or hides the outer card border and shadow (automatically disabled when `bg_opacity: 0`). |
| `show_footer` | `boolean` | `true` | Shows or hides the bottom WeSmart status bar. |
| `card_style` | `string` | `'normal'` | *(`light`, `climate`, `climate-compact`, `media-player`, `garbage`, `chart`, `history`)* Visual style: `'normal'` or `'mixer'` (keys with dash LED, classic knobs, faders with dashed LED meter, monospaced values, neutral surfaces). LEDs and meters use the card's **Accent Color** (`color`, or the light color with `dynamic_light_color`). The legacy value `'console'` (removed vintage style) is read as `'mixer'`. The **Reset** button in the editor's Appearance section restores theme, colors, background, opacity, borders and style to their defaults. |

#### Options for `card_type: light` (Unified Light)

| Property | Type | Default | Description |
|---|---|---|---|
| `light_layout` | `string` | `'single'` | Layout: `'single'` (1 light with full sliders), `'list'` (multi-light with switches) or `'expand'` (multi-light with inline per-row sliders). |
| `slider_orientation` | `string` | `'horizontal'` | *(`single` and `expand` layouts)* `'horizontal'` or `'vertical'` (vertical faders side by side like mixer channels). |
| `fader_control` | `string` | `'brightness'` | *(`single` layout, `slider_orientation: vertical`, `card_style: mixer`)* The card becomes a **mixer channel strip**: knobs on top, a single fader, the power key below it. Choose which control goes on the fader: `'brightness'`, `'color_temp'` or `'hue'`; the others become knobs. If the light does not support the chosen control, the first available one is used. For several faders of the same light, duplicate the card side by side with a different `fader_control`. |
| `strip_header` | `string` | `'name'` | *(Vertical mixer channel strip only)* What to show at the top: `'name'` (name only) or `'icon'` (icon only). The strip has no room for both. |
| `card_style` | `string` | `'normal'` | `'normal'` or `'mixer'` (faders with a thin groove, cap with a colored line, scale ticks and dashed LED meter; color temperature on a knob; LED power keys instead of switches). |
| `entity` | `string` | **Required** *(`single` layout)* | `light.*` entity ID (e.g. `light.living_room`). |
| `entities` | `array` | **Required** *(`list` / `expand` layouts)* | Array of entity ID strings (`light.id`) or objects `{ entity, name, icon }`. |
| `title` | `string` | `'Lights'` | *(`list` / `expand` layouts)* Group title displayed in the card header. |
| `name` | `string` | `null` | Custom display name override. |
| `icon` | `string` | `null` | Custom MDI icon override (e.g. `mdi:floor-lamp`; header icon in multi-light layouts). |
| `show_brightness` | `boolean` | `true` | Displays the Brightness slider (1–100%). |
| `show_color_temp` | `boolean` | `true` | Displays the Color Temperature slider (Kelvin), if supported. |
| `show_color` | `boolean` | `true` | Displays the RGB Hue slider (0–360°), if supported. |
| `collapse_when_off` | `boolean` | `false` | Collapses all sliders when the light is turned off. |
| `dynamic_light_color` | `boolean` | `false` | Tints the card accent with the real RGB color of the active bulb. |

Compatibility: `card_type: lights` equals `light` with `light_layout: list`; `card_type: lights-expand` equals `light` with `light_layout: expand`. Color temperature uses `color_temp_kelvin` (mired attributes are still read as a fallback for older integrations).

#### Options for `card_type: button` (Button Pad / Physical Mixer Key)

| Property | Type | Default | Description |
|---|---|---|---|
| `entity` | `string` | **Required** | Any entity ID (`light.*`, `scene.*`, `switch.*`, `script.*`, `input_boolean.*`, `button.*`). |
| `name` | `string` | `null` | Custom button label override. |
| `icon` | `string` | `null` | Custom MDI icon override. |
| `button_size` | `string` | `'1x1'` | Button format: `'1x1'` (`136x136px`), `'2x2'` (`220x220px`), or `'full'` (100% width). |
| `show_icon` | `boolean` | `true` | Shows or hides the button icon. |
| `show_name` | `boolean` | `true` | Shows or hides the button name/text (when hidden, the icon automatically centers and scales up). |
| `show_state` | `boolean` | `true` | Shows or hides the status line below the name. |
| `tap_action` | `string` | `'toggle'` | Short press action: `'toggle'`, `'more-info'`, `'turn_on'`, `'turn_off'`, `'call-service'`, `'none'`. |
| `hold_action` | `string` | `'more-info'` | Long press action (500ms): `'more-info'`, `'toggle'`, `'turn_on'`, `'turn_off'`, `'call-service'`, `'none'`. |
| `tap_service` | `string` | `null` | Service to call when `tap_action: 'call-service'` (e.g. `'scene.turn_on'`). |
| `hold_service` | `string` | `null` | Service to call when `hold_action: 'call-service'` (e.g. `'script.goodnight'`). |
| `dynamic_light_color` | `boolean` | `false` | Tints the corner LED and icon with the real RGB color of the active bulb. |

#### Options for `card_type: climate` (Thermostat)

| Property | Type | Default | Description |
|---|---|---|---|
| `entity` | `string` | **Required** | A `climate.*` entity (e.g. `climate.living_room`). |
| `name` | `string` | `null` | Custom display name. |
| `icon` | `string` | `null` | Custom MDI icon (by default it follows the HVAC action: heating, cooling, idle). |
| `temp_step` | `number` | `null` *(Auto)* | Step of the `+ / −` buttons (`0.1`, `0.5`, `1`). When omitted, the entity's `target_temp_step` is used, otherwise `0.5` (°C) or `1` (°F). |
| `show_hvac_modes` | `boolean` | `true` | Shows pills for the supported HVAC modes (`off`, `heat`, `cool`, `heat_cool`, `auto`, `dry`, `fan_only`). |
| `show_fan_mode` | `boolean` | `true` | Shows fan pills (only if the entity exposes `fan_modes`). |
| `show_preset_mode` | `boolean` | `true` | Shows preset pills (only if the entity exposes `preset_modes`). |
| `show_humidity` | `boolean` | `true` | Shows the current humidity (only if the entity exposes `current_humidity`). |
| `card_style` | `string` | `'normal'` | Visual style (the legacy name `climate_style` is still accepted): `'normal'` (classic pills and steppers) or `'mixer'` (knob for the target temperature, draggable or keyboard-adjustable, with `− / +` keys at its sides; keys with corner LEDs for mode, fan and preset; power key instead of the toggle). Also applies to `climate-compact`. |

Behavior: repeated taps on `+ / −` update the displayed value immediately and are sent as a single `climate.set_temperature` call after a short pause (about 650 ms). In `heat_cool` mode the card shows two separate setpoints (*Heat to* / *Cool to*) and keeps the low setpoint below the high one. The power toggle restores the last HVAC mode used.

#### Options for `card_type: climate-compact` (Multi-zone)

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `'Climate'` | Header title. |
| `icon` | `string` | `'mdi:home-thermometer-outline'` | Header icon. |
| `entities` | `array` | **Required** | Array of entity ID strings (`climate.id`) or objects `{ entity, name, icon }`. |
| `temp_step` | `number` | `null` *(Auto)* | Step of the inline steppers (same as `climate`). |

In `heat_cool` mode the row stepper shifts the whole range (low and high together).

#### Options for `card_type: media-player` (Media Player)

| Property | Type | Default | Description |
|---|---|---|---|
| `entity` | `string` | **Required** | A `media_player.*` entity. |
| `name` | `string` | `null` | Custom display name. |
| `icon` | `string` | `null` | Custom MDI icon (defaults to `mdi:speaker`, `mdi:television` for TVs). |
| `card_style` | `string` | `'normal'` | `'normal'` or `'mixer'` (LED transport keys, progress bar with cap, volume on a knob). |
| `show_artwork` | `boolean` | `true` | Shows the artwork thumbnail and blurred background. |
| `show_volume` | `boolean` | `true` | Shows the volume bar and mute key. |
| `show_shuffle` | `boolean` | `true` | Shows the Shuffle key. |
| `show_repeat` | `boolean` | `true` | Shows the Repeat key (off / all / one). |
| `show_source` | `boolean` | `true` | Shows the source selector. |

Each control appears only if the device supports it (`supported_features`). Progress and volume bars are draggable; in `mixer` style the volume also has `− / +` keys (5% step).

#### Options for `card_type: garbage` (Waste Collection)

No entity, sensor or integration is needed: the schedule is part of the card configuration. In the Visual Editor you add, remove and reorder waste types and pick the days with the Mon–Sun keys.

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `'Raccolta Rifiuti'` | Card title. |
| `icon` | `string` | `'mdi:trash-can-outline'` | Header icon. |
| `remind_hour` | `number` | `18` | Hour (0–23) from which tomorrow's pickup turns into "Put out now" and today's is shown as collected. |
| `card_style` | `string` | `'normal'` | `'normal'` or `'mixer'` (Today and Tomorrow tiles colored by status, rows and keys colored per waste type, green LED on collection day and amber when it must be put out). |
| `schedule` | `array` | 4 sample types | List of waste types (see below). |

Fields of each `schedule` item:

| Field | Type | Default | Description |
|---|---|---|---|
| `name` | `string` | **Required** | Waste type name (e.g. `Glass`). |
| `icon` | `string` | `'mdi:trash-can'` | MDI icon. |
| `waste_color` | `string` | card accent | Hex color of the waste type. |
| `days` | `array` / `number` | `[]` | Weekdays: `1` = Monday … `7` = Sunday. |
| `every_weeks` | `number` | `1` | Frequency: `1` every week, `2` alternate weeks, up to `4`. |
| `start_date` | `string` | — | *(With `every_weeks` > 1)* A `YYYY-MM-DD` date on which a pickup actually happened: weeks are counted from there. The editor sets it automatically when you choose the frequency. |

YAML from the catalog card (`cards/Garbage`) works as is: just use `type: custom:wesmart-card` with `card_type: garbage`.

#### Options for `card_type: chart` & `card_type: history` (Graphs & History)

| Property | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | `'Grafico'` / `'History'` | Header title. |
| `icon` | `string` | `'mdi:chart-areaspline'` | Header icon. |
| `entities` | `array` | **Required** | List of any entities (`sensor.*`, `binary_sensor.*`, `light.*`, etc.) as strings or `{ entity, name, icon, color }` objects. If `color` (`#RRGGBB`) is omitted, an automatic theme-harmonized color is assigned. |
| `aggregation` | `string` | `'raw'` | Value calculation mode: `'raw'` (instantaneous **Raw points**) or `'avg'` (**Time-weighted average** grouped by interval: `5m` for 1h, `15m` for 6h, `30m` for 24h, `3h` for 7d). Can also be toggled live on the card. |
| `hours` | `number` | `24` | Default time range in hours (`1`, `6`, `24`, `168`). |
| `height` | `number` | `100` | *(`chart` only)* Height in pixels of the SVG chart area (`60` – `220`). |
| `show_grid` | `boolean` | `false` | *(`chart` only)* Renders horizontal guide lines behind the chart. |
| `zoom` | `boolean` | `true` | *(`chart` only)* Enables interactive mouse/touch Drag-to-Zoom (double-click to reset). |
| `card_style` | `string` | `'normal'` | `'normal'` or `'mixer'` (hour and calculation selectors as keys, legend and rows on recessed wells, taller timelines with an hour grid; in `history` each row without `color` gets its own automatic color). |

---

### 4. YAML Examples

Every option can be set from the Visual Editor; the examples below show the equivalent YAML.

```yaml
# Single light with vertical faders in Mixer style
type: custom:wesmart-card
card_type: light
light_layout: single
entity: light.living_room
slider_orientation: vertical
card_style: mixer
```

```yaml
# Expandable light group
type: custom:wesmart-card
card_type: light
light_layout: expand
title: Ground Floor
entities:
  - light.living_room
  - entity: light.kitchen
    name: Kitchen
```

```yaml
# Thermostat in Mixer style
type: custom:wesmart-card
card_type: climate
entity: climate.living_room
card_style: mixer
temp_step: 0.5
```

```yaml
# Multi-zone climate
type: custom:wesmart-card
card_type: climate-compact
title: Home Climate
entities:
  - climate.living_room
  - climate.bedroom
```

```yaml
# Media Player in Mixer style
type: custom:wesmart-card
card_type: media-player
entity: media_player.living_room
card_style: mixer
show_source: true
```

```yaml
# 2x2 mixer key for a scene
type: custom:wesmart-card
card_type: button
entity: scene.cinema
button_size: 2x2
hold_action: more-info
```

```yaml
# Waste collection with glass on alternate weeks
type: custom:wesmart-card
card_type: garbage
title: Waste Collection
remind_hour: 19
card_style: mixer
schedule:
  - name: Organic
    icon: mdi:leaf
    waste_color: "#8B5A2B"
    days: [1, 4]
  - name: Plastic
    icon: mdi:recycle
    waste_color: "#F59E0B"
    days: [2]
  - name: Glass
    icon: mdi:bottle-wine
    waste_color: "#22A06B"
    days: [4]
    every_weeks: 2
    start_date: "2026-12-10"
```

```yaml
# Chart with two sensors and a custom color
type: custom:wesmart-card
card_type: chart
title: Temperature
hours: 24
entities:
  - sensor.living_room_temperature
  - entity: sensor.outdoor_temperature
    color: "#3B82F6"
```
