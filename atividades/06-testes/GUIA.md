# Missão 6: testes automatizados (Vitest + Supertest)

> **Como usar:** os exemplos usam **descontos** e **livros**, e a missão é testar a **sua API de tarefas**. Esta missão **evolui a Missão 5**: copie o seu código para esta pasta.
>
> **Por que agora?** Você já tem uma API com 10+ rotas, banco e autenticação. Testar tudo isso clicando no Thunder Client a cada mudança é lento e você esquece casos. Teste automatizado é a sua rede de segurança: muda o código, roda `pnpm test` e em segundos sabe se quebrou algo.

---

## 0. A missão

1. **Separar `app` de `server`:** um arquivo **cria e exporta** o app Express, e outro só faz o `listen`. (A seção 4 explica por quê.)
2. **Banco de testes separado:** os testes **nunca** tocam no banco de desenvolvimento.
3. **Cada teste começa com o banco limpo**, sem depender da ordem nem de outro teste.
4. **Cobertura mínima:**

| Área | O que testar (no mínimo) |
|---|---|
| Unitário | 2 funções puras suas (ex.: um schema Zod, um helper) |
| `/health` | 200 |
| `/auth/register` | 201, 400 (senha curta), 409 (email repetido), hash não vem na resposta |
| `/auth/login` | 200 com token, 401 com senha errada, **mesma mensagem** para email inexistente |
| `/tasks` sem token | 401 |
| CRUD de `/tasks` | criar, listar, buscar, atualizar e apagar (caminho feliz + 1 erro de cada) |
| Isolamento | usuário B **não** lê, altera nem apaga tarefa do usuário A |

5. `pnpm test` roda tudo e passa. Bônus: relatório de cobertura (`--coverage`).

### Setup
```bash
pnpm add -D vitest supertest @types/supertest
```
No `package.json` da pasta: `"test": "vitest run"` (roda uma vez) e `"test:watch": "vitest"` (roda de novo a cada mudança).

---

## 1. Conceito: tipos de teste

```
        /\        E2E (navegador, sistema todo)     → poucos, lentos
       /  \
      /----\      Integração (rota + banco real)    → a maior parte DESTA missão
     /      \
    /--------\    Unitário (uma função isolada)     → muitos, rapidíssimos
```

- **Unitário:** testa uma função sozinha, sem banco nem rede.
- **Integração:** testa várias peças juntas, por exemplo uma requisição HTTP que passa por middleware, controller e service até o banco.

🤔 **Pense:** numa API como a sua, onde ficam os bugs mais perigosos: dentro de uma função isolada ou na **junção** entre as camadas? Isso ajuda a decidir onde investir mais testes.

📖 [Martin Fowler: The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html) (longo; leia até a seção *Unit tests*)

---

## 2. Exemplo A: o primeiro teste unitário

```ts
// discount.ts
export function applyDiscount(price: number, percent: number): number {
  if (percent < 0 || percent > 100) {
    throw new Error("Percentual inválido");
  }
  return price - (price * percent) / 100;
}
```

```ts
// discount.test.ts   (o Vitest acha sozinho arquivos *.test.ts)
import { describe, it, expect } from "vitest";
import { applyDiscount } from "./discount.js";

describe("applyDiscount", () => {
  it("aplica 10% de desconto", () => {
    // Arrange (prepara) → Act (executa) → Assert (confere)
    const price = 200;
    const result = applyDiscount(price, 10);
    expect(result).toBe(180);
  });

  it("recusa percentual acima de 100", () => {
    expect(() => applyDiscount(100, 150)).toThrow("Percentual inválido");
  });
});
```

🧪 **Experimente:**
- Rode `pnpm exec vitest`, mude o `180` para `181` e veja como o erro é mostrado.
- Por que no segundo teste a função está dentro de `() => ...`? Tire a arrow function e veja o que acontece.
- Que **outros casos** valeriam um teste? (0%? 100%? preço negativo?) Pensar nos **casos de borda** é metade do trabalho.

