# 📐 Architecture & Contexte Technique — NetOps Academy

## 1. Vision & Double Vocation

NetOps Academy est construite autour de deux axes interconnectés mais strictement délimités pour garantir clarté et efficacité :

1. **Cockpit NOC (Network Operations Center)** :
   - Écran de pilotage en direct de la préparation (`/tableau-de-bord`).
   - Radar visuel des domaines de faiblesse technique (BGP, IPsec, VXLAN, Zero Trust).
   - Métriques d'endurance : Streak quotidien, temps de session en direct, readiness score global (84.5%).
   - Accès rapide aux outils de diagnostic : Calculatrice de sous-réseaux CIDR / VLSM, terminal Cisco IOS-XE.

2. **Moteur Pédagogique & d'Évaluation (Academy)** :
   - Parcours complets de certifications (**Cisco CCNA, CCNP ENCOR, CCNP ENARSI, CCNP SCOR, Palo Alto PCNSE, Fortinet FCP FortiGate, CompTIA, Juniper**).
   - **2 900+ fiches de révision actives** synchronisées avec les blueprints officiels.
   - Algorithme de répétition espacée (SRS) basé sur les **5 boîtes de Leitner**.
   - Simulateur d'examen officiel chronométré avec surveillance proctorisée et seuil à 825/1000 points.
   - Encyclopédie multi-cloud comparative (AWS Direct Connect, Azure ExpressRoute, GCP Cloud Interconnect).

---

## 2. Système de Navigation & Composants Majeurs

L'arborescence est désormais catégorisée et accessible par trois points d'entrée unifiés :

- **Barre Latérale Rétractable (Sidebar Desktop)** :
  - Mode développé (largeur 288px) et mode replié iconique (largeur 80px) pour libérer l'espace sur terminal et examens.
  - Catégorisation hiérarchique : Accueil, Apprendre, Réviser, Pratiquer, Évaluer, Utilitaires.
