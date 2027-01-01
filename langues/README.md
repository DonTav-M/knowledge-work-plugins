# Langues

Une extension pour apprendre plusieurs langues en parallèle avec Claude, par séances d'environ 15 minutes. Les explications sont en français. Elle est réglée au départ pour l'allemand, l'italien et l'arabe, et accepte d'autres langues.

## Installation

```
claude plugin marketplace add DonTav-M/knowledge-work-plugins
claude plugin install langues@knowledge-work-plugins
```

## Skills

| Skill | Ce qu'elle fait | Exemple |
|---|---|---|
| `lecon-courte` | Une leçon interactive sur un seul thème | « Une leçon d'italien » |
| `revision-vocabulaire` | Une interrogation sur les mots à revoir ce jour-là | « Interroge-moi en allemand » |
| `conversation` | Un jeu de rôle à votre niveau, par écrit ou en vocal | « Joue le serveur dans un café italien » |
| `automatismes` | Des séries de phrases courtes pour ancrer une structure | « Entraîne-moi aux verbes en allemand » |
| `bilan-progression` | L'avancement par langue et la prochaine étape | « Où j'en suis en arabe ? » |

## Révision espacée

Un mot réussi revient après 3, 7, 14, puis 30 jours. Un mot nouveau ou raté revient le lendemain.

## Vos carnets

Votre suivi est gardé dans un carnet par langue, `carnets/<langue>/carnet.md`, dans votre dossier de travail. Ce sont des fichiers texte que vous pouvez lire et corriger. Rouvrez le même dossier à chaque séance pour retrouver votre progression. Si vous avez déjà des carnets à ce format, copiez le dossier `carnets/` dans votre dossier de travail. Aucun connecteur n'est nécessaire.

Le niveau, la durée et la variété de langue se changent dans la section « Profil ». L'arabe est réglé sur l'arabe standard moderne et commence par l'alphabet.
