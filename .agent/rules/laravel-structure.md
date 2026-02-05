# Laravel Structure Rule

## Objectif
Garantir que toutes les fonctionnalités générées respectent
l’architecture standard Laravel.

## Règles principales

- Respecter le pattern MVC
- Controllers → `app/Http/Controllers`
- Models → `app/Models`
- Views → `resources/views`
- Routes → `routes/web.php` ou `api.php`

## Organisation

- Une fonctionnalité = un Controller dédié
- Les noms doivent être explicites
- Éviter la logique métier dans les vues
- Utiliser les migrations pour la base de données

## Bonnes pratiques

- Code clair et lisible
- Utilisation des conventions Laravel
- Réutilisation des composants existants
