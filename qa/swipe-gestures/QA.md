# QA gesti (pagine + tendina dall'alto) — rig mock `adk-rig`

## Build verificati
- **Prima (baseline)**: `main` `0949899`, `./build.sh`, APK sha256 `2e7e3f7f759877e79694ec59a44f55cb0e7cf192f76a5358ef83aba93216b1d1`.
  Hash dell'APK estratto dal device dopo l'installazione: uguale.
- **Dopo**: commit `050b993` (branch `perf/swipe-gestures`), `./build.sh`, APK sha256 `af1e11beaad27979eb0c7612e61675330fdf68ec3feb34bcd46097f9f161a544`.
  Hash dell'APK estratto dal device dopo l'installazione: uguale.

## Rig
- Docker `adk-rig` (immagine `emu-base`), AVD `mg4` x86_64 Android 9 (API 28), `wm size 1920x720`, `wm density 160`, GPU `angle_indirect`, TCG (`-accel off`).
- Per far riconoscere la SWI68 (`Firmware.kind`) è stato installato solo per la QA il mock `com.saicmotor.hmi.aroundview`
  (`indicator-cam/qa-avm/build/MG4-AVM-Mock-QA.apk`), poi disinstallato al ripristino.
- Servizio di accessibilità del launcher attivo (`BootAccessibility`), `show_touches=1` durante le catture per rendere
  visibile il punto del dito, `hide_error_dialogs=1` per gli ANR della SystemUI sul TCG.
- Tocchi sintetici: iniettore raw evdev x86_64 (`inject_touch`, protocollo MT Type B con `ABS_MT_PRESSURE` e
  `ABS_MT_POSITION_X/Y`), profili a 120 Hz con pause/reversi; coordinate logiche 1920×720 (Y raw scalata su display
  fisico 1920×1080 con offset 180). Usato anche `input swipe` dove indicato.
- Auto reale **non toccata**: nessun comando ADB/ADK verso l'auto.

## Prova chiave — tendina, dito fermo a metà trascinamento
Profilo: `down 400,6 → 400,250` in 400 ms, pausa lunga (5–12 s), rilascio. Il dito è a (400, 250) in entrambe le
catture (`show_touches`); a riposo il pannello è alto 382 px.

| | Prima (`before-hold.png`) | Dopo (`after-hold.png`) |
|---|---|---|
| Bordo inferiore pannello (colonna x=1700) | **y=382** (tutto aperto) | **y=246** (parziale) |
| Dito (`show_touches`) | y=250 | y=250 |
| Esito | il pannello non segue il dito: scatta a tutto aperto quando arrivano i dati | segue il dito 1:1 (scarto misurato ~4 px, dovuto al backlog del TCG) |

![Prima](before-hold.png)
![Dopo](after-hold.png)

## Altri casi verificati (build finale `af1e11…`, salvo indicazione)
- **`input swipe` rapido** (baseline `400,6 → 400,300` in 300 ms; build finale stesso gesto in 400 ms):
  - prima: `tendina.gesto = non aperta: trascinata poco (0% della tendina, 0 px/s)` → `tendina.stato = chiusa (trascinata poco)`;
  - dopo: `tendina.gesto = usato: tendina del launcher aperta` (13:46:28.945) → `tendina.stato = aperta (trascinata)` (13:46:29.374).
- **Apertura raw veloce** (`400,6 → 400,300`, 120 ms, build finale): apre (`tendina.stato = aperta (trascinata)`
  13:49:46.964 in `logcat-behavior.txt`).
- **Chiusura corta lenta** (`1500,350 → 1500,300`, 50 px in 500 ms): resta aperta (nessun log di chiusura);
  screenshot `after-short-close-open.png`.
- **Chiusura lenta** (`1500,350 → 1500,150`, 200 px in 500 ms): `tendina.stato = chiusa (scorrimento verso l'alto)`.
- **Ciclo 3× apri/chiudi** (stessi profili del baseline): 3 aperture `aperta (trascinata)` e 3 chiusure
  `chiusa (scorrimento verso l'alto)` (nessun `tocco fuori` o `chiusura interrotta`; vedi `logcat-behavior.txt` e
  `logcat-daynight.txt`).
- **Inversione in apertura** (`400,6 → 400,250` in 250 ms → `400,30` in 250 ms, pausa 100 ms): `tendina.gesto = non
  aperta: trascinata poco (5% della tendina, -330 px/s)` → `chiusa (trascinata poco)`.
- **Pagine Home ↔ App**: ciclo di 4 swipe (2 a sinistra, 2 a destra) con cambio pagina corretto; screenshot della
  pagina App (`after-apps.png`) e ritorno Home. Anche con tema giorno (`after-day-panel.png`: pannello chiaro, apertura
  e chiusura in giorno da `logcat-daynight.txt`).
- **Tema**: passaggio Automatico → Notte → Giorno → Automatico dal riquadro «Tema notte», catture in notte e giorno.

## gfxinfo / frame (limite dichiarato del rig TCG)
Su questo emulatore senza accelerazione hardware il renderer software produce **frame 100% janky anche a riposo**:
i percentili misurano il TCG, non l'auto, e non vanno letti come fps reali. Misure registrate (reset `dumpsys gfxinfo`
prima di ogni sequenza, stessi profili prima/dopo):

| Sequenza | Build | Frame | Janky | 50° | 90° | 95° | 99° | Missed Vsync | Slow UI thread |
|---|---|---|---|---|---|---|---|---|---|
| Pagine (4 swipe) | prima | 107 | 100% | 150 ms | 250 ms | 300 ms | 650 ms | 56 | 79 |
| Pagine (4 swipe) | dopo | 109 | 100% | 150 ms | 300 ms | 350 ms | 500 ms | 56 | 78 |
| Pannello (3 cicli) | prima | 162 | 100% | 200 ms | 450 ms | 600 ms | 950 ms | 102 | 130 |
| Pannello (3 cicli) | dopo | 165 | 100% | 250 ms | 500 ms | 650 ms | 950 ms | 110 | 136 |

Conclusione onesta: sul TCG i numeri sono dominati dal rendering software e sono sostanzialmente equivalenti (la 99ª
delle pagine migliora, il pannello peggiora leggermente nel rumore); non dimostrano i 60 fps, che vanno verificati
sull'auto reale (non usata per richiesta). Le prove funzionali sopra e i test automatici sono la verifica sul rig.
Anche `screenrecord` sul TCG produce ~0,8 fps (2–3 fotogrammi in 2–5 s): per questo l'evidenza visiva è fatta di
screenshot reali 1920×720 con `show_touches`.

## Test automatici e controlli
- `./build.sh` (JDK 17, shim zip): APK `1.4.3` con `classes.dex`, firma OK; sha256 `af1e11…`.
- `python3 -m unittest discover tests`: 7 test OK (`tests/test_gesti.py` + `SwipeLogicCheck`, 28 casi su target pagina,
  soglie e lanci della tendina).
- `python3 tools/check_i18n.py`: `1065 chiavi, 0 problemi`.

## Ripristino rig
Ripristinato l'APK precedente (sha256 `59158ab0ba43f78c24bc7f71643278a23586147f91c36da1e85ee5ea7080e7b7`, verificato sul
device), rimosso `com.saicmotor.hmi.aroundview`, ripristinati `wm size` fisico 1920×1080 / density 160, accessibilità
0/null, `show_touches` rimosso, `hide_error_dialogs` rimosso, emulatore spento; lock rilasciato (`rig free`).
Dettagli in `state-before-swipe.txt` e `state-after-restore.txt`.
