---
title: "Games: juegos para navegador y móvil"
summary: "Juegos clásicos en una web instalable, sin anuncios ni registro, que también funciona sin conexión."
year: 2026
role: Proyecto personal
stack: [JavaScript, HTML, CSS, PWA]
order: 5
demo: https://games.eloyalonso.dev/
---

## La idea

Juegos para pasar el rato en el navegador o en el móvil, sin anuncios, sin cuentas y sin descargar nada de una tienda.

## Qué tiene

- **Muchos juegos**: sudoku, buscaminas, solitario, nonogramas, palabra oculta, minigolf, serpiente y más.
- **Pensado primero para el móvil** en vertical, con controles táctiles; también se juega con ratón y teclado.
- **Instalable y sin conexión**, como PWA.
- **Cinco idiomas** (español, gallego, inglés, portugués y ruso) y tres temas visuales.
- **Las partidas y récords se quedan en el navegador**, con copia de seguridad para exportarlos y restaurarlos.

## Cómo está hecho

HTML, CSS y JavaScript, sin frameworks, dependencias ni compilación. Cada juego separa la lógica, sin DOM, de la interfaz, así que las reglas se prueban con el ejecutor de pruebas de Node.

- **Sudokus generados en el navegador**, siempre con solución única. En fácil y medio salen solo con deducciones simples.
- **Nonogramas sin adivinar**: un resolutor descarta los dibujos aleatorios que no se puedan completar línea a línea.
- **Traducciones comprobadas**: una prueba falla si a un idioma le falta un texto.
- **Arte propio** de portadas y fondos.

## Despliegue

La web se sirve desde un móvil Android con nginx, publicada a través de un túnel de Cloudflare. Un script pasa las pruebas, sube cada versión a su propia carpeta y la activa cambiando un enlace simbólico, lo que permite volver a la anterior con un comando.
