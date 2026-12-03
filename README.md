# CRM SaaS

Projeto pessoal em andamento: backend de um CRM com Django REST Framework, PostgreSQL e autenticação JWT. A API atual expõe cadastro, login, renovação de token e perfil do usuário. Os módulos de produtos, clientes e vendas ainda não têm rotas públicas.

## Rodar localmente

Com Docker e Docker Compose:

```bash
cp .env.example .env
docker compose up -d --build
docker compose exec web python manage.py migrate
docker compose exec web python manage.py check
```

A aplicação fica em `http://localhost:8000` e o Django Admin em `http://localhost:8000/admin/`. Use os valores de `.env.example` apenas para desenvolvimento e não versione o arquivo `.env`. Para qualquer ambiente compartilhado, configure uma chave e uma senha próprias por variáveis de ambiente.

## Autenticação

- `POST /api/v1/auth/register/`: cadastro.
- `POST /api/v1/auth/login/`: emissão de tokens JWT.
- `POST /api/v1/auth/token/refresh/`: renovação do token de acesso.
- `GET /api/v1/auth/me/`: perfil do usuário autenticado. Envie o token no cabeçalho `Authorization: Bearer <token>`.
