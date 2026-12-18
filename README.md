# Mots caviardés · Projet d'un espace numérique interactif

**Cours DAD · Nouvelles narrations · ESAD Orléans · 2026-2027**

**Thématique :** la censure dans le domaine du jeu vidéo.
**Sujet de diplôme :** la censure par la localisation (L10n) dans le jeu vidéo.

> 📖 **Le dossier complet du projet (texte, images, vidéo) :**
> [Projet d'un espace numérique interactif](Projet%20d%E2%80%99un%20espace%20num%C3%A9rique%20interactif.md)

---

## Le projet en bref

*Mots caviardés* est une installation interactive. Des mots caviardés, c'est-à-dire en partie cachés, sont imprimés et répartis dans l'espace. Le visiteur scanne un QR code pour ouvrir le mini-jeu sur son téléphone, Android ou iPhone. Il cherche ensuite les mots dans l'espace et les scanne un à un (reconnaissance d'image avec MindAR).

Pour chaque mot scanné :
1. le joueur propose la fin du mot, en français ou en anglais ;
2. il a **trois vies** : après une erreur, la catégorie du mot s'affiche en indice ; après deux erreurs, une lettre de la partie cachée se dévoile ;
3. qu'il gagne (« BONNE RÉPONSE ») ou qu'il perde (« RATÉ »), le mot est révélé. Deux images comparent la **version originale** d'un jeu et sa **version localisée**, avec une courte explication de la modification ou de la censure.

Un **système de progression** sous forme de dossiers à obtenir pousse le joueur à parcourir tout l'espace. Le parcours suit une gradation : il va d'une simple bouteille de champagne effacée jusqu'à la réécriture de l'histoire d'un jeu.

## La vidéo de l'installation

[![Vidéo : test du jeu Mots caviardés (cliquer pour la lancer)](images/motscaviardes-apercu.jpg)](images/motscaviardes.mp4)

*▶ Cliquer sur l'image pour voir la vidéo (11 min 43).*

## Références artistiques

- **Jenny Holzer**, *Redaction Paintings* : de grands tirages de documents caviardés.
- **Cory Arcangel**, *Super Mario Clouds* (2002) : des éléments de design de jeu isolés.
- **Clyde Mandelin** (« Mato »), traducteur spécialisé dans la localisation de jeux vidéo et d'animés, du japonais vers l'anglais.

## Ma progression

Toutes les étapes du projet sont enregistrées dans l'historique Git : **[voir tous les commits](https://github.com/nolanamestonn-design/DAD_nouvelles_narration/commits/main)**.

| Période | Étapes |
|---|---|
| 23 – 25 nov. | Fiche du cours, premières idées, découverte du caviardage, premier mini-jeu (mots à compléter en français puis en anglais), premiers tests avec la classe |
| 27 – 30 nov. | Premières images du jeu, nouveau design rétro, premiers panneaux à scanner (police Russo One, MindAR) |
| 1er – 4 déc. | Système de progression, mise en espace, références, conversations avec Claude, nouveaux mots |
| 7 – 10 déc. | Choix final des mots (27 au départ, puis 18 en gardant 2 mots par catégorie), fin du mini-jeu, plan, réécriture du texte |
| 18 déc. | Dernières images (86 à 94), derniers mots, vidéo de l'installation |

## Contenu du dépôt

| Fichier | Contenu |
|---|---|
| [`Projet d'un espace numérique interactif.md`](Projet%20d%E2%80%99un%20espace%20num%C3%A9rique%20interactif.md) | Le dossier du projet, avec le récit de la démarche, des images et la vidéo |
| [`Fiche de cours - exemple.md`](Fiche%20de%20cours%20-%20exemple.md) | La fiche pédagogique fournie pour le cours |
| [`images/`](images) | Les images du dossier, l'aperçu et la vidéo de l'installation |
| `avec Claude.ia sur le TERMIN.textClipping` | Extrait de ma conversation avec Claude dans le terminal |

## Outils

Claude (claude.ai sur le web, puis Claude Code dans le terminal), Node.js, MindAR, VS Code avec Live Server, GitHub Desktop.
