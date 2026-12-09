# Quiz HTML, CSS & JS

Projet Front-End – Développement Web (AU 2026/2027) – ESC Sfax

## Description
Application web d'une seule page (`index.html`) : un quiz interactif de 10 questions sur HTML, CSS et JavaScript, chronométré, avec score, correction détaillée et historique des résultats. Réalisé en HTML, CSS et JavaScript purs, sans framework.

## Fonctionnalités principales
- QCM de 10 questions, ordre des questions et des réponses mélangé à chaque partie
- Chronomètre de 20 s par question avec barre de progression animée
- Validation du formulaire d'accueil (prénom obligatoire, lettres uniquement)
- Retour immédiat après chaque réponse (bonne/mauvaise) avec explication
- Écran de résultat : score, message personnalisé et correction complète
- Résultats sauvegardés avec `localStorage` (historique des 5 derniers scores, bouton pour l'effacer)
- Raccourcis clavier (touches A, B, C, D)
- Interface responsive, animations CSS, respect de `prefers-reduced-motion`

## Rendu final
🔗 **GitHub Pages : https://VOTRE-PSEUDO.github.io/nom_prenom_quiz/**

## Nouveautés explorées
- Utilisation de `localStorage` avec `JSON.parse` / `JSON.stringify`
- Animations CSS (`@keyframes`, `transform`, `transition`) et barre de temps pilotée par JavaScript
- Algorithme de mélange Fisher-Yates
- Validation avec expression régulière Unicode (`\p{L}`)
- Protection contre l'injection HTML (échappement du prénom)

## Difficultés rencontrées
- Remise à zéro de l'animation de la barre de temps à chaque nouvelle question
- Garder la bonne réponse correcte après le mélange des options
- Éviter que le chronomètre et le clic ne comptent deux fois la même réponse

## Solutions apportées
- Désactivation temporaire de la transition puis forçage du recalcul (`offsetWidth`) avant de la relancer
- Stockage de l'état `ok` dans chaque option avant le mélange
- Variable `locked` + `clearInterval` pour bloquer toute double réponse
- Recherche dans la documentation MDN et tests manuels sur ordinateur et téléphone
