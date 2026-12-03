[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | **🇪🇸 Español** | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Colloqui

![Colloqui: preguntas dentro, respuestas contratadas fuera](docs/screenshot-colloqui-es.png)

![Demo Colloqui: simula, responde, autovalora, informe — paso a paso](docs/demo-colloqui-es.gif)

Web app, tu **simulador de entrevistas local**: elige puesto y categoría, responde en voz alta con cronómetro 120s, grabación y transcripción, ponte estrellas, lee el informe final. Añade tus preguntas en cualquier idioma. Todos los datos quedan en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 💼 12 preguntas listas (presentación, motivación, técnicas, estrés) + las tuyas
- ⏱️ Cronómetro 120s, grabación de audio (MediaRecorder) + transcripción en vivo (Web Speech)
- ⭐ Autovaloración 1–5 + notas por respuesta, media de sesión, informe TXT, archivo CSV
- 🌐 5 idiomas de interfaz, cero dependencias, instalable, 100% sin conexión

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Colloqui.git
cd BoduareLabs-NEW-Colloqui
```

1. Abre `index.html` (o `python3 server.py`).
2. + Simular: puesto, empresa, categoría — Empezar.
3. Responde en voz alta, ponte estrellas, Siguiente — lee el informe final.

## Privacidad

Todo queda en tu dispositivo (localStorage + audio de sesión). Las preguntas de ejemplo están en italiano; la documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): TIPS y SOLUCIONES

Pensado para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB de RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, el último macOS oficial para esta máquina. Catalina sigue siendo compatible: abajo hay notas adicionales para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 vale para lo básico; micrófono y dictado van mejor en Chrome). Todo corre en local: abre `index.html` o `python3 server.py 808X` y ve a http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y offline**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página offline. Sin cuenta, sin nube.
- **WORKAROUND puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
