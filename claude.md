# CLAUDE.md — Synapplink

> **Document de référence pour le développement assisté par IA**
> Application mobile + Landing page + Back-office administration
> Version : 1.0 — Cahier des charges & fonctionnalités

---

## 🎯 1. Vue d'ensemble du projet

### Nom du produit
**Synapplink** — *Excellence in Motion*

### Pitch
Plateforme intelligente de mise en relation entre **entreprises/clients** et **consultants spécialisés**, augmentée par l'IA pour optimiser le matching, la gestion RH et l'évaluation des profils.

### Mission
Redéfinir la mise en relation professionnelle en transformant la recherche de talents en une expérience optimisée par l'IA, interactive et immersive.

### Cibles
| Cible | Description |
|---|---|
| **Clients / Entreprises** | Structures recherchant des consultants spécialisés pour des missions ponctuelles ou récurrentes |
| **Consultants** | Experts indépendants proposant leurs services dans divers domaines |
| **Administrateurs** | Équipe interne Synapplink en charge de la modération et du pilotage |

### Périmètre du livrable
1. **Application mobile** (iOS + Android) — produit principal
2. **Landing page web** — vitrine commerciale + redirection vers les stores
3. **Back-office d'administration** (dashboard web) — gestion plateforme

---

## 🏗️ 2. Architecture fonctionnelle

### 2.1 Trois espaces, trois expériences

```
┌─────────────────────────────────────────────────────────────┐
│                    ÉCOSYSTÈME SYNAPPLINK                    │
├─────────────────────┬─────────────────────┬─────────────────┤
│   APP MOBILE        │   LANDING PAGE      │   BACK-OFFICE   │
│   (Client +         │   (Web public)      │   (Admin web)   │
│    Consultant)      │                     │                 │
│                     │                     │                 │
│  • iOS / Android    │  • Présentation     │  • Modération   │
│  • Auth + onboard   │  • Téléchargement   │  • Stats        │
│  • Matching IA      │  • Contact          │  • Gestion users│
│  • Missions         │  • SEO              │  • Domaines     │
│  • Avis & notation  │                     │  • Avis/litiges │
└─────────────────────┴─────────────────────┴─────────────────┘
```

### 2.2 Rôles utilisateurs et permissions

| Rôle | Permissions principales |
|---|---|
| **Visiteur** | Consultation landing page, téléchargement app |
| **Client** | Inscription, recherche consultants, favoris, missions, notation, gestion RH |
| **Consultant** | Profil/fiche poste, quizz d'entrée, missions reçues, favoris, désactivation |
| **Admin** | CRUD complet utilisateurs, modération avis, ajout domaines, statistiques |
| **Super-Admin** | Toutes les permissions admin + gestion des admins + config plateforme |

---

## 📱 3. Application mobile — Spécifications fonctionnelles

### 3.1 Onboarding & Authentification (commun)

#### F-AUTH-01 — Écran de bienvenue (Splash)
- Logo animé Synapplink (icône + wordmark)
- Tagline : *"Excellence in Motion"*
- Transition fluide vers l'écran de choix de rôle

#### F-AUTH-02 — Choix du profil
- Deux cartes interactives : **« Je suis Client »** / **« Je suis Consultant »**
- Le choix oriente vers le bon parcours d'inscription

#### F-AUTH-03 — Inscription
- **Champs communs** : nom, prénom, email, téléphone, mot de passe (force vérifiée)
- **Champs Client** : nom de l'entreprise, secteur, taille, fonction du contact
- **Champs Consultant** : domaines d'expertise (multi-select), années d'expérience, localisation
- Validation email obligatoire (lien magique ou OTP)
- Acceptation CGU + politique RGPD (cases à cocher)

#### F-AUTH-04 — Connexion
- Email + mot de passe
- Connexion biométrique (Face ID / empreinte) après 1ère connexion
- SSO Google / Apple / LinkedIn (optionnel phase 2)
- Récupération de mot de passe par email

