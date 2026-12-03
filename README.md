# Duelo Stickman

Duelo de stickmen por turnos com arco, bazuca e granada, jogado no navegador.

- `index.html`: página de apresentação, com SEO e imagens
- `jogar.html`: o jogo (1 jogador, 2 na mesma tela e online)
- `peerjs.min.js`: biblioteca PeerJS 1.5.5 (MIT), que faz a conexão direta entre os jogadores
- `img/`: imagens da página e de compartilhamento

## Modo online

Funciona sem servidor próprio. Quem cria a sala vira o "anfitrião", e os dois navegadores se conectam direto por WebRTC. Para isso, o jogo usa o servidor público e gratuito do PeerJS, que só apresenta um jogador ao outro. O convite é um link do tipo `jogar.html?sala=ABCD`.

Se a conexão não sair em alguma rede, tente outra (por exemplo, trocar o Wi-Fi pelo 4G).
