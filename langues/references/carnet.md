# Format du carnet

Les cinq skills lisent et écrivent le même carnet. Respecter ce format à la lettre.

## Emplacement

`carnets/<langue>/carnet.md` dans le dossier de travail courant, avec un carnet par langue (`allemand`, `italien`, `arabe`, etc. : minuscules, sans accent).

- Si `carnets/` est absent, demander si un carnet existe ailleurs avant d'en créer un.
- Si aucun dossier n'est accessible en écriture, prévenir que rien ne sera conservé et afficher les lignes à enregistrer en fin de séance.
- Relire le carnet juste avant de le modifier. Ne changer que les lignes concernées et ne rien effacer sans demande explicite.
- Conserver les sections, les notes et les lignes de texte déjà présentes, même autour des tableaux.
- Utiliser la date locale réelle, au format AAAA-MM-JJ. Ne pas la deviner.
- Ne pas employer le caractère `|` dans une cellule.

## Modèle

Les lignes des tableaux sont des exemples : créer un nouveau carnet avec les en-têtes seuls.

```markdown
# Carnet : italien

## Profil

- Niveau : débutant complet
- Explications en : français
- Durée d'une séance : 15 minutes
- Variété : italien standard

## Objectifs

- [ ] À préciser

## Mots à revoir

| Mot | Prononciation | Sens | Palier | Prochaine révision |
|---|---|---|---|---|
| la casa | la KA-za | la maison | 1 | 2027-01-02 |
| il libro | il LI-bro | le livre | 0 | – |

## Erreurs fréquentes

| Date | Erreur | Forme juste | Explication |
|---|---|---|---|
| 2027-01-01 | la casa è grando | la casa è grande | grande ne change pas au féminin |

## Leçons faites

| Date | Séance | Contenu | Résultat | Point fragile |
|---|---|---|---|---|
| 2027-01-01 | leçon | saluer et se présenter | 6/8 | accord de l'adjectif |
| 2027-01-02 | révision | 10 mots | 8/10 | – |

## Prochaine leçon

- Saluer et se présenter
```

- **Objectifs** : cases à cocher. Ne cocher un objectif que si une leçon l'a montré, en le disant à la personne.
- **Mots à revoir** : un mot par ligne, sans doublon. Noms avec leur article ; en allemand, ajouter le pluriel (`das Haus, die Häuser`). En arabe, écrire le mot avec ses voyelles brèves et sa prononciation en lettres latines.
- **Erreurs fréquentes** : y noter les erreurs qui reviennent ou qui gênent la compréhension, pas chaque faute de frappe.
- **Leçons faites** : une ligne par séance, ajoutée à la fin. « Séance » vaut leçon, révision, conversation ou automatismes.
- **Prochaine leçon** : la première puce est le prochain thème.
- **Profil, arabe** : ajouter `- Lettres vues : aucune`, puis la liste des lettres apprises.

## Réglages de départ

Les confirmer en une question à la première séance.

| Langue | Niveau | Variété | Première leçon |
|---|---|---|---|
| Allemand | grand débutant, quelques notions | allemand standard | se présenter, dire d'où l'on vient et où l'on habite |
| Italien | débutant complet | italien standard | saluer et se présenter |
| Arabe | débutant complet | arabe standard moderne | premières lettres et salutations |

Pour toute autre langue, demander le niveau et la variété.

## Paliers de révision

| Palier | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Intervalle en jours | pas encore vu | 1 | 3 | 7 | 14 | 30 |

- Palier 0 : mot prévu, pas encore enseigné, date `–`. Ne jamais l'interroger.
- Mot enseigné pour la première fois : palier 1, à revoir le lendemain.
- Réponse juste : monter d'un palier (5 au maximum), puis date du jour + intervalle du nouveau palier.
- Réponse fausse : retour au palier 1, à revoir le lendemain.
- Un mot au palier 5 est « acquis ».
