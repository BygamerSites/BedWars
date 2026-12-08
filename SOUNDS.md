# Inventário de áudio do BAD WARS

## Arquivos CC0 preexistentes

A seleção original da pasta `assets/audio/` veio do pacote **100 CC0 SFX #2**, publicado por OwlishMedia no OpenGameArt. A página identifica o pacote como CC0 e disponibiliza `sfx_100_v2.zip`: [página do pacote](https://opengameart.org/content/100-cc0-sfx-2) · [download original](https://opengameart.org/sites/default/files/sfx_100_v2.zip) · [termos CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Essa informação de licença cobre somente os arquivos desse pacote.

| Arquivo | Uso atual |
|---|---|
| `assets/audio/ui-click.ogg` | Clique de interface e loja. |
| `assets/audio/step-sand.ogg` | Passos nos mapas de areia. |
| `assets/audio/step-wood.ogg` | Passos em blocos de madeira colocados. |
| `assets/audio/block-break.ogg` | Quebra final de blocos. |
| `assets/audio/item-use.ogg` | Som de uso/acionamento da TNT. |
| `assets/audio/ambient-loop.ogg` | Ambiência baixa durante a partida, sob a música. |

Os arquivos `step-grass.ogg`, `block-place.ogg`, `sword-hit.ogg` e `pickup.ogg` do pacote continuam no repositório como originais, mas os usos correspondentes agora apontam para derivados em `assets/audio/optimized/`.

## MP3 enviados ao repositório e derivados

Os MP3 de origem foram mantidos na raiz do repositório. Os arquivos abaixo em `assets/audio/optimized/` são cópias derivadas em OGG Vorbis (`q=4`, estéreo, 44,1 kHz). Efeitos receberam cortes nas regiões ativas, ganho estático para controlar o nível e fades curtos nas bordas. Não foi aplicada compressão dinâmica. As faixas de música tiveram ganho estático e crossfade PCM equal-power de 1,2 s para suavizar a volta ao começo.

| Derivado | Origem e trecho | Evento no jogo |
|---|---|---|
| `menu-moog-city-loop.ogg` | `moog-city.mp3`, 45,531 s originais; crossfade de 1,2 s; saída de 44,297 s. Ganho de −8,5 dB para reduzir o original forte (−8,0 LUFS, pico verdadeiro medido em +0,6 dBTP). | Música do menu e lobby. |
| `match-verity-loop.ogg` | `verity-intro.mp3`, 18,103 s; crossfade de 1,2 s; saída de 16,874 s. Ganho de −2,5 dB, para manter headroom. | Música da partida; transição gradual a partir do início da partida. |
| `step-grass-single.ogg` | `minecraft-walking-on-grass.mp3`, corte de 0,25 a 0,60 s; apenas um passo por disparo. | Passos em grama no mapa clássico, a cada ~0,42 s de movimento. |
| `bow-shot.ogg` | `bow_shoot.mp3`, 0–0,22 s. | Disparo do arco do jogador local. |
| `sword-swing.ogg` | `minecraft-sword-swing.mp3`, 0,28–0,61 s. | Tentativa de golpe. |
| `sword-hit.ogg` | `minecraft_hit_soundmp3converter.mp3`, 0,12–0,56 s. | Golpe que acerta. |
| `critical-hit.ogg` | `minecraft-critical-hit.mp3`, 0,26–0,70 s. | Confirmação de acerto de flecha para quem disparou. |
| `pickaxe-hit.ogg` | `minecraft-pickaxe-sound.mp3`, 0,37–0,65 s. | Toques curtos ao minerar; limitado a um por ~260 ms. |
| `wood-place.ogg` | `minecraft-wood-break-place.mp3`, 0–0,18 s. | Colocação de bloco. |
| `pickup-chime.ogg` | `minecraft-pickup.mp3`, 0,22–0,40 s. | Coleta de recursos e compras. |
| `armor-equip.ogg` | `minecraft-armor-equip.mp3`, 0,16–0,53 s. | Compra de armadura. |
| `eat.ogg` | `nom-nom-nom_gPJiWn4.mp3`, 0,08–1,59 s. | Maçã dourada. |
| `teleport.ogg` | `teleport1_Cw1ot9l.mp3`, 0–0,58 s. | Teleporte do jogador local. |
| `ghast-fireball.ogg` | `minecraft-ghast-sound.mp3`, 0,17–1,48 s. | Lançamento de bola de fogo pelo jogador local. |
| `explosion.ogg` | `creeper-explosion.mp3`, 2,38–4,00 s; removidos o silêncio e o trecho anterior ao impacto. | Explosão de bola de fogo ou TNT. |
| `bed-destroy-horn.ogg` | `minecraft-raid-horn-3.mp3`, 0,13–1,90 s, com fade curto. | Alerta quando uma cama é destruída; substitui o alarme sintetizado duplicado. |
| `respawn-totem.ogg` | `minecraft-totem-sound.mp3`, 0,69–2,55 s; nível reduzido. | Respawn do jogador local. |

