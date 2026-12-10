# Jogar online

Abra o site do BAD WARS e clique em **Jogar Online (sala pública)**. A primeira pessoa a clicar ocupa a sala pública e vira anfitriã; as próximas entram automaticamente nela, sem código. O anfitrião deve escolher o mapa e iniciar a partida quando os amigos já estiverem no lobby.

A sala usa PeerJS para sinalização e conexão WebRTC direta entre os navegadores. Não há um servidor de jogo dedicado: o navegador do anfitrião mantém a partida. Por isso, ele precisa permanecer com o jogo aberto; se sair ou perder a conexão, a partida termina. A sala aceita até oito jogadores no total e não aceita novos participantes depois que a partida começa. A sala é pública, portanto qualquer pessoa que encontre o site pode entrar enquanto houver vaga.

O modo LAN com código continua disponível para salas privadas.


## Erro `network` em redes escolares

Esse erro significa que o navegador não conseguiu alcançar o servidor de sinalização do PeerJS. O servidor público padrão usa `0.peerjs.com` na porta 443; a escola precisa permitir WebSocket seguro (WSS) para esse host. É possível que o anfitrião consiga abrir a sala e os convidados falhem, porque cada participante precisa conectar-se à sinalização e também ao anfitrião por WebRTC. Este jogo não tem servidor relay próprio, então bloqueios nessas rotas não podem ser contornados apenas pelo código. Consulte a [referência de PeerJS](https://peerjs.com/client/api/peer) e a [FAQ](https://peerjs.com/client/faq).
