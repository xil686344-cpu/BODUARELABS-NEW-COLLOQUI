[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | **🇩🇪 Deutsch**

# ★ Colloqui

![Colloqui: Fragen rein, eingestellte Antworten raus](docs/screenshot-colloqui-de.png)

![Colloqui-Demo: üben, antworten, bewerten, Bericht — Schritt für Schritt](docs/demo-colloqui-de.gif)

Web-App, dein **lokaler Bewerbungs-Simulator**: Stelle und Kategorie wählen, laut mit 120s-Zähler antworten, Aufnahme und Transkript, Sterne geben, Abschlussbericht lesen. Füge eigene Fragen in jeder Sprache hinzu. Alle Daten bleiben auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 💼 12 fertige Fragen (Vorstellung, Motivation, Fachlich, Stress) + eigene
- ⏱️ 120s-Zähler, Audioaufnahme (MediaRecorder) + Live-Transkript (Web Speech)
- ⭐ Selbstbewertung 1–5 + Notizen pro Antwort, Sitzungs-Schnitt, TXT-Bericht, CSV-Archiv
- 🌐 5 UI-Sprachen, keine Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Colloqui.git
cd BoduareLabs-NEW-Colloqui
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Üben: Stelle, Firma, Kategorie — Start.
3. Laut antworten, Sterne geben, Weiter — Abschlussbericht lesen.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage + Session-Audio). Beispielfragen sind auf Italienisch; die interne Dokumentation ist auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — vollständiger Text in [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
