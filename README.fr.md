[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | **🇫🇷 Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Colloqui

![Colloqui : questions dedans, réponses embauchées dehors](docs/screenshot-colloqui-fr.png)

![Démo Colloqui : simulez, répondez, auto-notez, rapport — pas à pas](docs/demo-colloqui-fr.gif)

Web app, votre **simulateur d’entretiens local** : choisissez poste et catégorie, répondez à voix haute avec chrono 120s, enregistrement et transcription, notez-vous avec des étoiles, lisez le rapport final. Ajoutez vos questions dans toute langue. Toutes les données restent sur votre appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctionnalités

- 💼 12 questions prêtes (présentation, motivation, techniques, stress) + les vôtres
- ⏱️ Chrono 120s, enregistrement audio (MediaRecorder) + transcription en direct (Web Speech)
- ⭐ Auto-note 1–5 + notes par réponse, moyenne de séance, rapport TXT, archive CSV
- 🌐 5 langues d’interface, zéro dépendance, installable, 100 % hors ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Colloqui.git
cd BoduareLabs-NEW-Colloqui
```

1. Ouvrez `index.html` (ou `python3 server.py`).
2. + Simuler : poste, entreprise, catégorie — Commencer.
3. Répondez à voix haute, notez-vous, Suivante — lisez le rapport final.

## Confidentialité

Tout reste sur votre appareil (localStorage + audio de session). Les questions d’exemple sont en italien ; la documentation interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).










<p align="center">BoduareLabs ©</p>
