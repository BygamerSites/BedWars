# BAD WARS (Bedwars)

Jogo 3D em HTML/Three.js baseado no arquivo enviado. O título exibido no jogo é **BAD WARS**. O repositório público é [BygamerSites/BedWars](https://github.com/BygamerSites/BedWars).

## Abrir o jogo

Abra `index.html` por um servidor estático ou hospede os arquivos juntos. O jogo carrega Three.js e PeerJS por CDN, portanto precisa de internet para iniciar. Os sons locais ficam em `assets/audio/`; mantenha essa pasta ao lado do HTML. `bedwars.html` é uma cópia com o mesmo jogo para manter um nome de arquivo descritivo, enquanto `index.html` é a página inicial padrão de hospedagem.

## Jogar online

O jogo está publicado em [bygamersites.github.io/BedWars](https://bygamersites.github.io/BedWars/). Clique em **Jogar Online (sala pública)**: a primeira pessoa vira anfitriã e as demais entram automaticamente na mesma sala, sem código. O anfitrião deve ficar conectado e os amigos precisam entrar antes do início da partida. A sala é pública, suporta até oito jogadores e não é um servidor dedicado; detalhes em [`ONLINE.md`](ONLINE.md).

O site é servido pelo GitHub Pages a partir da branch `main` e da pasta raiz (`/(root)`).

A licença do código do jogo original não estava declarada no HTML de origem e deve ser escolhida separadamente pelo dono do repositório. Parte dos efeitos veio de um pacote CC0; os MP3 enviados depois foram processados, mas seus direitos/licença não foram confirmados. Veja fontes, cortes e observações em [`SOUNDS.md`](SOUNDS.md).

## O que mudou

- Menu inicial com céu, nuvens em movimento e uma prévia rotativa do mapa selecionado, em vez da tela azul lisa e da introdução MP4 gigante embutida.
- Mapas para 2, 4 ou 8 times, com três temas: clássico, tropical com coqueiros e deserto com castelo de areia.
- A textura externa de pedregulho foi mantida; as outras texturas externas de blocos foram removidas.
- Poções de velocidade, salto e força têm sprites próprios na loja, na barra rápida e nas mãos dos jogadores.
- O modelo 3D e a textura do aldeão foram preservados em `assets/models/villager/`; o Steve importado foi removido e o avatar procedural original continua ativo.
- Aldeões ficam acima do piso e voltados para o centro da ilha; jogadores presos em blocos são elevados automaticamente até sair da colisão.
- Nuvens animadas na partida e alternância para ligar/desligar o áudio.
- Efeitos CC0 e derivados dos MP3 enviados para passos, blocos, combate, coleta, itens, teleporte, respawn e explosões; `SOUNDS.md` documenta as fontes e tratamentos. Moog City toca no menu/lobby, Verity na partida, e ambas usam crossfade para repetição.
- Maçã dourada desenhada como imagem pixel art plana na mão do jogador, não como esfera 3D.
- Tons de lã mais suaves sem apagar a distinção das cores dos times.
- Camas deslocadas dois blocos para fora; forjas enterradas sob uma abertura 2×2, com respawns e drops afastados da abertura.

## Controles

Os controles de teclado, toque, tela dividida e Xbox 360 estão descritos no próprio menu do jogo. Para começar uma partida, escolha um time e aperte o botão vermelho no lobby.
