# Missão 3: validação com Zod e tratamento de erros centralizado

> **Como usar:** os exemplos usam **produtos** e **pessoas**, e a missão é com **tarefas**. Esta missão **evolui a Missão 2**: copie o seu código da Missão 2 para esta pasta e melhore em cima dele.

---

## 0. A missão

Hoje o seu código provavelmente tem `if (!title) ...` espalhado e respostas de erro em formatos diferentes. Agora você vai:

1. **Validar com Zod**: um schema para criar e outro para atualizar a tarefa.
   - `title`: texto, sem espaços sobrando nas pontas, entre 1 e 100 caracteres.
   - `done`: booleano, opcional na criação (padrão `false`).
   - O `PATCH` aceita os mesmos campos, todos opcionais, mas **pelo menos um** tem que vir.
   - Campos desconhecidos (ex.: `{ "id": 99 }`) não podem alterar nada.
2. **Validar o `:id`** da URL com Zod também.
3. **Padronizar todas as respostas de erro** num formato só, por exemplo:
   ```json
   { "error": { "message": "Dados inválidos", "details": [ ... ] } }
   ```
4. **Centralizar o tratamento de erros** num middleware de erro:

| Situação | Status |
|---|---|
| Body não passa no schema | 400, com os detalhes de cada campo |
| JSON quebrado no body | 400 (hoje o Express devolve uma página HTML!) |
| Tarefa não existe | 404 |
| Erro inesperado (bug) | 500, **sem** mostrar stack trace nem detalhes internos ao cliente |

**Regra:** nenhum controller pode ter `res.status(400)` ou `res.status(404)` escrito à mão. Os controllers **lançam** erros, e só o middleware de erro **responde** erros.

### Setup
```bash
pnpm add zod
```

---

## 1. Exemplo A: o que é um schema

Um schema descreve **o formato que um dado deve ter**. O Zod confere o dado em tempo de execução, o que o TypeScript sozinho não faz.

```ts
import { z } from "zod";

const productSchema = z.object({
  name: z.string().min(1),
  price: z.number().positive(),
});

const ok = productSchema.safeParse({ name: "Caneta", price: 2.5 });
console.log(ok); // { success: true, data: { ... } }

const bad = productSchema.safeParse({ name: "", price: -1 });
if (!bad.success) {
  console.log(bad.error.issues); // lista com um item por problema
}
```

🧪 **Experimente:** mande `price: "2.5"` (string). Passa? E se você mandar um campo extra, como `color: "azul"`? Ele aparece no `data`?

🤔 **Pense:** se o TypeScript já tem tipos, por que precisamos do Zod? (Dica: os tipos do TS **somem** quando o código é compilado. Quem confere o JSON que chega da internet em tempo de execução?)

