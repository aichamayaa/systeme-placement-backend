# Système de placement — Backend

API REST ASP.NET Core du système de placement en ligne du Cégep.

Le backend centralise l’authentification et les principales fonctionnalités de la plateforme : gestion des utilisateurs, des cégeps et des domaines d’études, profils d’entreprise, offres d’emploi et de stage, candidatures, demandes de stage, offres directes, confirmations et notifications.

## Technologies

- .NET 8 et ASP.NET Core Web API
- Entity Framework Core
- MySQL
- Authentification JWT

## Démarrage

1. Ouvrir `SystemePlacement.sln` dans Visual Studio.
2. Configurer la connexion MySQL dans `SystemePlacement.Web/appsettings.json`.
3. Définir `SystemePlacement.Web` comme projet de démarrage.
4. Lancer l’application.

Pour appliquer les migrations depuis un terminal :

```bash
dotnet ef database update --project SystemePlacement.Web

### Comptes de démonstration / Demo accounts

| Rôle / Role | Utilisateur / Username | Mot de passe / Password |
|---|---|---|
| Super administrateur / Super administrator | `superadmin` | `SuperAdmin123!` |
| Administrateur (Cégep Gérald-Godin) / Administrator | `admin` | `Admin123!` |

Les comptes employeur, étudiant et responsable de stage ne sont pas créés automatiquement : l'administrateur les crée dans « Gestion des utilisateurs ».
The employer, student and internship-coordinator accounts are not created automatically: the administrator creates them in "User management".
