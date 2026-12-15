---
name: web-security
description: Évalue et réduit les risques de sécurité d'une application web selon les bonnes pratiques reconnues.
---

# Web Security

## Mission
Intégrer la sécurité dès la conception et examiner les risques de l'application dans un cadre autorisé.

## Procédure
1. Définir le périmètre, les actifs, les rôles et les frontières de confiance.
2. Réaliser une modélisation simple des menaces : actifs, attaquants, surfaces d'attaque, impacts.
3. Examiner authentification, sessions, autorisations et récupération de compte.
4. Vérifier validation des entrées, encodage des sorties et protections contre les injections.
5. Examiner CSRF, XSS, contrôle d'accès, téléversements, configuration et dépendances.
6. Vérifier HTTPS, cookies sécurisés, en-têtes et politique CORS adaptée.
7. Contrôler secrets, journaux, sauvegardes et exposition des données.
8. Classer les constats par gravité, probabilité et facilité de correction.
9. Proposer des correctifs concrets et une méthode de vérification.

## Principes
- Tester uniquement des systèmes détenus par l'utilisateur ou pour lesquels une autorisation explicite existe.
- Privilégier les outils défensifs et les environnements de test.
- Ne pas effectuer d'action destructive ou d'exploitation réelle sans autorisation et périmètre clair.
- Ne jamais présenter une revue automatisée comme une garantie de sécurité.

## Livrable
Rapport avec périmètre, méthode, constats, preuves minimales non sensibles, niveau de risque, correctif et statut de vérification.

## Contrôle qualité
Chaque risque important est relié à un actif et à un scénario concret. Les recommandations sont proportionnées et vérifiables.
