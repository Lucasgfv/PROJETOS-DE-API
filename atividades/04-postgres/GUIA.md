# Missão 4: PostgreSQL no Docker (SQL puro com `pg`)

> **Como usar:** os exemplos usam uma **biblioteca** (livros), e a missão é com **tarefas**. Esta missão **evolui a Missão 3**: copie o seu código para esta pasta.
>
> **Por que SQL puro e não um ORM (Prisma/Drizzle)?** Pelo mesmo motivo do `node:http` antes do Express: escrevendo o SQL você entende o que um ORM faz por baixo. O ORM pode entrar depois, e aí você vai saber avaliar se ele vale a pena.

---

## 0. A missão

Trocar o array em memória por um **banco PostgreSQL** rodando no Docker, **sem mudar nenhuma rota**. Para o cliente da API, nada muda.

**Requisitos:**
1. `docker-compose.yml` subindo um Postgres com **volume** (os dados sobrevivem a um `docker compose down`).
2. Credenciais no `.env` (fora do git) e um `.env.example` (no git, com valores falsos).
3. Um script `db/init.sql` que cria a tabela `tasks`:
   - `id`: gerado pelo banco
   - `title`: texto, obrigatório
   - `done`: booleano, padrão `false`
   - `created_at`: data/hora, preenchida automaticamente
4. **Só a camada de service muda**: as funções passam a usar `pool.query(...)`.
5. **Toda query com valor vindo do usuário usa parâmetros** (`$1`, `$2`...), nunca concatenação de string.
6. A API devolve `createdAt` (camelCase), mesmo o banco usando `created_at`.
7. `GET /health` passa a checar também se o banco responde (200 se sim, 503 se não).

### Setup
```bash
pnpm add pg
pnpm add -D @types/pg
```

---

## 1. Exemplo A: Postgres no Docker Compose

```yaml
# docker-compose.yml (exemplo: banco da biblioteca)
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_USER: ${DB_USER}         # lido do arquivo .env
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: library
    ports:
      - "5432:5432"                     # porta_do_seu_pc:porta_do_container
    volumes:
      - library-data:/var/lib/postgresql/data

volumes:
  library-data:
```

```bash
docker compose up -d      # sobe em segundo plano
docker compose ps         # está rodando?
docker compose logs db    # o que o Postgres disse ao iniciar?
docker compose exec db psql -U <seu_usuario> -d library   # abre o terminal SQL dentro do container
```

