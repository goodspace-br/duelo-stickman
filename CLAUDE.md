# Duelo Stickman: regras do projeto

Site estático publicado pelo GitHub Pages em https://goodspace-br.github.io/duelo-stickman/ a partir da branch `main`. Não há build nem servidor.

## Arquivos

- `jogar.html`: o jogo inteiro (HTML, CSS e JS num arquivo só).
- `index.html`: página de entrada (SEO, imagens e link para `jogar.html`).
- `peerjs.min.js`: PeerJS 1.5.5, usado pelo modo online P2P.
- `arena-*.jpg`, `og.jpg`, `favicon.svg`, `robots.txt`, `sitemap.xml`: arquivos da página, na raiz.

## Regras

- O modo online é P2P via PeerJS. Não reintroduza servidor próprio (Socket.io, `server.js`, `package.json` de servidor).
- Se uma mudança alterar a física (qualquer coisa que a simulação determinística dos dois lados usa) ou as mensagens trocadas no modo online, troque o valor de `P2P_PREFIX` em `jogar.html` (ex.: `duelostickman-v2-` → `duelostickman-v3-`), para que versões antigas e novas não se conectem entre si.
- Depois de cada mudança: teste, faça commit e push direto para `main`. O site atualiza sozinho em cerca de 1 minuto.

## Testar

- Sirva a pasta com `python3 -m http.server 8000` e abra `http://localhost:8000/jogar.html` (Playwright funciona).
- Teste no desktop e num celular emulado (ex.: iPhone 13). Verifique que o console não mostra erros.
- O modo online depende do servidor público do PeerJS; se a rede bloquear, diga o que não pôde ser testado.

## Idioma

O jogo, os textos e as mensagens com o usuário são em português do Brasil.
