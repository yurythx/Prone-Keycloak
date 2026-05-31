# plone-web (Plone Frontend / Volto) — Interface Web

## Objetivo
- Disponibilizar a experiência de UI do Plone (Volto) como front-end React/Node.
- Consumir o back-end (`plone-api`) pela rede Docker e expor a UI no host para acesso via navegador.

Referência de configuração no compose: [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml#L81-L110)

## O que este serviço entrega
- Aplicação web na porta 3000 (HTTP).
- Roteamento/configuração para consumir a API do Plone em ambiente containerizado.
- “Gating” de inicialização via `depends_on` com `condition: service_healthy` (somente inicia após `plone-api` ficar saudável).

## Como acessamos (no host)
- UI: `http://localhost:3000`
  - Mapeamento atual: `3000 -> container:3000`

## Variáveis de ambiente (como usar)
O Volto precisa de duas “visões” da API:

### URL pública (navegador)
- `RAZZLE_API_PATH=http://localhost:8081/Plone`

Essa URL é usada pelo código executando no navegador do usuário. Por isso precisa apontar para uma URL que exista no host.

### URL interna (rede Docker)
- `RAZZLE_INTERNAL_API_PATH=http://plone-api:8080/Plone`
- `RAZZLE_DEV_PROXY_API_PATH=http://plone-api:8080/Plone`
- `PLONE_API_PATH=http://plone-api:8080/Plone`

Essas URLs são usadas dentro do ambiente Docker, permitindo comunicação container → container pelo nome do serviço.

## Healthcheck (como funciona)
- Verifica se a UI está respondendo na porta 3000: `GET http://127.0.0.1:3000/`
- Parâmetros: `interval=10s`, `timeout=5s`, `retries=3`, `start_period=30s`

## Como vamos usar no dia a dia
### Subir o serviço
O serviço sobe automaticamente com `docker compose up -d` (desde que o `plone-api` esteja saudável).

### Acompanhar logs
```bash
docker logs -f plone-web
```

### Reiniciar somente o front-end
```bash
docker compose restart plone-web
```

### Teste rápido no host
```bash
curl.exe -i http://127.0.0.1:3000/
```

## Observações importantes
- A imagem usada é `plone/plone-frontend:19` (tag existente e estável). Se desejar fixar versão patch/minor específica, ajuste a tag.
- Em caso de “tela branca” no navegador, valide primeiro:
  - `plone-api` saudável (`docker compose ps`)
  - API respondendo no host (`http://localhost:8081/ok`)
