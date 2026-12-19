# WatchTogether

Aplicação web progressiva (PWA) para **compartilhamento de tela entre duas pessoas**, com suporte ao áudio da aba compartilhada. A sessão não usa câmera nem microfone: apenas a tela e, quando selecionado, o áudio da aba.

A mídia trafega diretamente entre os navegadores via **WebRTC**. O servidor atua somente na sinalização, apresentando os dois participantes; vídeo e áudio não passam por ele.

## Como funciona

1. Cada pessoa abre o app e toca em **conectar**.
2. A sessão usa uma sala fixa, sem código ou nome para digitar.
3. Quem entra primeiro aguarda; quando a segunda pessoa entra, a conexão é estabelecida automaticamente.
4. O compartilhamento de tela funciona a partir de PC ou Android. Ao compartilhar uma aba, é possível incluir o áudio dela.

> **Limitação do iOS:** compartilhar a tela pelo navegador não é possível no iPhone (limitação da Apple), mas assistir à sessão funciona normalmente. No iOS, o app deve ser aberto e instalado pelo Safari (Compartilhar → Adicionar à Tela de Início).

## Stack

- **Frontend:** HTML, CSS e JavaScript puros, sem etapa de build; PWA com `manifest.json` e service worker
- **Sinalização:** Node.js + WebSocket (`server/`)
- **Mídia:** WebRTC, com suporte a servidor TURN para redes com CGNAT (comum em 4G/5G no Brasil)

## Estrutura

```
watchtogether/
├── server/             # Servidor de sinalização (Node.js + WebSocket)
│   ├── server.js
│   └── package.json
└── frontend/           # PWA estática, sem build
    ├── index.html
    ├── style.css
    ├── app.js
    ├── config.js       # URLs de sinalização e credenciais TURN
    ├── manifest.json
    ├── sw.js
    └── icons/
```

## Deploy

### 1. Servidor de sinalização

Em um serviço de hospedagem Node.js (por exemplo, Render):

- **Root Directory:** `server`
- **Build Command:** `npm install`
- **Start Command:** `npm start`

Ao final, copie a URL pública do serviço. Em planos gratuitos o servidor pode hibernar após inatividade e levar alguns segundos para responder na primeira conexão.

### 2. Configurar o frontend

Em `frontend/config.js`, aponte `SIGNALING_URL` para o servidor, trocando `https://` por `wss://`:

```js
SIGNALING_URL: "wss://seu-servidor-de-sinalizacao.onrender.com",
```

Opcionalmente, configure as credenciais de um servidor TURN no mesmo arquivo para melhorar a conexão em redes móveis.

### 3. Publicar o frontend

Publique a pasta `frontend/` como site estático (por exemplo, Vercel ou Netlify, com Root Directory `frontend` e sem build command).

### 4. Instalar como app

No celular, abra a URL publicada e adicione à tela inicial. No iPhone, use o Safari: Compartilhar → **Adicionar à Tela de Início**.

Para trocar a sala fixa da sessão, altere `fixedRoomId` em `frontend/app.js` e publique o frontend novamente.

## Status

Projeto pessoal funcional, pensado para sessões entre duas pessoas. A mesma base atende cenários maiores com ajustes de hospedagem e TURN.
