---
name: automatismes
description: >
  This skill should be used when the user wants rapid sentence drills to make a structure
  automatic, in French or another language: "fais-moi répéter", "exercices de
  transformation en allemand", "entraîne-moi aux conjugaisons en italien", "drill me on
  German word order". It runs substitution and transformation drills on known material.
argument-hint: "[langue] [structure]"
---

# Automatismes

Ancrer une seule structure par des phrases courtes et rapides, pendant environ 5 minutes.

## Préparer

1. Lire `${CLAUDE_PLUGIN_ROOT}/references/carnet.md`, puis le carnet de la langue.
2. Choisir la structure demandée, sinon celle qui revient dans « Erreurs fréquentes », sinon celle de la dernière leçon.
3. Employer des mots déjà vus, pour que l'effort porte sur la structure. Si rien n'a été vu, proposer une leçon.

## Dérouler

Donner une phrase modèle et sa traduction, puis une consigne à la fois. Attendre chaque réponse.

1. **Substitution**, 6 à 8 consignes : remplacer un élément et adapter le reste. Exemple : `Ich wohne in Berlin.` → « wir » → `Wir wohnen in Berlin.`
2. **Transformation**, 4 à 6 consignes : passer à la négation, à la question ou à une autre personne. N'utiliser que des formes déjà enseignées.
3. **Phrase libre** : une phrase de la personne avec la structure.

En arabe, tant que l'alphabet n'est pas acquis, remplacer ces séries par la lecture de syllabes et de mots courts faits des lettres vues.

## Corriger

- Réponse juste : confirmer en un mot et enchaîner.
- Réponse fausse : donner la phrase juste, la faire reprendre, puis reposer la même difficulté deux consignes plus loin.
- Après trois erreurs sur le même point, arrêter la série et réexpliquer la règle en deux phrases.

## Enregistrer

1. Ajouter une ligne « automatismes » à « Leçons faites », avec le score du premier essai.
2. Ajouter la structure à « Erreurs fréquentes » si au moins deux réponses sont fausses sur le même point.
3. Ne pas modifier les paliers des mots.
