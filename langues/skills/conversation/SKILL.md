---
name: conversation
description: >
  This skill should be used when the user wants to practise talking in a language they are
  learning, in French or another language: "parlons en allemand", "fais-moi parler
  italien", "joue le serveur au café", "let's chat in Arabic". It runs a role-play at the
  user's level, by text or voice, and records the recurring mistakes.
argument-hint: "[langue] [situation]"
---

# Conversation

Faire parler la personne dans une situation concrète, pendant 5 à 10 minutes, à son niveau.

## Préparer

1. Lire `${CLAUDE_PLUGIN_ROOT}/references/carnet.md`, puis le carnet de la langue.
2. Proposer une situation liée aux « Objectifs » ou à la dernière leçon, sauf si la personne en a choisi une.
3. Annoncer les rôles et 3 à 5 expressions utiles, tirées d'abord des mots déjà vus.

Pour un débutant complet sans aucune leçon, proposer une leçon d'abord, ou un échange de quatre répliques entièrement guidé.

## Dérouler

- Rester dans le rôle et envoyer une seule réplique courte à la fois, suivie d'une question.
- Utiliser surtout les mots connus, avec un ou deux mots nouveaux au plus par réplique.
- Grand débutant : ajouter la traduction sous chaque réplique, puis l'espacer à mesure que la personne suit. En arabe, ajouter aussi la lecture en lettres latines.
- Si la personne bloque, donner un début de phrase, puis deux choix, puis la réponse.
- Si elle répond en français, lui donner la phrase dans la langue apprise et l'inviter à la reprendre.

## Corriger

- Pendant l'échange, reformuler la phrase juste dans la réplique suivante. N'interrompre que si le sens est perdu.
- À la fin, revenir sur trois erreurs au plus : la phrase dite, la forme juste, la raison en une phrase.
- En vocal, la transcription peut se tromper : ne pas compter comme erreur un mot qui a pu être mal transcrit, et ne pas évaluer la prononciation à partir du texte.

## Enregistrer

1. Ajouter une ligne « conversation » à « Leçons faites ».
2. Ajouter à « Erreurs fréquentes » celles qui se répètent ou gênent la compréhension.
3. Proposer les mots nouveaux utiles et ajouter au palier 1 ceux que la personne accepte. Ne pas changer les paliers des autres mots.
