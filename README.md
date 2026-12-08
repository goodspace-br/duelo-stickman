# Duelo Stickman https://goodspace-br.github.io/duelo-stickman/

Duelo de stickmen por turnos com arco, bazuca e granada, jogado no navegador.

- `index.html`: página de apresentação, com SEO e imagens
- `jogar.html`: o jogo (1 jogador, 2 na mesma tela e online)
- `peerjs.min.js`: biblioteca PeerJS 1.5.5 (MIT), que faz a conexão direta entre os jogadores
- `arena-*.jpg`, `og.jpg` e `favicon.svg`: imagens da página e de compartilhamento (na raiz)

## Modo online

Funciona sem servidor próprio. Quem cria a sala vira o "anfitrião", e os dois navegadores se conectam direto por WebRTC. Para isso, o jogo usa o servidor público e gratuito do PeerJS, que só apresenta um jogador ao outro. O convite é um link do tipo `jogar.html?sala=ABCD`.

Se a conexão não sair em alguma rede, tente outra (por exemplo, trocar o Wi-Fi pelo 4G).
