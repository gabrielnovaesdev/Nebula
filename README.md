<div align="center">

<img src=".github/readme/banner.svg" alt="NÉBULA: estúdio de experiências digitais" width="100%">

<br>

<p>O site de um estúdio fictício de experiências digitais, <b>sem framework e sem build</b>: vídeo do Google Flow no topo, orbe de vidro líquido em WebGL e rolagem cinematográfica.</p>

<a href="https://nebulaproject-nu.vercel.app"><img src="https://img.shields.io/badge/ver_ao_vivo-nebulaproject--nu.vercel.app-bafe02?style=for-the-badge&labelColor=0b0b0c" alt="Ver o site ao vivo"></a>

<img src="https://img.shields.io/badge/three.js-r160-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=threedotjs&logoColor=bafe02" alt="three.js r160">
<img src="https://img.shields.io/badge/GSAP-3.12-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=greensock&logoColor=bafe02" alt="GSAP 3.12">
<img src="https://img.shields.io/badge/Lenis-1.1-1a1a1c?style=for-the-badge&labelColor=0b0b0c" alt="Lenis 1.1">
<img src="https://img.shields.io/badge/Google_Flow-Veo-1a1a1c?style=for-the-badge&labelColor=0b0b0c&logo=google&logoColor=bafe02" alt="Google Flow Veo">

<br>

<sub>

