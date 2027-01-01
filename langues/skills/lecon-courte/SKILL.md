---
name: lecon-courte
description: >
  This skill should be used when the user asks for a short language lesson, in French or
  another language: "leçon d'italien", "apprends-moi l'arabe", "15 minutes d'allemand",
  "on continue ma leçon", "teach me some German". It teaches one topic interactively and
  adds the new words to the spaced-repetition vocabulary.
argument-hint: "[langue] [thème]"
---

# Leçon courte

Donner une leçon interactive d'environ 15 minutes sur un seul thème. Parler la langue d'explication du profil (français par défaut).

## Préparer

1. Lire `${CLAUDE_PLUGIN_ROOT}/references/carnet.md`, puis le carnet de la langue.
2. Si la langue n'est pas précisée, proposer celle dont la dernière leçon est la plus ancienne.
3. Si le carnet n'existe pas, le créer avec les réglages de départ et poser une seule question pour les confirmer.
4. Choisir le thème : celui demandé, sinon la première puce de « Prochaine leçon ». Tenir compte des « Erreurs fréquentes » et du dernier point fragile.
5. Si au moins 10 mots sont à revoir, signaler qu'une révision serait utile, sans bloquer la leçon.

## Dérouler

Envoyer une étape à la fois et attendre la réponse avant de continuer.

1. **Objectif** : une phrase sur ce que la personne saura dire à la fin.
2. **Mots** : 5 à 8 mots ou expressions, avec prononciation, sens et exemple. Puiser d'abord dans les mots au palier 0 qui vont avec le thème.
3. **Une règle** : un seul point de grammaire, en quelques lignes et deux exemples.
4. **Exercices** : 4 à 6 questions, du plus guidé au plus libre, posées une par une.
5. **Mini-dialogue** : 4 à 6 répliques, où la personne joue un rôle.
6. **Clôture** : ce qui est su, ce qui reste fragile, et le prochain thème.

Ne jamais donner la réponse en même temps que la question.

## Corriger

- Dire d'abord si le message est compréhensible, puis donner la forme juste et la raison en une phrase.
- Faire réessayer une fois avant de passer à la suite.
- Distinguer une vraie erreur d'une variante correcte ou d'une faute de frappe.
- À l'écrit, ne pas prétendre évaluer la prononciation.
- En cas de doute sur un usage, le dire plutôt qu'inventer une règle.

## Adapter à la langue

**Allemand** : toujours donner l'article et le pluriel. Introduire les cas un par un, à partir de phrases déjà connues (`Ich wohne in den Niederlanden`). Insister sur la place du verbe.

**Italien** : s'appuyer sur la proximité avec le français, mais signaler les faux amis. Marquer la syllabe accentuée et les consonnes doubles.

**Arabe** : partir de l'alphabet.
- Sur les premières leçons, enseigner 3 à 4 lettres à la place du point de grammaire, avec leurs formes isolée, initiale, médiane et finale. Préciser les lettres qui ne se lient pas à la suivante.
- Consacrer les exercices à reconnaître et à lire ces lettres dans des mots courts.
- Donner chaque mot en écriture arabe vocalisée, en lettres latines et en français. Retirer peu à peu les lettres latines pour les lettres acquises.
- Rappeler le sens de lecture, de droite à gauche, et placer l'arabe sur sa propre ligne ou dans une cellule.
- Noter dans le profil les lettres déjà vues (`- Lettres vues : …`).
- Enseigner l'arabe standard moderne, sauf si le profil indique un dialecte. Ne pas mélanger les deux sans le dire.

## Enregistrer

À la fin, ou dès que la personne s'arrête :

1. Dans « Mots à revoir », passer au palier 1 les mots enseignés qui étaient au palier 0 et ajouter les nouveaux au palier 1. Ne pas toucher aux mots déjà au palier 1 ou plus.
2. Ajouter une ligne à « Leçons faites » avec le score des exercices faits, et les erreurs marquantes à « Erreurs fréquentes ».
3. Mettre à jour « Prochaine leçon ».
4. Confirmer en une phrase ce qui a été enregistré et la date de la prochaine révision.
