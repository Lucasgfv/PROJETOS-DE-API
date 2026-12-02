# Missão 2: CRUD completo com Express (dados em memória)

> **Como usar:** igual à Missão 1. Os exemplos usam **livros**, e a sua missão é com **tarefas**. Rode os exemplos num rascunho, experimente e depois monte a sua solução.
>
> **Pré-requisito:** Missão 1 feita. Você vai sentir na pele quanto trabalho o Express economiza.

---

## 0. A missão

Refaça a API de tarefas com **Express**, agora com o CRUD completo:

| Rota | Deve fazer | Status |
|---|---|---|
| `GET /health` | `{ "status": "ok" }` | 200 |
| `GET /tasks` | listar tudo; com `?done=true` ou `?done=false`, filtrar | 200 |
| `GET /tasks/:id` | buscar uma tarefa | 200 / 404 |
| `POST /tasks` | criar (`title` obrigatório) | 201 / 400 |
| `PATCH /tasks/:id` | alterar `title` e/ou `done` | 200 / 400 / 404 |
| `DELETE /tasks/:id` | remover | 204 / 404 |
| qualquer outra | erro em JSON | 404 |

**Regras extras:**
- Código separado em camadas: `routes` → `controllers` → `services` (seção 6).
- Um **middleware de log feito por você**, que imprime método, URL, status e tempo de cada requisição.
- `:id` que não é número (ex.: `/tasks/abc`) também precisa de uma resposta coerente. Qual status? Você decide e justifica.

### Setup
Dentro de `atividades/02-express-crud/`:
```bash
pnpm init
pnpm add express
pnpm add -D @types/express
```
Lembre de colocar `"type": "module"` no `package.json` da pasta (mesmo aviso da Missão 1).

---

## 1. Exemplo A: o mesmo servidor, agora com Express

```ts
import express from "express";

const app = express();

app.get("/hello", (req, res) => {
  res.json({ message: "Olá" }); // já faz JSON.stringify + Content-Type por você
});

app.listen(3000, () => console.log("http://localhost:3000"));
```

🤔 Compare com o seu código da Missão 1. Quais linhas sumiram? O que o `res.json()` faz que você fazia na mão?