- **Menu Hamburger Catégorisé (HamburgerMenuModal)** :
  - Modal/tiroir plein écran accessible sur mobile (via le bouton Menu du bas et l'en-tête) ainsi que sur desktop via le bouton de l'en-tête.
  - Recherche instantanée par mots-clés (RFC, CLI, domaine).
  - Accès direct au Calculateur CIDR, Paramètres Système, Thèmes et installation PWA.
  - **Accès Direct Vitrine & Présentation (Landing Page)** : Bannière supérieure dédiée avec icône `storefront` et carte dédiée dans la grille des outils rapides, permettant de basculer instantanément sur la page vitrine publique.
- **Barre Inférieure Mobile (MobileBottomNav)** :
  - Ergonomie tactile pouce avec accès direct Accueil, Flashcards, Examens, Labs et tiroir complet Menu.
- **Vitrine Publique & Séparation des Routes (`/` vs `/app`)** :
  - `/` (ou `#/`) : `src/views/LandingPageView.tsx` avec `LandingHeader.tsx`, `InteractiveTopologyGraphic.tsx`, `InteractiveTerminalPreview.tsx`, `InteractiveFlashcardDemo.tsx`, `InteractiveSubnetWidget.tsx` et `ScreenshotsGallery.tsx` (onglets, miniatures, zoom plein écran).
  - `/app` (ou `#/app`) : cockpit applicatif complet ; navigation bidirectionnelle sans rechargement via `history.pushState` / `popstate` préservant l'état React.
  - Actifs SEO associés : `public/robots.txt`, `public/sitemap.xml` (alternances `xhtml:link`) et balisage Schema.org `WebApplication` JSON-LD dans `index.html`.

---

## 3. Mises à Jour Automatiques & Gestion des Versions

Le système de cycle de vie logiciel est orchestré par `src/context/UpdateContext.tsx` et `/public/version.json` :

- **Métadonnées Système** :
  - `releaseDate` runtime : `4 novembre 2026` (`public/version.json` & `src/context/UpdateContext.tsx`).
  - `version` runtime : `2.6.0` (`package.json`, `public/version.json`, `UpdateContext.tsx` ; note : le message manuel dans `UpdateContext.tsx` affiche encore `v2.5.0` en dur, et le changelog/documentation suivent la série `v2.7.x`).
  - `lastCheckedDate` : Horodatage dynamique français mémorisé dans le stockage local.
- **Mises à Jour en Arrière-Plan (Background Worker)** :
  - Intervalle périodique toutes les 15 minutes vérifiant la disponibilité d'une nouvelle version sans perturber un examen ou une session de terminal active.
  - Cache purge et rafraîchissement transparent des assets statiques via `sw.js` (cache `netops-v2.6.0`).
- **Commandes Manuelles** :
  - « Vérifier les mises à jour » : interrogation immédiate et confirmation visuelle.
  - « Forcer la mise à jour » : purge des caches `CacheStorage`, `skipWaiting` sur le Service Worker et actualisation propre.

---

## 4. Gestion du Thème & Accessibilité

- `src/context/ThemeContext.tsx` gère l'état `'dark' | 'light'`.
- Synchronisation avec la classe `.dark` / `.light` sur la balise racine `<html>` et la balise `<meta name="theme-color">`.
- Préservation de la sélection dans `localStorage.getItem('netops_theme')`.
- Mode Sombre NOC : palette cyber sombre `#0f131c`, contrastes `#00daf3` et `#00e5ff`.
- Mode Clair : palette haute lisibilité `#f8fafc`, cartes `#ffffff`, bordures `#cbd5e1`, texte `#0f172a`.

---

## 5. Cadre Légal & Décharge de Responsabilité

- **Modal d'Onboarding** : affichée automatiquement à la première visite et réouvrable à tout moment.
- **Clauses juridiques explicites** :
  - Non-affiliation stricte avec Cisco Systems, Palo Alto Networks, Fortinet, CompTIA, Juniper.
  - Usage nominatif loyal des marques (Nominative Fair Use).
  - Politique Anti-Dump : questions et flashcards rédigées originalement à partir des standards RFC publics.
  - **Clause formelle d'exonération de responsabilité** : l'auteur décline toute responsabilité quant à l'exactitude des données techniques, commandes CLI ou questions fournies.

---

## 6. Persistance des Données & Firestore

- **Firebase Authentication** : Google Sign-In avec profil utilisateur (nom, avatar, rôle).
- **Google Cloud Firestore** :
  - `/users/{userId}` : profil utilisateur, streak, examen cible, précision globale.
  - `/users/{userId}/flashcards` : flashcards personnalisées rédigées par l'utilisateur.
  - `/users/{userId}/exam_results` : historique des examens blancs avec scores et date (immutables en écriture).
- **Règles de sécurité Firestore (firestore.rules - v2.6.0)** :
  - Modèle Zero Trust durci :
    - Écriture conditionnée au propriétaire vérifié : `isVerifiedOwner(userId)` avec `request.auth.token.email_verified == true`.
    - Support des Custom Claims Administrateur : `request.auth.token.admin == true` et annuaire Firestore `/admins/{uid}`.
    - Immutabilité des résultats d'examen (`exam_results`) : interdiction stricte de mise à jour (`allow update: if false`) et suppression réservée aux administrateurs.
    - Protection Denial-of-Wallet : plafonnement des payloads de requêtes à 150 Ko.

---

## 7. Système d'Internationalisation (i18n) Bilingue Français / Anglais

- **Moteur i18n** : `i18next` avec `react-i18next` (`/src/i18n/index.ts`).
- **Langue par défaut** : Français (`fr`), basculement bidirectionnel fluide vers l'Anglais (`en`).
- **Persistance** : Mémorisation locale sous `localStorage.getItem('netops_lang')` et synchronisation immédiate de l'attribut HTML `document.documentElement.lang`.
- **Zéro Rechargement de Page** : `i18n.changeLanguage()` met à jour l'arbre React de manière purement réactive, préservant sans perte les timers de simulation d'examen, le bloc-notes, les sessions du terminal virtuel et les cartes SRS.
- **11 Espaces de Noms Modulaires** :
  - `common` : Boutons universels, statuts, niveaux de certification, thèmes, métriques et PWA.
  - `navigation` : Catégories hiérarchiques, fil d'Ariane dynamique et libellés de menus.
  - `dashboard` : Métriques du cockpit NOC, session active, radar et sprint Blitz.
  - `flashcards` : Modes d'étude 3D, filtres Leitner, lecteur TTS (`en-US` / `fr-FR`).
  - `exams` : Conditions réelles d'examen proctorisé, notation officielle, barème.
  - `labs` : Ateliers pratiques de configuration CLI et ordonnancement d'étapes.
  - `terminal` : Terminal virtuel Cisco IOS-XE, complétion TAB et aides CLI.
  - `encyclopedia` : Topologies hybrides, schémas ASCII et comparatif Cloud.
  - `settings` : Paramètres système, mentions légales et calculateur CIDR/VLSM.
  - `errors` : Diagnostics réseau et messages d'erreur techniques.
  - `landing` : Vitrine publique, hero section, curriculum, bac à sable interactif et galerie visuelle des captures applicatives.
- **Actifs Visuels & Galerie Réelle (`public/screenshots/`)** :
  - Captures réelles et actualisées de la plateforme sans cadre : console NOC, simulateur d'examens proctorisé, terminal Cisco IOS-XE, flashcards Leitner SRS et vitrine publique.
  - Intégrées dans la galerie interactive de la landing page (`ScreenshotsGallery.tsx`) et documentées dans `README.md` et `README.en.md`.
- **Couverture & Audit (`npm run test:i18n`)** : 35 composants/vues scannés, dont **30** intégrant directement les hooks i18n/langue (`LandingPageView`, `LandingHeader`, `ScreenshotsGallery` inclus), et 5 composants purement présentationnels.
- **Préservation des Données Techniques** : Syntaxe exacte des commandes CLI (Cisco IOS-XE, Palo Alto PAN-OS, Fortinet FortiOS) et identifiants techniques stables pour les 2 900+ flashcards.

---

## 8. Automatisation, Qualité & Suite de Tests

- **Framework de Tests Automatisés** : Vitest + `@testing-library/react` + `jsdom`.
- **Scripts de Contrôle Qualité (`package.json`)** :
  - `npm run dev` / `npm run build` / `npm run preview` : cycle Vite.
  - `npm run typecheck` & `npm run lint` : validation TypeScript stricte (`tsc --noEmit`).
  - `npm run test` : 6 fichiers de tests (`bilingualPurity`, `examScoring`, `firestoreRulesLogic`, `landingPage`, `srsLeitner`, `utils`) — **29 tests unitaires et d'intégration**.
  - `npm run test:coverage` : rapport de couverture Vitest.
  - `npm run test:i18n` : audit automatique de parité des dictionnaires (**567 clés FR / 567 clés EN** sur 11 namespaces) et recensement exhaustif des contenus pédagogiques.
- **Intégration Continue (CI)** : Workflow GitHub Actions `.github/workflows/ci.yml` exécutant le pipeline complet sur Node 20.
