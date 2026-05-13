# 📱 SYNAPPLINK — Nomenclature des écrans & Parcours utilisateurs

> Document de référence pour l'organisation complète de l'application mobile.
> À utiliser dans Figma, le code, et la documentation projet.

---

## 🎯 Convention de nommage

### Structure standardisée
```
[ZONE]-[RÔLE]-[NUMÉRO]-[NomEcran]
```

### Codes ZONE
| Code | Zone |
|---|---|
| `ONB` | Onboarding (commun) |
| `AUTH` | Authentification |
| `CLI` | Espace Client |
| `CON` | Espace Consultant |
| `SHR` | Shared (commun aux deux rôles) |
| `SET` | Settings / Paramètres |
| `MOD` | Modales & Bottom sheets |
| `ERR` | Erreurs & États spéciaux |

### Codes RÔLE
| Code | Rôle |
|---|---|
| `ALL` | Tous les utilisateurs |
| `CLI` | Client uniquement |
| `CON` | Consultant uniquement |

### Exemple
`CLI-CLI-05-Dashboard` = écran Dashboard (n°5) de la zone Client, pour le rôle Client

---

## 🌐 ARBORESCENCE COMPLÈTE — TOUS LES ÉCRANS

### 🎬 1. ONBOARDING & LANCEMENT (commun)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `ONB-ALL-001-Splash` | Splash Screen | Logo animé au démarrage |
| `ONB-ALL-002-Welcome` | Bienvenue | Intro de la plateforme |
| `ONB-ALL-003-Tour01` | Tour produit — Étape 1 | Présentation matching IA |
| `ONB-ALL-004-Tour02` | Tour produit — Étape 2 | Gestion des missions |
| `ONB-ALL-005-Tour03` | Tour produit — Étape 3 | Notation & confiance |
| `ONB-ALL-006-RoleSelection` | Choix du rôle | Client ou Consultant |
| `ONB-ALL-007-LanguageSelection` | Choix de la langue | FR / EN (futur) |
| `ONB-ALL-008-LocationPermission` | Permission de géolocalisation | Demande système |
| `ONB-ALL-009-NotificationPermission` | Permission de notifications | Demande système |

---

### 🔐 2. AUTHENTIFICATION (commun)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `AUTH-ALL-010-AuthHub` | Hub d'authentification | Choix Login / Signup |
| `AUTH-ALL-011-Login` | Connexion | Email + mot de passe |
| `AUTH-ALL-012-LoginSSO` | Connexion SSO | Apple / Google / LinkedIn |
| `AUTH-ALL-013-Biometric` | Connexion biométrique | Face ID / Empreinte |
| `AUTH-ALL-014-ForgotPassword` | Mot de passe oublié | Saisie email |
| `AUTH-ALL-015-EmailSent` | Email envoyé | Confirmation envoi reset |
| `AUTH-ALL-016-ResetPassword` | Réinitialisation MDP | Nouveau mot de passe |
| `AUTH-ALL-017-PasswordChanged` | MDP modifié | Confirmation succès |
| `AUTH-CLI-018-SignupClient01` | Inscription Client — Étape 1 | Email + MDP |
| `AUTH-CLI-019-SignupClient02` | Inscription Client — Étape 2 | Infos personnelles |
| `AUTH-CLI-020-SignupClient03` | Inscription Client — Étape 3 | Infos entreprise |
| `AUTH-CLI-021-SignupClient04` | Inscription Client — Étape 4 | CGU + RGPD |
| `AUTH-CON-022-SignupConsultant01` | Inscription Consultant — Étape 1 | Email + MDP |
| `AUTH-CON-023-SignupConsultant02` | Inscription Consultant — Étape 2 | Infos personnelles |
| `AUTH-CON-024-SignupConsultant03` | Inscription Consultant — Étape 3 | Domaines & expertise |
| `AUTH-CON-025-SignupConsultant04` | Inscription Consultant — Étape 4 | Localisation |
| `AUTH-CON-026-SignupConsultant05` | Inscription Consultant — Étape 5 | CGU + RGPD |
| `AUTH-ALL-027-EmailVerification` | Vérification email | OTP / Lien magique |
| `AUTH-ALL-028-PhoneVerification` | Vérification téléphone | OTP SMS |
| `AUTH-ALL-029-SignupSuccess` | Inscription réussie | Animation + CTA |
| `AUTH-ALL-030-AccountBlocked` | Compte bloqué | Trop de tentatives |

---

