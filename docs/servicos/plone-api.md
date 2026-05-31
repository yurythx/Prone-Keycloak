# plone-api (Plone Backend) — API e Core do CMS

## Objetivo
- Disponibilizar o back-end do Plone 6 (core do CMS) e a API REST para consumo por front-ends (Volto) e testes locais.
- Manter dados persistentes (conteúdo, blobs, configurações) via volume nomeado.

## O que este serviço entrega
- Instância do Plone rodando em `0.0.0.0:8080` dentro do container.
- Site inicial criado automaticamente (quando configurado) para acelerar o bootstrap do ambiente.
- Base para consumo via Volto e para testes de API.

Referência de configuração no compose: [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml#L48-L77)

## Configuração principal
- `SITE=Plone`
  - Cria o site inicial chamado `Plone` no primeiro start.

## Como acessamos
### Comunicação interna (container → container)
- URL: `http://plone-api:8080/Plone`

Isso é o que outros serviços na rede Docker usam para falar com o back-end.

### Acesso via host (para navegador e testes locais)
- URL base (host): `http://localhost:8081`
- Site: `http://localhost:8081/Plone`
  - Mapeamento atual: `127.0.0.1:8081 -> container:8080`

O bind em `127.0.0.1` restringe o acesso ao host local.

## Persistência de dados
- Volume nomeado: `plone_test_data`
- Montagem no container: `/data`

Esse volume mantém os dados de teste entre ciclos de `down/up` (sem `-v`).

## Healthcheck (como funciona)
O healthcheck tenta primeiro um endpoint “de aplicação”, e caso não esteja disponível, faz fallback para um endpoint simples que valida que o servidor HTTP do Plone está respondendo.

Ordem:
1) `GET /Plone/@@healthcheck` (quando disponível)
2) Fallback: `GET /ok` e valida resposta contendo `OK`

Parâmetros: `interval=10s`, `timeout=5s`, `retries=3`, `start_period=30s`.

## Como vamos usar no dia a dia
### Subir o serviço
O serviço sobe automaticamente com `docker compose up -d`.

### Acompanhar logs
```bash
docker logs -f plone-api
```

### Reiniciar somente o Plone back-end
```bash
docker compose restart plone-api
```

### Testes rápidos de saúde no host
```bash
curl.exe -i http://127.0.0.1:8081/ok
```

## Integração com o front-end (Volto)
O `plone-web` utiliza:
- `RAZZLE_API_PATH` (URL pública acessível pelo navegador): `http://localhost:8081/Plone`
- `RAZZLE_INTERNAL_API_PATH` (URL interna para chamadas server-side/middleware): `http://plone-api:8080/Plone`

Essa separação evita problemas de roteamento típicos em Docker (onde “localhost” dentro do container não é o host).

## Observações importantes
- Este container é para Sandbox. Ajustes de produção normalmente incluem DB externa (ex.: PostgreSQL/RelStorage), políticas de backup, TLS e hardening.
