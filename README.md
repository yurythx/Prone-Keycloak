# Sandbox Local — Keycloak + Plone Backend + Volto

Ambiente local de desenvolvimento/testes (Sandbox) composto por três serviços em containers Docker:

- `keycloak-auth` (Keycloak): provedor de identidade (IdP) para autenticação/autorização.
- `plone-api` (Plone Backend): core do Plone 6 e API REST do CMS.
- `plone-web` (Plone Frontend / Volto): interface web consumindo a API do Plone.

O ambiente foi desenhado para:
- Subir rápido e ser reproduzível.
- Manter dados persistentes via volumes nomeados.
- Restringir exposição desnecessária usando bind em `127.0.0.1` onde faz sentido.
- Garantir ordem de start via healthchecks e dependências.

## Documentação
- Integração do stack: [docs/integracao.md](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docs/integracao.md)
- Microserviços:
  - Keycloak: [docs/servicos/keycloak-auth.md](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docs/servicos/keycloak-auth.md)
  - Plone API: [docs/servicos/plone-api.md](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docs/servicos/plone-api.md)
  - Volto: [docs/servicos/plone-web.md](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docs/servicos/plone-web.md)

## Pré-requisitos
- Docker Desktop (Windows) com Docker Engine e Docker Compose v2 habilitados
- Portas livres no host:
  - 3000 (Volto)
  - 8080 (Keycloak)
  - 8081 (Plone API)

## Deploy local (passo a passo)
### 1) Subir o stack
No diretório do projeto:

```bash
docker compose pull
docker compose up -d
```

### 2) Verificar status
```bash
docker compose ps
```

Esperado:
- `plone-api` e `plone-web` em `healthy`
- `keycloak-auth` pode levar um pouco mais para ficar `healthy` devido ao bootstrap

### 3) Acessar no navegador
- Volto (UI): `http://localhost:3000`
- Plone (host): `http://localhost:8081/Plone`
- Keycloak (admin): `http://localhost:8080`

### 4) Validar rapidamente via CLI (opcional)
```bash
curl.exe -s -o NUL -w "Keycloak=%{http_code}\n" http://127.0.0.1:8080/
curl.exe -s -o NUL -w "PloneAPI_ok=%{http_code}\n" http://127.0.0.1:8081/ok
curl.exe -s -o NUL -w "Volto=%{http_code}\n" http://127.0.0.1:3000/
```

## Funcionalidades do Sandbox
### Isolamento e rede
- Rede bridge dedicada: `sandbox-net`
- Comunicação interna via DNS do Docker (ex.: `http://plone-api:8080`)

### Persistência
- Volume `keycloak_test_data`: mantém dados do Keycloak
- Volume `plone_test_data`: mantém dados do Plone

### Robustez de inicialização
- `restart: unless-stopped` em todos os serviços
- Healthchecks configurados e dependência de start do `plone-web` condicionada ao `plone-api` saudável

### Segurança operacional (Sandbox)
- Portas sensíveis bindadas em `127.0.0.1`:
  - Keycloak: `127.0.0.1:8080`
  - Plone API: `127.0.0.1:8081`

## Operação (comandos úteis)
### Logs
```bash
docker compose logs -f
```

Logs de um serviço específico:
```bash
docker logs -f keycloak-auth
docker logs -f plone-api
docker logs -f plone-web
```

### Reiniciar serviços
```bash
docker compose restart keycloak-auth
docker compose restart plone-api
docker compose restart plone-web
```

### Parar e remover containers
Mantém volumes (dados):
```bash
docker compose down
```

Reset completo (apaga volumes e dados):
```bash
docker compose down -v
```

## Detalhes técnicos relevantes
### Por que o Volto usa duas URLs para a API?
- O navegador do usuário precisa acessar a API pelo host:
  - `RAZZLE_API_PATH=http://localhost:8081/Plone`
- O container do Volto precisa acessar o backend pela rede Docker:
  - `RAZZLE_INTERNAL_API_PATH=http://plone-api:8080/Plone`

Isso evita problemas de roteamento e garante que o mesmo stack funcione de forma consistente em Docker.

### Healthchecks
O Keycloak não vem com `curl/wget`, então o healthcheck usa Java para chamar o endpoint de saúde no management port (9000).

O Plone pode não expor um endpoint específico de aplicação em todas as variantes de imagem; por isso há fallback para `/ok`, que valida que o servidor está pronto para receber requisições HTTP.

## Troubleshooting
### Porta em uso no host
Sintomas: `bind: address already in use`.

Ações:
- Troque as portas no [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml) (ex.: `3001:3000`, `8082:8080`, `8083:8080`).
- Ou finalize o processo que está usando a porta.

### Container “unhealthy”
1) Veja logs do serviço:
```bash
docker logs --tail 200 plone-api
docker logs --tail 200 keycloak-auth
docker logs --tail 200 plone-web
```
2) Em caso de inconsistência de dados de teste, faça reset completo:
```bash
docker compose down -v
docker compose up -d
```

### UI não carrega ou fica em branco
- Confirme `plone-api` saudável: `docker compose ps`
- Confirme API acessível no host: `http://localhost:8081/ok`
- Veja logs do `plone-web`: `docker logs -f plone-web`

## Arquivo principal do stack
- Compose: [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml)
