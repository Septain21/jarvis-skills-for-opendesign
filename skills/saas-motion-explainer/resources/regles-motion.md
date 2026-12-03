Format et cadre
Master 1920×1080 à 60 i/s, durée standard de 30 s soit « 1 800 images exactement ». Marges de sécurité de 96 px sur les côtés et 54 px en haut/bas, positions centrées sur (960, 540). Recadrages 9:16 et 1:1 recomposés.

Histoire et lisibilité
Structure en quatre temps : accroche, problème, solution, résultat, avec un seul point focal par scène. Un texte important reste lisible environ 1,5 s après son entrée, un compteur anime sur ~1 s, le logo et le CTA final tiennent au moins 2,5 s.

Mouvements et courbes
Entrées ~0,5 s en `back.out(1.4)`, sorties ~0,3 s en `power2.in`, travellings 1 à 1,5 s en `power3.inOut`. La linéarité (`ease: "none"`) est proscrite sur un élément visible. Chaque écran vit dans un groupe parent, à la manière des nulls d'After Effects.

Continuité
Principe clé : « rien ne s'arrête complètement ». Décalages de 3 à 4 images, chevauchements entre scènes, dérive lente du fond pendant les lectures. Curseur en arc, clics qui enfoncent le bouton (échelle 0,96), cartes posées une par une avec statuts en cascade.

Polices et interface
Chargement des polices exactes de la marque avant l'image 0, arrêt explicite si une police manque, interface en SVG plutôt qu'en capture.

Direction artistique
Un fil conducteur unique traverse tout le film et devient le logo final. Interdiction explicite : « Jamais de scène "titre à gauche + carte à droite" ». Palette stricte fond/texte/accent, trio typographique titres serif, interface sans-serif, étiquettes mono. Options avancées : flou de mouvement par rendu à 240 i/s (coût ×4) et musique générée en code autour de 100 BPM.