### 🎓 3. PARCOURS CONSULTANT — VALIDATION (Quizz d'entrée)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-031-QuizIntro` | Intro Quizz | Présentation du test |
| `CON-CON-032-QuizDomainSelection` | Sélection domaine quizz | Choix du domaine à tester |
| `CON-CON-033-QuizQuestion` | Question Quizz | QCM (réutilisable) |
| `CON-CON-034-QuizPause` | Pause Quizz | Confirmation de quitter |
| `CON-CON-035-QuizSubmitting` | Envoi en cours | Loader |
| `CON-CON-036-QuizSuccess` | Quizz réussi | Badge + animation succès |
| `CON-CON-037-QuizFailed` | Quizz échoué | Message + retry 7j |
| `CON-CON-038-QuizCooldown` | Période d'attente | Compte à rebours retry |
| `CON-CON-039-CertificationBadge` | Badge de certification | Détails du badge obtenu |

---

### 🏠 4. ESPACE CLIENT

#### 4.1 Accueil & Navigation principale

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-040-Dashboard` | Dashboard Client | Accueil avec suggestions IA |
| `CLI-CLI-041-DashboardEmpty` | Dashboard vide | Premier usage, pas de mission |

#### 4.2 Recherche & Découverte

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-042-Search` | Recherche consultants | Barre + résultats |
| `CLI-CLI-043-SearchEmpty` | Aucun résultat | État vide avec suggestions |
| `CLI-CLI-044-SearchHistory` | Historique de recherche | Recherches récentes |
| `CLI-CLI-045-SearchSuggestions` | Suggestions de recherche | Auto-complete |
| `CLI-CLI-046-Filters` | Filtres avancés | Bottom sheet de filtres |
| `CLI-CLI-047-SortOptions` | Options de tri | Match / Note / Expérience / TJM |
| `CLI-CLI-048-DomainsList` | Liste des domaines | Exploration par domaine |
| `CLI-CLI-049-DomainDetail` | Détail d'un domaine | Consultants d'un domaine |
| `CLI-CLI-050-AISuggestions` | Suggestions IA détaillées | Top consultants pour vous |

#### 4.3 Fiche consultant

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-051-ConsultantProfile` | Profil consultant | Fiche détaillée |
| `CLI-CLI-052-ConsultantAbout` | Onglet À propos | Bio + compétences |
| `CLI-CLI-053-ConsultantExperience` | Onglet Expériences | Timeline professionnelle |
| `CLI-CLI-054-ConsultantReviews` | Onglet Avis | Tous les avis reçus |
| `CLI-CLI-055-ConsultantPortfolio` | Onglet Portfolio | Galerie réalisations |
| `CLI-CLI-056-ConsultantCV` | CV consultant | Visualisation PDF |
| `CLI-CLI-057-ContactConsultant` | Contacter | Modal de prise de contact |

#### 4.4 Missions

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-058-MissionsList` | Mes missions | Vue Kanban / liste |
| `CLI-CLI-059-MissionsEmpty` | Aucune mission | État vide + CTA |
| `CLI-CLI-060-MissionCreate01` | Créer mission — Étape 1 | Titre + description |
| `CLI-CLI-061-MissionCreate02` | Créer mission — Étape 2 | Compétences requises |
| `CLI-CLI-062-MissionCreate03` | Créer mission — Étape 3 | Budget + durée |
| `CLI-CLI-063-MissionCreate04` | Créer mission — Étape 4 | Localisation + dates |
| `CLI-CLI-064-MissionCreate05` | Créer mission — Étape 5 | Récapitulatif |
| `CLI-CLI-065-MissionPublishSuccess` | Mission publiée | Confirmation + matches |
| `CLI-CLI-066-MissionMatchesPreview` | Aperçu des matches | 5 consultants suggérés |
| `CLI-CLI-067-MissionDetail` | Détail mission | Vue complète |
| `CLI-CLI-068-MissionEdit` | Modifier mission | Édition |
| `CLI-CLI-069-MissionApplications` | Candidatures reçues | Consultants intéressés |
| `CLI-CLI-070-MissionAssigned` | Mission assignée | Mission en cours |
| `CLI-CLI-071-MissionDeliverables` | Livrables | Suivi des livrables |
| `CLI-CLI-072-MissionMilestones` | Jalons mission | Timeline jalons |
| `CLI-CLI-073-MissionHistory` | Historique mission | Activités passées |
| `CLI-CLI-074-MissionClose` | Clôturer mission | Confirmation fin |
| `CLI-CLI-075-MissionArchived` | Mission archivée | Vue read-only |

#### 4.5 Relais d'activité

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-076-RelayActivity` | Déléguer une activité | Sélection consultant |
| `CLI-CLI-077-RelayCompose` | Rédiger la délégation | Message + briefing |
| `CLI-CLI-078-RelaySent` | Délégation envoyée | Confirmation |
| `CLI-CLI-079-RelayTracking` | Suivi délégation | Statut envoyé/lu/répondu |

#### 4.6 Gestion RH & Reporting

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-080-HRDashboard` | Dashboard RH | Vue d'ensemble |
| `CLI-CLI-081-ConsultantsManaged` | Consultants gérés | Liste équipe consultants |
| `CLI-CLI-082-Reporting` | Reporting | Stats & graphiques |
| `CLI-CLI-083-ReportingExport` | Export rapport | CSV / PDF |
| `CLI-CLI-084-BudgetTracking` | Suivi budget | Consommation par mission |

