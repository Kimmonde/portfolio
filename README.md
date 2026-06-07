# Portfoli Personal — Joaquín Mondéjar

## Origen de les imatges
Les imatges utilitzades en aquest projecte provenen de Pexels (pexels.com),
un banc d'imatges gratuït i lliure de drets. Les he escollit intentant que
tinguessin relació amb el contingut de cada projecte.

## Decisions per als textos alternatius (alt)
Per a cada imatge he intentat descriure què es veu realment,
no només posar el nom del projecte.

Per exemple, en lloc de posar alt="App del temps", he posat:
"Interfície de l'aplicació del temps amb temperatura actual i previsió setmanal en targetes"

Això és útil per a persones que usen lector de pantalla,
perquè entenen el contingut sense veure la imatge.

## Canvis fets en HTML semàntic
Quan vaig revisar el codi em vaig adonar que feia servir molts div
on hauria d'haver etiquetes amb més significat. He canviat:

- El header de la navegació per un `<header>` real amb `<nav>` a dins
- Les seccions de contingut ara usen `<section>` amb aria-labelledby
- Cada projecte i entrada de blog és un `<article>`
- Les imatges de projecte van dins d'un `<figure>` amb `<figcaption>`
- He afegit un skip link per poder saltar al contingut principal amb el teclat
- Els encapçalaments segueixen l'ordre correcte: h1, després h2, després h3