#### F-AUTH-05 — Sécurité
- Hash bcrypt/argon2 des mots de passe
- JWT avec refresh tokens
- Rate limiting sur les tentatives de connexion
- 2FA optionnel (TOTP)

---

### 3.2 Espace CLIENT

#### F-CLI-01 — Dashboard d'accueil
- Header avec logo et avatar utilisateur
- Carte de bienvenue personnalisée
- Section **« Suggestions IA »** : 3 consultants top-matching pour les missions actives
- Section **« Missions en cours »** avec statut visuel
- Section **« Favoris »** (raccourci)
- Bottom navigation : Accueil / Recherche / Missions / Notifications / Profil

#### F-CLI-02 — Recherche de consultants
- Barre de recherche full-text (nom, compétence, mots-clés)
- **Filtres** :
  - Domaine d'expertise (multi-select)
  - Compétences techniques
  - Niveau d'expérience (junior / intermédiaire / senior / expert)
  - Localisation / disponibilité remote
  - Tarif journalier (slider min/max)
  - Note moyenne (étoiles)
  - Disponibilité immédiate
- Résultats sous forme de cartes consultants avec **% de matching IA**
- Tri : matching, note, expérience, tarif
- Pagination ou scroll infini

#### F-CLI-03 — Fiche consultant détaillée
- Photo, nom, titre, score IA de matching
- Étoiles + nombre d'avis
- Domaines & compétences (tags)
- Bio / présentation
- Expériences (timeline)
- Portfolio / réalisations (galerie)
- CV téléchargeable (PDF)
- Bouton **« Contacter »** / **« Proposer une mission »**
- Bouton **« Ajouter aux favoris »** (cœur)
- Section avis clients (lecture)

#### F-CLI-04 — Création de mission
- Formulaire structuré :
  - Titre de la mission
  - Description (rich text)
  - Domaines/compétences requis (tags)
  - Durée prévue
  - Budget / TJM
  - Lieu (présentiel / remote / hybride)
  - Date de début souhaitée
  - Niveau d'expérience requis
- Pièces jointes possibles (cahier des charges PDF, etc.)
- Bouton **« Publier »** ou **« Sauvegarder en brouillon »**
- Suggestion IA immédiate : *« Voici X consultants correspondant à votre besoin »*

#### F-CLI-05 — Relais d'activité
- Possibilité de **déléguer** une mission à un consultant favori en un clic
- Workflow : sélection consultant → message contextualisé → envoi proposition
- Suivi du statut (envoyé / lu / accepté / refusé)

#### F-CLI-06 — Gestion RH & Suivi des missions
- Vue Kanban des missions : *À pourvoir / En cours / Terminées / Archivées*
- Détail mission : consultant assigné, deadline, livrables, échanges
- Messagerie intégrée (chat 1-to-1 avec le consultant)
- Validation des livrables / jalons
- Reporting :
  - Nombre de missions actives
  - Budget consommé / restant
  - Heures consultants
  - Export CSV/PDF

#### F-CLI-07 — Favoris
- Liste de consultants favoris (cœur ajouté)
- Organisation par tags personnels
- Notifications de disponibilité

#### F-CLI-08 — Notation & Avis
- À la fin d'une mission : invitation à noter
- 5 étoiles + commentaire texte (min 50 caractères)
- Modération automatique (mots interdits) puis manuelle
- Possibilité d'éditer son avis pendant 7 jours

---

### 3.3 Espace CONSULTANT

#### F-CON-01 — Création de profil / Fiche de poste
- Photo professionnelle
- Titre / headline
- Bio (textarea, 500 caractères)
- Domaines d'expertise (multi-select avec suggestions)
- Compétences (tags, max 20)
- Expériences professionnelles (CRUD entries : poste, entreprise, dates, description)
- Formations / certifications
- Langues parlées
- TJM / tarification
- Disponibilité (calendrier)
- Localisation + remote
- Liens : LinkedIn, portfolio, site web
- Upload CV (PDF) + portfolio (images/PDF)
- **Score de complétude du profil** (jauge visuelle motivante)

