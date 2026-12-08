# BAD WARS (Bedwars)

Jogo 3D em HTML/Three.js baseado no arquivo enviado. O título exibido no jogo é **BAD WARS**. O repositório público é [BygamerSites/BedWars](https://github.com/BygamerSites/BedWars).

## Abrir o jogo

Abra `index.html` por um servidor estático ou hospede os arquivos juntos. O jogo carrega Three.js e PeerJS por CDN, portanto precisa de internet para iniciar. Os sons locais ficam em `assets/audio/`; mantenha essa pasta ao lado do HTML. `bedwars.html` é uma cópia com o mesmo jogo para manter um nome de arquivo descritivo, enquanto `index.html` é a página inicial padrão de hospedagem.

## Publicar no GitHub Pages

O repositório já está público, mas o GitHub Pages ainda não está ativado. Para criar um link jogável, abra **Settings → Pages**, selecione a branch `main` e a pasta raiz (`/(root)`). Depois da publicação, o endereço será `https://BygamerSites.github.io/BedWars/`.

A licença do código do jogo original não estava declarada no HTML de origem e deve ser escolhida separadamente pelo dono do repositório. Parte dos efeitos veio de um pacote CC0; os MP3 enviados depois foram processados, mas seus direitos/licença não foram confirmados. Veja fontes, cortes e observações em [`SOUNDS.md`](SOUNDS.md).

## O que mudou

- Menu inicial com céu, nuvens em movimento e uma prévia rotativa do mapa selecionado, em vez da tela azul lisa e da introdução MP4 gigante embutida.
- Mapas para 2, 4 ou 8 times, com três temas: clássico, tropical com coqueiros e deserto com castelo de areia.
- Nuvens animadas na partida e alternância para ligar/desligar o áudio.
- Efeitos CC0 e derivados dos MP3 enviados para passos, blocos, combate, coleta, itens, teleporte, respawn e explosões; `SOUNDS.md` documenta as fontes e tratamentos. Moog City toca no menu/lobby, Verity na partida, e ambas usam crossfade para repetição.
- Maçã dourada desenhada como imagem pixel art plana na mão do jogador, não como esfera 3D.
- Tons de lã mais suaves sem apagar a distinção das cores dos times.
- Camas deslocadas dois blocos para fora; forjas enterradas sob uma abertura 2×2, com respawns e drops afastados da abertura.

## Controles

Os controles de teclado, toque, tela dividida e Xbox 360 estão descritos no próprio menu do jogo. Para começar uma partida, escolha um time e aperte o botão vermelho no lobby.