📖 [Vitest: Getting Started](https://vitest.dev/guide/) e [Vitest: expect API](https://vitest.dev/api/expect.html)

---

## 3. Exemplo B: comparando objetos

```ts
import { it, expect } from "vitest";

it("diferença entre toBe, toEqual e toMatchObject", () => {
  const book = { id: 7, title: "Duna", createdAt: new Date().toISOString() };

  // expect(book).toBe({ id: 7, title: "Duna" });       ❌ toBe compara REFERÊNCIA
  expect(book.id).toBe(7);                               // ✅ ok para valores simples

  // toEqual exige TODOS os campos iguais. O createdAt muda a cada execução...
  expect(book).toMatchObject({ title: "Duna" });         // ✅ só confere os campos que você listou
  expect(book).toEqual({
    id: expect.any(Number),                              // ✅ "qualquer número"
    title: "Duna",
    createdAt: expect.any(String),
  });
  expect(book).not.toHaveProperty("password");           // ✅ útil para o password_hash!
});
```

🤔 **Pense:** no teste do `POST /tasks`, você não sabe qual `id` o banco vai gerar. Qual dessas ferramentas resolve?

---

## 4. Exemplo C: testando rotas com Supertest

O Supertest faz requisições HTTP direto no seu **app Express**, sem precisar subir o servidor numa porta.

```ts
// books.app.ts: só CRIA o app (sem listen!)
import express from "express";

export const app = express();
app.use(express.json());

app.get("/books", (req, res) => {
  res.json([{ id: 1, title: "Duna" }]);
});

app.post("/books", (req, res) => {
  if (!req.body.title) {
    res.status(400).json({ error: "title obrigatório" });
    return;
  }
  res.status(201).json({ id: 2, title: req.body.title });
});
```

```ts
// books.test.ts
import { describe, it, expect } from "vitest";
import request from "supertest";
import { app } from "./books.app.js";

describe("POST /books", () => {
  it("cria um livro", async () => {
    const response = await request(app).post("/books").send({ title: "Neuromancer" });

    expect(response.status).toBe(201);
    expect(response.body).toMatchObject({ title: "Neuromancer" });
  });

  it("recusa sem title", async () => {
    const response = await request(app).post("/books").send({});
    expect(response.status).toBe(400);
  });
});
```

🤔 **Pense:**
- Por que o `app` **não pode** ter o `app.listen(...)` no mesmo arquivo? O que aconteceria ao importar o arquivo no teste? (Dica: vários arquivos de teste importando o app ao mesmo tempo, todos querendo a porta 3000.)
- Como mandar o header `Authorization: Bearer ...` com o Supertest? Procure `.set(...)` na documentação.

📖 [Supertest no npm](https://www.npmjs.com/package/supertest)

---

## 5. Exemplo D: preparar e limpar (hooks)

```ts
import { describe, it, expect, beforeEach, afterAll } from "vitest";

const cart: string[] = [];

describe("carrinho", () => {
  beforeEach(() => {
    cart.length = 0; // roda ANTES de cada `it`: todo teste começa do zero
  });

  afterAll(() => {
    console.log("acabou tudo"); // roda uma vez, no final (ex.: fechar o pool do banco)
  });

  it("adiciona um item", () => {
    cart.push("caneta");
    expect(cart).toHaveLength(1);
  });

  it("começa vazio, mesmo depois do teste anterior", () => {
    expect(cart).toHaveLength(0);
  });
});
```

🤔 **Pense (para o banco):**
- Como esvaziar as tabelas antes de cada teste? Compare `DELETE FROM` com `TRUNCATE`. O que `RESTART IDENTITY` e `CASCADE` fazem? 📖 [PostgreSQL: TRUNCATE](https://www.postgresql.org/docs/current/sql-truncate.html)
- Quase todo teste de `/tasks` precisa de um usuário logado. Como evitar repetir "cadastrar + logar" em cada `it`? (Uma função auxiliar que devolve o token?)
- Se você esquecer de fechar o pool (`pool.end()`), o que acontece quando os testes acabam?

📖 [Vitest: Setup and Teardown](https://vitest.dev/api/#setup-and-teardown)

---

## 6. Exemplo E: configurando o Vitest para usar o banco de testes

```ts
// vitest.config.ts
import { defineConfig } from "vitest/config";

export default defineConfig({
  test: {
    setupFiles: ["./tests/setup.ts"], // roda antes dos arquivos de teste
  },
});
```

```ts
// tests/setup.ts (exemplo)
process.loadEnvFile(".env.test"); // um .env só para testes, com OUTRO banco
```

🤔 **Pense:**
- Onde criar o banco de testes? Outro container no compose, ou outro *database* dentro do mesmo Postgres? (Dica: um único container Postgres pode ter vários bancos. Um script em `docker-entrypoint-initdb.d` consegue criar os dois.)
- ⚠️ **Pegadinha importante:** o Vitest roda **arquivos** de teste **em paralelo**. Se dois arquivos limpam e escrevem no mesmo banco ao mesmo tempo, o que acontece? Procure `fileParallelism` em 📖 [Vitest: Config](https://vitest.dev/config/).
- O `.env.test` vai para o git ou não? (Ele aponta só para um banco local de testes... Mas e o `JWT_SECRET`?)

---

## 7. Cobertura de código (bônus)

```bash
pnpm add -D @vitest/coverage-v8
pnpm exec vitest run --coverage
```

O relatório mostra quais linhas **nunca** foram executadas pelos testes.

🤔 **Pense:** 100% de cobertura significa que o código não tem bugs? Dê um exemplo de código 100% coberto e ainda assim errado.

📖 [Vitest: Coverage](https://vitest.dev/guide/coverage.html)

---

## 8. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `EADDRINUSE` ao rodar os testes | O arquivo importado pelo teste faz `app.listen` |
| Testes passam sozinhos e falham juntos | Dependem da ordem, ou rodam em paralelo no mesmo banco |
| Vitest não termina (fica "pendurado") | Pool do banco não foi fechado no `afterAll` |
| Seus dados de desenvolvimento sumiram | Os testes usaram o banco de dev (o `.env.test` não foi carregado) |
| `response.body` é `{}` no erro | A rota respondeu com `.end()` ou texto, não com JSON |
| Teste passa mesmo com o código errado | Faltou `await` no `request(app)...` |

---

## 9. Perguntas-guia (sem resposta)

1. Como você sabe que um teste está testando de verdade? (Dica: quebre o código de propósito e veja se o teste falha.)
2. Teste de integração com banco real ou com banco "falso" (*mock*)? Quais as vantagens de cada um?
3. Que nome dar a cada teste para que, quando falhar, você entenda o problema só pelo nome?
4. Que bug das missões anteriores um teste teria pegado antes?

## Checklist
- [ ] `app` e `server` em arquivos separados
- [ ] Banco de testes separado do de desenvolvimento
- [ ] Banco limpo antes de cada teste
- [ ] Todos os itens da tabela da seção 0 testados
- [ ] Teste de isolamento entre dois usuários
- [ ] `pnpm test` passa e termina sozinho
- [ ] Quebrei o código de propósito e vi pelo menos um teste falhar

## 🎤 Na revisão, prepare-se para explicar
- Por que separou `app` de `server`.
- Como garante que um teste não interfere no outro.
- Qual teste você considera o mais importante da suíte, e por quê.

---

## 📋 Enunciado completo da missão

> **Contexto:** na semana passada, uma mudança no login **quebrou o cadastro**, e ninguém percebeu por dois dias. Testar tudo na mão no Thunder Client depois de cada alteração não está funcionando: é lento e sempre fica algum caso de fora.
>
> **Por que fazer assim:** testes automatizados são uma rede de segurança. Com um comando você confere a API inteira em segundos, antes de cada commit. Testar com um banco real (de testes) pega os bugs onde eles mais aparecem: na junção entre rota, validação e banco.

**Sua tarefa:** criar uma **suíte de testes automatizados** com **Vitest + Supertest** para a API da Missão 5, rodando num **banco de testes separado**, com cada teste independente dos outros.

### Cenários obrigatórios

| Área | Cenário | Resultado esperado |
|---|---|---|
| Unitário | 2 funções puras suas (ex.: um schema Zod, um helper) | casos válidos e inválidos |
| Saúde | `GET /health` | 200 |
| Cadastro | dados válidos | 201, e a resposta não tem `password_hash` |
| Cadastro | senha curta | 400 |
| Cadastro | email repetido | 409 |
| Login | credenciais certas | 200 com `token` |
| Login | senha errada × email inexistente | 401 com a **mesma** mensagem |
| Tarefas | qualquer rota sem token | 401 |
| Tarefas | criar, listar, buscar, atualizar e apagar | caminho feliz de cada uma |
| Tarefas | um erro de cada rota (dado inválido ou id inexistente) | 400 ou 404 |
| Isolamento | usuário B tenta ler, alterar e apagar uma tarefa de A | bloqueado nas três |

### Regras
- O app Express é **criado e exportado** num arquivo, e o `listen` fica em outro.
- Os testes **nunca** usam o banco de desenvolvimento.
- Cada teste começa com o banco limpo e não depende da ordem dos outros.
- A suíte termina sozinha (sem ficar "pendurada").

### Entrega
- `pnpm test` roda todos os cenários e passa.
- Prova de que os testes testam de verdade: quebre uma regra de propósito (ex.: tire a checagem de `user_id`) e mostre um teste falhando.
- O checklist da seção 9 completo.
