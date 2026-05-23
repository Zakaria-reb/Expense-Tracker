# Expense Tracker
<img width="1919" height="944" alt="Image" src="https://github.com/user-attachments/assets/e092d8e4-d5da-4d62-999d-62c56fe0a0b8" />

Expense Tracker est une application web ASP.NET Core MVC pour la gestion des dépenses personnelles et professionnelles.

L’application permet de créer, modifier et suivre des catégories et des transactions, avec un tableau de bord synthétique pour visualiser l’activité financière.

## Principales fonctionnalités

- Gestion des catégories de dépenses
- Suivi des transactions (ajout, modification, suppression)
- Tableau de bord visuel avec graphiques et statistiques
- Recherche, tri et pagination des données
- Interface web responsive
- Connexion à une base de données SQL Server via Entity Framework Core

## Architecture

- ASP.NET Core 6.0
- MVC (Models, Views, Controllers)
- Entity Framework Core pour l’accès aux données
- Syncfusion pour les composants UI avancés
- Swashbuckle/Swagger pour la documentation d’API

## Configuration

1. Ouvrez le projet dans Visual Studio ou Visual Studio Code.
2. Vérifiez la chaîne de connexion dans `Expense Tracker/appsettings.json` ou `Expense Tracker/appsettings.Development.json`.

Exemple de connexion SQL Server :

```json
"ConnectionStrings": {
  "DevConnection": "Server=localhost;Database=ExpenseTrackerDb;Trusted_Connection=True;MultipleActiveResultSets=true"
}
```

3. Assurez-vous que SQL Server est disponible sur la machine.
4. Exécutez les migrations si nécessaire :

```powershell
cd "d:\Bureau\tmp\dotnet\Expense-Tracker\Expense Tracker"
dotnet ef database update
```

## Démarrage

Lancez l’application depuis Visual Studio ou en ligne de commande :

```powershell
dotnet run --project "d:\Bureau\tmp\dotnet\Expense-Tracker\Expense Tracker\Expense Tracker.csproj"
```

Ensuite, ouvrez le navigateur à l’adresse affichée par la console, par défaut `https://localhost:5001` ou `http://localhost:5000`.

## Contenu du projet

- `Controllers/` : contrôleurs MVC
- `Models/` : modèles de données et contextes EF Core
- `Views/` : vues Razor
- `wwwroot/` : ressources statiques (CSS, JavaScript, librairies)
- `Migrations/` : historique des migrations de la base de données

## Dépendances clés

- `Microsoft.EntityFrameworkCore` 6.0.5
- `Microsoft.EntityFrameworkCore.SqlServer` 6.0.5
- `Microsoft.EntityFrameworkCore.Tools` 6.0.5
- `Swashbuckle.AspNetCore` 6.3.0
- `Syncfusion.EJ2.AspNet.Core` 20.1.0.58

## Licence Syncfusion

Le projet utilise une licence Syncfusion. Vérifiez que la clé de licence est valide avant de déployer en environnement de production.

## Bonnes pratiques

- Sécurisez la chaîne de connexion et ne publiez pas vos identifiants en clair.
- Testez les migrations sur une base de données de développement avant de mettre en production.
- Environnement de développement : `ASPNETCORE_ENVIRONMENT=Development`.

## Support

Pour toute amélioration ou question, consultez le code source des contrôleurs et des vues, puis adaptez les modèles selon vos besoins.
