# Missão 1: guia de estudo (servidor HTTP com `node:http`)

> **Como usar este guia:** os exemplos abaixo usam **outro assunto** (livros, saudações, eco), **não** tarefas. Eles mostram como cada peça funciona isolada. Juntar as peças para cumprir os requisitos da missão é com você.
>
> Sugestão: rode cada exemplo num arquivo de rascunho (ex.: `rascunho.ts`), brinque com ele, quebre de propósito, e só depois escreva o seu `src/server.ts`.

---

## 0. A missão (relembrando)

Lista de tarefas em memória (`id`, `title`, `done`), só com `node:http`:

| Rota | Deve fazer | Status |
|---|---|---|
| `GET /health` | responder `{ "status": "ok" }` | 200 |
| `GET /tasks` | listar todas as tarefas | 200 |
| `POST /tasks` | criar uma tarefa a partir do JSON enviado | 201 |
| qualquer outra | erro em JSON | 404 |

**Pronto quando:** todas as respostas têm `Content-Type: application/json`, a tarefa tem um tipo TS, `POST` sem `title` devolve 400, e você testou as quatro rotas.

---

## 1. O ciclo de uma requisição

```
Cliente (Thunder Client / curl)            Seu servidor Node
        │                                          │
        │  POST /livros HTTP/1.1                   │
        │  Content-Type: application/json          │
        │  {"titulo":"Duna"}          ───────────► │  req = o que CHEGOU (método, url, headers, body)
        │                                          │  ... sua lógica decide o que fazer ...
        │  HTTP/1.1 201 Created                    │
        │  Content-Type: application/json          │  res = o que você VAI DEVOLVER
        │  {"id":1,"titulo":"Duna"}   ◄─────────── │  (status, headers, body) e então res.end()
```

Toda requisição chama **a mesma função** que você passa para `createServer`. É ela que olha o `req` e decide o que escrever no `res`. Não existe "rota" no `node:http`: rota é só um `if` que **você** escreve.

