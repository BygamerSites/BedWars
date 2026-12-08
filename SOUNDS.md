# Inventário de áudio do BAD WARS

## Efeitos adicionados

Os arquivos usados pelo jogo estão em `assets/audio/`. Foram selecionados do pacote **100 CC0 SFX #2**, publicado por OwlishMedia no OpenGameArt. A página do pacote o identifica como CC0 e oferece o arquivo `sfx_100_v2.zip`: [página do pacote](https://opengameart.org/content/100-cc0-sfx-2) · [download original](https://opengameart.org/sites/default/files/sfx_100_v2.zip) · [termos CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/).

| Arquivo no projeto | Ação do jogo |
|---|---|
| `ui-click.ogg` | Clique em botões do menu, interface e loja. |
| `step-grass.ogg` | Passos em ilhas do tema clássico. |
| `step-sand.ogg` | Passos em ilhas dos temas tropical e deserto. |
| `step-wood.ogg` | Passos quando o jogador pisa em um bloco de madeira colocado. |
| `block-place.ogg` | Colocação de blocos. |
| `block-break.ogg` | Quebra de blocos e camas; também dá retorno discreto ao minerar. |
| `item-use.ogg` | Uso de projéteis/itens e maçã dourada. |
| `sword-hit.ogg` | Golpes de combate e rebatida de bola de fogo. |
| `pickup.ogg` | Coleta de recursos e compra de itens/melhorias. |
| `ambient-loop.ogg` | Ambiência em loop quando a partida começa. |

Os arquivos foram renomeados para indicar a função no jogo, sem alterar o conteúdo do áudio. O pacote também inclui amostras de metal, madeira, pedra, passos e loops ambientais, mas só as amostras listadas acima foram copiadas para este projeto.

## Música do menu

O menu toca uma melodia curta criada pelo próprio jogo com osciladores do WebAudio. Não é uma faixa do Minecraft nem uma gravação extraída do vídeo anterior. O botão **Som** ativa ou desativa a música, os efeitos e a ambiência.

## Áudio que já existia no HTML enviado

Antes da atualização, a função `tone()` gerava tons simples via WebAudio. O código usava esses tons para coletar um item, receber um teleporte, comprar item, comprar melhoria, usar a maçã dourada, rebater projétil, disparar flecha, ativar armadilha, iniciar TNT e apresentar a vitória. A função `alarm()` fazia o alerta alternado de cama destruída; `boom()` produzia ruído curto de explosão; a tela de vitória tocava quatro notas ascendentes.

O HTML original também continha um vídeo MP4 inteiro em base64 dentro da tela de entrada. Esse vídeo foi removido para reduzir o arquivo e evitar carregar uma mídia de introdução escondida. A tela de entrada agora serve para habilitar áudio no navegador e iniciar a música original do menu.

## Atribuição e licença

O pacote é identificado como CC0 1.0 no OpenGameArt. CC0 permite copiar, modificar e distribuir sem obrigação de atribuição; a referência acima é mantida aqui como crédito e trilha de origem. Esta nota cobre apenas os arquivos de áudio do pacote. A licença do código do jogo não estava declarada no HTML de origem e deve ser escolhida separadamente pelo dono do repositório.