#### 4.7 Favoris

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-085-Favorites` | Mes favoris | Liste consultants favoris |
| `CLI-CLI-086-FavoritesTags` | Tags favoris | Organisation par tag |
| `CLI-CLI-087-FavoritesEmpty` | Aucun favori | État vide |

#### 4.8 Notation

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CLI-CLI-088-RateConsultant` | Noter le consultant | 5 étoiles + avis |
| `CLI-CLI-089-RateSuccess` | Avis publié | Confirmation |
| `CLI-CLI-090-EditReview` | Modifier l'avis | Édition (7j) |
| `CLI-CLI-091-MyReviews` | Mes avis donnés | Historique |

---

### 🧠 5. ESPACE CONSULTANT

#### 5.1 Accueil & Navigation principale

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-092-Dashboard` | Dashboard Consultant | Accueil + stats + missions |
| `CON-CON-093-DashboardOnboarding` | Onboarding dashboard | Premier usage post-quizz |

#### 5.2 Profil & Fiche de poste

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-094-MyProfile` | Mon profil | Vue de mon profil public |
| `CON-CON-095-ProfileEditor` | Éditer profil | Hub d'édition |
| `CON-CON-096-EditMainInfo` | Infos principales | Headline + bio |
| `CON-CON-097-EditDomains` | Domaines d'expertise | Multi-select |
| `CON-CON-098-EditSkills` | Compétences | Tags ajoutables |
| `CON-CON-099-EditExperiences` | Expériences pro | Liste timeline |
| `CON-CON-100-AddExperience` | Ajouter expérience | Formulaire |
| `CON-CON-101-EditExperience` | Modifier expérience | Formulaire édition |
| `CON-CON-102-EditEducation` | Formations | Liste |
| `CON-CON-103-AddEducation` | Ajouter formation | Formulaire |
| `CON-CON-104-EditCertifications` | Certifications | Liste |
| `CON-CON-105-AddCertification` | Ajouter certification | Formulaire |
| `CON-CON-106-EditLanguages` | Langues parlées | Multi-select avec niveau |
| `CON-CON-107-EditPricing` | Tarification | TJM + options |
| `CON-CON-108-EditAvailability` | Disponibilité | Calendrier |
| `CON-CON-109-EditLocation` | Localisation | Adresse + remote |
| `CON-CON-110-EditExternalLinks` | Liens externes | LinkedIn, site, portfolio |
| `CON-CON-111-UploadCV` | Upload CV | Sélection fichier |
| `CON-CON-112-UploadPortfolio` | Upload portfolio | Galerie |
| `CON-CON-113-ProfilePreview` | Aperçu profil | Vue côté client |
| `CON-CON-114-CompletionScore` | Score de complétude | Détails à compléter |

#### 5.3 Missions reçues

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-115-ReceivedMissions` | Missions reçues | Liste propositions |
| `CON-CON-116-ReceivedEmpty` | Aucune proposition | État vide |
| `CON-CON-117-MissionInvitation` | Détail invitation | Mission proposée |
| `CON-CON-118-AcceptMission` | Accepter mission | Confirmation |
| `CON-CON-119-RefuseMission` | Refuser mission | Motif optionnel |
| `CON-CON-120-NegotiateMission` | Négocier mission | Contre-proposition |
| `CON-CON-121-ActiveMissions` | Missions actives | En cours |
| `CON-CON-122-ActiveMissionDetail` | Détail mission active | Suivi mission |
| `CON-CON-123-DeliverableUpload` | Soumettre livrable | Upload + commentaire |
| `CON-CON-124-MissionsHistory` | Historique missions | Terminées + archivées |

#### 5.4 Recherche de missions (côté consultant)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-125-MissionsSearch` | Chercher des missions | Marketplace missions |
| `CON-CON-126-MissionsFilters` | Filtres missions | Bottom sheet |
| `CON-CON-127-MissionPublicDetail` | Détail mission publique | Vue mission ouverte |
| `CON-CON-128-ApplyMission` | Postuler à une mission | Candidature |
| `CON-CON-129-ApplicationSent` | Candidature envoyée | Confirmation |
| `CON-CON-130-MyApplications` | Mes candidatures | Suivi statut |

