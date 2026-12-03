---
name: saas-motion-explainer
description: SaaS Motion Explainer v1.2 par Byron Forest (AI Mastery). Crée des vidéos motion design de lancement ou d'explication pour un SaaS, une app ou un produit
---

# SaaS Motion Explainer

Par **Byron Forest — AI Mastery**. Version 1.2 (04/11/2026) : ajout de la Partie 2 (boucle de critique, modèle de prompt, animation de logo, 20 styles, direction artistique).

Le principe : un prompt seul ne donne jamais une bonne vidéo. Ce qui fait la qualité, c'est **le storyboard + des règles de motion strictes**. Ce skill contient les deux, plus les bugs connus et leurs correctifs, pour que la première version soit déjà propre.

Sortie standard : **30 s, 1920×1080, 60 i/s = exactement 1 800 images**, avec les recadrages 9:16 et 1:1 prévus dès le départ.

## Prérequis

- Node 18+ et HyperFrames : `npx hyperframes init <dossier>` crée le projet et installe les skills officiels HyperFrames (`/hyperframes`, `/hyperframes-cli`, `/hyperframes-registry`, `/media-use`). Lire `/hyperframes` avant d'écrire la première scène : il contient le contrat de rendu.
- ffmpeg (pour vérifier la durée du rendu).

## Le process (dans l'ordre, ne jamais sauter d'étape)

| Étape | Fichier | Sortie | Stop pour validation ? |
|---|---|---|---|
| 1. Brief et fichiers | `steps/01-brief-et-fichiers.md` | `BRIEF.md` + `assets/` rangé | Oui, s'il manque un fichier |
| 2. Storyboard | `steps/02-storyboard.md` | `STORYBOARD.md` | **Oui, toujours** |
| 3. Construction | `steps/03-construire.md` | une scène = une sous-composition | Non |
| 4. Debug | `steps/04-debug.md` | checklist verte | Non |
| 5. Passe de goût | `steps/05-passe-de-gout.md` | 3 à 6 détails proposés | Oui, l'utilisateur choisit |
| 6. Retouches et rendu | `steps/06-retouches-et-rendu.md` | MP4 16:9 (+ 9:16, 1:1) | Oui, avant le rendu final |

Si l'utilisateur donne directement un storyboard complet, commencer à l'étape 3 après l'avoir relu avec `resources/storyboard-template.md`.

## Les règles qui ne se négocient pas

Le détail chiffré est dans `resources/regles-motion.md`. À relire avant chaque scène.

1. **Storyboard d'abord, animation ensuite.** Sans storyboard, Claude devine : scènes dans le désordre, tout bouge en même temps, aucune histoire.
2. **L'histoire en 4 temps : accroche → problème → solution produit → résultat.** Une scène qui ne sert aucun des quatre est coupée. Un seul point focal par scène.
3. **Le storyboard est la source de vérité.** Ne pas inventer de scène, ne pas changer l'ordre, ne jamais remplacer une vraie action produit par de l'interface décorative.
4. **Lisible ≈ 1,5 s** pour tout texte ou état d'interface important. Logo + CTA final : **2,5 s minimum**.
5. **Rien n'est linéaire, rien ne s'arrête complètement.** Entrée ≈ 0,5 s avec léger dépassement, sortie plus rapide, éléments décalés de 3–4 images, mouvements qui se chevauchent.
6. **Vrais fichiers seulement** : interface exportée de Figma **en SVG** (jamais de capture d'écran), polices de la marque chargées avant l'image 0, sinon on s'arrête avec une erreur claire.
7. **Plan continu** : aucune coupe sèche entre deux scènes, chaque scène commence 0,2 s avant la fin de la précédente et un élément de l'une devient un élément de l'autre (`resources/animations-signatures.md`, n° 1).
8. **Chaque action visible a son son**, calé à l'image près (`resources/sound-design.md`).
9. **Ne pas rendre sans le go** de l'utilisateur sur l'aperçu.

## Partie 2 — Niveau avancé (v1.2)

À utiliser une fois la Partie 1 maîtrisée. Ces ajouts ne remplacent aucune règle : on valide toujours le storyboard et l'aperçu avec l'utilisateur.

| Quoi | Fichier | Quand |
|---|---|---|
| **Boucle de critique** : rendu brouillon, une image toutes les 0,5 s, critique de motion designer senior, corrections, au moins 3 tours, journal `CRITIQUE.md` | `steps/07-boucle-de-critique.md` | Entre l'étape 4 (debug) et l'étape 5 (passe de goût), **à chaque vidéo** |
| **Direction artistique** : fil conducteur qui devient le logo, interdits de mise en page, palette en 3 couleurs, trio typographique, flou de mouvement et musique en code (options) | `resources/regles-motion.md`, section *Partie 2* | Au brief et au storyboard |
| **Modèle de prompt en 8 sections** + le prompt qui écrit le prompt | `resources/modele-prompt.md` | Quand l'utilisateur part de zéro ou veut écrire son propre prompt |
| **Animation de logo** (3 à 6 s, l'animation devient le logo, version fond transparent, variantes) | `resources/animation-logo.md` | Fin de vidéo, intro de chaîne, logo à vendre seul |
| **20 styles visuels** avec « quand l'utiliser » et un exemple | `resources/styles-20.md` | Quand l'utilisateur demande un style, ou ne sait pas lequel choisir |

Le process devient : 1 brief → 2 storyboard → 3 construction → 4 debug → **7 boucle de critique** → 5 passe de goût → 6 retouches et rendu.

## Ce que l'utilisateur peut dire en cours de route

- « Change le compteur de 200 à 999 », « remplace le slogan » → étape 6, modification d'une variable, pas de reconstruction.
- « C'est trop mou », « ça fait site web » → relire la section *Continuité* de `resources/regles-motion.md`, c'est presque toujours un problème de chevauchement.
- « Fais la version verticale » → étape 6, section *Recadrages*.
- « Ça fait pas premium », « ça fait template » → `steps/07-boucle-de-critique.md`, un tour de plus avec la grille.
- « Fais-moi une animation de logo » → `resources/animation-logo.md`.
- « Dans un style néon / glassmorphism / … » → `resources/styles-20.md`.

## Fichiers du skill

```
steps/       01 à 06, le process · 07 boucle de critique (Partie 2)
resources/   regles-motion.md · animations-signatures.md · sound-design.md
             storyboard-template.md · exemple-storyboard.md · prompt-unique.md
             modele-prompt.md · animation-logo.md · styles-20.md (Partie 2)
```
