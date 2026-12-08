# Jogar online

Abra o site do BAD WARS e clique em **Jogar Online (sala pública)**. A primeira pessoa a clicar ocupa a sala pública e vira anfitriã; as próximas entram automaticamente nela, sem código. O anfitrião deve escolher o mapa e iniciar a partida quando os amigos já estiverem no lobby.

A sala usa PeerJS para sinalização e conexão WebRTC direta entre os navegadores. Não há um servidor de jogo dedicado: o navegador do anfitrião mantém a partida. Por isso, ele precisa permanecer com o jogo aberto; se sair ou perder a conexão, a partida termina. A sala aceita até oito jogadores no total e não aceita novos participantes depois que a partida começa. A sala é pública, portanto qualquer pessoa que encontre o site pode entrar enquanto houver vaga.

O modo LAN com código continua disponível para salas privadas.