#### 5.5 Favoris consultant

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-131-FavoritesMissions` | Missions favorites | Liste |
| `CON-CON-132-FavoritesClients` | Clients favoris | Liste |
| `CON-CON-133-FavoritesEmpty` | Aucun favori | État vide |

#### 5.6 Statistiques & Performance

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `CON-CON-134-Statistics` | Mes statistiques | Vues, matches, missions |
| `CON-CON-135-EarningsOverview` | Revenus | Vue mensuelle/annuelle |
| `CON-CON-136-PerformanceInsights` | Insights performance | Recommandations IA |
| `CON-CON-137-ReputationScore` | Score de réputation | Détails note moyenne |
| `CON-CON-138-MyReviewsReceived` | Avis reçus | Tous les avis clients |

---

### 💬 6. MESSAGERIE & NOTIFICATIONS (commun)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SHR-ALL-139-Messages` | Liste conversations | Inbox |
| `SHR-ALL-140-MessagesEmpty` | Aucune conversation | État vide |
| `SHR-ALL-141-MessageThread` | Conversation | Chat 1-to-1 |
| `SHR-ALL-142-MessageAttachment` | Pièce jointe | Visualisation |
| `SHR-ALL-143-MessageSearch` | Rechercher dans messages | Recherche full-text |
| `SHR-ALL-144-Notifications` | Notifications | Liste notifs |
| `SHR-ALL-145-NotificationsEmpty` | Aucune notif | État vide |
| `SHR-ALL-146-NotificationDetail` | Détail notification | Action contextuelle |

---

### ⚙️ 7. PARAMÈTRES & COMPTE (commun)

#### 7.1 Hub paramètres

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-147-Settings` | Paramètres | Hub principal |
| `SET-ALL-148-Account` | Mon compte | Infos compte |
| `SET-ALL-149-EditAccount` | Modifier compte | Édition email/téléphone |
| `SET-ALL-150-ChangePassword` | Changer MDP | Form |
| `SET-ALL-151-ChangeEmail` | Changer email | Form + verification |
| `SET-ALL-152-Personalization` | Personnalisation | Thème, langue |
| `SET-ALL-153-LanguageSettings` | Langue | Sélection FR/EN |
| `SET-ALL-154-AppearanceSettings` | Apparence | Sombre / clair / auto |

#### 7.2 Notifications

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-155-NotificationSettings` | Paramètres notifs | Préférences globales |
| `SET-ALL-156-PushSettings` | Notifications push | Config par catégorie |
| `SET-ALL-157-EmailSettings` | Notifications email | Config par catégorie |
| `SET-ALL-158-SMSSettings` | Notifications SMS | Config |

#### 7.3 Confidentialité & Sécurité

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-159-PrivacySettings` | Confidentialité | Hub vie privée |
| `SET-ALL-160-DataExport` | Exporter mes données | RGPD export |
| `SET-ALL-161-DataExportSent` | Export envoyé | Confirmation |
| `SET-ALL-162-BlockedUsers` | Utilisateurs bloqués | Liste |
| `SET-ALL-163-Security` | Sécurité | Hub sécurité |
| `SET-ALL-164-TwoFactorAuth` | Double authentification | Configuration 2FA |
| `SET-ALL-165-TwoFactorSetup` | Activer 2FA | Setup TOTP |
| `SET-ALL-166-ConnectedDevices` | Appareils connectés | Sessions actives |
| `SET-ALL-167-LoginHistory` | Historique connexions | Logs |
| `SET-ALL-168-BiometricSettings` | Paramètres biométrie | Activer Face ID |

#### 7.4 Disponibilité (consultant)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-CON-169-AvailabilityToggle` | Statut disponibilité | Disponible / Indisponible |
| `SET-CON-170-AvailabilitySchedule` | Planning disponibilité | Calendrier |
| `SET-CON-171-VacationMode` | Mode vacances | Pause temporaire |

#### 7.5 Facturation & Paiement (futur)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-172-Billing` | Facturation | Hub facturation |
| `SET-ALL-173-PaymentMethods` | Moyens de paiement | CB, virement |
| `SET-ALL-174-AddPaymentMethod` | Ajouter moyen paiement | Form |
| `SET-ALL-175-Invoices` | Factures | Liste |
| `SET-ALL-176-InvoiceDetail` | Détail facture | PDF visualisation |
| `SET-ALL-177-Subscription` | Abonnement | Plan actuel |
| `SET-ALL-178-UpgradePlan` | Changer de plan | Comparaison |

#### 7.6 Aide & Support

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-179-HelpCenter` | Centre d'aide | FAQ + recherche |
| `SET-ALL-180-FAQ` | FAQ | Questions fréquentes |
| `SET-ALL-181-FAQDetail` | Détail FAQ | Réponse étendue |
| `SET-ALL-182-ContactSupport` | Contacter support | Form |
| `SET-ALL-183-ContactSent` | Message envoyé | Confirmation |
| `SET-ALL-184-LiveChat` | Chat en direct | Support live |
| `SET-ALL-185-ReportProblem` | Signaler un problème | Form bug report |

#### 7.7 À propos & Légal

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-186-About` | À propos | Version + équipe |
| `SET-ALL-187-Terms` | CGU | Conditions générales |
| `SET-ALL-188-Privacy` | Politique de confidentialité | RGPD |
| `SET-ALL-189-Cookies` | Cookies | Politique cookies |
| `SET-ALL-190-Licenses` | Licences | Open source |
| `SET-ALL-191-WhatsNew` | Nouveautés | Changelog |

