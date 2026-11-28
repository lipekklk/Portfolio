# Portfólio: Felipe Passos

Site em **HTML, CSS e JavaScript puros**, sem build. Animações com **GSAP + ScrollTrigger** e rolagem suave com **Lenis** (via CDN).

## Como abrir

- **Mais simples:** dois cliques em `index.html`.
- **Servidor local** (para testar o GitHub): `python3 -m http.server 8000` e abra http://localhost:8000
- **Publicar:** arraste a pasta para https://app.netlify.com/drop (o `netlify.toml` já está pronto).

## Estrutura

```
index.html          todo o conteúdo (textos, projetos, certificados...)
css/
  tokens.css        cores, fontes e temas (cobalto / gelo / índigo)
  base.css          reset, seções empilhadas, títulos
  components.css    cabeçalho, botões, cartões, código, rodapé, formulário, visualizador
  sections.css      estilos de cada seção
js/
  config.js         seus links: e-mail, WhatsApp, GitHub, LinkedIn e projetos
  lib.js            utilitários (scroll, botões magnéticos, links sociais)
  header.js         menu mobile, esconder ao rolar, seção ativa
  motion.js         animações (GSAP / ScrollTrigger / Lenis)
  github.js         seção GitHub com a API pública
  contact.js        validação e envio do formulário
  viewer.js         visualizador de certificados (imagem) e currículos (PDF)
  projects.js       botões e tecnologias dos projetos (vêm do config.js)
  main.js           liga tudo
assets/             foto, imagens dos projetos, certificados e currículos
```

## O que editar

| O que | Onde |
|---|---|
| E-mail, WhatsApp, GitHub, LinkedIn | `js/config.js` |
| Links e tecnologias dos projetos | `js/config.js`, campo `projetos` |
| Textos, formação, experiência, skills | `index.html` |
| Novo certificado | copie um `<li class="cert">` em `index.html` e ponha a imagem em `assets/certificados/` |
| Cores e fontes | `css/tokens.css` |

## Pendências de conteúdo

- `js/config.js`: as `tags` (tecnologias) de cada projeto estão vazias.
- Textos aproximados, para conferir: a bio em "Sobre mim", o texto de apoio de "Stack & Tecnologias" e de "Currículos", e as descrições de T-CEG e GreenSafety.
- O título "Treino Medicina" foi deduzido do nome do arquivo.
- "React Native" aparece só no currículo em inglês; remova de `#skills` se não for usar.

## Formulário de contato

Usa o **Netlify Forms** (o formulário já tem `data-netlify` e campo armadilha contra robôs). Só envia com o site publicado no Netlify; abrindo localmente aparece um aviso. Se o envio falhar, o formulário oferece **Enviar por e-mail** e **Enviar pelo WhatsApp** com a mensagem já escrita.

Não está enviando no site publicado?
1. Abra o console (F12) e veja `[contato] envio recusado, HTTP xxx`. 404 ou 405 = o Netlify não detectou o formulário.
2. Em *Forms* deve aparecer um formulário `contact`. Se não aparecer, ative a detecção em *Site configuration → Forms* e faça um novo deploy.
3. Para receber por e-mail: *Forms → Form notifications*.

## GitHub

Dados reais da API pública (perfil, contagens, linguagens e 6 repositórios recentes, sem forks), com cache de 10 min. Se a API falhar, aparece "Tentar de novo".

## Animações e acessibilidade

- Com `prefers-reduced-motion`, nenhuma animação é criada. Sem a CDN, o site aparece completo, só sem animação.
- No celular a rolagem é nativa; o pin da "Minha Jornada" só ocorre em telas ≥ 900px.
- Foco visível, link "Pular para o conteúdo", menu fecha com Esc e devolve o foco.
- Para funcionar offline, baixe `gsap.min.js`, `ScrollTrigger.min.js` (3.13) e `lenis.min.js` (1.3) para `js/vendor/` e troque os três `<script>` do `index.html`.
