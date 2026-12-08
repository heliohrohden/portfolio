# Portfólio — Helio H. Rohden (Trading & Finance)

Site de portfólio de uma página, tema trading, em **um único arquivo `index.html`** (HTML + CSS + JS juntos). Não precisa de build nem de dependências: é só hospedar.

## O que o site tem

- **Topo:** foto circular (embutida em base64 no próprio HTML), nome `Helio H. Rohden | Video Editor` e a frase de posicionamento.
- **Faixa estilo "ticker tape"** rolando (decorativa, para o clima de trading). Para quem ativou "reduzir movimento" no sistema, ela fica parada.
- **Videos (long-form 16:9):** 3 cards com a miniatura oficial do YouTube (`maxresdefault.jpg`, troca sozinha para `hqdefault.jpg` se a primeira não existir).
- **Shorts (9:16):** 3 cards verticais.
- **Player dentro do site:** clicar no card (ou Enter/Espaço no teclado) troca a miniatura por um player do YouTube já tocando. Nada redireciona para o YouTube.
- **Contato:** ícones circulares de Email (abre o app de email), X/Twitter (nova aba) e Discord (abre um pop-up com o usuário e o botão "Copy" → "Copied!"; fecha no X, clicando fora ou com Esc).
- **My story:** texto sobre você + botão de contato.
- **Mobile:** vídeos longos em 1 coluna; shorts em 2 colunas em telas médias e 1 coluna em telas muito pequenas; sem rolagem horizontal.

## Como editar

Abra o `index.html` em qualquer editor (VS Code, Bloco de Notas...).

### Trocar vídeos e shorts
Cada card é um bloco `<article class="card" data-id="...">`. O `data-id` é o ID do vídeo no YouTube:

- `https://www.youtube.com/watch?v=yr9Zmw59ugg` → ID `yr9Zmw59ugg`
- `https://www.youtube.com/shorts/ssprSpM7rZ0` → ID `ssprSpM7rZ0`

Troque o `data-id`, o canal (`<div class="ch">`) e o título (`<div class="t">`). Para adicionar mais, copie um `<article>` inteiro e cole embaixo.

### Trocar a foto
A foto está em `src="data:image/webp;base64,...."` na tag `<img class="avatar">`.
- Jeito fácil: coloque um arquivo `foto.jpg` na mesma pasta e troque o `src` por `src="foto.jpg"`.
- Para manter tudo num arquivo só: converta a imagem em base64 (no PowerShell: `[Convert]::ToBase64String([IO.File]::ReadAllBytes("foto.jpg"))`) e cole depois de `data:image/jpeg;base64,`.

### Trocar textos
Procure pelo texto que você quer mudar (Ctrl+F) e edite: nome, frase, "My story", rodapé, palavras da faixa ticker (`.tape-track`; ela tem os itens repetidos duas vezes de propósito para o loop ficar contínuo, então mude nos dois).

### Trocar cores
No começo do `<style>`, em `:root`:
- `--accent: #00d26a;` → verde de destaque (hover, botões, detalhes)
- `--bg: #07090b;` → fundo
- `--dot: rgba(255,255,255,.09);` → pontinhos do fundo
- `--text: #ffffff;` → texto

### Ícones de trading no fundo
No fim do arquivo, dentro do `<script>`, a linha `const ICON_OPACITY = 0.13;` controla a força dos ícones ($, velas, gráfico...). Use `0.2` para mais visíveis e `0.08` para quase sumirem. Os desenhos ficam logo abaixo, dentro de `const svg = ...`.

### Trocar contatos
Procure `mailto:`, `x.com/helioh_editor` e `helioh_editor` (dentro do pop-up do Discord).

## Publicar no GitHub + Vercel (passo a passo)

1. Crie uma conta em [github.com](https://github.com) (se ainda não tiver).
2. Clique em **New repository**, dê um nome (ex.: `portfolio`), deixe **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**, arraste o `index.html` (e o `README.md`) e clique em **Commit changes**.
4. Entre em [vercel.com](https://vercel.com) e faça login com **Continue with GitHub**.
5. Clique em **Add New… → Project**, escolha o repositório `portfolio` e clique em **Import**.
6. Não mude nada (Framework Preset: **Other**, sem build command) e clique em **Deploy**.
7. Pronto: a Vercel te dá um link tipo `portfolio-xxxx.vercel.app`. Em **Settings → Domains** você pode trocar o nome ou ligar um domínio próprio.

Toda vez que você subir uma nova versão do `index.html` no GitHub, a Vercel atualiza o site sozinha em alguns segundos.
