---
feature: slug-court
statut: brouillon     # brouillon | en_cours | terminé | abandonné
securite: non         # requise | non — requise : revue sécurité bloquante en fin de feature
tests: oui            # oui | non (« OK sans tests »)
---

# Plan — [Nom de la feature]

> Fichier : `agent-project/plans/AAAA-MM-JJ-HHMM-slug.md`
> Sections marquées *(si utile)* : à supprimer quand elles ne s'appliquent pas.

## Objectif
- Pourquoi, et comportement actuel
- Non-objectifs :

## Fichiers concernés
- À lire :
- À modifier / créer :

## Étapes
- [ ] 1. …
- [ ] 2. …

## Vérification
| Exigence | Preuve |
|---|---|
| … | test `…` (agent/rules/tests.md) ou commande `…` |

## Règles métier
- Existantes concernées : `BR-…`
- Nouvelles ou modifiées (écrites en fin de feature si le plan est validé) : …

## Implications transverses
- Code :
- Asynchrone :
- Exploitation :
- Infrastructure :

## Modèle de données *(si utile)*
- Schémas, migrations, contraintes

## Décisions *(si utile)*
- Décision : choix · source (`agent-project/<fichier>` ou réponse de l'utilisateur du JJ/MM)
- À ajouter à `architecture.md` / `memory.md` (écrit en fin de feature) : …
- Direction `ddd-lite` et nouvelle zone métier : résultat du test de décision

## Hypothèses et questions
- Hypothèses (validées par le OK sur le plan) : …
- Points flous ou contradictoires : …
- Questions à trancher (métier comprises) : …

## Notes d'implémentation *(remplie pendant l'implémentation, si besoin)*
- Écart, incident, cause, correctif

## Revue sécurité *(remplie en fin de feature si `securite: requise`)*
- Violations socle : …
- Autres risques : …
- Vérifié (outil ou code cité) / non vérifié : …