## Trilhas selecionáveis durante a partida

As opções ficam no menu de pausa. A música do menu inicial continua usando `menu-moog-city-loop.ogg` e não muda com a escolha da partida.

| Opção | Arquivo reproduzido | Faixa |
|---|---|---|
| Rock | `Ilyuzium_-_I_feel_like_a_monster_(mp3.pm).aac` | I Feel Like a Monster. |
| Phonk (padrão) | `assets/audio/optimized/match-verity-loop.ogg` | Faixa atual de Verity. |
| 8-bit | `djartmusic-the-return-of-the-8-bit-era-301292.mp3` | The Return of the 8-Bit Era. |
| Pop | `M._Jackson_-_Billie_Jean_(mp3.pm).mp3` | Billie Jean, de Michael Jackson. |
| Desligada | — | Sem trilha musical durante a partida. |

## Efeito gerado para o jogo

`assets/audio/optimized/potion-drink.mp3` é um efeito original de cerca de 1,23 s, criado para o consumo de poção. Ele não pertence ao pacote CC0 nem aos MP3 de origem listados neste inventário.

### Nível e continuidade

A medição inicial encontrou `moog-city.mp3` em −8,0 LUFS e pico verdadeiro de +0,6 dBTP, acima de 0 dBFS; o ganho foi reduzido antes da exportação. `verity-intro.mp3` estava em −14,3 LUFS e com pico próximo de 0 dBTP. Os dois derivados usam headroom digital; as faixas receberam crossfade de 1,2 s para que o final se misture ao início em repetição, e o jogo faz uma transição gradual entre menu e partida. Os efeitos com transientes altos, especialmente a explosão, também foram atenuados. Os números descrevem medições técnicas; a audição no próprio navegador continua sendo a verificação final de preferência subjetiva e compatibilidade do dispositivo.

### Arquivos não integrados

`minecraft-raid-horn-3 (1).mp3` e `minecraft-totem-sound (1).mp3` são duplicatas binárias das versões sem sufixo; somente uma fonte de cada foi usada. Não integrei `minecraft-explosion-meme-sound-effect.mp3` por ser uma variante de meme, `breaking-stone-minecraft-sound-effect.mp3` por ser longo/baixo para um toque de mineração, nem os cliques/orb de nível muito baixo ou redundantes com o clique de interface já existente. Os arquivos originais permanecem no repositório; nenhum outro MP3 recebeu declaração de licença.

## Origem e direitos das faixas enviadas

As novas faixas e fontes de efeitos foram colocadas no repositório pelo proprietário do projeto e seus nomes foram tratados como identificadores dos arquivos, não como prova de autoria ou licença. Não foi possível confirmar direitos ou autorização de redistribuição. Antes de usar as faixas ou efeitos em uma distribuição pública, confirme que você tem permissão para publicá-los. Não atribua CC0 a essas faixas: o status CC0 acima se aplica apenas ao pacote OpenGameArt.
