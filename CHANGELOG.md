# 📝 Journal des Modifications (CHANGELOG) — NetOps Academy

Toutes les modifications notables apportées au projet sont documentées dans ce fichier.

## [2.7.2] — 2026-12-21

### 📚 Synchronisation & Harmonisation de la Documentation (`README`, `README.en`, `CONTEXT`, `CHANGELOG`)
- **`README.md` & `README.en.md`** :
  - Mise à jour du badge de version (`v2.7.2-PROD`), du sommaire et de la section vitrine pour documenter la galerie interactive `ScreenshotsGallery` (`#screenshots`).
  - Mise à jour du nombre de dictionnaires i18n (**11 namespaces** dont `landing.json`, **567 clés FR / 567 clés EN** en parité 1:1) et de la couverture des composants (35 scannés, 30 connectés directement aux hooks i18n).
  - Ajout des métriques de tests & CI (Vitest 6 fichiers / 29 tests, `npm run test:i18n`, GitHub Actions).
  - Clarification entre version runtime (`2.6.0` dans `package.json`, `public/version.json`, cache `netops-v2.6.0`) et notes de release documentaires.
- **`CONTEXT.md`** :
  - Ajout de la documentation architecturale de la landing page (`/` vs `/app`), des composants interactifs (`LandingHeader`, `InteractiveTopologyGraphic`, `InteractiveTerminalPreview`, `InteractiveFlashcardDemo`, `InteractiveSubnetWidget`, `ScreenshotsGallery`) et des actifs SEO (`robots.txt`, `sitemap.xml`, JSON-LD).
  - Alignement exact des versions runtime (`2.6.0`, `4 novembre 2026`), de la liste des scripts `package.json`, des 6 fichiers de tests et de l'audit i18n (`npm run test:i18n`).

---

## [2.7.1] — 2026-11-08

### 📸 Galerie Visuelle de Captures Réelles & Vitrine Landing Page Actualisée
- **Captures Écran Réelles & Haute Définition (`public/screenshots/`)** :
  - Génération et intégration de 5 véritables captures d'écran de l'interface applicative sans cadre d'appareil (zero device frame) :
    - `noc-dashboard.jpg` : Console de supervision NOC, topologie vectorielle WAN/BGP/Firewall/Core/Leaf-Spine, radar 6 axes de préparation Cisco CCNA/CCNP et télémétrie temps réel.
    - `exam-simulator.jpg` : Simulateur d'examens officiels proctorisé avec chronomètre réel, barre de progression, question OSPFv2 scénarisée et schéma ASCII.
    - `cisco-terminal.jpg` : Terminal interactif Cisco IOS-XE avec tables de routage authentiques (`show ip route ospf`), statut BGP et checklist guidée d'objectifs lab.
    - `flashcards-srs.jpg` : Moteur pédagogique SRS Leitner à 5 boîtes avec cartes 3D interactives, références normatives RFC 4271 et filtres par domaine.
    - `landing-page.jpg` : Vitrine publique d'accueil avec bac à sable interactif et présentation sans friction.
  - Mise à jour de `public/screenshot.jpg` avec la console NOC actualisée.
- **Enrichissement Visuel du README (`README.md` & `README.en.md`)** :
  - Remplacement de la capture unique fictive par une galerie visuelle complète à 5 panneaux détaillant le rôle et les fonctionnalités de chaque écran en français et en anglais.