#### F-CON-02 — Test d'entrée / Quizz de validation
- **Obligatoire** avant publication du profil
- Quizz adaptatif par domaine (10–20 questions)
- QCM + questions ouvertes courtes
- Score minimum requis : 70 %
- En cas d'échec : possibilité de représenter après 7 jours
- Génération d'un **badge « Validé Synapplink »** sur le profil
- Re-test annuel pour maintenir la certification (phase 2)

#### F-CON-03 — Tableau de bord consultant
- Score IA de visibilité
- Nombre de vues du profil (7j / 30j)
- Missions reçues / en attente
- Notifications de nouvelles propositions
- Revenus du mois (si tracking activé)

#### F-CON-04 — Gestion des missions reçues
- Liste des propositions de mission
- Pour chaque mission :
  - Détails complets
  - % de matching avec son profil
  - Bouton **« Accepter »** / **« Refuser »** / **« Négocier »**
- Mission acceptée → bascule en mission active
- Chat avec le client
- Suivi des livrables

#### F-CON-05 — Favoris (côté consultant)
- Mettre en favoris des **missions** intéressantes
- Mettre en favoris des **clients** récurrents

#### F-CON-06 — Désactivation du profil
- Toggle **« Disponible / Indisponible »** (visible/invisible des recherches)
- Désactivation temporaire avec date de retour optionnelle
- Désactivation définitive avec confirmation + suppression RGPD à 30 jours

---

### 3.4 Fonctionnalités transverses

#### F-TRX-01 — Notifications
- Push notifications (FCM / APNs)
- In-app notifications avec centre de notifications
- Email digest (configurable)
- Types : nouvelle mission, message, avis reçu, matching trouvé, validation admin

#### F-TRX-02 — Messagerie temps réel
- Chat 1-to-1 entre client et consultant
- Lecture / non-lu
- Pièces jointes (images, PDF, max 10 Mo)
- Indicateur "en train d'écrire"
- Historique des conversations
- Modération : signalement de message

#### F-TRX-03 — Recherche & Filtres
- Recherche globale full-text
- Filtres persistés en local
- Recherches sauvegardées avec alertes (phase 2)

#### F-TRX-04 — Multilingue
- Phase 1 : français
- Phase 2 : anglais
- Architecture i18n prête dès le départ (clés de traduction)

---

## 🤖 4. Intégration de l'IA

### 4.1 Matching intelligent (cœur de la plateforme)

**Objectif** : calculer un pourcentage de correspondance entre une mission et un consultant.

**Variables d'entrée** :
- Compétences requises vs compétences déclarées
- Domaine d'expertise
- Années d'expérience vs niveau requis
- Localisation / remote
- Disponibilité
- TJM client vs TJM consultant
- Historique de notes du consultant
- Réussite sur missions similaires passées

**Approche technique recommandée** :
- **Embeddings sémantiques** (OpenAI, Cohere, Voyage AI ou modèle open-source) pour matcher la sémantique des compétences et descriptions
- **Système de pondération** sur les critères durs (localisation, budget)
- **Score final** = combinaison pondérée embedding + filtres durs + signaux de qualité (avis)
- Affiché en pourcentage (0–100 %) avec code couleur

### 4.2 Suggestions automatiques
- Pour chaque nouvelle mission publiée → top 5 consultants suggérés
- Pour chaque consultant → missions recommandées dans son feed
- Calcul **asynchrone** (worker / queue) pour ne pas bloquer l'UX

### 4.3 Modération IA
- Détection automatique de contenu inapproprié dans les avis et messages
- Détection de doublons / fake profiles
- Alerte admin en cas de score de risque élevé

### 4.4 Génération assistée (phase 2)
- Aide à la rédaction de mission (Claude/GPT) côté client
- Aide à la rédaction de bio côté consultant
- Génération de questions de quizz par domaine

---

## 🌐 5. Landing page web

