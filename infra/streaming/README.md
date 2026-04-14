# Streaming (dev)

## Requisiti
- Docker Desktop

## Avvio
1. (Opzionale) Copia `infra/.env.example` in `infra/.env` se vuoi cambiare porte o nome app.
2. Compila il server realtime (serve per il container):
   - `.\gradlew.bat -p server installDist`
3. Avvia realtime + RTMP/HLS:
   - `docker compose -f infra/docker-compose.yml --env-file infra/.env up --build`

Se non vuoi creare `infra/.env`, puoi avviare anche così (usa `host.docker.internal` come default):
- `docker compose -f infra/docker-compose.yml up --build`

## Impostazione app
- Profilo → Server URL: `ws://<IP_DEL_PC>:8080/ws`

## Come funziona la one-tap live
- L'app chiede al server `GET /stream-config?userId=...` e ottiene:
  - `rtmp://<host>:1935/live/<userId>`
  - `http://<host>:8088/live/<userId>.m3u8`
