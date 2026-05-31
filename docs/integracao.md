# Integração do Sandbox (Keycloak + Plone Backend + Volto)

## Visão geral
Este Sandbox local é composto por três serviços isolados em containers e integrados por uma rede bridge dedicada (`sandbox-net`):

- `keycloak-auth`: provedor de identidade (IdP) para autenticação/autorização.
- `plone-api`: core do Plone e API REST (CMS).
- `plone-web`: interface web (Volto) consumindo a API do Plone.

Referência: [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml)

## Rede e descoberta de serviços
- Todos os containers entram na rede `sandbox-net`.
- Dentro dessa rede, os serviços resolvem DNS pelo nome do serviço:
  - `http://plone-api:8080`
  - `http://keycloak-auth:8080` (HTTP principal)
  - `http://keycloak-auth:9000` (management/health, interno)

Isso garante comunicação container → container sem depender de IPs dinâmicos.

## Portas (exposição para o host)
| Serviço | Porta no host | Porta no container | Acesso | Motivo |
|---|---:|---:|---|---|
| keycloak-auth | 8080 | 8080 | `127.0.0.1` | Console admin local sem exposição externa |
| plone-api | 8081 | 8080 | `127.0.0.1` | Acesso pelo navegador/testes locais (RAZZLE_API_PATH) |
| plone-web | 3000 | 3000 | `0.0.0.0` | UI acessível pelo navegador |

Observação: o management port do Keycloak (9000) não é publicado no host; ele existe para health/observabilidade interna.

## Persistência de dados
O Compose define volumes nomeados para preservar dados entre restarts:
- `keycloak_test_data` → `/opt/keycloak/data`
- `plone_test_data` → `/data`

O ambiente é resetado apenas quando executado:
```bash
docker compose down -v
```

## Orquestração e ordem de subida
### depends_on (saúde)
O `plone-web` depende do `plone-api` com condição `service_healthy`:
- A UI só sobe após o back-end estar operacional.

### Restart policy
Todos os serviços usam `restart: unless-stopped`:
- Se o Docker/host reiniciar, os containers voltam automaticamente.
- Se você der `docker compose stop`, eles não sobem sozinhos até novo `up`.

## Healthchecks (critério de prontidão)
### Keycloak
- `KC_HEALTH_ENABLED=true` habilita endpoints.
- O healthcheck chama o endpoint no management port (`9000`) usando Java dentro do container (a imagem não traz curl/wget por padrão).

### Plone API
- Verifica saúde por HTTP; tenta primeiro um endpoint de aplicação e faz fallback para `/ok`.
- O fallback existe para evitar falso-negativo quando um endpoint opcional não estiver habilitado.

### Volto
- Valida que a porta 3000 está respondendo.

## Fluxos de comunicação
### Fluxo principal (UI → API)
1) Browser acessa `http://localhost:3000` (Volto).
2) O Volto, no navegador, monta chamadas para a API usando:
   - `RAZZLE_API_PATH=http://localhost:8081/Plone`
3) O Volto, em rotinas server-side/middleware, utiliza o endereço interno:
   - `RAZZLE_INTERNAL_API_PATH=http://plone-api:8080/Plone`

Isso elimina o erro clássico “container tentando acessar `localhost` do host”.

### Fluxo de autenticação (Keycloak)
O Keycloak já está disponível no ambiente, mas a integração funcional (OIDC) com `plone-web`/`plone-api` depende de configuração de cliente/realm.

Padrão sugerido:
- `plone-web` como cliente OIDC (redirect URIs e CORS alinhados).
- `plone-api` como recurso protegido (quando aplicável), com validação de token.

## Ajustes comuns
- Exposição externa: remova `127.0.0.1:` do mapeamento de portas (não recomendado para Sandbox compartilhado em rede).
- Alterar portas: ajuste `8080/8081/3000` se houver conflito no host.
- Reset total: `docker compose down -v` (apaga volumes e dados).
