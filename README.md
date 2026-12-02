# Kamikaze | Painel da facção

Painel estático (HTML, CSS e JavaScript), sem servidor e sem etapa de build.

## Arquivos
- `index.html`: o painel inteiro.
- `components/Particles.js` e `Particles.css`: plano de fundo de todo o site (React Bits, Particles, em WebGL puro). As pétalas de sakura são CSS puro no `index.html` e ficam por cima.
- `components/GradientText.js` e `GradientText.css`: gradiente animado em todas as palavras KAMIKAZE (React Bits, GradientText).
- `components/JellyRadio.js` e `JellyRadio.css`: seletor de cargo da tela de login (React Bits, JellyRadio).

Os componentes são os mesmos do React Bits (variante JS-CSS), com o JSX já convertido para `createElement`, para rodarem direto no navegador. React e `motion` carregam do esm.sh pelo `importmap` no topo do `index.html`, então o site precisa de internet.

## Publicar no GitHub Pages
1. Crie um repositório no GitHub e envie `index.html`, `README.md` e a pasta `components`.
2. Vá em Settings > Pages.
3. Em Source, escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Em alguns minutos o site abre em `https://SEU-USUARIO.github.io/NOME-DO-REPOSITORIO/`.

Para testar no computador, abra a pasta com um servidor local (por exemplo `python3 -m http.server`). Abrir o `index.html` com duplo clique não funciona, porque o navegador bloqueia módulos em `file://`.

## Ajustes rápidos
- Fundo: as opções do Particles e do GradientText ficam nos blocos `<script type="module">` do `index.html`.
- Seletor de cargo: as opções do JellyRadio estão no objeto `JELLY`, no último bloco `<script type="module">`.
- Se o JellyRadio não carregar, os três botões de cargo originais continuam funcionando.

## Observação
Os dados (senhas, metas, ações, fotos) ficam salvos só no navegador de cada aparelho.
