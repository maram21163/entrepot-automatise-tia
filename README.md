# Entrepôt automatisé

Un transstockeur programmé sous TIA Portal range et sort des colis.

Projet d’automatisme, 2026.

![Maquette 3D dessinée pour le portfolio](images/entrepot-3d.jpg)

## Fonctionnement

- Cycle décrit en GRAFCET, puis programmé dans un automate Siemens S7-1200 (CPU 1214C DC/DC/DC)
- Convoyeurs d’entrée, de chargement, de déchargement et de sortie
- Fourches à gauche et à droite, levage et position cible du transstockeur
- Commandes de marche, d’arrêt et de réinitialisation, avec leurs voyants
- Fonctionnement validé dans Factory IO

## Contenu

| Fichier | Rôle |
|---|---|
| `tia_portal/entrepot_automatise_v20.zip` | Projet complet pour TIA Portal V20 |

## Ouvrir le projet

1. Télécharger l’archive et la décompresser.
2. Ouvrir `automated/automated.ap20` dans TIA Portal V20.

Le projet part d’un modèle pour S7-1200 qui contient le bloc `MHJ-PLC-Lab-Function-S71200`. Ce bloc sert à la simulation et vient de son éditeur. La scène Factory IO n’est pas fournie.

## Portfolio

Maquette 3D et autres projets : [portfolio de Maram Sallami](https://maram21163.github.io/maram-sallami-portfolio/#entrepot)
