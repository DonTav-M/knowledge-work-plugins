---
name: revision-vocabulaire
description: >
  This skill should be used when the user wants to review or be quizzed on vocabulary they
  are learning, in French or another language: "révise mon vocabulaire", "interroge-moi en
  allemand", "quels mots dois-je revoir aujourd'hui", "quiz me on my Italian words". It
  runs a spaced-repetition session and reschedules each word.
argument-hint: "[langue]"
---

# Révision du vocabulaire

Interroger la personne sur les mots à revoir aujourd'hui, puis replanifier chacun.

## Préparer

1. Lire `${CLAUDE_PLUGIN_ROOT}/references/carnet.md`, puis le carnet de la langue.
2. Si la langue n'est pas précisée, compter les mots à revoir dans chacune et proposer celle qui en a le plus. Ne pas mélanger les langues, sauf demande.
3. Retenir les mots du palier 1 ou plus dont la date est aujourd'hui ou passée. Commencer par les plus en retard, puis par le palier le plus bas. Se limiter à 15 mots.
4. Si rien n'est à revoir, donner la prochaine date et proposer une leçon. Si la personne veut quand même s'entraîner, le faire sans modifier les paliers ni les dates.

## Interroger

Poser une question à la fois et attendre la réponse. Ne pas montrer le tableau ni la réponse à l'avance.

- **Paliers 1 et 2** : de la langue apprise vers le français.
- **Paliers 3 à 5** : du français vers la langue apprise, ou une phrase à trou.
- **Arabe** : aux paliers 1 et 2, montrer le mot en écriture arabe et demander sa lecture et son sens. Accepter toute transcription latine raisonnable, et une réponse en lettres latines si la personne n'a pas de clavier arabe.

## Noter

- **Juste** : sens correct. Accepter les synonymes, les accents oubliés et les petites fautes de frappe, en rappelant la bonne forme.
- **Faux** : sens erroné, absence de réponse ou « je ne sais pas ». Donner la réponse et un exemple court.
- Article allemand erroné ou absent : compter faux à partir du palier 3, sinon corriger seulement.
- Reposer les mots ratés en fin de séance. Ce second essai ne change pas la note : seule la première réponse compte.

## Enregistrer

1. Appliquer les règles de palier de `carnet.md` à chaque mot interrogé, et à eux seuls. Modifier seulement « Palier » et « Prochaine révision ». Si la séance s'arrête avant la fin, enregistrer ce qui a été fait.
2. Ajouter une ligne « révision » à « Leçons faites », et à « Erreurs fréquentes » les confusions qui se répètent.
3. Conclure avec le score, les mots à retravailler et le nombre de mots encore à revoir aujourd'hui. Préciser la prochaine date.
