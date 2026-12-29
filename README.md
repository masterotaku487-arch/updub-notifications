# Up Dub+ Notifications

Arquivo público de notificações do aplicativo Up Dub+.

Edite `notifications.json` diretamente pelo GitHub. Cada aviso deve conter:

```json
{
  "id": "aviso-unico-2026-11-06",
  "type": "app",
  "title": "Título do aviso",
  "message": "Texto que aparecerá no aplicativo.",
  "date": "2026-11-06T22:00:00-03:00"
}
```

Tipos aceitos: `app` para avisos do aplicativo e `launch` para lançamentos.
Após salvar o arquivo na branch `main`, o app buscará a atualização automaticamente na próxima abertura ou recarga.

## Avisos do Yona Fã-Dub

O Yona usa o mesmo arquivo, mas lê só a lista `"yona"`. O UpDub+ continua lendo só `"notices"`.

```json
"yona": [
  {
    "id": "aviso-unico-2026-12-28",
    "title": "Título do aviso",
    "message": "Texto do aviso.",
    "date": "2026-12-28T12:00:00-03:00",
    "image": "https://link-da-capa.jpg",
    "url": "https://link-para-abrir"
  }
]
```

Só `id` e `title` são obrigatórios. Use um `id` novo a cada aviso: é ele que dispara a notificação no celular.
`image` é a capa e `url` vira o botão "Abrir link". O celular verifica de tempos em tempos (no mínimo a cada 15 minutos).

Episódio novo de anime que está na Minha lista não precisa de aviso aqui: o app avisa sozinho.