#### 7.8 Désactivation & Suppression

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-192-DeactivateAccount` | Désactiver compte | Confirmation |
| `SET-ALL-193-DeactivateReason` | Motif désactivation | Survey |
| `SET-ALL-194-DeactivateConfirm` | Confirmation désactivation | Double check |
| `SET-ALL-195-AccountDeactivated` | Compte désactivé | Écran final |
| `SET-ALL-196-DeleteAccount` | Supprimer compte | Avertissement RGPD |
| `SET-ALL-197-DeleteAccountReason` | Motif suppression | Survey |
| `SET-ALL-198-DeleteAccountConfirm` | Confirmation suppression | Saisie mot de passe |
| `SET-ALL-199-AccountDeleted` | Compte supprimé | Écran final |

#### 7.9 Déconnexion

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SET-ALL-200-LogoutConfirm` | Confirmer déconnexion | Modal |
| `SET-ALL-201-LoggedOut` | Déconnecté | Retour au login |

---

### 🎁 8. PROGRAMMES SPÉCIAUX (futur / phase 2)

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `SHR-ALL-202-Referral` | Parrainage | Inviter des amis |
| `SHR-ALL-203-ReferralShare` | Partager invitation | Modal partage |
| `SHR-ALL-204-Achievements` | Réussites | Badges débloqués |
| `SHR-ALL-205-Promotions` | Promotions | Offres en cours |

---

### ⚠️ 9. ÉTATS SPÉCIAUX & ERREURS

| ID | Nom de l'écran | Description courte |
|---|---|---|
| `ERR-ALL-206-NoConnection` | Pas de connexion | Hors ligne |
| `ERR-ALL-207-ServerError` | Erreur serveur | 500 |
| `ERR-ALL-208-NotFound` | Page introuvable | 404 |
| `ERR-ALL-209-Maintenance` | Maintenance | Plateforme indisponible |
| `ERR-ALL-210-AppUpdateRequired` | Mise à jour requise | Force update |
| `ERR-ALL-211-SessionExpired` | Session expirée | Redirection login |
| `ERR-ALL-212-PermissionDenied` | Accès refusé | 403 |
| `ERR-ALL-213-RateLimited` | Trop de tentatives | Rate limiting |

---

### 🪟 10. MODALES & BOTTOM SHEETS COMMUNES

| ID | Nom | Description courte |
|---|---|---|
| `MOD-ALL-214-ConfirmAction` | Confirmation générique | Êtes-vous sûr ? |
| `MOD-ALL-215-Share` | Partager | Options de partage |
| `MOD-ALL-216-Report` | Signaler | Signaler un contenu |
| `MOD-ALL-217-BlockUser` | Bloquer utilisateur | Confirmation |
| `MOD-ALL-218-Filters` | Filtres | Réutilisable |
| `MOD-ALL-219-MoreActions` | Plus d'actions | Menu contextuel |
| `MOD-ALL-220-PhotoViewer` | Visualiseur photo | Plein écran |
| `MOD-ALL-221-VideoPlayer` | Lecteur vidéo | Plein écran |
| `MOD-ALL-222-DocumentViewer` | Visualiseur PDF | Plein écran |
| `MOD-ALL-223-CookieBanner` | Bannière cookies | Première visite |

---

## 🛤️ PARCOURS UTILISATEURS DÉTAILLÉS

### 🎬 Parcours 1 — Premier lancement (commun)

```
ONB-ALL-001-Splash
    ↓
ONB-ALL-002-Welcome
    ↓
ONB-ALL-003-Tour01 → ONB-ALL-004-Tour02 → ONB-ALL-005-Tour03
    ↓
ONB-ALL-006-RoleSelection
    ↓
    ├─[Client]──→ AUTH-ALL-010-AuthHub
    └─[Consultant]──→ AUTH-ALL-010-AuthHub
```

---

### 🆕 Parcours 2 — Inscription Client

```
AUTH-ALL-010-AuthHub
    ↓ [S'inscrire]
AUTH-CLI-018-SignupClient01      (Email + MDP)
    ↓
AUTH-CLI-019-SignupClient02      (Nom, prénom, téléphone)
    ↓
AUTH-CLI-020-SignupClient03      (Entreprise, secteur, fonction)
    ↓
AUTH-CLI-021-SignupClient04      (CGU + RGPD)
    ↓
AUTH-ALL-027-EmailVerification   (OTP / lien)
    ↓
AUTH-ALL-028-PhoneVerification   (OTP SMS)
    ↓
AUTH-ALL-029-SignupSuccess
    ↓
ONB-ALL-009-NotificationPermission
    ↓
ONB-ALL-008-LocationPermission
    ↓
CLI-CLI-040-Dashboard            ✅ Accueil Client
```

