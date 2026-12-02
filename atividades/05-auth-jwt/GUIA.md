# Missão 5: autenticação com JWT e senhas com bcrypt

> **Como usar:** os exemplos usam outro contexto (clientes, pedidos), e a missão é com **usuários e tarefas**. Esta missão **evolui a Missão 4**: copie o seu código para esta pasta.
>
> Esta é a missão com mais ligação ao seu estudo de **cybersecurity**. Pense como defensor **e** como atacante.

---

## 0. A missão

Cada usuário tem a sua própria lista de tarefas, e ninguém vê ou mexe nas tarefas dos outros.

| Rota | Deve fazer | Status |
|---|---|---|
| `POST /auth/register` | criar usuário (`email`, `password`) | 201 / 400 / 409 |
| `POST /auth/login` | conferir a senha e devolver um token JWT | 200 / 401 |
| `GET /auth/me` | dados do usuário logado (exige token) | 200 / 401 |
| todas as `/tasks` | passam a **exigir token** | 401 sem token |

**Regras:**
1. **Banco:** tabela `users` (`id`, `email` único, `password_hash`, `created_at`) e uma coluna `user_id` em `tasks` (chave estrangeira).
2. **Senha nunca é salva em texto puro**, só o hash bcrypt. Mínimo de 8 caracteres (Zod).
3. **O hash nunca sai na resposta**, em nenhuma rota.
4. **Login com erro sempre dá a mesma mensagem**, seja o email inexistente ou a senha errada.
5. **Token:** JWT assinado com um segredo do `.env` (`JWT_SECRET`), com expiração.
6. **Middleware de autenticação:** lê `Authorization: Bearer <token>`, valida e disponibiliza o id do usuário para as rotas.
7. **Isolamento:** `GET /tasks/5` de uma tarefa **de outro usuário** não pode mostrar a tarefa. Status 403 ou 404? Escolha e justifique.

### Setup
```bash
pnpm add jsonwebtoken bcryptjs
pnpm add -D @types/jsonwebtoken
```
> Por que `bcryptjs` e não `bcrypt`? O `bcrypt` precisa compilar código C++ na instalação, o que costuma dar problema no Windows. O `bcryptjs` é JavaScript puro, com o mesmo algoritmo. É mais lento, mas não faz diferença para estudo.

---

## 1. Conceito: autenticação × autorização

| | Pergunta | Erro típico |
|---|---|---|
| **Autenticação** | *Quem é você?* | **401** Unauthorized (sem token, token inválido ou expirado) |
| **Autorização** | *Você pode fazer isso?* | **403** Forbidden (logado, mas sem permissão) |

📖 [MDN: 401](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status/401) e [MDN: 403](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status/403)

---

## 2. Exemplo A: hash de senha com bcrypt

```ts
import bcrypt from "bcryptjs";

const pin = "minhaSenha123";

const hash = await bcrypt.hash(pin, 10); // 10 = "custo" (quanto mais alto, mais lento)
console.log(hash); // $2b$10$... (rode duas vezes: o hash muda!)

console.log(await bcrypt.compare("minhaSenha123", hash)); // true
console.log(await bcrypt.compare("outraSenha", hash));    // false
```

