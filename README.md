# NLW Agents

Projeto desenvolvido durante o evento Rocketseat NLW.

## Tecnologias Utilizadas
- Fastify (API web)
- Drizzle ORM (mapeamento objeto-relacional)
- PostgreSQL (banco de dados)
- Zod (validação de dados)
- @fastify/cors (CORS)
- Biome (linter/formatter)

## Padrões de Projeto
- Organização modular por domínio (db, http/routes, env)
- Validação de ambiente com Zod
- Schema único para modelos de banco

## Setup e Configuração
1. Clone o repositório:
   ```powershell
   git clone <repo-url>
   cd server
   ```
2. Instale as dependências:
   ```powershell
   npm install
   ```
3. Configure o banco de dados:
   - Edite o arquivo `.env` com sua `DATABASE_URL` (ex: `postgresql://docker:docker@localhost:5432/agents`)
   - Inicie o PostgreSQL:
     ```powershell
     docker-compose up -d
     ```
4. Execute as migrações:
   ```powershell
   npx drizzle-kit migrate
   ```
5. (Opcional) Popule o banco com seed:
   ```powershell
   npm run db:seed
   ```
6. Inicie o servidor:
   ```powershell
   npm run dev
   ```

## Endpoints Principais
- `GET /health` — Health check
- `GET /rooms` — Listagem de salas

---
Projeto NLW Agents — Rocketseat
