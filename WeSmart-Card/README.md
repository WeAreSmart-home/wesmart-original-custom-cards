# WeSmart Card (`wesmart-card.js` v1.9.5-exp) — All-in-One Modular Suite

**[Italiano](#italiano)** | **[English](#english)**

![WeSmart Card All-in-One Visual Configurator](./assets/wesmart-card-configurator.png)

---

<a name="italiano"></a>
## Italiano

**`WeSmart-Card`** rappresenta il passo evolutivo successivo rispetto alle card singole WeSmart: un sistema **All-in-One** per Home Assistant pensato per migliorare, unificare e ottimizzare l'esperienza d'uso grazie a **un solo file `.js` da installare** (`wesmart-card.js`) e a una **finestra di configurazione grafica dedicata (Visual Editor GUI)** ispirata al paradigma *Bubble Card*.

### Visione e Obiettivo del Progetto

Dopo aver consolidato il catalogo delle card standalone (nella cartella `cards/`) e il motore cromatico **InfiniteColor**, l'obiettivo di **`WeSmart-Card`** è:
1. **Configurazione Visuale (Zero YAML obbligatorio)**: configurare qualsiasi card, entità, opzione, **stile di sfondo/trasparenza (`bg_color`, `bg_opacity` 0–100%, rimozione bordi)** e palette cromatica direttamente dall'interfaccia visuale di Home Assistant con anteprima in tempo reale.
2. **Un solo file per tutte le card**: eliminare la necessità di registrare decine di risorse separate in Lovelace; basta installare `wesmart-card.js` e selezionare il **Tipo di Card (`card_type`)** in cima al configuratore.
3. **Migrazione, Ottimizzazione e Nuove Card**: il goal del progetto è portare progressivamente **tutte le card WeSmart** dentro questa nuova architettura All-in-One, migliorandone prestazioni, animazioni e opzioni di personalizzazione, oltre a introdurre nuove tipologie di card.

---

### Tipi di Card Integrati (`card_type` — v1.9.5-exp)

Appena aggiungi **WeSmart Card (All-in-One)** nella tua dashboard, in cima alla finestra di configurazione puoi selezionare tra **8 tipologie**:

| `card_type` | Nome | Descrizione |
|---|---|---|
| **`light`** *(Default)* | **Light (Unificata)** | Un'unica card per le luci con tre layout (`light_layout`): **Singola** (1 luce con slider Luminosità, Temperatura Colore in Kelvin e Colore RGB), **Lista** (multi-luce con interruttore generale e interruttore per riga) ed **Espandibile** (multi-luce con slider inline per riga). Slider orizzontali o verticali (`slider_orientation`) e stile `normal` oppure `mixer` (fader con scala graduata e meter LED tratteggiato, temperatura colore a manopola, tasti con LED; in verticale la luce singola diventa una strip da mixer con un fader a scelta, `fader_control`). I vecchi `card_type: lights` e `lights-expand` restano supportati. |
| **`button`** | **Button Pad (Mixer)** | Tasto fisico da mixer in rilievo 3D (`1x1`, `2x2` o `full`) con **LED luminoso nell'angolo in alto a destra**, compatibile con luci, scene, switch e script, azioni `tap_action` / `hold_action` e visibilità icona/testo/stato personalizzabile. |
| **`chart`** | **Chart (Grafico)** | Grafico interattivo per 1 o più entità sovrapposte con **scala Y condivisa reale** (`min / mid / max`), **colore personalizzabile per singola entità** (`Auto` o HEX/swatch da GUI), commutazione tra **Valori Puntuali (`raw`)** e **Media Ponderata (`avg`)**, Drag-to-Zoom, Tooltip hover e selettori `1h / 6h / 24h / 7d`. |
| **`climate`** | **Climate (Termostato)** | Termostato singolo con temperatura attuale e umidità, regolazione del target con `+ / −` (tocchi rapidi raggruppati in un'unica chiamata), doppio target per la modalità `heat_cool` (*Heat to* / *Cool to*), pillole HVAC, Ventola e Preset. Bagliore arancione in riscaldamento e blu in raffreddamento. Stile selezionabile (`card_style`): `normal` oppure `mixer` (manopola per il target, tasti con LED a trattino). |
| **`climate-compact`** | **Climate Compact (Multi-zona)** | Lista compatta di più termostati: per ogni zona stato attuale, temperatura corrente e stepper del target in linea; riepilogo zone attive nell'header e *More Info* al tocco sulla riga. |
| **`media-player`** | **Media Player** | Copertina con sfondo sfocato, titolo / artista / album, barra di avanzamento trascinabile (seek), Shuffle, Precedente, Play/Pausa, Successivo, Repeat, volume trascinabile con muto, selettore sorgente e tasto di accensione. Ogni controllo compare solo se supportato dal dispositivo. Stile selezionabile: `normal` oppure `mixer` (tasti con LED, volume su manopola e tasti `− / +`). |
| **`garbage`** | **Garbage** | Calendario della raccolta differenziata: in alto i ritiri di oggi e domani affiancati, sotto i prossimi in ordine di data. Per ogni rifiuto scegli nome, icona, colore, giorni della settimana e frequenza (ogni settimana oppure ogni 2, 3 o 4 settimane). Dall'ora di avviso (`remind_hour`, default 18:00) il ritiro di domani diventa "Esporre adesso". **Non richiede sensori né integrazioni**: il calendario si modifica dall'Editor Visuale e viene salvato nella dashboard. Stile `normal` oppure `mixer` (tasti colorati con LED). |
| **`history`** | **History (Storico)** | Lista storica multi-entità dove ogni riga ha il proprio mini-grafico dedicato e colore personalizzabile (curva SVG con `Media · min–max` per sensori numerici, barra timeline con `Attivo X%` per entità binarie). |

---

### Roadmap di Migrazione verso `WeSmart-Card`

| Modulo / Famiglia | Stato in `wesmart-card.js` | Caratteristiche nella Nuova Versione GUI |
|---|---|---|
| **Light (Singola · Lista · Espandibile)** | Disponibile (`v1.7-exp`, unificata) | Un solo tipo con selettore layout, slider orizzontali o verticali, stile Normale o Mixer |
| **Button Pad (Mixer)** | Disponibile (`v1.4-exp`) | Tasto fisico 3D `1x1` / `2x2` / `full`, LED angolare in alto a destra, `tap_action` & `hold_action`, compatibile con luci, scene, switch e script |
| **Chart (Grafico)** | Disponibile (`v1.2+`) | Qualsiasi sensore, scala Y condivisa, calcolo Puntuali/Media, colore per entità da GUI, Drag-to-Zoom, Tooltip, `1h/6h/24h/7d` |
| **History (Storico)** | Disponibile (`v1.2+`) | Mini-grafico linea o barra timeline per riga con colore per entità e statistiche `Media · min–max` / `Attivo %` |
| **Climate & Compact** | Disponibile (`v1.5-exp`) | Termostato singolo e multi-zona, range `heat_cool`, pillole HVAC / Ventola / Preset, step temperatura configurabile da GUI |
| **Sensors & Battery** | In arrivo | Soglie alert visuali, display lineare/circolare/icona da GUI |
| **Doors & Switches** | In arrivo | Sensori porte/finestre e interruttori multi-entità con icone dinamiche |
| **Buttons Bar & Grid** | In arrivo | Creazione visuale di pulsanti rapidi, scene e chiamate servizio |
| **Media Player** | Disponibile (`v1.6-exp`) | Copertina, seek trascinabile, trasporto completo, volume, sorgente, stile Normale o Mixer |
| **Garbage** | Disponibile (`v1.8-exp`) | Calendario raccolta senza integrazioni, frequenza ogni N settimane, editor visuale dei giorni, stile Normale o Mixer |
| **Energy & Weather** | In arrivo | Flussi energetici e meteo configurabili interamente da interfaccia |

---

### Installazione su Home Assistant

#### 1. Copia il file `.js` in una sottocartella ordinata
Dentro la cartella `/config/www/` di Home Assistant, crea la sottocartella `wesmart-cards` e copia al suo interno solo il file `wesmart-card.js`:

```text
/config/www/wesmart-cards/wesmart-card.js
```

#### 2. Aggiungi la Risorsa in Home Assistant
Vai su **Impostazioni → Dashboard → Menu (in alto a destra) → Risorse → Aggiungi risorsa**:

- **URL:** `/local/wesmart-cards/wesmart-card.js?v=1.9.5-exp`
- *Ad ogni aggiornamento del file cambia il numero dopo `?v=` (es. `?v=1.9.6-exp`): così il browser scarica la nuova versione invece di quella in cache.*
- **Tipo di risorsa:** `Modulo JavaScript`

*(Nota: in Home Assistant la cartella fisica `/config/www/` corrisponde sempre all'indirizzo web `/local/`).*

#### 3. Aggiungi la Card dalla Dashboard
1. Apri la Dashboard → **Modifica Dashboard** → **Aggiungi Card**.
2. Cerca e seleziona **WeSmart Card (All-in-One)**.
3. In cima alla finestra dell'Editor Visuale, scegli il **Tipo di Card** (`Light`, `Button Pad`, `Climate`, `Climate Compact`, `Media Player`, `Garbage`, `Chart`, `History`), seleziona le entità e personalizza la palette **InfiniteColor**.

Per i dettagli tecnici e gli esempi YAML completi, consulta [`DOCUMENTATION.md`](./DOCUMENTATION.md). Le novità di ogni versione sono in [`CHANGELOG.md`](./CHANGELOG.md).

---

<a name="english"></a>
## English

**`WeSmart-Card`** is the next evolutionary step beyond standalone WeSmart cards: a unified **All-in-One** system for Home Assistant designed to improve, streamline, and optimize the user experience through **a single `.js` file to install** (`wesmart-card.js`) and a **dedicated graphical configuration window (Visual Editor GUI)** inspired by the *Bubble Card* paradigm.

### Project Vision & Goal

After consolidating the standalone card catalog (in `cards/`) and the **InfiniteColor** dynamic engine, the goal of **`WeSmart-Card`** is:
1. **Visual Configuration (Zero mandatory YAML)**: configure any card, entity, behavior, **card background style/transparency (`bg_color`, `bg_opacity` 0–100%, borderless mode)**, and color palette directly from the Home Assistant visual interface with live preview.
2. **One File, All Cards**: eliminate the need to register dozens of separate Lovelace resources; simply install `wesmart-card.js` and select the **Card Type (`card_type`)** at the top of the visual configurator.
3. **Migration, Optimization & New Cards**: the overarching goal is to progressively bring **all WeSmart cards** into this new All-in-One architecture, enhancing their performance, animations, and customization options, while introducing brand-new card types along the way.

---

### Integrated Card Types (`card_type` — v1.9.5-exp)

When you add **WeSmart Card (All-in-One)** to your dashboard, the top selector in the configuration dialog lets you choose among **8 card types**:

| `card_type` | Name | Description |
|---|---|---|
| **`light`** *(Default)* | **Light (Unified)** | One card for lights with three layouts (`light_layout`): **Single** (1 light with Brightness, Kelvin Color Temperature and RGB Color sliders), **List** (multi-light with master and per-row switches) and **Expandable** (multi-light with inline per-row sliders). Horizontal or vertical sliders (`slider_orientation`) and `normal` or `mixer` style (faders with scale ticks and dashed LED meter, color temperature knob, LED keys; in vertical the single light becomes a mixer channel strip with a selectable fader, `fader_control`). Legacy `card_type: lights` and `lights-expand` are still supported. |
| **`button`** | **Button Pad (Mixer)** | Tactile 3D mixer button (`1x1`, `2x2`, or `full`) with a **recessed top-right corner LED**, compatible with lights, scenes, switches, and scripts, configurable `tap_action` / `hold_action`, and toggleable icon/name/state visibility. |
| **`chart`** | **Chart** | Interactive chart for 1 or multiple overlaid entities featuring a **true shared Y-axis scale** (`min / mid / max`), **per-entity custom colors** (`Auto` or HEX/swatch picker in GUI), **Raw (`raw`) vs Time-Weighted Average (`avg`)** calculation modes, Drag-to-Zoom, hover Tooltip, and `1h / 6h / 24h / 7d` range pills. |
| **`climate`** | **Climate (Thermostat)** | Single thermostat with current temperature and humidity, `+ / −` target stepper (rapid taps are merged into a single service call), dual setpoints for `heat_cool` mode (*Heat to* / *Cool to*), and HVAC, Fan and Preset pills. Orange glow while heating, blue while cooling. Selectable style (`card_style`): `normal` or `mixer` (knob for the target, keys with dash LED). |
| **`climate-compact`** | **Climate Compact (Multi-zone)** | Compact list of multiple thermostats: per-zone status, current temperature and inline target stepper; active-zone summary in the header and *More Info* on row tap. |
| **`media-player`** | **Media Player** | Blurred artwork background, title / artist / album, draggable seek bar, Shuffle, Previous, Play/Pause, Next, Repeat, draggable volume with mute, source selector and power key. Each control appears only if the device supports it. Selectable style: `normal` or `mixer` (LED keys, volume on a knob with `− / +` keys). |
| **`garbage`** | **Garbage** | Waste collection calendar: today's and tomorrow's pickups side by side at the top, upcoming ones below by date. For each waste type you set name, icon, color, weekdays and frequency (every week or every 2, 3 or 4 weeks). From the reminder hour (`remind_hour`, default 18:00) tomorrow's pickup turns into "Put out now". **No sensors or integrations required**: the schedule is edited in the Visual Editor and saved in the dashboard. `normal` or `mixer` style (colored LED keys). |
| **`history`** | **History** | Multi-entity history list where each row displays its own dedicated mini-graph and custom color (SVG area curve with `Average · min–max` for numeric sensors, timeline bar with `Active X%` for binary entities). |

---

### All-in-One Migration Roadmap

| Module / Family | Status in `wesmart-card.js` | New GUI Version Highlights |
|---|---|---|
| **Light (Single · List · Expandable)** | Available (`v1.7-exp`, unified) | One type with layout selector, horizontal or vertical sliders, Normal or Mixer style |
| **Button Pad (Mixer)** | Available (`v1.4-exp`) | 3D physical mixer button (`1x1` / `2x2` / `full`), top-right corner LED, `tap_action` & `hold_action`, supports lights, scenes, switches, and scripts |
| **Chart** | Available (`v1.2+`) | Any sensor domain, shared Y-scale, Raw/Average calculation, per-entity color picker, Drag-to-Zoom, Tooltip, `1h/6h/24h/7d` |
| **History** | Available (`v1.2+`) | Per-row SVG line chart or binary timeline bar with custom entity colors & `Avg · min–max` / `Active %` stats |
| **Climate & Compact** | Available (`v1.5-exp`) | Single and multi-zone thermostat, `heat_cool` range, HVAC / Fan / Preset pills, temperature step configurable from the GUI |
| **Sensors & Battery** | Upcoming | Visual alert thresholds, linear/circular/icon display modes from GUI |
| **Doors & Switches** | Upcoming | Door/window binary sensors and multi-entity switches with dynamic icons |
| **Buttons Bar & Grid** | Upcoming | Visual builder for quick action buttons, scenes, and service calls |
| **Media Player** | Available (`v1.6-exp`) | Artwork, draggable seek, full transport, volume, source, Normal or Mixer style |
| **Garbage** | Available (`v1.8-exp`) | Integration-free collection calendar, every-N-weeks frequency, visual weekday editor, Normal or Mixer style |
| **Energy & Weather** | Upcoming | Energy flow and weather forecast configurable entirely via UI |

---

### Installation in Home Assistant

#### 1. Copy the `.js` file into a clean subfolder
Inside your Home Assistant `/config/www/` directory, create the `wesmart-cards` subfolder and copy `wesmart-card.js` into it:

```text
/config/www/wesmart-cards/wesmart-card.js
```

#### 2. Register the Resource in Home Assistant
Go to **Settings → Dashboards → Menu (top right) → Resources → Add resource**:

- **URL:** `/local/wesmart-cards/wesmart-card.js?v=1.9.5-exp`
- *Whenever you update the file, change the number after `?v=` (e.g. `?v=1.9.6-exp`) so browsers load the new version instead of the cached one.*
- **Resource type:** `JavaScript Module`

*(Note: in Home Assistant the physical folder `/config/www/` always maps to the `/local/` web URL).*

#### 3. Add the Card from the Dashboard UI
1. Open your Dashboard → **Edit Dashboard** → **Add Card**.
2. Search for and select **WeSmart Card (All-in-One)**.
3. At the top of the Visual Editor dialog, choose the **Card Type** (`Light`, `Button Pad`, `Climate`, `Climate Compact`, `Media Player`, `Garbage`, `Chart`, `History`), pick your entities, and customize the **InfiniteColor** palette.

For full technical details and YAML examples, see [`DOCUMENTATION.md`](./DOCUMENTATION.md). What changed in each version is in [`CHANGELOG.md`](./CHANGELOG.md#english).