📖 [Express: Hello world](https://expressjs.com/en/starter/hello-world.html) e [Express: Basic routing](https://expressjs.com/en/starter/basic-routing.html)

---

## 2. Exemplo B: lendo o body (adeus, `req.on("data")`)

```ts
import express from "express";

const app = express();
app.use(express.json()); // middleware que lê o stream e faz JSON.parse

app.post("/books", (req, res) => {
  console.log(req.body); // já é um objeto
  res.status(201).json({ received: req.body });
});

app.listen(3000);
```

🧪 **Experimente:**
- Comente a linha `app.use(express.json())` e mande um POST. O que vira o `req.body`?
- Mande um JSON quebrado (`{"title":`). O que o Express responde sozinho? (Isso vai importar na Missão 3.)

---

## 3. Exemplo C: parâmetros de rota e query string

```ts
import express from "express";

const app = express();

type Book = { id: number; title: string; read: boolean };
const books: Book[] = [
  { id: 1, title: "Duna", read: true },
  { id: 2, title: "Neuromancer", read: false },
];

// GET /books/2 → req.params.id === "2"   (sempre STRING!)
app.get("/books/:id", (req, res) => {
  const id = Number(req.params.id);
  const book = books.find((b) => b.id === id); // Book | undefined

  if (!book) {
    res.status(404).json({ error: "Livro não encontrado" });
    return;
  }

  res.json(book);
});

// GET /books?author=gibson → req.query.author === "gibson"
app.get("/books", (req, res) => {
  console.log(req.query);
  res.json(books);
});

app.listen(3000);
```

🤔 **Pense:**
- `Number("abc")` dá o quê? E `Number("")`? E `Number("2.5")`? Teste no terminal com `node -e "console.log(Number('abc'))"`. Como saber se o resultado é um id válido?
  - 📖 [MDN: Number.isInteger](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Number/isInteger)
- `req.query.done` chega como `true` (booleano) ou `"true"` (texto)? Faça um `console.log(typeof ...)` e descubra.
- Para o filtro, qual método de array você usaria? 📖 [MDN: Array.filter](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Global_Objects/Array/filter)

---

## 4. Exemplo D: status sem corpo, e alterar ou remover itens de um array

```ts
const fruits = ["maçã", "banana", "uva"];

const index = fruits.indexOf("banana");
if (index !== -1) {
  fruits.splice(index, 1); // remove 1 item na posição index
}
console.log(fruits); // ["maçã", "uva"]
```

Responder **sem corpo** (comum no `DELETE`):
```ts
res.status(204).end(); // 204 = "No Content": deu certo e não há nada para devolver
```

🤔 **Pense:**
- `indexOf` serve para string, mas e para objetos? Pesquise `findIndex`.
- No `PATCH`, o cliente pode mandar só `{ "done": true }`. Como atualizar **só** o que veio sem apagar o `title`? 📖 [MDN: Spread syntax](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Operators/Spread_syntax) (ou atribuir campo a campo: qual é mais seguro? Pense no que acontece se o cliente mandar `{ "id": 999 }`.)
- Qual a diferença entre `PUT` e `PATCH`? 📖 [MDN: PATCH](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Methods/PATCH)

---

## 5. Exemplo E: middleware (o coração do Express)

Middleware é uma função que fica **no meio do caminho** entre a requisição e a rota. Ela pode olhar ou modificar o `req`/`res` e então chamar `next()` para passar adiante.

```
requisição → [express.json] → [seu middleware] → [rota] → resposta
```

```ts
import express, { type Request, type Response, type NextFunction } from "express";

const app = express();

function requestCounter(req: Request, res: Response, next: NextFunction) {
  console.log(`Chegou: ${req.method} ${req.originalUrl}`);
  next(); // sem isso a requisição trava aqui
}

app.use(requestCounter); // vale para TODAS as rotas registradas DEPOIS desta linha

app.get("/ping", (req, res) => {
  res.json({ pong: true });
});

app.listen(3000);
```

🤔 **Pense (para o seu logger):**
- O **status** da resposta só existe depois que a rota respondeu. Como o middleware vai saber dele, se roda **antes**?
  - Dica: o `res` é um *EventEmitter* e emite um evento quando a resposta termina. Procure por `"finish"` em [Node.js: http.ServerResponse](https://nodejs.org/api/http.html#class-httpserverresponse).
- Para medir o tempo, onde você pega o horário de início, e onde o de fim? 📖 [MDN: performance.now()](https://developer.mozilla.org/pt-BR/docs/Web/API/Performance/now)
- O 404 genérico (rota desconhecida) também é um middleware. Em que **posição** do arquivo ele precisa ficar, e por quê?
  - ⚠️ No Express 5, `app.get("*", ...)` não funciona mais. Use `app.use((req, res) => ...)` sem caminho.

📖 [Express: Writing middleware](https://expressjs.com/en/guide/writing-middleware.html) e [Express: Using middleware](https://expressjs.com/en/guide/using-middleware.html)

---

## 6. Exemplo F: separando em camadas

Por que separar? Para cada arquivo ter **uma responsabilidade**. Quando você trocar o array por banco de dados (Missão 4), só a camada de *service* muda.

| Camada | Responsabilidade | Sabe que existe HTTP? |
|---|---|---|
| `routes` | liga URL + método a uma função do controller | sim |
| `controllers` | lê `req`, chama o service, escolhe status e responde | sim |
| `services` | regra de negócio e dados (o array) | **não** |

Exemplo do **router** (o único pedaço de estrutura que vou mostrar):

```ts
// books.routes.ts
import { Router } from "express";
import { listBooks, getBook } from "./books.controller.js"; // .js mesmo, por causa do ESM

export const booksRouter = Router();

booksRouter.get("/", listBooks);
booksRouter.get("/:id", getBook);
```

```ts
// app.ts
import express from "express";
import { booksRouter } from "./books.routes.js";

const app = express();
app.use("/books", booksRouter); // tudo do router ganha o prefixo /books
```

⚠️ **Por que `.js` no import de um arquivo `.ts`?** O seu `tsconfig` usa `module: nodenext`, que segue a regra do Node ESM: o import aponta para o arquivo que **vai existir depois de compilado**. O TS entende e acha o `.ts`.

🤔 **Pense:**
- Quando o controller fica num arquivo separado, `req.params.id` perde o tipo (o TS não sabe mais qual é a rota). Como resolver? Pesquise os **generics** de `Request`: `Request<{ id: string }>`.
- O service deve devolver `undefined` quando não acha a tarefa, ou deve lançar um erro? Quem decide o status 404, o service ou o controller? (Não tem resposta única. Escolha e saiba justificar.)

📖 [Express: express.Router](https://expressjs.com/en/guide/routing.html#express-router)

---

## 7. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `req.body` é `undefined` | Faltou `app.use(express.json())`, ou ele está **depois** das rotas |
| `Cannot set headers after they are sent` | Respondeu duas vezes (faltou `return` depois de um `res.status(...).json(...)`) |
| Toda rota cai no 404 | O middleware de 404 está **antes** das rotas |
| `find` nunca acha o id | Comparando `number` com `string` (`req.params.id` é texto) |
| `ERR_MODULE_NOT_FOUND` | Import sem `.js` no final |
| Erro com `*` na rota | Sintaxe antiga: no Express 5 o wildcard mudou |

---

## 8. Perguntas-guia (sem resposta)

1. Onde fica o array de tarefas agora que o código está dividido em arquivos? Quem pode alterá-lo?
2. O que o `PATCH` deve fazer se o body vier vazio (`{}`)?
3. O que acontece com os ids se você deletar a tarefa 2 e criar outra? O id 2 deve ser reaproveitado?
4. O `DELETE` de uma tarefa que já foi deletada deve dar 204 ou 404? Por quê?

## Checklist
- [ ] As 7 rotas da tabela funcionando com os status corretos
- [ ] Filtro `?done=true` / `?done=false`
- [ ] `/tasks/abc` com resposta coerente
- [ ] Logger mostrando método, URL, status e tempo
- [ ] Pastas/arquivos separados em routes, controllers e services
- [ ] Nenhum `any` no código

## 🎤 Na revisão, prepare-se para explicar
- Por que dividiu as responsabilidades do jeito que dividiu.
- Como o seu logger descobre o status e o tempo.
- O que acontece, passo a passo, quando chega um `PATCH /tasks/1`.

---

## 📋 Enunciado completo da missão

> **Contexto:** o protótipo da Missão 1 agradou. Agora o app precisa **editar, concluir, apagar e filtrar** tarefas. A equipe vai crescer, então o código precisa ser organizado de forma que outra pessoa ache cada coisa sem ler tudo.
>
> **Por que fazer assim:** o Express resolve o trabalho repetitivo que você fez na mão (roteamento, leitura do corpo, JSON), e a separação em camadas é como o mercado organiza APIs. Quando o array virar banco de dados na Missão 4, só uma camada vai mudar.

**Sua tarefa:** reescrever a API de tarefas com **Express**, com o CRUD completo, dados em memória, código separado em `routes`, `controllers` e `services`, e um middleware de log próprio.

### Rotas

| Método e rota | Corpo enviado | Resposta de sucesso |
|---|---|---|
| `GET /health` | (nenhum) | **200** `{ "status": "ok" }` |
| `GET /tasks` | (nenhum) | **200** lista de tarefas |
| `GET /tasks?done=true` | (nenhum) | **200** só as concluídas (`done=false`: só as pendentes) |
| `GET /tasks/:id` | (nenhum) | **200** a tarefa |
| `POST /tasks` | `{ "title": "Ler sobre REST" }` | **201** a tarefa criada |
| `PATCH /tasks/:id` | `{ "done": true }` e/ou `{ "title": "..." }` | **200** a tarefa atualizada |
| `DELETE /tasks/:id` | (nenhum) | **204** sem corpo |

### Problemas de dados inválidos que a API deve resolver

| Situação | Resposta esperada |
|---|---|
| Tarefa com o `id` informado não existe | **404** `{ "error": "Tarefa não encontrada" }` |
| `:id` que não é número inteiro (ex.: `/tasks/abc`) | **400** ou **404**: você decide e justifica na revisão |
| `POST` sem `title`, ou com `title` vazio ou que não é texto | **400** |
| `PATCH` com corpo vazio (`{}`) | **400** |
| `PATCH` com `done` que não é booleano (ex.: `"sim"`) | **400** |
| `?done=` com valor diferente de `true` ou `false` | **400** |
| Rota que não existe | **404** em JSON |

### Regras
- O `PATCH` altera **só** os campos enviados, e nunca o `id`.
- O log mostra, para cada requisição: método, URL, status e tempo em ms (ex.: `PATCH /tasks/1 200 3ms`).
- Nenhum `any` no código.

### Entrega
- Código na pasta da missão, com arquivos separados por camada.
- As 7 rotas e todos os casos de erro testados.
- O checklist da seção 8 completo.
