---
language:
- fr
license: other
---

# documentation-atelier — le journal technique de l'atelier Onyx

Onyx est un personnage de jeu vidéo, modélisé dans Blender et animé
dans Unreal Engine 5, dans un atelier à Montréal. Ce dépôt est la
**bibliothèque technique publique** de ce chantier — les guides, les
normes et les savoirs que l'atelier a construits en fabriquant le
personnage, écrits pour être relus et réutilisés.

Le code des outils vit dans les dépôts voisins (`porte-fidelite`,
`file-gpu`, `gabarits-porte-3d`, `onyx-agent`, `charte-graphique`) ; ici,
c'est le **pourquoi** et le **comment** documentés.

## La chaîne et ses normes

| Document | Sujet |
| --- | --- |
| `ETAT-DE-LA-STACK.md` | L'état courant de la stack de l'atelier : machine, outils et chaînes en service. |
| `PROVENANCE-V1.md` | La provenance des contenus : signatures et manifestes, pour prouver ce qui sort de l'atelier. |

## La voie 3D et les jeux

| Document | Sujet |
| --- | --- |
| `PLAN-VOIE-3D-V1.md` | Le plan de la voie 3D : étapes 0 à 6, de la fiche modèle au modèle passé à la porte stricte. |
| `GUIDE-BLENDER-V1.md` | Le guide Blender de l'atelier (modélisation, armature, mesures) pour ce chantier précis. |
| `HORIZON-JEUX-VIDEO-V1.md` | L'horizon jeux vidéo : le personnage dans Unreal Engine 5.9 ; licences d'apparition seulement. |

## Comment ces documents vivent

Chaque document est versionné dans le dépôt de travail de l'atelier avant
d'arriver ici ; les versions publiées sont des **copies publiques
assainies** (aucun identifiant personnel, aucun détail d'infrastructure
interne). Si un document et la pratique divergent, c'est le document qui
est corrigé — jamais l'inverse en silence.

## Licence

Documentation publiée pour lecture et référence. Les textes restent la
propriété de l'atelier ; le personnage Onyx, ses fichiers maîtres et ses
références canoniques ne sont publiés dans aucun dépôt (voir
`LICENCE.md`).
