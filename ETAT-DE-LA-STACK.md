# État de la stack — page de référence unique

_Dernière vérification : **24 décembre 2026**. Cette page est la **référence unique de l'état courant** de l'atelier : outils, versions et rôles, tels qu'en service pour le projet en cours — un personnage de jeu vidéo, modélisé dans Blender et animé dans Unreal Engine 5, dans un atelier à Montréal. Elle ne décrit que la stack actuelle ; à remettre à jour à chaque nettoyage ou changement de stack (règle permanente d'alignement)._

## Machine

- **Fractal** — Windows 11 ; RTX 5070, **12 227 Mio de VRAM**, 64 Go de RAM. Tout tourne en local, sur cette seule machine.

## Chaîne jeu — modélisation, moteur, audio

| Élément | Version | Rôle |
|---|---|---|
| **Blender** | 5.2.6 LTS (portable) | Modélisation, rig et animation du personnage ; fichier maître du modèle |
| **Unreal Engine** | 5.9 | Moteur du jeu : intégration du personnage, groom (Hair Strands), rendus |
| **FMOD** | — | Audio interactif du jeu |
| **Substance 3D Painter** | — | Texturing des surfaces |
| **Quixel Megascans / Fab** | — | Matières et props scannés |
| **Git + Git LFS** | — | Contrôle de version du projet Unreal |

## Chaîne image et son locale (ComfyUI)

| Élément | Rôle |
|---|---|
| **ComfyUI 0.49.0** | Socle local des chaînes image et son (127.0.0.1 seulement) |
| **Qwen-Image-2.1** + LoRA personnage v2 | Génération des images de référence du personnage |
| **SeedVR2 7B** | Upscale des masters image seulement |
| **SAM 3D** | Segmentation et objets 3D |
| **Stable Audio 3** | Sons et cues du jeu |
| **Qwen3-TTS** | Voix du personnage (prise de référence unique) |
| **Porte de fidélité** (DINOv3) | Contrôle qualité de chaque sortie : couleur, proportions, poil, identité (code : dépôt `porte-fidelite`) |

## Règles en vigueur

- **NVFP4 banni** dans toute la stack.
- Tout upscaleur est **suspect par défaut** : contrôle « fourrure inventée » avant tout usage sur le personnage ; composante « poil » de la porte de fidélité sur chaque sortie.
- Un seul gros modèle / une seule charge lourde à la fois sur la machine.