- **Module Interactif Galerie sur la Landing Page (`ScreenshotsGallery.tsx`)** :
  - Nouveau composant interactif `ScreenshotsGallery` intégré dans `LandingPageView.tsx` (#screenshots).
  - Sélecteur d'onglets réactif, carrousel de miniatures, vue agrandie plein écran modale et descriptifs techniques contextualisés.
  - Lien de navigation direct « Captures » / « Screenshots » dans la barre d'en-tête desktop et mobile.
- **Internationalisation & Dictionnaires Synchronisés (`landing.json`)** :
  - Ajout des libellés et descriptions d'écrans dans `src/i18n/locales/fr/landing.json` et `src/i18n/locales/en/landing.json`.
  - Parité stricte 1:1 maintenue (567 clés FR / 567 clés EN sur 11 espaces de noms), validée par `npm run test:i18n`.
- **Validation & Tests Automatisés** :
  - Ajout d'un test dédié dans `src/test/landingPage.test.tsx` pour valider le rendu du composant et le basculement d'onglets de la galerie.
  - 29 tests unitaires validés avec succès sur l'ensemble de la suite Vitest.

---

## [2.7.0] — 2026-11-08

### 🚀 Landing Page Professionnelle Vitrine & Intégration Navigation
- **Landing Page Publique & Séparation des Routes (`/` & `/app`)** :
  - Création de la landing page vitrine moderne, épurée et technologique pour NetOps Academy (`/src/views/LandingPageView.tsx`).
  - Hero section avec titre officiel, accroche et statistiques réelles (2 900+ fiches, 102 questions certifiantes, terminal simulé, 100% PWA).
  - Topologie réseau et télémétrie interactive SVG/React (transit WAN Tier-1, firewall NGFW-HA, switch Core L3 OSPF et matrice Spine-Leaf VLAN) avec inspection télémétrique au clic.
  - Bac à sable interactif : aperçu en direct du terminal Cisco IOS-XE simulé, d'une fiche SRS Leitner 3D avec références RFC, et du calculateur de sous-réseaux CIDR / VLSM.
  - Présentation en 6 piliers et curriculum réel couvrant les 6 domaines d'ingénierie réseau.
  - Parcours méthodique en 4 étapes : Learn, Practice, Evaluate, Improve.
  - Section bilingue avec démonstration interactive du basculement instantané FR / EN.
  - Section expérience multi-appareils & PWA (desktop, tablette, smartphone) avec bouton d'installation directe.
  - Publics cibles (étudiants, techniciens, ingénieurs, candidats certifiants) avec mention de non-affiliation constructeurs.
  - Call to action final vers l'application et lien officiel vers le dépôt GitHub (`https://github.com/sheriffhomard/Netops`).
  - Footer complet avec liens de navigation, mentions légales et copyright dynamique.
- **Accès Direct depuis le Menu Hamburger & Navigation Globale** :
  - **Menu Hamburger (`HamburgerMenuModal.tsx`)** : intégration d'une bannière supérieure dédiée avec icône `storefront` et d'une carte d'action dédiée dans la grille des outils rapides.
  - **En-tête Desktop (`Header.tsx`)** : bouton « Vitrine » dédié avec icône storefront.
  - **Barre Latérale (`Sidebar.tsx`)** : bouton « Vitrine / Accueil » accessible à tout moment.
  - **En-tête Mobile (`App.tsx`)** : bouton storefront d'accès rapide.
  - Transition réactive instantanée sans rechargement de page préservant toutes les sessions actives.
- **Internationalisation & Dictionnaires Dédiés (`landing.json`)** :
  - 137 clés de traduction avec parité stricte 1:1 en français (`src/i18n/locales/fr/landing.json`) et anglais (`src/i18n/locales/en/landing.json`).
  - Total de 541 clés parfaitement synchronisées réparties sur 11 espaces de noms, validées par `npm run test:i18n`.
- **Référencement SEO & Données Structurées** :
  - Données structurées Schema.org `WebApplication` en JSON-LD dans `index.html`.
  - Métadonnées complètes OpenGraph et Twitter Card pour le partage social.
  - Création de `public/robots.txt` et `public/sitemap.xml` avec balises d'alternance linguistique `xhtml:link`.
- **Suite de Tests Dédiée (`src/test/landingPage.test.tsx`)** :
  - 6 tests automatisés validant le rendu des 11 sections, les CTAs de lancement, le lien GitHub sécurisé, le basculement d'onglets du bac à sable, la réactivité bilingue et l'accès direct depuis `HamburgerMenuModal`.
  - 28 tests totaux validés avec succès sur l'ensemble du projet (`npm run test`).

---

## [2.6.0] — 2026-11-04

### 🛡️ Audit de Préproduction, Durcissement Sécurité & Suite de Tests
- **Sécurité Firestore & Isolation Zero-Trust (`firestore.rules`, `security_spec.md`)** :
  - Mise en conformité stricte avec `security_spec.md` : vérification obligatoire de l'adresse e-mail (`request.auth.token.email_verified == true`) sur toutes les opérations mutantes (`create`, `update`, `delete`).
  - Architecture administrateur triple niveau : support des Firebase Custom Claims (`request.auth.token.admin == true`), du répertoire `/admins/{uid}` et du compte propriétaire de secours.
  - Immutabilité absolue des résultats d'examens officiels (`allow update: if false;`).
  - Protection Denial of Wallet sur les longueurs de chaînes et limites de tableaux.
- **Suite de Tests Automatisés & Intégration Continue (Vitest & GitHub Actions)** :
  - Intégration complète de Vitest, jsdom et `@testing-library` (`npm run test`, `npm run test:coverage`).
  - 5 suites de tests unitaires et d'intégration validées (22 tests réussis) : calculs de sous-réseaux CIDR/VLSM, algorithme SRS Leitner, seuil officiel de scoring Cisco (825/1000), parité bilingue et règles de sécurité Firestore.
  - Pipeline GitHub Actions `.github/workflows/ci.yml` exécutant l'audit complet (install, typecheck, lint, test, test:i18n, build).
- **Internationalisation Exhaustive & Script d'Audit Pédagogique** :
  - Parité stricte 1:1 sur les 10 dictionnaires de traduction (402 clés FR = 402 clés EN).
  - Recensement exhaustif et transparent des contenus pédagogiques bilingues via `npm run test:i18n` (102 questions d'examen synchronisées, banque de questions bilingue, labs localisés, corpus de flashcards avec badge de transparence).
- **Conformité W3C PWA & Stratégie de Cache** :
  - Synchronisation de `public/manifest.json` avec identifiant canonique (`"id": "/"`), scope et séparation stricte des icônes masquables.
  - Service Worker incrémenté en cache `netops-v2.6.0`.
- **Documentation Complète d'Exploitation & Maintenance** :
  - Création de `DEPLOYMENT.md`, `SECURITY.md`, `OPERATIONS.md`, et `BACKUP_AND_RESTORE.md`.
  - Nettoyage des métadonnées `package.json` (`netops-academy` v2.6.0).

---

## [2.5.0] — 2026-11-02

### ✨ Ajouts Majeurs & Fonctionnalités Système
- **Menu Hamburger Catégorisé Multi-Niveaux** (`HamburgerMenuModal.tsx`) :
  - Regroupement des fonctionnalités par catégories : Accueil, Apprendre, Réviser, Pratiquer, Évaluer, Outils & Système.
  - Recherche et filtrage en temps réel dans le menu pour trouver un module ou une RFC.
  - Intégration sur mobile (barre inférieure et en-tête) et sur ordinateur (bouton dans l'en-tête).
- **Menu Paramètres Système & Cycle de Vie Logiciel** (`SystemSettingsModal.tsx`) :
  - Affichage de la **Date de sortie** (2 novembre 2026), de la **Date de la dernière vérification** horodatée en direct, et de la version `v2.5.0-PROD`.
  - Bouton interactif **« Vérifier les mises à jour »** avec indicateur animé.
  - Bouton **« Forcer la mise à jour »** avec purge complète des caches et réinitialisation propre du Service Worker.
- **Système de Mises à Jour Automatiques en Arrière-Plan** (`UpdateContext.tsx`) :
  - Contrôle périodique automatisé toutes les 15 minutes via `/public/version.json`.
  - Installation transparente en arrière-plan sans interruption des examens ou des labs en cours.
  - Notification non-intrusive informant l'utilisateur du déploiement de la nouvelle version.
- **Support Complet du Thème Clair** (`ThemeContext.tsx`, `index.css`) :
  - Nouveau thème clair haute lisibilité et contraste adapté aux environnements bureautiques lumineux.
  - Basculement instantané depuis l'en-tête, la barre latérale, le menu hamburger et les paramètres.
  - Mémorisation du choix utilisateur dans `localStorage`.
- **Onboarding Renforcé & Mentions Légales Dédiées** (`OnboardingModal.tsx`) :
  - Clause formelle et explicite d'**exonération de responsabilité** stipulant que l'éditeur/auteur n'est pas responsable des données, commandes et réponses fournies dans l'application.
  - Clause claire de **non-affiliation officielle** avec Cisco Systems, Palo Alto Networks, Fortinet, CompTIA, Juniper.
  - Double case d'engagement obligatoire pour finaliser l'onboarding.
- **Infobulles & Accompagnement des Utilisateurs Novices** (`Tooltip.tsx`, `FieldHelper`) :
  - Déploiement d'infobulles contextuelles explicatives sur les champs du calculateur CIDR/VLSM, les cartes du tableau de bord, les minuteurs d'examen et les boîtes Leitner des flashcards.
- **Bouton « Installer l'application » (PWA)** (`InstallAppButton.tsx`, `manifest.json`, `sw.js`) :
  - Prise en charge native de l'événement `beforeinstallprompt` pour installer l'application sur smartphone Android, iPhone/iPad (guide pas-à-pas Safari) et ordinateur de bureau (Chrome, Edge).
- **Ressources & Documentation** :
  - Intégration du logo officiel et de la capture d'écran du cockpit dans le `README.md`.
  - Création de `CONTEXT.md` et mise à jour de `CHANGELOG.md`.

---

## [2.4.0] — 2026-11-01

### 🎓 Contenu Pédagogique & Flashcards
- Ajout de 100 nouvelles Flashcards pour **Fortinet FCP FortiGate 7.4** (Domaines D1 à D4 : Système, Politiques UTM, ZTNA, VPN IPsec, Haute Disponibilité).
- Complétion à 100% de la banque de Flashcards **Palo Alto PCNSE** (600 Flashcards : Domaines D1 à D6).
- Complétion à 100% de la banque de Flashcards **Cisco CCNP Security SCOR 350-701** (600 Flashcards : Domaines D1 à D6).
- Total de fiches actives porté à **2 900+ flashcards professionnelles**.

---

## [2.3.0] — 2026-10-28

### 🧭 Navigation & Expérience Utilisateur
- Implémentation du fil d'Ariane dynamique (`Breadcrumbs.tsx`) avec retour au tableau de bord.
- Ajout du bouton de repli/déploiement de la barre latérale de bureau (mode compact 80px).
- Préservation stricte des sessions de travail dans le DOM : le simulateur d'examen et le lab terminal ne perdent plus leur état lors de la navigation entre modules.
- Intégration de la palette de commandes globale `Ctrl+K`.

---

## [2.0.0] — 2026-10-15

### 🚀 Architecture Fondatrice & Synchronisation Cloud
- Intégration de **Firebase Authentication** (Google Sign-In) et **Google Cloud Firestore**.
- Modèle de règles de sécurité ABAC Zero Trust (`firestore.rules`).
- Simulateur interactif de terminal Cisco IOS-XE avec topologie de laboratoire en temps réel.
- Moteur d'évaluation chronométré avec notation pondérée et calcul de score officiel (seuil 825/1000).
- Encyclopédie cloud et matrice d'équivalence multi-cloud AWS / Azure / GCP.
