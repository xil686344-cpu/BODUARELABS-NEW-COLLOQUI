[🇬🇧 English](README.md) | **🇮🇹 Italiano** | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Colloqui

![Colloqui: domande dentro, risposte assunte fuori](docs/screenshot-colloqui-it.png)

![Demo Colloqui: simula, rispondi, autovaluta, report — passo passo](docs/demo-colloqui-it.gif)

Web app, il tuo **simulatore di colloqui locale**: scegli ruolo e categoria, rispondi a voce col timer 120s, registrazione e trascrizione, datti le stelle, leggi il report finale. Aggiungi le tue domande in qualsiasi lingua. Tutti i dati restano sul tuo dispositivo. Gira su **Mac, PC, iOS e Android**. ★ BoduareLabs ©.

## Funzioni

- 💼 12 domande pronte (presentazione, motivazione, tecniche, stress) + le tue
- ⏱️ Timer risposta 120s, registrazione audio (MediaRecorder) + trascrizione live (Web Speech)
- ⭐ Autovalutazione 1–5 + note per risposta, media di sessione, report TXT, archivio CSV
- 🌐 5 lingue interfaccia, zero dipendenze, installabile, 100% offline

## Avvio rapido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Colloqui.git
cd BoduareLabs-NEW-Colloqui
```

1. Apri `index.html` (oppure `python3 server.py`).
2. + Simula: ruolo, azienda, categoria — Inizia.
3. Rispondi a voce, datti le stelle, Prossima — leggi il report finale.

## Privacy

Tutto resta sul tuo dispositivo (localStorage + audio di sessione).

## Monterey su Mac Pro 2013 (Trashcan): TIPS e WORKAROUND

Pensato per questo Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6-core, 64 GB di RAM, doppia AMD FirePro D500 — con macOS Monterey (12.x)**, l'ultimo macOS ufficiale per questa macchina. Catalina resta supportata: sotto trovi note aggiuntive per Monterey.

- **Browser**: su Monterey usa Chrome o Firefox aggiornati (Safari 16 va bene per le funzioni base; microfono e dettatura funzionano meglio su Chrome). Tutto gira in locale: apri `index.html` oppure `python3 server.py 808X` e vai su http://localhost:808X.
- **Microfono**: concedilo al browser in Impostazioni di Sistema → Privacy e Sicurezza; la dettatura usa la voce integrata del browser.
- **Installabile e offline**: su iPhone/Android Condividi → Aggiungi a Home; su Mac/PC funziona come pagina offline. Nessun account, nessun cloud.
- **WORKAROUND porte**: se la porta è occupata cambiala (`python3 server.py 8085`) o chiudi l'altra app — il Trashcan Pack usa 8081–8098.

## Licenza

**MIT © 2026 BoduareLabs** — testo completo in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
