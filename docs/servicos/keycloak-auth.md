# keycloak-auth (Keycloak) — Provedor de Identidade

## Objetivo
- Fornecer um IdP (Identity Provider) para autenticação e autorização em ambiente de desenvolvimento/teste.
- Centralizar identidades (usuários), grupos, roles e clientes (aplicações) via padrões como OpenID Connect (OIDC).

Este container existe para simular o papel de “Auth Server” dentro do ecossistema, permitindo testes locais de fluxos de login, emissão/validação de tokens e integração com sistemas clientes.

## O que este serviço entrega
- Console administrativo do Keycloak (gestão de realms, usuários e clients).
- Emissão de tokens (OIDC) para aplicações.
- Endpoints de health (liveness/readiness) habilitados para o Compose gerenciar dependências.

## Como acessamos (no host)
- Console/Admin: `http://localhost:8080`
  - Mapeamento atual: `127.0.0.1:8080 -> container:8080`

## Credenciais padrão (Sandbox)
- Usuário admin: `admin`
- Senha admin: `admin_password`

Essas credenciais são propositalmente fracas por se tratar de Sandbox local. Para uso em equipe, altere antes de compartilhar o arquivo.

Referência de configuração no compose: [docker-compose.yml](file:///c:/Users/yuri.menezes/Desktop/Projetos/Prone-Keycloak/docker-compose.yml#L13-L43)

## Persistência de dados
- Volume nomeado: `keycloak_test_data`
- Montagem no container: `/opt/keycloak/data`

O volume mantém dados entre `docker compose down` e `docker compose up`, incluindo base de dados e artefatos internos do Keycloak em modo dev.

## Healthcheck (como funciona)
O Keycloak não inclui `curl`/`wget` por padrão. Por isso o healthcheck utiliza o Java (source-file launcher) para chamar o endpoint de saúde no management port.

- Endpoint verificado: `http://127.0.0.1:9000/health/live`
- Parâmetros: `interval=10s`, `timeout=5s`, `retries=3`, `start_period=30s`

## Como vamos usar no dia a dia
### Subir o serviço
O serviço sobe automaticamente com `docker compose up -d`.

### Acompanhar logs
```bash
docker logs -f keycloak-auth
```

### Reiniciar somente o Keycloak
```bash
docker compose restart keycloak-auth
```

### Acessar um terminal dentro do container
```bash
docker exec -it keycloak-auth bash
```

## Integração (visão prática)
Neste Sandbox, o Keycloak fica disponível como IdP para futuras integrações com:
- `plone-web` (Volto) como cliente OIDC no front-end.
- `plone-api` (Plone) como recurso protegido por token (quando configurado).

Em termos operacionais, o fluxo típico é:
1) Criar um Realm (ou usar `master` em Sandbox).
2) Criar um Client (ex.: `plone-web`) e configurar redirect URIs.
3) Ajustar o front/back para usar OIDC (dependendo da estratégia escolhida: frontend-only, backend token exchange, etc.).

## Observações importantes
- O Keycloak está em `start-dev`. Isso é intencional e não deve ser replicado em produção.
- O acesso ao console é restrito ao host (`127.0.0.1`) para minimizar exposição na rede.
