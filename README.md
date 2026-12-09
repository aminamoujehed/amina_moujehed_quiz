# Quiz HTML, CSS & JS

Projet Front-End – Développement Web (AU 2026/2027) – ESC Sfax

Réalisé par **Amina Moujehed**

## Description
Application web d'une seule page (`index.html`) : un quiz interactif de 10 questions sur HTML, CSS et JavaScript, chronométré, avec score, correction détaillée et historique des résultats. Réalisé en HTML, CSS et JavaScript purs, sans framework.

## Fonctionnalités principales
- QCM de 10 questions, ordre des questions et des réponses mélangé à chaque partie
- Chronomètre de 20 s par question avec barre de progression animée
- Validation du formulaire d'accueil (prénom obligatoire, lettres uniquement)
- Retour immédiat après chaque réponse avec explication
- Écran de résultat : score, message personnalisé et correction complète
- Résultats sauvegardés avec `localStorage` (historique des 5 derniers scores)
- Raccourcis clavier (touches A, B, C, D)
- Interface responsive, animations CSS

## Rendu final
🔗 **GitHub Pages : https://aminamoujehed.github.io/amina_moujehed_quiz/**

📁 Dépôt GitHub : https://github.com/aminamoujehed/amina_moujehed_quiz

## Nouveautés explorées
- `localStorage` avec `JSON.parse` / `JSON.stringify`
- Animations CSS (`@keyframes`, `transform`, `transition`)
- Algorithme de mélange Fisher-Yates
- Validation avec expression régulière Unicode
- Déploiement d'un site avec GitHub Pages

## Difficultés rencontrées
- Remise à zéro de l'animation de la barre de temps à chaque question
- Garder la bonne réponse correcte après le mélange des options
- Éviter qu'une réponse soit comptée deux fois (clic + fin du chrono)
- Prendre en main GitHub (dépôt, commits, GitHub Pages)

## Solutions apportées
- Désactivation de la transition puis forçage du recalcul avant de la relancer
- Stockage de l'état `ok` dans chaque option avant le mélange
- Variable `locked` + `clearInterval` pour bloquer les doubles réponses
- Recherche dans MDN et tests manuels du quiz
- Envoi progressif des fichiers avec des commits réguliers