---

### 🧠 Parcours 3 — Inscription Consultant

```
AUTH-ALL-010-AuthHub
    ↓ [S'inscrire]
AUTH-CON-022-SignupConsultant01  (Email + MDP)
    ↓
AUTH-CON-023-SignupConsultant02  (Nom, prénom, téléphone)
    ↓
AUTH-CON-024-SignupConsultant03  (Domaines + expertise)
    ↓
AUTH-CON-025-SignupConsultant04  (Localisation + remote)
    ↓
AUTH-CON-026-SignupConsultant05  (CGU + RGPD)
    ↓
AUTH-ALL-027-EmailVerification
    ↓
AUTH-ALL-028-PhoneVerification
    ↓
AUTH-ALL-029-SignupSuccess
    ↓
CON-CON-031-QuizIntro            🎓 Validation obligatoire
    ↓
CON-CON-032-QuizDomainSelection
    ↓
CON-CON-033-QuizQuestion         (×10 questions)
    ↓
CON-CON-035-QuizSubmitting
    ↓
    ├─[Réussi ≥70%]──→ CON-CON-036-QuizSuccess
    │                       ↓
    │                  CON-CON-039-CertificationBadge
    │                       ↓
    │                  CON-CON-094-MyProfile  → Compléter le profil
    │                       ↓
    │                  CON-CON-093-DashboardOnboarding
    │                       ↓
    │                  CON-CON-092-Dashboard ✅ Accueil Consultant
    │
    └─[Échec <70%]───→ CON-CON-037-QuizFailed
                            ↓
                       CON-CON-038-QuizCooldown (7 jours)
```

---

### 🔐 Parcours 4 — Connexion (utilisateur existant)

```
ONB-ALL-001-Splash
    ↓
AUTH-ALL-013-Biometric           (si activé)
    │
    ├─[Succès]────────→ Dashboard (Client ou Consultant)
    │
    └─[Échec / désactivé]
        ↓
AUTH-ALL-011-Login
    ↓
    ├─[OK]────────────→ Dashboard
    ├─[MDP oublié]
    │   ↓
    │   AUTH-ALL-014-ForgotPassword
    │   ↓
    │   AUTH-ALL-015-EmailSent
    │   ↓ [clic lien email]
    │   AUTH-ALL-016-ResetPassword
    │   ↓
    │   AUTH-ALL-017-PasswordChanged
    │   ↓
    │   AUTH-ALL-011-Login
    │
    └─[Trop de tentatives]──→ AUTH-ALL-030-AccountBlocked
```

---

### 🔍 Parcours 5 — Client : Trouver et engager un consultant

```
CLI-CLI-040-Dashboard
    ↓ [Section "Suggestions IA" ou icône Search]
CLI-CLI-042-Search
    ↓ [Filtres]
CLI-CLI-046-Filters → retour à Search avec résultats
    ↓ [Tap sur une card consultant]
CLI-CLI-051-ConsultantProfile
    ↓
    ├─→ CLI-CLI-052-ConsultantAbout
    ├─→ CLI-CLI-053-ConsultantExperience
    ├─→ CLI-CLI-054-ConsultantReviews
    ├─→ CLI-CLI-055-ConsultantPortfolio
    └─→ CLI-CLI-056-ConsultantCV
    ↓ [CTA "Proposer une mission"]
CLI-CLI-060-MissionCreate01
    ↓
CLI-CLI-061-MissionCreate02
    ↓
CLI-CLI-062-MissionCreate03
    ↓
CLI-CLI-063-MissionCreate04
    ↓
CLI-CLI-064-MissionCreate05      (Récap)
    ↓ [Publier]
CLI-CLI-065-MissionPublishSuccess
    ↓
CLI-CLI-066-MissionMatchesPreview (5 consultants matchés)
    ↓
[En attente de réponse du consultant]
    ↓
SHR-ALL-144-Notifications        → Consultant a accepté
    ↓
CLI-CLI-070-MissionAssigned
    ↓
SHR-ALL-141-MessageThread        (Échanges)
    ↓
CLI-CLI-071-MissionDeliverables  (Validation livrables)
    ↓
CLI-CLI-074-MissionClose
    ↓
CLI-CLI-088-RateConsultant       ⭐ Notation
    ↓
CLI-CLI-089-RateSuccess
    ↓
CLI-CLI-075-MissionArchived
```

---

### 📩 Parcours 6 — Consultant : Recevoir et accepter une mission

