# Guess Game — Docker Compose

Estrutura Docker Compose para o jogo [`guess_game`](https://github.com/fams/guess_game), com três serviços: backend Flask, banco PostgreSQL e NGINX fazendo proxy reverso, balanceamento de carga e servindo o frontend React.

> O código da aplicação (`guess/`, `repository/`, `frontend/`, `run.py`, etc.) não foi alterado. O trabalho está nos arquivos de infraestrutura: `Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf` e `docker-compose.yml`.

---

## URL da aplicação

Após subir os containers, acesse **http://localhost:8088**.

A porta 8088 foi escolhida para evitar conflito com a porta 80 (reservada pelo Windows/`http.sys`) e a 8080 (frequentemente ocupada por outros serviços). Para mudar, edite o `ports` do serviço `nginx` no `docker-compose.yml`.

---

## Arquitetura

```
                      http://localhost:8088
                               |
                      ┌────────▼────────┐
                      │      NGINX      │   
                      │   (porta 80)    │   
                      └────────┬────────┘   
                               |
             round-robin (resolver DNS do Docker)
          ┌────────────────────┼────────────────────┐
          ▼                    ▼                    ▼
    ┌───────────┐        ┌───────────┐        ┌───────────┐
    │ backend-1 │        │ backend-2 │        │ backend-3 │   Flask (porta 5000)
    └─────┬─────┘        └─────┬─────┘        └─────┬─────┘
          └────────────────────┼────────────────────┘
                               ▼
                      ┌─────────────────┐
                      │   PostgreSQL    │   volume "pgdata" (persistente)
                      │   (porta 5432)  │
                      └─────────────────┘

   Rede interna "appnet" (bridge) — só o NGINX é exposto ao host.
```

| Serviço   | Imagem base        | Função                                                  | Exposto ao host |
|-----------|--------------------|---------------------------------------------------------|-----------------|
| `nginx`   | `nginx:alpine`     | Proxy reverso, balanceador e servidor do frontend React | Sim (8088)      |
| `backend` | `python:3.12-slim` | API Flask do jogo (3 réplicas)                          | Não             |
| `db`      | `postgres:16`      | Persistência dos jogos                                  | Não             |

---

## Como rodar

Na raiz do projeto:

```bash
docker compose up -d --build
```

Verificar o status:

```bash
docker compose ps
```

Acompanhar os logs:

```bash
docker compose logs -f          # todos os serviços
docker compose logs -f backend  # só o backend
```

Parar:

```bash
docker compose down       # para e remove containers (mantém os dados)
docker compose down -v    # idem, mas apaga o volume do banco
```

---

## Decisões de design

### Backend (Flask)

- Imagem `python:3.12-slim`.
- As dependências são instaladas antes de copiar o código, aproveitando o cache de camadas do Docker.
- As credenciais do banco (`FLASK_DB_TYPE`, `FLASK_DB_HOST`, etc.) são injetadas via variáveis de ambiente pelo docker-compose — o `Dockerfile` não precisa mudar entre ambientes.
- O backend não publica portas no host; o acesso passa exclusivamente pelo NGINX.

### Banco de dados (PostgreSQL)

- Imagem oficial `postgres:16`.
- Os dados ficam no volume nomeado `pgdata`, então um `docker compose down` seguido de `up` mantém os jogos criados.
- A tabela é criada pela própria aplicação na primeira conexão (`CREATE TABLE IF NOT EXISTS`), sem script de inicialização.
- O `healthcheck` com `pg_isready` garante que o backend só sobe depois que o banco estiver aceitando conexões.

### NGINX (proxy reverso + balanceamento + frontend)

Um único container cumpre os três papéis:

1. Serve o build estático do React em `/`, com `try_files` para roteamento de SPA.
2. Faz proxy reverso para a API em `/api/`, removendo o prefixo antes de repassar (`/api/create` → `/create`).
3. Distribui as requisições entre as réplicas do backend.

O frontend é construído em multi-stage build: o primeiro estágio (`node:18-alpine`) gera os arquivos estáticos; o segundo (`nginx:alpine`) só copia esses arquivos. A imagem final não carrega Node.

O React aponta o backend para `REACT_APP_BACKEND_URL=/api` em build-time, então as chamadas saem na mesma origem do frontend e não há problema de CORS.

#### Balanceamento de carga

Em vez de listar réplicas fixas no `upstream`, o NGINX usa o resolver DNS interno do Docker (`127.0.0.11`) com uma variável no `proxy_pass`:

```nginx
location /api/ {
    resolver 127.0.0.11 valid=10s;
    set $backend http://backend:5000;
    rewrite ^/api/(.*)$ /$1 break;
    proxy_pass $backend;
}
```

Usar uma variável força o NGINX a reconsultar o DNS a cada 10 segundos, distribuindo a carga entre as instâncias e se adaptando quando réplicas são adicionadas ou removidas — sem precisar alterar a configuração.

### Rede e isolamento

Todos os serviços ficam na rede bridge `appnet` e se comunicam pelo nome do serviço (`db`, `backend`). Só o NGINX tem porta publicada no host.

---

## Resiliência

- Todos os serviços usam `restart: unless-stopped`, então se um container cair o Docker reinicia sozinho.
- O backend aguarda o banco estar saudável antes de subir (`depends_on: condition: service_healthy`).
- O volume `pgdata` garante que os dados persistem entre reinicializações.

---

## Atualização dos componentes

Para atualizar qualquer componente, basta trocar a versão da imagem no `docker-compose.yml` e recriar só aquele serviço:

| Componente | Campo                       | Exemplo                             |
|------------|-----------------------------|-------------------------------------|
| Banco      | `db.image`                  | `postgres:16` → `postgres:17`       |
| Backend    | `backend.image` + rebuild   | `guessgame-backend:1.0.0` → `1.1.0` |
| Frontend   | `nginx.image` + rebuild     | `guessgame-frontend:1.0.0` → `1.1.0` |

```bash
docker compose up -d --build backend   # recria só o backend
docker compose up -d db                # recria só o banco
```

Para escalar o número de backends:

```bash
docker compose up -d --scale backend=5
```

O NGINX passa a distribuir a carga entre as novas instâncias automaticamente.

---

## Estrutura do repositório

```
.
├── docker-compose.yml      # orquestração dos serviços
├── Dockerfile              # imagem do backend Flask
├── .dockerignore
├── requirements.txt
├── run.py, guess/, repository/, tests/
└── frontend/
    ├── Dockerfile          # multi-stage: Node 18 -> nginx
    ├── nginx.conf          # proxy reverso + balanceamento + SPA
    ├── .dockerignore
    └── src/, public/, package.json ...
```

---

## Validação rápida via curl

```bash
# Frontend
curl http://127.0.0.1:8088/

# Criar um jogo
curl -X POST http://127.0.0.1:8088/api/create \
     -H "Content-Type: application/json" \
     -d '{"password":"casa"}'

# Adivinhar (substitua <game_id> pelo id retornado acima)
curl -X POST http://127.0.0.1:8088/api/guess/<game_id> \
     -H "Content-Type: application/json" \
     -d '{"guess":"casa"}'
```