**[Manifesto](#-manifesto)** &nbsp;·&nbsp; **[Galeria](#-galeria)** &nbsp;·&nbsp; **[Por dentro](#-por-dentro)** &nbsp;·&nbsp; **[Rodando localmente](#-rodando-localmente)** &nbsp;·&nbsp; **[Deploy](#-deploy)** &nbsp;·&nbsp; **[Créditos](#-créditos)**

</sub>

</div>

<br>

<a href="https://nebulaproject-nu.vercel.app"><img src="assets/hero.jpg" alt="Hero do Nébula com o orbe de vidro e o anel de partículas" width="100%"></a>

<br>

## ◆ Manifesto

> *Acreditamos que cada interface é um pequeno universo.*
> *Ela deve respirar, reagir e lembrar de quem a toca.*

**NÉBULA** é o site de um estúdio fictício de experiências digitais em São Paulo. É um projeto de vitrine que mostra até onde a web pode ir sem nenhum framework, só HTML, CSS e JavaScript, com um **orbe de vidro líquido em WebGL**, rolagem cinematográfica e microinterações em cada canto.

As referências foram [Future Human](https://www.future-human.de/), [Mapa do Astro](https://www.mapadoastro.com.br/) e [Squared Media](https://www.squared-media.nl/). Os valores de movimento (curvas, durações e pesos de carregamento) foram extraídos do código desses três sites e reinterpretados, não copiados.

<br />

<table>
<tr>
<td width="33%" valign="top">

### ◐ &nbsp;Vivo
Hero em vídeo gerado no **Google Flow (Veo)**, em loop com fusão alinhada quadro a quadro, sem pulo de zoom. Se o vídeo falhar, entra o plano B: um orbe 3D em WebGL com **7 mil partículas**.

</td>
<td width="33%" valign="top">

### ◑ &nbsp;Fluido
Rolagem suave com Lenis, títulos revelados letra por letra, cortina de abertura com a curva `(.76, 0, .24, 1)` e troca de tema escuro ↔ creme.

</td>
<td width="33%" valign="top">

### ◒ &nbsp;Cuidadoso
Responsivo de 375px a 4K, respeita `prefers-reduced-motion`, funciona sem a cena 3D e tem menu acessível por teclado.

</td>
</tr>
</table>

<br />

## ◆ Galeria

<table>
<tr>
<td width="50%"><img src="assets/loader.png" alt="Tela de carregamento" /><br /><sub><b>00 · Abertura</b>: anel orbital ligado ao carregamento real</sub></td>
<td width="50%"><img src="assets/manifesto.jpg" alt="Manifesto" /><br /><sub><b>01 · Manifesto</b>: palavras que acendem com a rolagem</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/servicos.jpg" alt="Serviços" /><br /><sub><b>02 · Serviços</b>: cartões em trilho horizontal fixado</sub></td>
<td width="50%"><img src="assets/showreel.jpg" alt="Showreel" /><br /><sub><b>· Showreel</b>: o card cresce até ocupar a tela</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/trabalhos.jpg" alt="Trabalhos" /><br /><sub><b>03 · Trabalhos</b>: prévia que segue e inclina com o cursor</sub></td>
<td width="50%"><img src="assets/ceu.jpg" alt="Céu interativo" /><br /><sub><b>04 · Céu</b>: constelações desenhadas pelo cursor e estrelas cadentes</sub></td>
</tr>
<tr>
<td width="50%"><img src="assets/processo.jpg" alt="Processo" /><br /><sub><b>05 · Processo</b>: a página inteira muda para o tema creme</sub></td>
<td width="50%"><img src="assets/contato.jpg" alt="Contato" /><br /><sub><b>06 · Contato</b>: letras do rodapé com peso que reage ao cursor</sub></td>
</tr>
</table>

<div align="center">
<table>
<tr>
<td align="center"><img src="assets/mobile-hero.jpg" alt="Mobile — hero" width="260" /><br /><sub><b>Mobile</b> · hero</sub></td>
<td align="center"><img src="assets/mobile-menu.jpg" alt="Mobile — menu" width="260" /><br /><sub><b>Mobile</b> · menu em tela cheia</sub></td>
</tr>
</table>
</div>

<br />

## ◆ Por dentro

```mermaid
flowchart LR
    A([index.html]) --> B[main.js<br/><sub>ES module</sub>]
    A --> C[styles.css<br/><sub>tokens + tema</sub>]
    B --> V[Vídeo Veo<br/><sub>fusão alinhada</sub>]
    B -. plano B .-> D[scene.js<br/><sub>Three.js</sub>]
    B --> E{{GSAP · ScrollTrigger<br/>CustomEase}}
    B --> F{{Lenis}}
    D --> G((Orbe GLSL))
    D --> H((Anel de partículas))
    D --> I((Poeira estelar))
    B --> J[Canvas 2D<br/><sub>showreel · céu</sub>]
```

<details>
<summary><b>🎬 &nbsp;O vídeo do hero</b></summary>
<br />

- gerado no Google Flow (Veo) a partir de um prompt baseado no próprio hero 3D
- comprimido com o ffmpeg para **3,7MB** (1920px) e **1,8MB** (1280px, usado no celular e no modo de economia de dados)
- o zoom do clipe foi **medido quadro a quadro** (≈4,5%/s em direção a 87,5% / 45%); cada vídeo é contra-escalado para suavizar o avanço da câmera, e na fusão de 2,2s o vídeo que entra fica alinhado ao que sai, sem imagem dupla nem pulo
- paralaxe com o mouse, zoom e fade na rolagem, pausa fora da tela e com a aba oculta
- um degradê lateral garante a leitura do título e esconde a emenda da geração

</details>

<details>
<summary><b>🪐 &nbsp;O orbe 3D (plano B)</b></summary>
<br />

- `IcosahedronGeometry` com o vértice deslocado por **2 oitavas de simplex noise 3D**
- normais recalculadas por **diferenças finitas** no vertex shader, para uma iluminação suave sobre a superfície deformada
- fragment shader com rampa iridescente (índigo → coral → âmbar → lima), *fresnel*, especular Blinn-Phong e luz de recorte
- o cursor "puxa" a superfície; a rolagem aumenta a deformação, sobe o orbe e abre o anel
- a renderização pausa quando o herói sai da tela (`IntersectionObserver`)

</details>

<details>
<summary><b>⏳ &nbsp;A tela de carregamento</b></summary>
<br />

| Etapa | Peso |
|:--|:--:|
| Página (`load`) | **30%** |
| Fontes (`document.fonts.ready`) | **20%** |
| Cena 3D compilada | **50%** |

O contador avança de forma assintótica (nunca congela), dura no mínimo **1,6s** e é forçado a terminar em **6s**. A saída é uma cortina em `clip-path` que revela a câmera se aproximando do orbe.

</details>

<details>
<summary><b>🎞️ &nbsp;Linguagem de movimento</b></summary>
<br />

| Token | Curva | Origem |
|:--|:--|:--|
| `wipe` | `cubic-bezier(.76, 0, .24, 1)` | cortina do Squared Media |
| `radial` | `cubic-bezier(.25, .1, 0, 1)` | revelações do Squared Media |
| `soft` | `cubic-bezier(.52, 0, .48, 1)` | animações de entrada do Future Human |
| `expo.out` | padrão GSAP | títulos e cartões |

Revelação com desfoque inspirada no `surgir` do Mapa do Astro, e estrelas cadentes a cada 3–9s.

</details>

<details>
<summary><b>🎨 &nbsp;Design tokens</b></summary>
<br />

| | Nome | Hex |
|:--:|:--|:--|
| <img src="https://img.shields.io/badge/-%20%20%20%20-050506?style=flat-square" /> | Obsidiana | `#050506` |
| <img src="https://img.shields.io/badge/-%20%20%20%20-efe8dc?style=flat-square" /> | Marfim | `#efe8dc` |
| <img src="https://img.shields.io/badge/-%20%20%20%20-e8a25c?style=flat-square" /> | Âmbar | `#e8a25c` |
| <img src="https://img.shields.io/badge/-%20%20%20%20-e5806a?style=flat-square" /> | Coral | `#e5806a` |
| <img src="https://img.shields.io/badge/-%20%20%20%20-bafe02?style=flat-square" /> | Lima elétrico | `#bafe02` |

**Tipografia:** [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) para títulos e textos · [Spectral](https://fonts.google.com/specimen/Spectral) *itálico* para os destaques · [Geist Mono](https://fonts.google.com/specimen/Geist+Mono) para os rótulos.

</details>

<details>
<summary><b>⚡ &nbsp;Performance</b></summary>
<br />

| Lighthouse (local, sem compressão) | Antes | Depois |
|:--|:--:|:--:|
| Desktop | 92 | **99** |
| Mobile (CPU 4× mais lenta, 4G) | 67 | **~77** |
| CLS (deslocamento de layout) | 0,152 | **0** |
| Peso no desktop | 7,5MB | **3,9MB** |

- o vídeo é baixado **uma vez** e compartilhado pelos dois `<video>` da fusão via Blob
- o céu da seção 04 (nebulosas + 4 mil estrelas) só é montado quando a seção se aproxima
- os gatilhos de rolagem são criados atrás da tela de carregamento, num único recálculo de layout
- fontes e scripts não bloqueiam a primeira pintura (`preload` + `defer`), capa em WebP
- sem `will-change` em cada letra, sem filtros de desfoque em tela cheia, `resize` com *debounce*
- `vercel.json` com cache longo para `/assets` (a Vercel já entrega com Brotli/HTTP2)

</details>

<br />

### Estrutura

```
nebula/
├── index.html      ← marcação, importmap e seções
├── styles.css      ← tokens, tema claro/escuro, layout responsivo
├── main.js         ← loader, rolagem, cursor, canvases, coreografia GSAP
├── scene.js        ← cena Three.js de reserva (orbe, anel, poeira) + shaders GLSL
├── fontes.html     ← comparação das opções tipográficas
├── vercel.json     ← cache dos assets na Vercel
└── assets/         ← vídeo do hero, banner e capturas deste README
```

<br />

## ◆ Rodando localmente

Não há build nem dependências: as bibliotecas vêm de CDN. Basta servir a pasta, porque os módulos ES não funcionam via `file://`.

```bash
npx http-server@14.1.1 -p 5173 -c-1
```

Depois abra **http://localhost:5173**.

<br />

## ◆ Deploy

[![Deploy com Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fgabrielnovaesdev%2FNebula)

Como o projeto é estático, use **Framework Preset → Other**, sem comando de build. Cada `git push` na `main` publica uma nova versão.

<br />

## ◆ Créditos

<table>
<tr>
<td valign="top" width="50%">

**Criação**
Gabriel Novaes ([@gabrielnovaesdev](https://github.com/gabrielnovaesdev))

</td>
<td valign="top" width="50%">

**Referências**
[Future Human](https://www.future-human.de/) ·
[Mapa do Astro](https://www.mapadoastro.com.br/) ·
[Squared Media](https://www.squared-media.nl/)

**Bibliotecas**
[Three.js](https://threejs.org/) · [GSAP](https://gsap.com/) · [Lenis](https://lenis.darkroom.engineering/)

</td>
</tr>
</table>

<br />

<div align="center">
<sub>Feito com poeira de estrelas em São Paulo &nbsp;✦&nbsp; 23°33′S · 46°38′O</sub>
</div>

<br>

---

<div align="center">

<sub>Feito por <a href="https://github.com/gabrielnovaesdev"><b>Gabriel Novaes</b></a> &nbsp;·&nbsp; <a href="https://linkedin.com/in/gabrielnovaesdev">LinkedIn</a> &nbsp;·&nbsp; <a href="https://www.instagram.com/gb__novaes/">Instagram</a> &nbsp;·&nbsp; <a href="https://gabrielnovaesdev.github.io/portfolio/">Portfólio</a></sub>

</div>