```
CON-CON-092-Dashboard
    ↓ [Notification push]
SHR-ALL-144-Notifications
    ↓ [Tap notif "Nouvelle mission"]
CON-CON-117-MissionInvitation
    ↓
    ├─[Accepter]────────→ CON-CON-118-AcceptMission
    │                          ↓
    │                     CON-CON-121-ActiveMissions
    │                          ↓
    │                     CON-CON-122-ActiveMissionDetail
    │                          ↓
    │                     SHR-ALL-141-MessageThread (chat client)
    │                          ↓
    │                     CON-CON-123-DeliverableUpload
    │                          ↓
    │                     [Mission terminée]
    │                          ↓
    │                     CON-CON-124-MissionsHistory
    │
    ├─[Refuser]─────────→ CON-CON-119-RefuseMission
    │                          ↓
    │                     CON-CON-115-ReceivedMissions
    │
    └─[Négocier]────────→ CON-CON-120-NegotiateMission
                               ↓
                          SHR-ALL-141-MessageThread
```

---

### 🧠 Parcours 7 — Consultant : Compléter son profil

```
CON-CON-092-Dashboard
    ↓ [Banner "Complétez votre profil"]
CON-CON-114-CompletionScore
    ↓
CON-CON-095-ProfileEditor (hub)
    ↓
    ├─→ CON-CON-096-EditMainInfo       (Bio, headline)
    ├─→ CON-CON-097-EditDomains
    ├─→ CON-CON-098-EditSkills
    ├─→ CON-CON-099-EditExperiences
    │     ├─→ CON-CON-100-AddExperience
    │     └─→ CON-CON-101-EditExperience
    ├─→ CON-CON-102-EditEducation
    │     └─→ CON-CON-103-AddEducation
    ├─→ CON-CON-104-EditCertifications
    │     └─→ CON-CON-105-AddCertification
    ├─→ CON-CON-106-EditLanguages
    ├─→ CON-CON-107-EditPricing
    ├─→ CON-CON-108-EditAvailability
    ├─→ CON-CON-109-EditLocation
    ├─→ CON-CON-110-EditExternalLinks
    ├─→ CON-CON-111-UploadCV
    └─→ CON-CON-112-UploadPortfolio
    ↓ [Aperçu]
CON-CON-113-ProfilePreview
    ↓
CON-CON-094-MyProfile (publication)
```

---

### 💬 Parcours 8 — Messagerie (commun)

```
[Tap icône messages bottom nav]
    ↓
SHR-ALL-139-Messages
    ↓
    ├─[Aucune conv]────→ SHR-ALL-140-MessagesEmpty
    │
    └─[Tap conversation]
        ↓
        SHR-ALL-141-MessageThread
            ↓
            ├─[Pièce jointe]─→ SHR-ALL-142-MessageAttachment
            ├─[Recherche]────→ SHR-ALL-143-MessageSearch
            └─[Signaler]─────→ MOD-ALL-216-Report
```

---

### ⚙️ Parcours 9 — Paramètres complets

```
[Profile → Paramètres]
    ↓
SET-ALL-147-Settings (hub)
    ↓
    ├─→ SET-ALL-148-Account
    │     ├─→ SET-ALL-149-EditAccount
    │     ├─→ SET-ALL-150-ChangePassword
    │     └─→ SET-ALL-151-ChangeEmail
    │
    ├─→ SET-ALL-152-Personalization
    │     ├─→ SET-ALL-153-LanguageSettings
    │     └─→ SET-ALL-154-AppearanceSettings
    │
    ├─→ SET-ALL-155-NotificationSettings
    │     ├─→ SET-ALL-156-PushSettings
    │     ├─→ SET-ALL-157-EmailSettings
    │     └─→ SET-ALL-158-SMSSettings
    │
    ├─→ SET-ALL-159-PrivacySettings
    │     ├─→ SET-ALL-160-DataExport
    │     └─→ SET-ALL-162-BlockedUsers
    │
    ├─→ SET-ALL-163-Security
    │     ├─→ SET-ALL-164-TwoFactorAuth
    │     │     └─→ SET-ALL-165-TwoFactorSetup
    │     ├─→ SET-ALL-166-ConnectedDevices
    │     ├─→ SET-ALL-167-LoginHistory
    │     └─→ SET-ALL-168-BiometricSettings
    │
    ├─→ [Consultant uniquement] SET-CON-169-AvailabilityToggle
    │     ├─→ SET-CON-170-AvailabilitySchedule
    │     └─→ SET-CON-171-VacationMode
    │
    ├─→ SET-ALL-172-Billing
    │     ├─→ SET-ALL-173-PaymentMethods
    │     ├─→ SET-ALL-175-Invoices
    │     └─→ SET-ALL-177-Subscription
    │
    ├─→ SET-ALL-179-HelpCenter
    │     ├─→ SET-ALL-180-FAQ
    │     ├─→ SET-ALL-182-ContactSupport
    │     └─→ SET-ALL-184-LiveChat
    │
    ├─→ SET-ALL-186-About
    │     ├─→ SET-ALL-187-Terms
    │     ├─→ SET-ALL-188-Privacy
    │     └─→ SET-ALL-191-WhatsNew
    │
    └─→ [Zone danger]
          ├─→ SET-ALL-192-DeactivateAccount
          │     ↓
          │   SET-ALL-193-DeactivateReason
          │     ↓
          │   SET-ALL-194-DeactivateConfirm
          │     ↓
          │   SET-ALL-195-AccountDeactivated
          │
          ├─→ SET-ALL-196-DeleteAccount
          │     ↓
          │   SET-ALL-197-DeleteAccountReason
          │     ↓
          │   SET-ALL-198-DeleteAccountConfirm
          │     ↓
          │   SET-ALL-199-AccountDeleted
          │
          └─→ SET-ALL-200-LogoutConfirm
                ↓
              SET-ALL-201-LoggedOut
                ↓
              AUTH-ALL-011-Login
```

