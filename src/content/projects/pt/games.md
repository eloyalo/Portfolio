---
title: "Games: jogos para navegador e telemóvel"
summary: "Jogos clássicos numa web instalável, sem anúncios nem registo, que também funciona sem ligação."
year: 2026
role: Projeto pessoal
stack: [JavaScript, HTML, CSS, PWA]
order: 5
demo: https://games.eloyalonso.dev/
---

## A ideia

Jogos para passar o tempo no navegador ou no telemóvel, sem anúncios, sem contas e sem descarregar nada de uma loja.

## O que tem

- **Muitos jogos**: sudoku, campo minado, paciência, nonogramas, palavra oculta, minigolfe, cobra e mais.
- **Pensado primeiro para o telemóvel** na vertical, com controlos táteis; também se joga com rato e teclado.
- **Instalável e sem ligação**, como PWA.
- **Cinco idiomas** (espanhol, galego, inglês, português e russo) e três temas visuais.
- **Os jogos guardados e os recordes ficam no navegador**, com cópia de segurança para exportar e restaurar.

## Como está feito

HTML, CSS e JavaScript, sem frameworks, dependências nem compilação. Cada jogo separa a lógica, sem DOM, da interface, por isso as regras são testadas com o executor de testes do Node.

- **Sudokus gerados no navegador**, sempre com solução única. Os fáceis e médios só exigem deduções simples.
- **Nonogramas sem adivinhar**: um resolvedor rejeita os desenhos aleatórios que não se possam completar linha a linha.
- **Traduções verificadas**: um teste falha se faltar um texto em algum idioma.
- **Arte própria** de capas e fundos.

## Publicação

O site é servido a partir de um telemóvel Android com nginx, publicado através de um túnel da Cloudflare. Um script corre os testes, envia cada versão para a sua própria pasta e ativa-a trocando uma ligação simbólica, o que permite voltar à anterior com um comando.
