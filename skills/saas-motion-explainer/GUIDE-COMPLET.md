# SaaS Motion Explainer — le guide complet

Par **Byron Forest — AI Mastery** · version 1.2

👉 **Rejoins la communauté** : [Skool AI Mastery](https://www.skool.com/ai-mastery-academy-3572) · [Instagram @iambyronforest](https://www.instagram.com/iambyronforest/) · [Réserver un appel](https://calendly.com/byronforest/ai-mastery)

---

## Pourquoi ce skill change tout

Quand tu demandes à Claude « fais-moi une vidéo de lancement pour mon app », il te sort du texte centré, des couleurs par défaut et des éléments qui volent dans tous les sens. Ça ne ressemble pas aux vidéos qu'on voit en ligne, et un client ne paiera jamais pour ça.

Le problème ne vient pas de Claude : il lui manque **une méthode**. Ce skill, c'est cette méthode, écrite une fois pour toutes :

- **Résultats constants** : à chaque vidéo, Claude applique les mêmes règles (storyboard, timing, mouvements, son). Tu n'as plus une bonne vidéo sur cinq, mais une bonne vidéo à chaque fois.
- **Zéro compétence en motion design** : pas d'After Effects, pas un seul keyframe à la main. Claude écrit l'animation en code, HyperFrames la rend en MP4.
- **Moins d'allers-retours, moins de tokens** : les bugs connus et leurs correctifs sont déjà dans le skill, donc la première version est déjà propre.
- **Tu gardes le contrôle** : Claude te propose le storyboard et attend ton accord avant de coder, puis te montre l'aperçu avant le rendu final.
- **Une compétence qui se vend** : des entreprises paient entre 300 et 3 000 € pour une vidéo de 30 secondes à 2 minutes. Avec ce skill, tu peux en produire rapidement pour ton portfolio, puis pour tes clients.

## Ce que tu peux faire avec

| Tu veux… | Tu dis à Claude |
|---|---|
| Une **vidéo de lancement** de ton SaaS ou de ton app (30 s) | « Utilise le skill saas-motion-explainer, vidéo de lancement de 30 s pour [produit]. » |
| Une **vidéo d'explication** d'une fonctionnalité | « …explique la fonctionnalité [X] en 20 s. » |
| Une **animation de logo** (3 à 6 s), aussi sur fond transparent | « …Partie 2 : animation de logo de 6 s pour [marque]. » |
| Une **intro de chaîne YouTube** | « …intro de 8 s pour ma chaîne [nom], style particules. » |
| Un **reel vertical 9:16** qui arrête le scroll | « …reel 9:16 de 10 s, style typo cinétique, pour annoncer [offre]. » |
| Un **bilan chiffré** ou un graphique animé | « …bilan de l'année en 12 s, style split-flap. » |
| Expliquer un **process** ou une méthode | « …explique ma méthode en 5 étapes, style isométrique. » |
| Les **versions 9:16 et 1:1** d'une vidéo déjà faite | « Fais la version verticale et la version carrée. » |
| **Retoucher** une vidéo pour un client | « Scène 3 : le compteur va jusqu'à 999 », « Change le slogan ». Une phrase suffit. |

## Ce qu'il y a dans ce pack

```
TOUT-LE-PACK/
   GUIDE-COMPLET.md                   ce guide
   skill-saas-motion-explainer/       le skill Claude Code (Claude l'installe pour toi)
      SKILL.md                          le point d'entrée que Claude lit
      steps/                            le process en 6 étapes + la boucle de critique
      resources/                        règles chiffrées, 8 animations signatures (avec le code),
                                        sound design, storyboard, prompts,
                                        Partie 2 : modèle de prompt, animation de logo, 20 styles
   300-motion-designs/                300 animations d'interface + bonus, pour t'inspirer
      00-APERCU.html                    ouvre-le dans ton navigateur : les 300 sur une page
      00-GUIDE-UTILISATION.pdf          le guide des 300 animations
      00-PROMPTS-CLAUDE-50.txt          50 prompts prêts à copier
      00-OUTILS-ET-PRIX.txt             les outils et ce qu'ils coûtent
      01-Loaders … 10-Boutons-radio     les 300 animations, rangées par catégorie
      BONUS-Sons-Kenney                 ~100 sons d'interface libres (CC0)
      BONUS-Animate-css                 ~100 effets d'entrée et de sortie
      BONUS-Polices                     Inter Tight et Space Grotesk (licence OFL)
      LICENSE.txt · CREDITS.txt         licences et auteurs des animations
```

## Ce qu'il te faut

- [Claude Code](https://claude.com/claude-code)
- Node 18+ et ffmpeg (Claude peut t'aider à les installer : « installe-moi Node et ffmpeg, pas à pas »)
- HyperFrames (gratuit) : Claude le lance avec `npx hyperframes init mon-projet`, qui crée le projet et installe ses skills.
- Pour une vraie vidéo produit : l'interface exportée de Figma **en SVG**, le logo en SVG, les polices de la marque.

## Installation (2 minutes)

1. Glisse le dossier `TOUT-LE-PACK` dans Claude Code et colle :
   ```
   Installe le skill qui est dans ce dossier : copie « skill-saas-motion-explainer » dans
   ~/.claude/skills/ et renomme-le « saas-motion-explainer ». Puis lis GUIDE-COMPLET.md
   et explique-moi en 5 lignes comment utiliser le skill.
   ```
2. Redémarre Claude Code.

## Utilisation

Dans ton dossier de projet, dis à Claude :

```
Utilise le skill saas-motion-explainer. Je veux une vidéo de lancement de 30 s pour mon produit.
```

Claude te pose les questions du brief, te demande tes fichiers, te propose le storyboard, et **ne code rien tant que tu n'as pas validé**. Ensuite il construit scène par scène, vérifie lui-même les bugs connus, se critique sur plusieurs tours, te propose une passe de goût et ne lance le rendu final qu'avec ton go.

Pour t'inspirer : ouvre `300-motion-designs/00-APERCU.html`, choisis une animation, et dis à Claude « adapte cette animation à ma vidéo, dans ma DA ».

## Les 8 règles du skill

1. **Storyboard d'abord, animation ensuite.** Sans storyboard, la vidéo est de l'interface qui vole dans tous les sens.
2. **L'histoire en 4 temps : accroche → problème → solution → résultat.** Une scène qui ne sert aucun des quatre est coupée, et chaque scène a un seul point focal.
3. **Lisible ≈ 1,5 s.** Tout texte important reste 1,5 s à l'écran après son entrée ; le logo et le CTA, 2,5 s minimum.
4. **Rien n'est linéaire, rien ne s'arrête.** Entrée ≈ 0,5 s avec un léger dépassement, sortie plus rapide, éléments décalés de 3–4 images, et pendant la lecture le fond ou la caméra bougent toujours un peu.
5. **Plan continu.** Aucune coupe sèche : chaque scène commence 0,2 s avant la fin de la précédente, et un élément de l'une devient un élément de l'autre.
6. **Vrais fichiers seulement.** Interface et logo en SVG (jamais de captures d'écran, floues au zoom), polices de la marque chargées avant la première image.
7. **Chaque action visible a son son**, calé à l'image près, et la musique baisse sous les effets.
8. **Vérifier avant de montrer, montrer avant de rendre.** Claude passe la checklist des bugs connus, te montre l'aperçu, et ne rend la version finale qu'avec ton go.

## Partie 2 — Niveau avancé (nouveau en v1.2)

Une fois la Partie 1 maîtrisée, ces ajouts font passer tes vidéos de « propres » à « premium » :

- **La boucle de critique** : Claude rend un brouillon, regarde une image toutes les 0,5 s, se critique comme un motion designer senior, corrige, et recommence au moins 3 fois. Il note ce qu'il a amélioré à chaque tour dans `CRITIQUE.md`. C'est le plus gros saut de qualité.
- **La direction artistique** : un fil conducteur visuel qui traverse la vidéo et devient le logo, une palette en 3 couleurs, un trio de polices, les mises en page à ne jamais faire, et en option le vrai flou de mouvement et la musique créée en code.
- **Le modèle de prompt en 8 sections** (produit, histoire, format, look, mouvement, son, contrôle qualité, règles) et **le prompt qui écrit le prompt** à coller dans ChatGPT ou Claude.
- **L'animation de logo** (3 à 6 s) : l'animation devient le logo, version sur fond transparent, variantes en 3 et 4 s.
- **20 styles visuels** (glassmorphism, isométrique, blueprint, néon, split-flap, typo cinétique…) avec quand les utiliser et un exemple prêt à adapter.

**Bon à savoir** : ces vidéos se font en effort élevé, ce qui consomme vite tes limites Claude ; si tu fais beaucoup d'allers-retours, l'abonnement à 100 $ est plus confortable. Pour des images réalistes (un vrai visage, un vrai décor), connecte Higgsfield à Claude en MCP.

## Mes conseils pour aller vite

1. **Donne un exemple de style** dès le début (une vidéo que tu aimes, des captures) : Claude ne part pas dans tous les sens.
2. **Teste sur un petit extrait** avant de faire toute la vidéo : beaucoup moins de tokens.
3. **Basse qualité d'abord**, rendu final seulement quand tout est validé.
4. **Une retouche à la fois**, avec le timecode (« à 12 s, la carte arrive trop tôt »).
5. **Fais 3 vidéos pour ton portfolio**, puis propose-les à de vrais clients.

## Licences

- Le skill : licence MIT, © 2026 Byron Forest — AI Mastery. Tu peux l'utiliser et l'adapter librement, y compris pour tes clients.
- Les 300 animations : licence MIT, © Uiverse.io et leurs auteurs (voir `CREDITS.txt`). Garde la licence et les crédits si tu les repartages.
- Sons Kenney : CC0 · Animate.css : MIT · Polices : SIL Open Font License.

---

## Aller plus loin

Tu veux apprendre à **vendre** ce type de vidéo à des clients et monétiser tes compétences en IA ?

- 🎓 **Communauté Skool AI Mastery** (formations, entraide, questions) → [skool.com/ai-mastery-academy-3572](https://www.skool.com/ai-mastery-academy-3572)
- 📸 **Instagram** (coulisses, astuces IA) → [@iambyronforest](https://www.instagram.com/iambyronforest/)
- 📞 **Réserver un appel avec moi** → [calendly.com/byronforest/ai-mastery](https://calendly.com/byronforest/ai-mastery)

Fait par Byron Forest — AI Mastery.