### 5.1 Sections de la landing
1. **Hero** : titre fort + CTA téléchargement (App Store / Google Play)
2. **Pour qui ?** : sections clients et consultants avec bénéfices
3. **Comment ça marche ?** : 3–4 étapes illustrées
4. **Fonctionnalités phares** : matching IA, gestion RH, avis, etc.
5. **Témoignages** : avis utilisateurs (carrousel)
6. **Domaines couverts** : grille de domaines d'expertise
7. **Sécurité / RGPD** : engagement plateforme
8. **FAQ**
9. **Contact** : formulaire + coordonnées
10. **Footer** : mentions légales, CGU, politique de confidentialité, réseaux sociaux

### 5.2 Caractéristiques techniques
- **Responsive** mobile-first
- **Performance** : score Lighthouse ≥ 90
- **SEO** : balises meta, Open Graph, sitemap, schema.org
- **Tracking** : Google Analytics 4 / Plausible / Matomo (RGPD friendly)
- **Cookies** : bannière conforme RGPD
- **Accessibilité** : WCAG 2.1 niveau AA

---

## 🛠️ 6. Back-office administration

### 6.1 Authentification admin
- URL séparée (ex: `admin.synapplink.com`)
- 2FA obligatoire pour les admins
- Logs d'audit de toutes les actions

### 6.2 Modules d'administration

#### F-ADM-01 — Dashboard global
- KPIs : utilisateurs actifs, missions en cours, CA généré, NPS
- Graphiques : évolution inscriptions, missions, avis
- Alertes : signalements en attente, profils à valider

#### F-ADM-02 — Gestion des utilisateurs
- Liste paginée + recherche + filtres (rôle, statut, date inscription)
- Fiche détaillée par user
- Actions : valider, suspendre, supprimer (soft delete), réinitialiser MDP
- Validation des inscriptions consultant (après quizz)
- Vue de l'activité (missions, avis, signalements)

#### F-ADM-03 — Modération des avis
- File des avis à modérer (signalés ou flaggés par IA)
- Actions : valider, masquer, supprimer, contacter l'auteur
- Historique des modérations

#### F-ADM-04 — Gestion des domaines & compétences
- CRUD des domaines d'expertise
- CRUD des tags de compétences
- Fusion / scission de tags (nettoyage)

#### F-ADM-05 — Gestion des missions
- Vue toutes missions
- Détection de missions suspectes
- Possibilité de retirer une mission

#### F-ADM-06 — Gestion du quizz
- CRUD des questions par domaine
- Statistiques de réussite
- Niveau de difficulté

#### F-ADM-07 — Communications
- Envoi d'emails / push notifications de masse
- Création de campagnes ciblées (segments)
- Templates d'emails

#### F-ADM-08 — Paramètres plateforme
- Configuration générale
- Gestion des admins (rôles)
- Logs système
- Maintenance mode

---

## 🎨 7. Interface & ergonomie

### Principes UX
- **Mobile first** sur l'app
- **Navigation fluide** : 3 taps max pour atteindre toute fonctionnalité
- **Micro-interactions** soignées (animations Lottie, transitions)
- **Mode sombre** par défaut (cohérent avec la charte) + mode clair
- **Accessibilité** : contraste AA minimum, navigation clavier sur web, VoiceOver/TalkBack

### Standards
- iOS : Human Interface Guidelines
- Android : Material Design 3
- Web : WCAG 2.1 AA

---

## 🔒 8. Sécurité, RGPD & conformité

### 8.1 Sécurité technique
- HTTPS partout (TLS 1.3)
- Hash mots de passe : argon2id ou bcrypt cost ≥ 12
- JWT avec rotation des refresh tokens
- Rate limiting (anti brute-force, anti-DDoS)
- CORS strict
- CSP, HSTS, X-Frame-Options
- Validation et sanitisation de toutes les entrées
- Chiffrement des données sensibles au repos (AES-256)
- Audits de sécurité annuels

### 8.2 RGPD
- Mentions légales et politique de confidentialité accessibles
- Consentement explicite (cases à cocher non pré-cochées)
- Droit d'accès, rectification, suppression, portabilité
- Export des données utilisateur (JSON/PDF)
- Suppression de compte avec délai de grâce 30 jours
- Registre des traitements
- DPO désigné
- Hébergement UE (recommandé : OVH, Scaleway, AWS Paris/Frankfurt)
- Anonymisation des données analytics
- Sous-traitants conformes (DPA signés)