📖 [Zod: Basic usage](https://zod.dev/basics) e [Zod: Defining schemas](https://zod.dev/api)

---

## 2. Exemplo B: um schema vira um tipo (sem repetir)

```ts
import { z } from "zod";

const personSchema = z.object({
  name: z.string().trim().min(2),
  nickname: z.string().optional(),
  active: z.boolean().default(true),
});

type Person = z.infer<typeof personSchema>;
// Passe o mouse em Person: o TS gerou o tipo a partir do schema.

const result = personSchema.safeParse({ name: "  Ana  " });
if (result.success) {
  const person: Person = result.data;
  console.log(person); // repare no name e no active
}
```

🤔 **Pense:**
- Qual a diferença entre `.optional()` e `.default(...)` no tipo gerado?
- `parse` e `safeParse` fazem a mesma validação. Qual a diferença na forma de lidar com o erro? Em qual cenário cada um é melhor?
- Para o schema do `PATCH`, pesquise `.partial()` e `.refine()`. 📖 [Zod: Objects](https://zod.dev/api#objects) e [Zod: Refinements](https://zod.dev/api#refinements)
- Para o `:id` (que chega como texto), pesquise `z.coerce`. 📖 [Zod: Coercion](https://zod.dev/api#coercion)

---

## 3. Exemplo C: classes de erro próprias

Em vez de cada controller montar a resposta, ele **lança** um erro que carrega o status.

```ts
class HttpError extends Error {
  statusCode: number;

  constructor(statusCode: number, message: string) {
    super(message); // chama o construtor do Error (que guarda a message)
    this.statusCode = statusCode;
    this.name = "HttpError";
  }
}

function findUser(id: number) {
  if (id !== 1) {
    throw new HttpError(404, "Usuário não encontrado");
  }
  return { id: 1, name: "Ana" };
}

try {
  findUser(2);
} catch (error) {
  if (error instanceof HttpError) {
    console.log(error.statusCode, error.message); // 404 Usuário não encontrado
  }
}
```

🤔 **Pense:** você poderia criar uma classe `NotFoundError` que herda dessa. Vale a pena, ou um `HttpError(404, ...)` basta? O que fica mais legível no controller?

📖 [MDN: Classes](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Classes) e [MDN: extends](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Reference/Classes/extends)

---

## 4. Exemplo D: o middleware de erro

O Express reconhece um middleware de erro por ter **4 parâmetros**. Quando algo dá `throw` numa rota (ou alguém chama `next(erro)`), o Express pula direto para ele.

```ts
import express, { type ErrorRequestHandler } from "express";

const app = express();

app.get("/boom", () => {
  throw new Error("algo quebrou");
});

// No Express 5, funções async que dão throw (ou Promise rejeitada)
// também chegam aqui automaticamente.
app.get("/boom-async", async () => {
  throw new Error("quebrou depois de um await");
});

// Os 4 parâmetros são obrigatórios, mesmo sem usar o next.
const errorHandler: ErrorRequestHandler = (err, req, res, next) => {
  console.error(err); // o detalhe completo vai pro LOG, não pro cliente
  res.status(500).json({ error: { message: "Erro interno" } });
};

app.use(errorHandler); // precisa ser o ÚLTIMO app.use

app.listen(3000);
```

🤔 **Pense (para o seu errorHandler):**
- Ele vai receber erros de **tipos diferentes**: o seu `HttpError`, o `ZodError`, o erro de JSON quebrado do `express.json()` e erros inesperados. Como distinguir um do outro? (`instanceof`? Alguma propriedade?)
  - Para o JSON quebrado, dê um `console.log(err)` e descubra quais propriedades ele tem (procure por `type` e `status`).
- Por que **não** é seguro mandar `err.message` ou `err.stack` para o cliente num erro 500? Pense como atacante: o que essa informação revela? 📖 [OWASP: Improper Error Handling](https://owasp.org/www-community/Improper_Error_Handling)
- E o 404 de rota desconhecida: ele fica antes ou depois do errorHandler?

📖 [Express: Error handling](https://expressjs.com/en/guide/error-handling.html) (leia inteiro, principalmente a parte de Express 5 e promises)

---

## 5. Exemplo E: validar dentro do middleware (reaproveitando)

Uma ideia comum é um middleware que **recebe um schema** e devolve outro middleware. É uma função que **retorna** uma função:

```ts
function greeter(greeting: string) {
  return (name: string) => `${greeting}, ${name}!`;
}

const sayHi = greeter("Oi");
const sayGoodMorning = greeter("Bom dia");

console.log(sayHi("Ana"));          // Oi, Ana!
console.log(sayGoodMorning("Bia")); // Bom dia, Bia!
```

🤔 **Pense:** e se, em vez de `greeting`, a função recebesse um **schema do Zod**, e a função retornada fosse um **middleware** `(req, res, next) => ...`? O que esse middleware faria com o `req.body` antes de chamar `next()`?

Isso é **opcional**: validar direto no controller também está certo. Mas, se fizer assim, explique na revisão por que preferiu.

📖 [MDN: Closures](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript/Closures)

---

## 6. Erros comuns

| Sintoma | Causa provável |
|---|---|
| Middleware de erro nunca é chamado | Tem menos de 4 parâmetros, ou está **antes** das rotas |
| JSON quebrado ainda devolve HTML | O errorHandler não trata o erro do `express.json()` |
| `price: "10"` passa na validação | Você usou `z.coerce` onde não devia |
| Campo extra mudou a tarefa | Você usou `req.body` em vez do `data` validado pelo Zod |
| Erro 500 mostra o stack | Mandou `err.message`/`err.stack` na resposta |

---

## 7. Perguntas-guia (sem resposta)

1. Onde a validação deve acontecer: route, controller ou service? Por quê?
2. O schema de criação e o de atualização são parecidos. Como evitar repetir as regras do `title`?
3. Se o `title` tiver só espaços (`"   "`), o que o seu schema faz? Deveria aceitar?
4. Qual a diferença entre um erro "esperado" (dado inválido, não encontrado) e um "inesperado" (bug)? Como o cliente e o log devem tratar cada um?

## Checklist
- [ ] Schemas de criação, atualização e id com Zod
- [ ] Tipos gerados com `z.infer` (nenhum tipo de tarefa escrito duas vezes)
- [ ] `PATCH {}` → 400
- [ ] JSON quebrado → 400 em JSON (não HTML)
- [ ] 404 de tarefa e de rota no mesmo formato de erro
- [ ] Erro inesperado → 500 genérico, com detalhe só no log
- [ ] Nenhum `res.status(4xx)` escrito à mão nos controllers

## 🎤 Na revisão, prepare-se para explicar
- O caminho de um erro desde o `throw` até a resposta que chega ao cliente.
- Por que validação no TypeScript não basta.
- Que informação o seu 500 esconde, e por quê.

---

## 📋 Enunciado completo da missão

> **Contexto:** o app começou a ser usado e chegaram três reclamações: (1) cada rota devolve erro num formato diferente, e o app não consegue mostrar a mensagem ao usuário; (2) quem manda um JSON quebrado recebe uma **página HTML**; (3) num erro inesperado, a resposta mostrou o **stack trace**, com caminhos de pastas do servidor, uma informação útil para atacantes.
>
> **Por que fazer assim:** validar com schemas (Zod) deixa as regras num lugar só e gera os tipos TypeScript automaticamente. Centralizar os erros num middleware garante que **toda** falha saia no mesmo formato, e que detalhes internos fiquem só no log.

**Sua tarefa:** evoluir a API da Missão 2 para validar todos os dados de entrada com **Zod** e tratar todos os erros num **único middleware de erro**, com um formato de resposta padronizado.

### Formato padrão de erro (para TODOS os erros)

```json
{
  "error": {
    "message": "Dados inválidos",
    "details": [
      { "field": "title", "message": "O título deve ter entre 1 e 100 caracteres" }
    ]
  }
}
```
O `details` só aparece em erros de validação. Os nomes dos campos dentro de `details` podem ser outros, desde que sejam consistentes.

### Regras de validação

| Campo | Regra |
|---|---|
| `title` | texto, sem espaços sobrando nas pontas, de 1 a 100 caracteres |
| `done` | booleano; opcional na criação (padrão `false`) |
| corpo do `PATCH` | mesmos campos, todos opcionais, mas **pelo menos um** deve vir |
| `:id` da URL | número inteiro positivo |
| campos desconhecidos | ignorados; nunca alteram a tarefa |

### Problemas que a API deve resolver

| Situação | Resposta esperada |
|---|---|
| Corpo não passa na validação | **400**, com `details` por campo |
| JSON quebrado | **400** em JSON (nunca HTML) |
| `:id` inválido | **400** |
| Tarefa ou rota inexistente | **404** no formato padrão |
| Erro inesperado (bug) | **500** `{ "error": { "message": "Erro interno" } }`, com o detalhe completo **só no log** |

### Regras de código
- Os tipos da tarefa saem do schema (`z.infer`), e não são escritos duas vezes.
- Nenhum controller escreve `res.status(400)` ou `res.status(404)`: eles **lançam** erros, e só o middleware de erro **responde**.

### Entrega
- Código na pasta da missão, com os schemas e o middleware de erro.
- Todos os casos da tabela testados, incluindo um erro inesperado provocado de propósito.
- O checklist da seção 7 completo.
