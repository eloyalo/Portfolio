---
title: "Games: xogos para navegador e móbil"
summary: "Xogos clásicos nunha web instalable, sen anuncios nin rexistro, que tamén funciona sen conexión."
year: 2026
role: Proxecto persoal
stack: [JavaScript, HTML, CSS, PWA]
order: 5
demo: https://games.eloyalonso.dev/
---

## A idea

Xogos para pasar o anaco no navegador ou no móbil, sen anuncios, sen contas e sen descargar nada dunha tenda.

## Que ten

- **Moitos xogos**: sudoku, buscaminas, solitario, nonogramas, palabra oculta, minigolf, serpe e máis.
- **Pensado primeiro para o móbil** en vertical, con controis táctiles; tamén se xoga con rato e teclado.
- **Instalable e sen conexión**, como PWA.
- **Cinco idiomas** (español, galego, inglés, portugués e ruso) e tres temas visuais.
- **As partidas e os récords quedan no navegador**, con copia de seguridade para exportalos e restauralos.

## Como está feito

HTML, CSS e JavaScript, sen frameworks, dependencias nin compilación. Cada xogo separa a lóxica, sen DOM, da interface, así que as regras próbanse co executor de probas de Node.

- **Sudokus xerados no navegador**, sempre con solución única. En fácil e medio saen só con deducións simples.
- **Nonogramas sen adiviñar**: un resolutor descarta os debuxos aleatorios que non se poidan completar liña a liña.
- **Traducións comprobadas**: unha proba falla se a un idioma lle falta un texto.
- **Arte propia** de portadas e fondos.

## Despregamento

A web sérvese desde un móbil Android con nginx, publicada a través dun túnel de Cloudflare. Un script pasa as probas, sobe cada versión ao seu propio cartafol e actívaa cambiando unha ligazón simbólica, o que permite volver á anterior cun comando.