📖 **Leitura principal:** [Node.js: Anatomy of an HTTP Transaction](https://nodejs.org/learn/http/anatomy-of-an-http-transaction). Leia inteiro, é curto e cobre quase toda a missão.

---

## 2. Exemplo A: o menor servidor possível

```ts
import { createServer } from "node:http";

const server = createServer((req, res) => {
  res.end("Olá!"); // sem res.end() a requisição fica "pendurada" para sempre
});

server.listen(3000, () => {
  console.log("Rodando em http://localhost:3000");
});
```

Rode com `pnpm exec tsx watch rascunho.ts` e abra `http://localhost:3000` no navegador.

🧪 **Experimente:**
- Comente o `res.end(...)` e recarregue a página. O que acontece? Por quê?
- Rode o servidor em dois terminais ao mesmo tempo. Qual é o erro? (Procure por `EADDRINUSE`.)

---

## 3. Exemplo B: quem chamou e onde (`req.method` e `req.url`)

```ts
import { createServer } from "node:http";

const server = createServer((req, res) => {
  console.log(req.method, req.url); // olhe o terminal a cada requisição

  if (req.method === "GET" && req.url === "/saudacao") {
    res.end("Bom dia!");
    return; // sem o return, o código continua e cai no próximo res.end
  }

  if (req.method === "GET" && req.url === "/hora") {
    res.end(new Date().toISOString());
    return;
  }

  res.end("Não conheço essa rota");
});

server.listen(3000);
```

🧪 **Experimente:**
- Acesse `/saudacao?nome=Ana`. O `if` ainda funciona? Olhe o que o `console.log` mostrou em `req.url`.
  - Dica de leitura: [MDN: URL](https://developer.mozilla.org/pt-BR/docs/Web/API/URL) (`new URL(...)` e `.pathname`).
- Remova um `return`. Que erro aparece no terminal? (Procure por `ERR_STREAM_WRITE_AFTER_END`.)

---

## 4. Exemplo C: respondendo JSON com status certo

```ts
import { createServer } from "node:http";

const server = createServer((req, res) => {
  const book = { id: 1, title: "Duna", author: "Frank Herbert" };

  // Status + headers PRIMEIRO, corpo DEPOIS.
  res.writeHead(200, { "Content-Type": "application/json" });

  // res.end só aceita texto (ou bytes), então o objeto vira string JSON.
  res.end(JSON.stringify(book));
});

server.listen(3000);
```

Pontos importantes:
- **`Content-Type: application/json`** avisa o cliente de que o corpo é JSON. Sem ele, o cliente recebe só texto.
- **`JSON.stringify`** transforma objeto em texto; **`JSON.parse`** faz o caminho inverso (vai aparecer no Exemplo E).
- O status é um **número**: 200, 201, 400, 404... Cada um tem um significado.

📖 [MDN: Códigos de status HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/Status). Leia pelo menos 200, 201, 400, 404 e 500.

🤔 **Pense:** você vai responder JSON em várias rotas. Vale repetir `writeHead` + `JSON.stringify` em cada uma, ou criar uma **função auxiliar**? Quais parâmetros ela receberia?

---

## 5. Exemplo D: tipando os dados (TypeScript)

```ts
type Book = {
  id: number;
  title: string;
  read: boolean;
};

const books: Book[] = [
  { id: 1, title: "Duna", read: true },
];

// books.push({ id: 2, title: "1984" });
// ☝️ descomente: o TS reclama. Do que ele sente falta?

const first = books[0];
// Passe o mouse em `first` no VS Code: o tipo é `Book | undefined`.
// Seu tsconfig tem "noUncheckedIndexedAccess": true, e por isso o TS
// lembra que o índice 0 pode não existir.
console.log(first?.title);
```

📖 [TypeScript Handbook: Object Types](https://www.typescriptlang.org/docs/handbook/2/objects.html)

⚠️ **Detalhe do seu projeto:** o `tsconfig.json` usa `verbatimModuleSyntax`. Se você importar **só um tipo** de um módulo, precisa usar `import type` (ou `type` dentro das chaves):

```ts
import { createServer, type IncomingMessage, type ServerResponse } from "node:http";
```

`IncomingMessage` é o tipo do `req` e `ServerResponse` é o tipo do `res`. Você vai precisar deles se criar funções auxiliares fora do `createServer`.

---

## 6. Exemplo E: lendo o corpo da requisição (a parte mais difícil)

O body **não chega pronto**. O `req` é um **stream**: os dados chegam em pedaços (*chunks*), e você precisa juntá-los e esperar o fim.

```ts
import { createServer } from "node:http";

// Servidor "eco": devolve o que recebeu
const server = createServer((req, res) => {
  let body = "";

  req.on("data", (chunk) => {
    body += chunk; // cada pedaço que chega vai sendo concatenado
  });

  req.on("end", () => {
    // só AQUI o corpo está completo
    console.log("Recebi:", body);
    res.end(`Você mandou: ${body}`);
  });

  // ⚠️ Se você tentar usar `body` aqui embaixo, ele ainda está vazio. Por quê?
});

server.listen(3000);
```

Teste no **Git Bash** (no PowerShell 5.1, `curl` é outro comando; use `curl.exe` ou o Thunder Client):

```bash
curl -X POST http://localhost:3000 -H "Content-Type: application/json" -d '{"title":"Duna"}'
```

🤔 **Pense:**
- Por que o `res.end` está **dentro** do `"end"` e não fora?
- Existe outra forma de ler o stream, com `async`/`await` e `for await (const chunk of req)`. Pesquise e compare. Qual delas fica mais legível se você quiser uma função `readBody(req)` que **retorna** o corpo?
  - 📖 [MDN: for await...of](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Statements/for-await...of)

---

## 7. Exemplo F: JSON inválido e dados que você não controla

Quem chama sua API pode mandar **qualquer coisa**: JSON quebrado, campo faltando, número no lugar de texto. Nunca confie no body.

```ts
// Teste isso fora do servidor, num arquivo solto:
const texts = ['{"name":"Ana"}', '{"name":', '{"age":30}', '"só uma string"'];

for (const text of texts) {
  try {
    const data: unknown = JSON.parse(text); // `unknown` = "ainda não sei o que é"
    console.log("JSON válido:", data);
  } catch (error) {
    console.log("JSON inválido:", text);
  }
}
```

O tipo `unknown` obriga você a **verificar** antes de usar. Exemplo de verificação (assunto: pessoa, não tarefa):

```ts
function hasName(data: unknown): boolean {
  return (
    typeof data === "object" &&
    data !== null &&           // typeof null === "object" (pegadinha clássica do JS)
    "name" in data &&
    typeof data.name === "string"
  );
}
```

🤔 **Pense:**
- Um JSON válido como `{"title": ""}` (string vazia) deveria ser aceito na sua API?
- Se o JSON for inválido, qual status faz mais sentido: 400 ou 500? Por quê? (Releia a MDN.)

📖 [TypeScript Handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html) (seções `typeof`, *truthiness* e `in`).

---

## 8. Erros comuns (consulte quando travar)

| Sintoma | Causa provável |
|---|---|
| Requisição fica carregando para sempre | Algum caminho do código não chama `res.end()` |
| `ERR_HTTP_HEADERS_SENT` | Você respondeu duas vezes (faltou um `return`?) |
| `EADDRINUSE` | Já tem outro servidor na porta 3000 |
| `body` vazio | Você usou o corpo fora do evento `"end"` (ou antes do `await`) |
| `SyntaxError: Unexpected token` no terminal | `JSON.parse` com texto inválido e sem `try/catch` |
| Cliente mostra o JSON como texto puro | Faltou o header `Content-Type: application/json` |
| TS reclama de import de tipo | Use `import type` / `type` (por causa do `verbatimModuleSyntax`) |

---

## 9. Montando a sua solução: perguntas-guia (sem resposta 😉)

Responda cada uma para você mesmo antes de escrever o código:

1. Onde o array de tarefas deve ficar: dentro ou fora da função do `createServer`? O que acontece em cada caso a cada requisição?
2. Como gerar o `id` da próxima tarefa sem repetir?
3. Qual campo vem do cliente no `POST`, e quais campos **o servidor** decide sozinho?
4. Em que ordem as verificações do `POST` devem acontecer? (Body lido → JSON válido → `title` ok → criar → responder.)
5. Como garantir que **toda** resposta, inclusive o 404, saia em JSON com o header certo?

### Sugestão de estrutura de pastas
```
atividades/01-servidor-http/
├── GUIA.md        ← este arquivo
├── package.json   ← (opcional) para virar um workspace: pnpm init dentro da pasta
└── src/
    └── server.ts  ← sua solução
```

⚠️ Se você criar o `package.json` dentro da pasta com `pnpm init`, adicione `"type": "module"` nele, como já existe no `package.json` da raiz. Sem isso, o TypeScript trata seus arquivos como CommonJS e reclama dos `import` com o erro `TS1295`.

### Checklist final
- [ ] `GET /health` → 200 `{ "status": "ok" }`
- [ ] `GET /tasks` → 200 com o array
- [ ] `POST /tasks` válido → 201 com a tarefa criada
- [ ] `POST /tasks` sem `title` → 400 com mensagem de erro
- [ ] `POST /tasks` com JSON quebrado → 400 (e o servidor **não** cai)
- [ ] Rota desconhecida → 404 em JSON
- [ ] Todas as respostas com `Content-Type: application/json`
- [ ] Tipo `Task` definido

Quando terminar (ou travar), me mande o código e diga **o que tentou, o que esperava e o que aconteceu**. Eu reviso apontando o porquê, e a correção fica com você.

---

## 📋 Enunciado completo da missão

> **Contexto:** uma equipe está criando um app de lista de tarefas e precisa de um backend mínimo para validar a ideia antes de escolher um framework. O app já espera que **toda** resposta venha em JSON, com o status HTTP correto. Hoje, quando algo dá errado, o app trava, porque recebe HTML, texto solto ou resposta nenhuma.
>
> **Por que fazer assim:** escrever o servidor sem framework mostra o que acontece "por baixo" de toda API: ler o método e a URL, juntar o corpo da requisição, decidir o status e montar a resposta. Esse é o alicerce de todas as próximas missões.

**Sua tarefa:** criar um **servidor HTTP puro** (só `node:http`, sem Express nem outra biblioteca) na porta **3000**, que guarda as tarefas **em memória** e responde às rotas abaixo.

### Rotas

| Método e rota | Corpo enviado | Resposta de sucesso |
|---|---|---|
| `GET /health` | (nenhum) | **200** `{ "status": "ok" }` |
| `GET /tasks` | (nenhum) | **200** `[ { "id": 1, "title": "Estudar HTTP", "done": false } ]` |
| `POST /tasks` | `{ "title": "Estudar HTTP" }` | **201** `{ "id": 1, "title": "Estudar HTTP", "done": false }` |

### Problemas de dados inválidos que o servidor deve resolver

| Situação | Resposta esperada |
|---|---|
| Corpo que não é JSON válido (ex.: `{"title":`) | **400** `{ "error": "JSON inválido" }` |
| `title` ausente, que não é texto, ou vazio | **400** `{ "error": "O campo title é obrigatório" }` |
| Rota ou método que não existe (ex.: `DELETE /tasks`, `GET /abc`) | **404** `{ "error": "Rota não encontrada" }` |

As mensagens podem ser outras, mas o **formato** (`{ "error": "..." }`) deve ser o mesmo em todos os erros.

### Regras
- Toda resposta, inclusive os erros, tem o header `Content-Type: application/json`.
- O `id` é gerado pelo servidor (sequencial, sem repetir) e `done` sempre começa como `false`.
- O cliente só envia o `title`. Qualquer outro campo (como `id` ou `done`) é ignorado.
- Uma requisição ruim **nunca** pode derrubar o servidor.
- A tarefa tem um tipo TypeScript (`Task`).

### Entrega
- O código na pasta da missão (sugestão: `src/server.ts`).
- Prova de que funciona: as 3 rotas e os 3 casos de erro testados no Thunder Client (ou curl).
- O checklist da seção 9 completo.