🤔 **Pense:**
- O que acontece com os dados se você remover o bloco `volumes` e rodar `docker compose down` + `up`? Teste!
- Como fazer o Postgres **rodar o seu `init.sql` automaticamente** na primeira vez que o container sobe? Procure por `docker-entrypoint-initdb.d` em 📖 [Docker Hub: postgres](https://hub.docker.com/_/postgres) (seção *Initialization scripts*).
  - ⚠️ Pegadinha: esse script só roda se o volume estiver **vazio**. Como você "zera" o banco para ele rodar de novo?
- Se você já tiver um Postgres instalado no Windows usando a porta 5432, o que acontece? Como resolver mudando só um número?

📖 [Docker: Compose quickstart](https://docs.docker.com/compose/gettingstarted/) e [Docker: Variable interpolation](https://docs.docker.com/compose/how-tos/environment-variables/variable-interpolation/)

---

## 2. Exemplo B: criando a tabela (SQL)

```sql
-- exemplo: livros
CREATE TABLE IF NOT EXISTS books (
  id         INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  title      TEXT NOT NULL,
  pages      INTEGER CHECK (pages > 0),
  added_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

🤔 **Pense:**
- O que `NOT NULL`, `DEFAULT` e `CHECK` garantem que o Zod **já** garante? Faz sentido validar nos dois lugares? (Dica: quem mais pode escrever no banco além da sua API?)
- `TIMESTAMP` vs `TIMESTAMPTZ`: qual a diferença? Por que fuso horário importa num sistema no Brasil? 📖 [PostgreSQL: Date/Time Types](https://www.postgresql.org/docs/current/datatype-datetime.html)
- Por que `GENERATED ALWAYS AS IDENTITY` e não `SERIAL`? Pesquise a diferença (as duas funcionam).

📖 [PostgreSQL Tutorial: Creating a New Table](https://www.postgresql.org/docs/current/tutorial-table.html)

---

## 3. Exemplo C: variáveis de ambiente (sem instalar nada)

O Node 24 já lê `.env` sozinho:

```ts
process.loadEnvFile(); // lê o .env da pasta onde você rodou o comando

const port = process.env.PORT;
console.log(port); // string | undefined (o TS sabe que pode não existir!)
```

```
# .env.example  (vai pro git: mostra QUAIS variáveis existem, com valores falsos)
DB_USER=troque_aqui
DB_PASSWORD=troque_aqui
DATABASE_URL=postgres://troque_aqui:troque_aqui@localhost:5432/nome_do_banco
```

🤔 **Pense:**
- Se `DATABASE_URL` não existir, a API deve subir mesmo assim e quebrar na primeira requisição, ou deve se recusar a iniciar? Qual é mais fácil de depurar? (Dica: você já sabe validar dados com Zod... `process.env` também é um dado.)
- Confira se o seu `.gitignore` da raiz já ignora o `.env` (ele ignora: vale entender **qual** linha faz isso).

📖 [Node.js: process.loadEnvFile](https://nodejs.org/api/process.html#processloadenvfilepath)

---

## 4. Exemplo D: conectando e consultando com `pg`

```ts
import pg from "pg";

// Pool = um conjunto de conexões reaproveitadas (abrir conexão é caro).
const pool = new pg.Pool({
  connectionString: process.env.DATABASE_URL,
});

type BookRow = { id: number; title: string; pages: number | null; added_at: Date };

async function listBooks() {
  const result = await pool.query<BookRow>("SELECT * FROM books ORDER BY id");
  return result.rows; // BookRow[]
}

async function findBook(id: number) {
  const result = await pool.query<BookRow>(
    "SELECT * FROM books WHERE id = $1", // $1 = primeiro valor do array abaixo
    [id],
  );
  return result.rows[0]; // BookRow | undefined
}

console.log(await listBooks());
console.log(await findBook(1));
await pool.end(); // fecha as conexões (num script solto; num servidor você não fecha)
```

🤔 **Pense:**
- Para o `INSERT`, como pegar a linha criada (com `id` e data) **sem fazer um segundo SELECT**? Pesquise `RETURNING`. 📖 [PostgreSQL: Returning Data](https://www.postgresql.org/docs/current/dml-returning.html)
- No `UPDATE` e no `DELETE`, como saber se alguma linha foi afetada (para decidir o 404)? Procure `rowCount` em 📖 [node-postgres: Queries](https://node-postgres.com/features/queries)
- O `PATCH` pode mandar só `title`, só `done` ou os dois. Como montar um `UPDATE` que mexe só no que veio? Pesquise `COALESCE` como uma das formas de fazer isso.
- Onde converter `created_at` → `createdAt`: na query SQL (`AS`) ou no código TS? Escolha e justifique.

📖 [node-postgres: Pooling](https://node-postgres.com/features/pooling)

---

## 5. Exemplo E: por que `$1` e nunca concatenação (SQL Injection)

Este é o ponto onde o seu estudo de cyber encontra o código.

```ts
// ❌ NUNCA faça isso
const search = "Duna'; DROP TABLE books; --";
const sql = `SELECT * FROM books WHERE title = '${search}'`;
console.log(sql);
// Rode e leia o SQL gerado. O que o banco executaria?

// ✅ Assim o valor vai SEPARADO do comando, e o banco nunca o interpreta como SQL
// pool.query("SELECT * FROM books WHERE title = $1", [search]);
```

🤔 **Pense:** com parâmetros, o que acontece com aquele texto malicioso? Ele é executado, dá erro ou vira só uma busca por um título esquisito? Teste no seu banco!

📖 [OWASP: SQL Injection](https://owasp.org/www-community/attacks/SQL_Injection) e [OWASP Cheat Sheet: Query Parameterization](https://cheatsheetseries.owasp.org/cheatsheets/Query_Parameterization_Cheat_Sheet.html)

---

## 6. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `ECONNREFUSED 127.0.0.1:5432` | Container não está rodando, ou a porta está errada |
| `password authentication failed` | Senha do `.env` diferente da usada quando o volume foi criado (a senha fica gravada no volume!) |
| `relation "tasks" does not exist` | O `init.sql` não rodou (volume já existia?) |
| `DATABASE_URL` é `undefined` | `.env` não foi lido: rodou o comando de outra pasta? |
| A API "trava" sem responder | Faltou `await` em alguma query |
| `created_at` chega como string no JSON | Normal: `Date` vira texto ISO no `JSON.stringify` |

---

## 7. Perguntas-guia (sem resposta)

1. Por que um **Pool** e não uma conexão nova a cada requisição?
2. O controller precisou mudar? Se sim, o que vazou da camada de service?
3. As funções do service agora são `async`. O que muda para quem as chama? E se uma query falhar, o erro chega ao seu errorHandler da Missão 3?
4. O `/health` com banco fora do ar: como você testou?

## Checklist
- [ ] `docker compose up -d` sobe o banco e cria a tabela sozinho
- [ ] Dados continuam lá depois de `docker compose down` + `up`
- [ ] `.env` fora do git, `.env.example` no git
- [ ] Todas as rotas das missões anteriores funcionando igual
- [ ] Nenhuma query com concatenação de valor do usuário
- [ ] Resposta em camelCase (`createdAt`)
- [ ] `/health` → 503 com o banco parado (`docker compose stop db`)

## 🎤 Na revisão, prepare-se para explicar
- O que é SQL injection e como o seu código se protege.
- O que acontece, da requisição até o banco e de volta, num `POST /tasks`.
- Por que os dados sobrevivem ao `down` (e quando **não** sobreviveriam).

---

## 📋 Enunciado completo da missão

> **Contexto:** o servidor reiniciou durante uma atualização e **todas as tarefas sumiram**, porque estavam na memória. Além disso, um colega perguntou se a API está protegida contra **SQL injection**, já que agora vai conversar com um banco.
>
> **Por que fazer assim:** um banco relacional guarda os dados com segurança e regras (tipos, obrigatoriedade). Escrever o SQL você mesmo, com queries parametrizadas, ensina o que acontece por baixo de qualquer ORM e como evitar uma das falhas mais exploradas da web.

**Sua tarefa:** trocar o array em memória por um **PostgreSQL rodando no Docker**, acessado com a biblioteca `pg` e **SQL puro**, sem mudar o comportamento de nenhuma rota da Missão 3.

### O que construir

| Peça | Requisito |
|---|---|
| `docker-compose.yml` | sobe o Postgres com **volume** (os dados sobrevivem a `docker compose down` + `up`) |
| `db/init.sql` | cria a tabela `tasks` (`id` gerado pelo banco, `title` obrigatório, `done` com padrão `false`, `created_at` automático) e roda sozinho na primeira subida |
| `.env` e `.env.example` | credenciais só no `.env` (fora do git); o `.env.example` (no git) lista as variáveis com valores falsos |
| Camada de service | passa a usar `pool.query(...)`; routes e controllers continuam iguais |

### Resposta de uma tarefa (agora com data)

```json
{ "id": 1, "title": "Subir o banco", "done": false, "createdAt": "2026-12-01T13:00:00.000Z" }
```
O banco usa `created_at`, mas a API responde em **camelCase** (`createdAt`).

### Problemas que a API deve resolver

| Situação | Resposta esperada |
|---|---|
| Todas as situações da Missão 3 | mesmo comportamento de antes |
| `UPDATE`/`DELETE` de um `id` que não existe | **404** (descoberto pelo resultado da query) |
| Banco fora do ar e chamada a `GET /health` | **503** `{ "status": "error", "database": "down" }` |
| Título com aspas ou SQL malicioso (ex.: `Duna'; DROP TABLE tasks; --`) | é salvo como **texto comum**, e nada é executado |

### Regras
- **Toda** query com valor vindo do usuário usa parâmetros (`$1`, `$2`...). Concatenação de valores no SQL é proibida.
- A API se recusa a iniciar se `DATABASE_URL` não estiver definida.

### Entrega
- `docker compose up -d` + iniciar a API e tudo funciona, sem passos manuais no banco.
- Teste de persistência: criar tarefas, rodar `docker compose down` e `up`, e as tarefas continuam lá.
- O checklist da seção 7 completo.
