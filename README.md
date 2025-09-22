<!-- Minimal Blog Card | devChallenges -->

<h1 align="center">Minimal Blog Card | devChallenges</h1>

<div align="center">
   Solução para o desafio <a href="https://devchallenges.io/challenge/minimal-blog-card" target="_blank">Minimal Blog Card</a> do <a href="https://devchallenges.io" target="_blank">devChallenges.io</a>.
</div>

<div align="center">
  <h3>
    <a href="https://alencar-bianca.github.io/minimal-blog-card/">
      Demo
    </a>
    <span> | </span>
    <a href="https://github.com/alencar-bianca/minimal-blog-card">
      Solution
    </a>
    <span> | </span>
    <a href="https://devchallenges.io/challenge/minimal-blog-card">
      Challenge
    </a>
  </h3>
</div>

## Table of Contents
- [Table of Contents](#table-of-contents)
- [Overview](#overview)
  - [What I learned](#what-i-learned)

## Overview

![screenshot](./resources/preview.png)

Card de blog minimalista com imagem, tag, título, texto e divisor sutil, seguindo o layout do desafio. Projeto focado em HTML/CSS, sem JS.

### What I learned

- Como “cortar” a imagem com cantos arredondados usando `overflow: hidden`.
- Fazer o `<hr>` ocupar toda a largura do card usando `margin: 0 -16px` (mesmo valor do padding).
- Reset simples com `box-sizing: border-box` e tipografia com Google Fonts (Sora).
- Boas práticas de layout com Flexbox e `max-width` para manter o card responsivo.

Trechos-chave:

```css
.card { border-radius: 14px; padding: 16px; box-shadow: 8px 8px 20px rgba(85,85,85,.08); }

.card .img { overflow: hidden; border-radius: 10px; }

.card img { display: block; width: 100%; height: 168px; object-fit: cover; }

.card hr { border: 0; height: 1px; background: #E5EAF1; margin: 0 -16px; }