### 8.3 Modération & sécurité utilisateur
- Signalement de contenu en 1 tap
- Blocage d'utilisateur
- Détection de harcèlement / spam (IA)

---

## 🧱 9. Architecture technique recommandée

### Stack proposée

| Couche | Technologies recommandées |
|---|---|
| **App mobile** | React Native + Expo, ou Flutter |
| **Landing page** | Next.js (SSG/ISR) ou Astro |
| **Back-office** | React + Vite + Tailwind, ou Next.js |
| **API Backend** | Node.js (NestJS ou Fastify) ou Python (FastAPI) |
| **Base de données** | PostgreSQL (relationnel) + Redis (cache, sessions) |
| **Stockage fichiers** | S3 / Scaleway Object Storage / OVH |
| **Recherche** | Meilisearch ou Typesense (full-text) |
| **Embeddings IA** | pgvector (extension PostgreSQL) ou Pinecone/Qdrant |
| **LLM matching** | OpenAI / Anthropic Claude / Mistral (selon coût et latence) |
| **Temps réel** | WebSocket (Socket.io) ou Pusher |
| **Push notifications** | Firebase Cloud Messaging + APNs |
| **Emails transactionnels** | Resend, Postmark ou Brevo |
| **Authentification** | JWT custom, ou Clerk / Supabase Auth |
| **Monitoring** | Sentry, LogRocket, Datadog |
| **CI/CD** | GitHub Actions + déploiement automatisé |
| **Hébergement** | Vercel (front) + Railway/Render/Scaleway (back) |
| **Conteneurisation** | Docker + Docker Compose |

### Architecture haut niveau

```
┌──────────────┐    ┌──────────────┐    ┌──────────────┐
│  App Mobile  │    │ Landing Page │    │  Back-office │
│ (RN / Flutter│    │  (Next.js)   │    │   (React)    │
└──────┬───────┘    └──────┬───────┘    └──────┬───────┘
       │                   │                    │
       └───────────────────┼────────────────────┘
                           │  HTTPS / REST + WS
                  ┌────────▼──────────┐
                  │   API Gateway     │
                  │  (Node / FastAPI) │
                  └────┬──────────┬───┘
                       │          │
        ┌──────────────┘          └─────────────┐
        │                                        │
┌───────▼────────┐                      ┌────────▼────────┐
│  PostgreSQL    │                      │  Redis Cache    │
│  + pgvector    │                      │  + Queues       │
└────────────────┘                      └─────────────────┘
        │                                        │
┌───────▼────────┐  ┌───────────────┐  ┌─────────▼───────┐
│  S3 Storage    │  │ LLM / IA APIs │  │ Worker (BullMQ) │
│  (fichiers)    │  │ (OpenAI etc.) │  │ matching async  │
└────────────────┘  └───────────────┘  └─────────────────┘
```

### Modèle de données — entités principales

```
User (id, email, role, ...)
├── ClientProfile (company, sector, ...)
├── ConsultantProfile (bio, tjm, validated, ...)
│   ├── Skill (n-n)
│   ├── Domain (n-n)
│   ├── Experience (1-n)
│   └── Certification (1-n)
├── Mission (title, description, budget, status, ...)
│   ├── Application (consultant_id, status, ...)
│   ├── Message (content, sent_at, ...)
│   └── Review (rating, text, ...)
├── Favorite (target_type, target_id)
├── Notification (type, read, ...)
└── QuizAttempt (score, passed, ...)
```

---

## 📦 10. Livrables attendus