🤔 **Pense:**
- Se o hash muda a cada execução, como o `compare` consegue conferir? (Pesquise **salt** e olhe as partes da string `$2b$10$...`.)
- Por que um hash **lento** é uma vantagem aqui? Pense num atacante que roubou o banco e tenta 1 bilhão de senhas.
- Por que não usar SHA-256, que também é hash? 📖 [OWASP: Password Storage Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

---

## 3. Exemplo B: criando e validando um JWT

```ts
import jwt from "jsonwebtoken";

const secret = "segredo-so-para-este-exemplo"; // na missão: vem do .env

const token = jwt.sign({ sub: "42", role: "customer" }, secret, { expiresIn: "15m" });
console.log(token); // três partes separadas por "."

try {
  const payload = jwt.verify(token, secret);
  console.log(payload); // { sub, role, iat, exp }
} catch (error) {
  console.log("Token inválido ou expirado");
}
```

🧪 **Experimente:**
- Cole o token em [jwt.io](https://jwt.io) (só tokens de teste!). Você consegue ler o payload **sem** o segredo? O que isso diz sobre o que você pode colocar no token?
- Troque **uma letra** no meio do token e rode o `verify`. O que acontece?
- Crie com `expiresIn: "2s"`, espere 3 segundos e verifique.

🤔 **Pense:**
- JWT é **criptografado** ou só **assinado**? Qual a diferença?
- O que é a claim `sub`? Por que ela é uma string? 📖 [jwt.io: Introduction](https://jwt.io/introduction)
- O `jwt.verify` retorna `string | JwtPayload`. Como você garante, com TypeScript (ou com Zod 😉), que o payload tem o formato que você espera?

📖 [jsonwebtoken no npm](https://www.npmjs.com/package/jsonwebtoken) (seções `jwt.sign` e `jwt.verify`)

---

## 4. Exemplo C: lendo o header `Authorization`

```ts
// Formato que o cliente envia:  Authorization: Bearer eyJhbGciOi...
const header: string | undefined = "Bearer abc.def.ghi";

const [scheme, value] = header?.split(" ") ?? [];
console.log(scheme, value); // "Bearer" "abc.def.ghi"
```

🤔 **Pense:** e se o header vier vazio, só com `"Bearer"`, com `"bearer"` minúsculo ou com o token sem o `Bearer`? O que cada caso deve gerar?

No Thunder Client/Insomnia, procure a aba **Auth → Bearer** para mandar o token sem digitar o header na mão.

---

## 5. Exemplo D: passando dados do middleware para a rota

O middleware de auth descobre **quem** é o usuário. Como a rota fica sabendo? Um jeito comum é **estender o tipo do `Request`** (*declaration merging*):

```ts
// src/types/express.d.ts (exemplo: um id de rastreio por requisição)
declare global {
  namespace Express {
    interface Request {
      traceId?: string;
    }
  }
}

export {}; // transforma o arquivo em módulo (necessário para o declare global)
```

```ts
import express, { type Request, type Response, type NextFunction } from "express";
import { randomUUID } from "node:crypto";

const app = express();

function addTraceId(req: Request, res: Response, next: NextFunction) {
  req.traceId = randomUUID(); // o TS aceita por causa do arquivo acima
  next();
}

app.use(addTraceId);

app.get("/trace", (req, res) => {
  res.json({ traceId: req.traceId });
});

app.listen(3000);
```

🤔 **Pense:**
- Na rota protegida, o `req.userId` vai ser `number | undefined` por causa do `?`. Como lidar com isso sem usar `!` em todo lugar?
- Alternativa: pesquise `res.locals`. Quais as vantagens e desvantagens em relação a estender o `Request`?
- Como aplicar o middleware de auth em **todas** as rotas de `/tasks` de uma vez, sem repetir em cada rota?

📖 [TypeScript: Declaration Merging](https://www.typescriptlang.org/docs/handbook/declaration-merging.html) e [Express: res.locals](https://expressjs.com/en/api.html#res.locals)

---

## 6. Exemplo E: relacionando tabelas (SQL)

```sql
CREATE TABLE customers (
  id    INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  email TEXT NOT NULL UNIQUE
);

CREATE TABLE orders (
  id          INTEGER GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id INTEGER NOT NULL REFERENCES customers(id) ON DELETE CASCADE,
  total       NUMERIC(10, 2) NOT NULL
);

-- Pedidos de UM cliente:
SELECT * FROM orders WHERE customer_id = $1;
```

🤔 **Pense:**
- Para buscar **uma** tarefa, basta `WHERE id = $1`? O que falta para garantir que ela é do usuário logado?
- Se dois usuários se cadastrarem com o mesmo email, o que o banco faz por causa do `UNIQUE`? Como transformar esse erro do Postgres num **409** bonito? (Dê `console.log` no erro e procure a propriedade `code`. 📖 [PostgreSQL: Error Codes](https://www.postgresql.org/docs/current/errcodes-appendix.html))
- `ANA@email.com` e `ana@email.com` são o mesmo usuário? Onde você resolve isso?
- ⚠️ Lembre: o `init.sql` só roda com volume vazio. Como aplicar a tabela nova no banco que já existe?

---

## 7. Segurança: pense como atacante

| Ataque | Pergunta para você |
|---|---|
| **Enumeração de usuários** | Se o login responder "email não existe" vs "senha errada", o que o atacante aprende? |
| **IDOR** (OWASP A01: Broken Access Control) | O usuário 1 consegue ler, alterar ou apagar a tarefa do usuário 2 trocando o número na URL? |
| **Segredo fraco** | O que um atacante faz se descobrir o `JWT_SECRET`? 📖 Gere um forte: `node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"` |
| **Vazamento de hash** | Alguma resposta (cadastro, `/me`, erro) devolve o `password_hash`? |
| **Força bruta** | O que impede alguém de tentar 10 mil senhas no login? (Não precisa implementar; pesquise *rate limiting* e saiba explicar.) |

📖 [OWASP Top 10: A01 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/) e [OWASP: Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)

---

## 8. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `secretOrPrivateKey must have a value` | `JWT_SECRET` não foi lido do `.env` |
| Todo token dá inválido | Assinou com um segredo e verificou com outro |
| `req.userId` dá erro de tipo | O arquivo `.d.ts` não está incluído no projeto, ou falta o `export {}` |
| Usuário vê tarefas de outro | Faltou `AND user_id = $2` em alguma query |
| `jwt expired` | Normal! O cliente precisa fazer login de novo |
| Senha certa dá falso no `compare` | Gravou a senha (e não o hash) no banco, ou trocou a ordem dos argumentos |

---

## 9. Perguntas-guia (sem resposta)

1. Onde fica a lógica de "criar hash" e "conferir senha": controller ou service?
2. O que vai dentro do payload do token? O que **nunca** deve ir?
3. Se o usuário for deletado, o token dele ainda funciona até expirar? Isso é um problema?
4. Por que o `user_id` da tarefa vem do token e **não** do body da requisição?

## Checklist
- [ ] Cadastro com hash, email único (409) e senha mínima (400)
- [ ] Login com mensagem genérica (401) e token com expiração
- [ ] `GET /auth/me` funcionando
- [ ] Todas as `/tasks` exigem token (401 sem ele)
- [ ] Usuário A não lê, altera nem apaga tarefas do usuário B (teste com dois usuários!)
- [ ] `password_hash` nunca aparece em nenhuma resposta
- [ ] `JWT_SECRET` forte no `.env` e listado no `.env.example`

## 🎤 Na revisão, prepare-se para explicar
- A diferença entre autenticação e autorização, com exemplos do seu código.
- O que um atacante consegue (e não consegue) fazer com um JWT roubado.
- Como você testou que um usuário não acessa as tarefas do outro.

---

## 📋 Enunciado completo da missão

> **Contexto:** o app vai ser liberado para várias pessoas, mas hoje **todo mundo vê e altera as tarefas de todo mundo**, e não existe login. Antes do lançamento, cada pessoa precisa ter uma conta, e as tarefas precisam ser **privadas**.
>
> **Por que fazer assim:** senha nunca é guardada em texto (bcrypt), e o JWT permite saber quem está fazendo a requisição sem guardar sessão no servidor. Separar **autenticação** (quem é você) de **autorização** (o que você pode acessar) evita a falha mais comum em APIs: um usuário acessar dados de outro só trocando um número na URL (IDOR).

**Sua tarefa:** adicionar **cadastro, login e autenticação por JWT** à API da Missão 4, e fazer cada usuário enxergar e alterar **somente as próprias tarefas**.

### Rotas novas

| Método e rota | Corpo enviado | Resposta de sucesso |
|---|---|---|
| `POST /auth/register` | `{ "email": "ana@email.com", "password": "senhaForte123" }` | **201** `{ "id": 1, "email": "ana@email.com" }` |
| `POST /auth/login` | `{ "email": "ana@email.com", "password": "senhaForte123" }` | **200** `{ "token": "eyJhbGciOi..." }` |
| `GET /auth/me` | (nenhum; header `Authorization: Bearer <token>`) | **200** `{ "id": 1, "email": "ana@email.com" }` |
| todas as `/tasks` | iguais às da Missão 4, **mais** o header `Authorization` | mesmas respostas, mas só com as tarefas do usuário logado |

### Problemas que a API deve resolver

| Situação | Resposta esperada |
|---|---|
| Cadastro com email inválido ou senha com menos de 8 caracteres | **400** com `details` |
| Cadastro com email já usado (inclusive com letras maiúsculas diferentes) | **409** |
| Login com email inexistente **ou** senha errada | **401** com **a mesma mensagem** nos dois casos |
| Requisição sem token, com token inválido ou expirado | **401** |
| Usuário A acessa, altera ou apaga uma tarefa do usuário B | **403** ou **404**: você decide e justifica |

### Regras
- No banco: tabela `users` (`id`, `email` único, `password_hash`, `created_at`) e coluna `user_id` em `tasks`, como chave estrangeira.
- A senha é salva **só** como hash bcrypt, e o hash **nunca** aparece em nenhuma resposta.
- O token é assinado com `JWT_SECRET` (do `.env`) e expira (ex.: em 1 hora).
- O `user_id` de uma tarefa vem **do token**, nunca do corpo da requisição.

### Entrega
- Código e SQL atualizados na pasta da missão, e `JWT_SECRET` no `.env.example` (com valor falso).
- Teste com **dois usuários**: A cria tarefas, e B não consegue ver, alterar nem apagar nenhuma delas.
- O checklist da seção 9 completo.