---

## 📊 RÉCAPITULATIF NUMÉRIQUE

| Catégorie | Nombre d'écrans |
|---|---|
| 🎬 Onboarding & Lancement | 9 |
| 🔐 Authentification | 21 |
| 🎓 Quizz consultant | 9 |
| 🏠 Espace Client | 52 |
| 🧠 Espace Consultant | 47 |
| 💬 Messagerie & Notifications | 8 |
| ⚙️ Paramètres & Compte | 55 |
| 🎁 Programmes spéciaux | 4 |
| ⚠️ États spéciaux & Erreurs | 8 |
| 🪟 Modales communes | 10 |
| **TOTAL** | **~223 écrans** |

> **Note** : ce chiffre inclut tous les états (intro, formulaire, succès, échec, vide, etc.). Pour le MVP, sélectionne ~80-100 écrans essentiels.

---

## 🎯 PRIORISATION POUR LE MVP

### 🔴 PHASE 1 — MVP (60 écrans essentiels)

**Onboarding minimum (5)** :
- Splash, Welcome, RoleSelection, Notification/Location permissions

**Auth essentielle (8)** :
- AuthHub, Login, ForgotPassword, EmailSent, ResetPassword, SignupClient (1 step), SignupConsultant (1 step), SignupSuccess

**Quizz (4)** :
- QuizIntro, QuizQuestion, QuizSuccess, QuizFailed

**Client core (15)** :
- Dashboard, Search, Filters, ConsultantProfile, MissionCreate (3 steps), MissionsList, MissionDetail, MissionAssigned, RateConsultant, Favorites, plus états vides

**Consultant core (15)** :
- Dashboard, MyProfile, ProfileEditor, EditMainInfo, EditSkills, ReceivedMissions, MissionInvitation, AcceptMission, ActiveMissions, ActiveMissionDetail, MyReviewsReceived, plus états vides

**Shared (5)** :
- Messages, MessageThread, Notifications

**Settings (8)** :
- Settings hub, Account, NotificationSettings, ChangePassword, About, Terms, LogoutConfirm, DeleteAccount

### 🟠 PHASE 2 — Enrichissement (~80 écrans)
+ Tous les sous-écrans d'édition profil consultant
+ Reporting RH client
+ Statistiques consultant
+ Modération avancée
+ Aide & support

### 🟡 PHASE 3 — Premium features (~80 écrans)
+ Facturation & Paiement
+ Parrainage
+ Achievements / Badges
+ Profile preview avancé
+ Multi-langue complet

---

## 💡 BONNES PRATIQUES D'ORGANISATION

### Dans Figma
- **Pages** par zone : `00 — Cover`, `01 — Onboarding`, `02 — Auth`, `03 — Client`, `04 — Consultant`, `05 — Shared`, `06 — Settings`, `07 — Errors`, `08 — Modals`, `09 — Components`
- **Frames** nommés avec l'ID complet : `CLI-CLI-040-Dashboard`
- **Sections Figma** par sous-catégorie
- **Couleur de bordure** par rôle : orange (Client), bleu (Consultant), gris (Commun)

### Dans le code
- **Routes** alignées : `/client/dashboard`, `/consultant/dashboard`, `/auth/login`
- **Composants** d'écran nommés en PascalCase avec suffixe `Screen` : `DashboardClientScreen.tsx`
- **Dossiers** : `src/screens/client/`, `src/screens/consultant/`, `src/screens/shared/`

### Dans la documentation
- Une fiche par écran avec : ID, capture, parcours d'arrivée/sortie, états, composants utilisés, API liées
- Lier chaque écran à un ticket Jira / Linear
- Versionner les écrans (v1, v2, v3) lors d'évolutions

---

*Document de référence — version 1.0 — À mettre à jour au fil du projet.*