| Livrable | Description |
|---|---|
| **App mobile iOS** | Build .ipa publiable sur App Store |
| **App mobile Android** | Build .aab publiable sur Google Play |
| **Landing page** | Site déployé sur domaine principal |
| **Back-office admin** | Dashboard déployé sur sous-domaine sécurisé |
| **API backend** | Documentation OpenAPI / Swagger |
| **Code source** | Repository Git avec README + branches gitflow |
| **Documentation technique** | Architecture, déploiement, schéma BDD |
| **Documentation utilisateur** | Guides client, consultant, admin |
| **Cahier de tests** | Tests unitaires (≥ 70% couverture), e2e (Cypress/Playwright/Detox) |
| **Cahier de recette** | Plan de tests d'acceptation |
| **Formation** | Sessions live + tutoriels vidéo |
| **Maintenance** | SLA, plan de support post-livraison |

---

## 📅 11. Planning prévisionnel

| Phase | Durée | Activités principales |
|---|---|---|
| **Phase 1 — Conception** | 1 mois | UX research, wireframes, design system, prototypes Figma, validation client |
| **Phase 2 — Développement** | 3 mois | Sprint Agile 2 semaines, backend + front + IA, intégration continue |
| **Phase 3 — Tests & Recette** | 1 mois | Tests unitaires, e2e, recette utilisateur, corrections |
| **Phase 4 — Déploiement & Formation** | 1 mois | Mise en production, soumission aux stores, formation, support post-launch |

**Durée totale : 6 mois**

---

## ✅ 12. Critères d'acceptation (Definition of Done)

- [ ] Toutes les fonctionnalités du cahier des charges implémentées
- [ ] Tests unitaires : couverture ≥ 70 %
- [ ] Tests e2e des parcours critiques verts
- [ ] Performance : LCP < 2.5s, score Lighthouse ≥ 90
- [ ] Sécurité : audit OWASP Top 10 sans vulnérabilité critique
- [ ] RGPD : conformité validée
- [ ] App publiée sur App Store et Google Play
- [ ] Landing page indexée par Google
- [ ] Documentation complète livrée
- [ ] Formation des admins effectuée
- [ ] Plan de support défini

---

## 🚀 13. Évolutions futures (Roadmap V2+)

- Paiement intégré (Stripe Connect)
- Facturation automatique
- Signature électronique de contrats (DocuSign / Yousign)
- Marketplace de formations
- Module de timesheet / pointage
- Intégrations : Slack, Teams, Google Calendar
- Application desktop (Electron / Tauri)
- API publique pour partenaires
- Marque blanche pour grandes entreprises
- Internationalisation : EN, ES, DE, IT
- Mode IA conversationnel (chatbot d'aide à la recherche)

---

## 📚 14. Glossaire

| Terme | Définition |
|---|---|
| **Matching IA** | Score de correspondance calculé entre un consultant et une mission |
| **Mission** | Projet ou prestation publié(e) par un client |
| **Fiche de poste** | Profil professionnel détaillé du consultant |
| **Quizz d'entrée** | Test de validation des compétences avant accès plateforme |
| **Relais d'activité** | Délégation d'une activité par un client à un consultant |
| **Embeddings** | Représentations vectorielles utilisées par l'IA pour la similarité sémantique |
| **TJM** | Tarif Journalier Moyen |

---

## 🤝 15. Notes pour l'IA de développement (Claude / Cursor / Copilot)

> Ce projet utilise l'identité visuelle Synapplink — voir `design.md`.

**Conventions de code** :
- Langues UI : français en phase 1
- Nomenclature : camelCase pour JS/TS, snake_case pour SQL
- Composants : PascalCase
- Conventional Commits : `feat:`, `fix:`, `docs:`, `refactor:`, `test:`, `chore:`
- Branches : `feature/`, `bugfix/`, `hotfix/`

**Priorités produit (en cas d'arbitrage)** :
1. Sécurité & RGPD
2. Qualité du matching IA
3. Fluidité de l'expérience utilisateur
4. Performance
5. Esthétique fidèle à la charte

**À toujours respecter** :
- Charte graphique (`design.md`)
- Accessibilité WCAG 2.1 AA
- Architecture évolutive (modulaire, découplée)
- Pas de lock-in fournisseur sur les composants critiques
- Tests systématiques pour toute fonctionnalité critique

---

*Ce document est vivant et évoluera selon les retours des parties prenantes et les itérations produit.*
