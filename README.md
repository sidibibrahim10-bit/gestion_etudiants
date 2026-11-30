# Application mobile de gestion des étudiants

Projet fil rouge – *Développement d'applications mobiles 2* – Licence 3
Auteur : Ibrahim `<NOM>` – Groupe / binôme : `<à compléter>`

## Présentation

`gestion_etudiants` est une application mobile Flutter qui permet à un étudiant de Licence 3
de consulter ses informations académiques : tableau de bord, cours, notes et profil.
Elle est organisée selon une architecture **MVVM** et utilise **Material 3**.

> ⚠️ Toutes les données sont **fictives** et l'authentification est **simulée**
> (aucun serveur réel). Voir « Limites connues ».

## Fonctionnalités

Fonctionnalités réellement opérationnelles :

- **Connexion** : formulaire validé (e-mail contenant `@`, mot de passe non vide), affichage/masquage
  du mot de passe, indicateur de chargement, message en cas d'échec d'authentification.
- **Tableau de bord** : message de bienvenue, indicateurs (cours, notes, notifications non lues,
  moyenne pondérée) dans un `Wrap`, liste des notifications, accès rapides, déconnexion.
- **Liste des cours** : 6 cours (code, intitulé, enseignant, crédits) dans un `ListView.builder`.
- **Liste des notes** : note sur 20, coefficient, appréciation et moyenne pondérée.
- **Profil étudiant** : informations personnelles et académiques.
- **États asynchrones** : chargement, succès, liste vide et erreur (widget `AsyncStateView`).

## Captures d'écran

| Connexion | Validation | Échec d'authentification | Tableau de bord |
|---|---|---|---|
| <img src="docs/screenshots/01_connexion.png" width="170"> | <img src="docs/screenshots/02_validation_email.png" width="170"> | <img src="docs/screenshots/03_echec_authentification.png" width="170"> | <img src="docs/screenshots/04_tableau_de_bord.png" width="170"> |

| Notifications | Mes cours | Mes notes | Profil |
|---|---|---|---|
| <img src="docs/screenshots/05_notifications.png" width="170"> | <img src="docs/screenshots/06_liste_cours.png" width="170"> | <img src="docs/screenshots/07_liste_notes.png" width="170"> | <img src="docs/screenshots/08_profil.png" width="170"> |

## Technologies

- Flutter (Material 3) et Dart 3.5 ou plus
- Gestion d'état : `ChangeNotifier` + `ListenableBuilder` (aucun package externe)
- Dépendances : `cupertino_icons` (icônes) ; `flutter_lints` (analyse statique, développement)

## Architecture

```
lib/
├── main.dart
├── models/        Student, Course, Grade, AppNotification
├── screens/       login, home, courses, grades, profile
├── viewmodels/    base, auth, home, courses, grades, profile
├── repositories/  interfaces + implémentations (auth, student, course, grade, notification)
├── services/      MockApiService (données fictives, latence simulée)
├── widgets/       AsyncStateView, StatCard, CourseCard, GradeCard, InfoTile
└── utils/         AppTheme, Validators, ViewState, AppDependencies
```

Flux : `Screen → ViewModel → Repository → Service`. Les écrans ne contiennent ni appel asynchrone
ni logique métier. Le détail figure dans le rapport : [`docs/Rapport_TP_Final_gestion_etudiants.pdf`](docs/Rapport_TP_Final_gestion_etudiants.pdf).

## Installation et exécution

Prérequis : Flutter installé (`flutter doctor`), un émulateur Android ou un téléphone.

```bash
git clone <URL-du-dépôt>
cd <dossier-du-projet>
flutter pub get
flutter run
```

Si les dossiers `android/` ou `ios/` sont absents : `flutter create .` (ne modifie pas `lib/`).

**Identifiants de démonstration (fictifs)** : `etudiant@univ.ml` / `123456`

## Tests

- Aucun test automatisé n'a été écrit à ce stade.
- Tests manuels réalisés sur émulateur Android : e-mail sans `@` refusé, identifiants incorrects
  refusés avec un message clair, connexion avec les identifiants de démonstration, affichage des
  cours, des notes, du profil et des notifications (voir captures et rapport).
- Analyse statique : `flutter analyze` → 
PS C:\Users\IBRAHIM\Downloads\gestion_etudiants\gestion_etudiants> flutter analyze

┌─────────────────────────────────────────────────────────┐
│ A new version of Flutter is available!                  │
│                                                         │
│ To update to the latest version, run "flutter upgrade". │
└─────────────────────────────────────────────────────────┘
Analyzing gestion_etudiants...                                          
No issues found! (ran in 2.6s)

## Limites connues

- Authentification et données **simulées** (pas d'API REST ni de backend).
- **une seule fonctionnalité native** ( notifications système) :
  le panneau « notifications » affiche des données simulées.
- Pas de recherche ni de filtre, pas de persistance locale (la session est perdue au redémarrage).
- Pas de test automatisé ; APK/AAB de release non préparé (`flutter build apk --release` à exécuter).
- Les erreurs inattendues affichent le message brut de l'exception.
- Les identifiants de démonstration sont codés en dur dans le service simulé (aucun secret réel).
