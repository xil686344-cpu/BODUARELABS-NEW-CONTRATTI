[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | 🇫🇷 **Français** | [🇩🇪 Deutsch](README.de.md)

# ★ Contratti

![Contrats : collez, analysez, jamais de renouvellement manqué](docs/screenshot-contratti-fr.png)

![Démo de Contrats : collez, analysez, échéances, archives — pas à pas](docs/demo-contratti-fr.gif)

Web app, ton **suivi local de contrats avec alertes d'échéance** : colle le texte, extraction auto de la contrepartie, des dates, du montant et du renouvellement — avec contrôle à 90 jours, rappels ICS pour le calendrier, estimation annuelle, graphiques mensuels + par type, recherche par étiquettes et export CSV. Tout reste sur ton appareil. Fonctionne sur **Mac, PC, iOS et Android**. ★ BoduareLabs ©.

## Fonctions

- 🧾 Analyse du texte collé : contrepartie, dates (FR + ISO), montant (€ 1.234,56 / 1,234.56), renouvellement auto et jours de préavis
- ⏳ Onglet Échéances : compte à rebours par contrat, badges de préavis, export rappel ICS
- 🔁 Marque de renouvellement + jours de préavis, photo du document jointe (compressée, limitée)
- ⚠️ Alerte données sensibles (IBAN, téléphones, codes fiscaux) avant enregistrement
- 📤 Export CSV, 🌐 5 langues UI, zéro dépendance, installable, 100 % hors-ligne

## Démarrage rapide

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Contratti.git
cd BoduareLabs-NEW-Contratti
```

1. Ouvre `index.html` (ou `python3 server.py`).
2. + Nouveau : colle le texte, touche Analyser, vérifie contrepartie/dates/montant/renouvellement, Enregistrer.
3. Échéances affiche ce qui finit sous 90 jours ; Archives montre totaux et graphiques ; Recherche filtre par texte ou étiquette.

## Confidentialité

Tout reste sur ton appareil (localStorage). La doc interne est en italien.

## Monterey sur Mac Pro 2013 (Trashcan) : TIPS et SOLUTIONS

Pensé pour ce Mac : **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon 6 cœurs, 64 Go de RAM, double AMD FirePro D500 — sous macOS Monterey (12.x)**, le dernier macOS officiel pour cette machine. Catalina reste pris en charge : ci-dessous des notes pour Monterey.

- **Navigateur** : sur Monterey, Chrome ou Firefox à jour (Safari 16 suffit pour la base ; micro et dictée marchent mieux sur Chrome). Tout tourne en local : ouvre `index.html` ou `python3 server.py 808X`, puis http://localhost:808X.
- **Micro** : autorise-le pour le navigateur dans Réglages Système → Confidentialité et Sécurité ; la dictée utilise la voix intégrée du navigateur.
- **Installable et hors-ligne** : sur iPhone/Android Partager → Ajouter à l'accueil ; sur Mac/PC, page hors-ligne. Sans compte, sans cloud.
- **WORKAROUND ports** : si le port est pris, change-le (`python3 server.py 8085`) ou quitte l'autre app — le Trashcan Pack utilise 8081–8098.

## Licence

**MIT © 2026 BoduareLabs** — texte complet dans [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
