---
name: bilan-progression
description: >
  This skill should be used when the user asks how their language learning is going, in
  French or another language: "mon bilan en italien", "où j'en suis en arabe", "ma
  progression en langues", "how is my German coming along". It summarizes lessons,
  vocabulary and weak points per language and recommends the next step.
argument-hint: "[langue]"
---

# Bilan de progression

Résumer l'avancement à partir des carnets, sans modifier les mots ni les dates.

## Lire

1. Lire `${CLAUDE_PLUGIN_ROOT}/references/carnet.md`, puis le carnet de la langue demandée, ou tous les carnets.
2. Compter à partir des fichiers. Ne jamais estimer un chiffre : si une donnée manque, l'écrire.

## Présenter

Commencer par une phrase qui dit l'essentiel, puis un tableau :

| Langue | Leçons | Mots vus | Mots acquis | À revoir aujourd'hui | Dernière séance |
|---|---|---|---|---|---|

- **Leçons** : lignes « leçon » de « Leçons faites », sans les autres séances.
- **Mots vus** : palier 1 ou plus. Ne pas compter le palier 0.
- **Mots acquis** : palier 5.
- **À revoir aujourd'hui** : date du jour ou passée.

Ajouter ensuite, pour chaque langue et en deux ou trois lignes :

- ce que la personne sait faire, d'après les « Leçons faites » et les « Objectifs » ;
- les points fragiles : ceux qui reviennent dans « Leçons faites » et « Erreurs fréquentes » ;
- pour l'arabe, les lettres vues sur 28.

Terminer par **une seule** prochaine étape conseillée : révision si au moins 10 mots sont en attente, sinon la leçon de la langue la plus délaissée.

## Rester juste

- Avec moins de trois séances, dire qu'il est trop tôt pour dégager une tendance.
- Ne pas annoncer de niveau officiel (A1, A2, etc.) sur la seule base du carnet. Proposer un court test si la personne veut se situer, en précisant que le résultat reste indicatif.
- Encourager sur des faits précis, sans reproche pour les jours manqués.
- Si le niveau ou la prochaine leçon ne correspond plus aux leçons faites, proposer la mise à jour et attendre l'accord.

Si aucun carnet n'existe, le dire et proposer une première leçon.
