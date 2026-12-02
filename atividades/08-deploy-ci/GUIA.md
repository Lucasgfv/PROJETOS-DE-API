# Missão 8: qualidade, Docker, CI e deploy (a API vira projeto de portfólio)

> **Como usar:** os exemplos usam um projeto de **livros**, e a missão é publicar a **sua API de tarefas**. Esta missão **evolui a Missão 7**.
>
> **Objetivo final:** um repositório público no GitHub, com lint e testes rodando sozinhos a cada push, e a API **no ar** com um link no README. Isso é o que um recrutador abre.

---

## 0. A missão

| # | Requisito |
|---|---|
| 1 | **Repositório próprio** (ex.: `tasks-api`), fora desta pasta de estudos, com o código final da Missão 7 |
| 2 | **ESLint + Prettier** configurados, e `pnpm lint` passa sem erros |
| 3 | **Build de produção:** `pnpm build` compila para `dist/`, e `pnpm start` roda o JS compilado (sem `tsx`) |
| 4 | **Dockerfile** da API: multi-stage, só dependências de produção, rodando como usuário **não-root** |
| 5 | **`.dockerignore`**: `node_modules`, `.env`, `dist` e `.git` não entram na imagem |
| 6 | **`docker-compose.yml`** sobe API + banco com **um** comando, e a API espera o banco ficar pronto |
| 7 | **GitHub Actions:** a cada push e PR roda lint, typecheck e testes (com Postgres de verdade) |
| 8 | **Deploy** da API + banco num serviço gratuito, com `/health` respondendo publicamente |
| 9 | **README** completo: sobre, tecnologias, como rodar, endpoints, link do deploy e badge da CI |
| 10 | Histórico de commits no **seu padrão** (Conventional Commits com emoji) |

---

## 1. Por que um repositório separado?

A pasta `D:/API` é o seu **caderno de estudos** (8 versões da mesma API). Um recrutador quer ver **um projeto**, com a CI e o README na raiz e um histórico que conta a evolução.

🤔 **Pense:** você copia só o código final e começa um histórico novo, ou tenta preservar a evolução? (As duas opções são válidas. Escolha e saiba justificar.)

📖 [GitHub: criar um repositório](https://docs.github.com/pt/repositories/creating-and-managing-repositories/creating-a-new-repository)

---

## 2. ⚠️ Problema real que vai aparecer: TypeScript 7 × typescript-eslint

O seu projeto usa **TypeScript 7** (a versão nova, reescrita em Go). O `typescript-eslint` (o plugin que ensina o ESLint a ler TypeScript) ainda **não suporta** essa versão. Com pnpm, o problema aparece em **dois momentos**:

**1. Na instalação, só um aviso** (o pnpm instala mesmo assim):
```
 WARN  Issues with peer dependencies found
├─┬ @typescript-eslint/parser 8.74.0
│ ├── ✕ unmet peer typescript@">=4.8.4 <6.1.0": found 7.0.2
```

**2. Ao rodar o ESLint, o erro de verdade:**
```
typescript-eslint does not support TS 7.0.
Oops! Something went wrong! :(
```

Isso é um **conflito de peer dependency**: o `typescript-eslint` declara que só funciona com o TypeScript até a 6.0.

🤔 **Pense (isso é ótimo para entrevista):**
- Leia o aviso com calma. Qual pacote exige o quê? Qual versão você tem?
- O npm **recusaria** instalar (erro `ERESOLVE`), e o pnpm instala com aviso. Qual comportamento você prefere, e por quê? Por que ignorar avisos de *peer dependency* é perigoso? (Pesquise a opção `strict-peer-dependencies` do pnpm.)
- Opções reais:
  1. Usar **TypeScript 6.0** no repositório final (`pnpm add -D typescript@~6.0`). É a versão que o ecossistema já suporta.
  2. Manter o TS 7 e trocar ESLint + Prettier por uma ferramenta que não depende do TypeScript (pesquise **Biome**).
  3. Esperar o `typescript-eslint` lançar suporte ao TS 7.

  💡 **Minha recomendação: opção 1.** O ESLint + Prettier é o padrão das vagas, e o TS 6.0 compila o seu código igual. Mas a decisão é sua: na revisão, explique o que escolheu e por quê.
- O que `~6.0` significa no `package.json`? E `^6.0`? 📖 [npm: semver](https://docs.npmjs.com/about-semantic-versioning)

> Lição geral: quando sai uma versão **major** de uma ferramenta central, o ecossistema leva meses para acompanhar. Em projeto profissional, muitas vezes a versão "mais nova" não é a mais adequada.

---

## 3. Exemplo A: ESLint + Prettier

```bash
pnpm add -D eslint @eslint/js typescript-eslint prettier
```

```js
// eslint.config.js (formato "flat config", o padrão atual)
import eslint from "@eslint/js";
import { defineConfig } from "eslint/config";
import tseslint from "typescript-eslint";

export default defineConfig(
  eslint.configs.recommended,
  tseslint.configs.recommended,
  { ignores: ["dist/"] },
);
```

```json
// .prettierrc (exemplo; os valores são escolha sua)
{ "singleQuote": false, "semi": true, "printWidth": 100 }
```

🧪 **Experimente:** rode `pnpm exec eslint .` no seu código da Missão 7. Quais regras reclamaram? Para cada uma, leia a explicação no site da regra antes de corrigir.

🤔 **Pense:**
- ESLint e Prettier fazem a mesma coisa? Qual cuida de **bugs prováveis** e qual cuida de **aparência**?
- Pesquise a configuração `recommendedTypeChecked` do typescript-eslint. O que ela pega que a `recommended` não pega? Qual o custo?
- Instale as extensões do ESLint e do Prettier no VS Code e ative *format on save*.

📖 [typescript-eslint: Getting Started](https://typescript-eslint.io/getting-started/) e [Prettier: Install](https://prettier.io/docs/install)

---

## 4. Exemplo B: build de produção

Até agora você rodava com `tsx`, que traduz o TypeScript **na hora**. Em produção, o padrão é compilar antes:

```
src/*.ts  ──(tsc)──►  dist/*.js  ──(node)──►  API rodando
```

```json
// package.json (scripts de exemplo)
{
  "scripts": {
    "dev": "tsx watch src/server.ts",
    "build": "tsc",
    "start": "node dist/server.js"
  }
}
```

🤔 **Pense:**
- Para o `tsc` gerar os arquivos em `dist/`, quais opções do `tsconfig.json` você precisa? Procure `rootDir` e `outDir`. O seu tsconfig atual tem `"declaration": true`: uma API precisa disso? 📖 [TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- Os arquivos de teste (`*.test.ts`) devem ir para o `dist/`? Como evitar?
- Por que não rodar `tsx` em produção? Pense em tempo de inicialização, dependências e erros de tipo.

---

## 5. Exemplo C: um Dockerfile que FUNCIONA, mas está ruim

```dockerfile
# Dockerfile do projeto de livros. Funciona, mas tem pelo menos 5 problemas.
FROM node:24
WORKDIR /app
COPY . .
RUN npm install
EXPOSE 3000
CMD ["npx", "tsx", "src/server.ts"]
```

🕵️ **Desafio:** encontre os problemas antes de escrever o seu. Pistas:
1. O que o `COPY . .` leva junto que **não deveria** (pense no `.env` e na pasta `node_modules` do Windows)?
2. Mudou uma linha de código: o Docker vai reinstalar **todas** as dependências? Pesquise *layer caching* e a ordem dos `COPY`.
3. `npm install` × `npm ci`: qual é feito para builds reproduzíveis? (O exemplo usa npm. No seu projeto, com pnpm, o equivalente é `pnpm install --frozen-lockfile`. Pesquise também **corepack**, para ter o pnpm dentro da imagem.)
4. As dependências de desenvolvimento (vitest, eslint, tsx...) vão para a imagem final?
5. Com qual usuário o processo roda dentro do container? Por que isso importa se alguém explorar uma falha na API? (A imagem oficial do Node já tem um usuário `node`.)
6. Bônus: `node:24` × `node:24-slim` × `node:24-alpine`. Qual o tamanho de cada um?

**Multi-stage build:** um estágio **compila** (com as dependências de dev), e o estágio final copia **só** o `dist/` e as dependências de produção.

📖 [Docker: Multi-stage builds](https://docs.docker.com/build/building/multi-stage/), [Docker: Build best practices](https://docs.docker.com/build/building/best-practices/) e [Node.js Docker best practices](https://github.com/nodejs/docker-node/blob/main/docs/BestPractices.md)

🧪 Depois de pronto: `docker images` mostra o tamanho. Compare a versão "ruim" com a sua.

---

## 6. Exemplo D: API + banco no mesmo compose

Agora o compose sobe **dois** serviços. Pontos que você vai precisar pesquisar:

🤔 **Pense:**
- Dentro do compose, a API acessa o banco por `localhost:5432`? (Não! Cada container tem o seu próprio `localhost`.) Qual endereço usar? Dica: o **nome do serviço** vira um endereço na rede do compose. 📖 [Docker: Networking in Compose](https://docs.docker.com/compose/how-tos/networking/)
- `depends_on` sozinho espera o Postgres **iniciar** ou **ficar pronto para conexões**? São coisas diferentes. Pesquise `healthcheck` com `pg_isready` e `condition: service_healthy`. 📖 [Docker: Control startup order](https://docs.docker.com/compose/how-tos/startup-order/)
- As variáveis de ambiente da API vão no compose (`environment:`) ou num `env_file:`?

---

## 7. Exemplo E: CI com GitHub Actions

Workflow mínimo (do projeto de livros) que roda **só o lint**:

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: pnpm/action-setup@v6   # instala o pnpm (lê a versão do "packageManager" do package.json)
      - uses: actions/setup-node@v7
        with:
          node-version: 24
          cache: pnpm
      - run: pnpm install --frozen-lockfile
      - run: pnpm lint
```

🤔 **Pense (para o seu workflow):**
- Faltam o typecheck e os testes. Os testes precisam de um **Postgres rodando** dentro do GitHub Actions. Pesquise **service containers**. 📖 [GitHub: Creating PostgreSQL service containers](https://docs.github.com/pt/actions/use-cases-and-examples/using-containerized-services/creating-postgresql-service-containers)
- O seu `.env.test` não está no GitHub (ou está?). De onde os testes vão tirar `DATABASE_URL` e `JWT_SECRET` na CI? Pesquise `env:` no workflow e **GitHub Secrets**. Qual dos dois é segredo de verdade?
- Como criar as tabelas no banco da CI antes dos testes?
- Badge no README: procure *workflow status badge*. 📖 [GitHub: Adding a workflow status badge](https://docs.github.com/pt/actions/monitoring-and-troubleshooting-workflows/monitoring-workflows/adding-a-workflow-status-badge)

📖 [GitHub Actions: Quickstart](https://docs.github.com/pt/actions/writing-workflows/quickstart)

---

## 8. Deploy

Os planos gratuitos mudam com frequência, então **pesquise as opções atuais** antes de escolher. Combinações comuns:
- **API:** Render, Railway, Koyeb (aceitam Dockerfile ou Node direto)
- **Postgres gerenciado:** Neon, Supabase, ou o próprio banco do serviço da API

🤔 **Pense:**
- As variáveis de ambiente de produção (`DATABASE_URL`, `JWT_SECRET`, `CORS_ORIGINS`) vão onde? (Nunca no código nem no git.)
- Como criar as tabelas no banco de produção, que não roda o seu `init.sql` automaticamente? Isso é um gancho para pesquisar **migrations**.
- O serviço usa um proxy na frente da API. Lembra do `trust proxy` da Missão 7?
- Bancos gerenciados geralmente exigem **SSL** na conexão. Como o `pg` lida com isso? (Procure `ssl` em 📖 [node-postgres: SSL](https://node-postgres.com/features/ssl).)
- Plano gratuito costuma "dormir" sem uso. Como isso aparece para quem testa a sua API? Vale avisar no README?

⚠️ **Antes de publicar:** o deploy expõe a sua API à internet de verdade. Confira o checklist de segurança da Missão 7, e nunca use o seu `JWT_SECRET` de desenvolvimento em produção.

---

## 9. README que vende o projeto

Estrutura (a mesma do seu padrão):
1. **Sobre:** o que a API faz, em 2–3 linhas, mais o link do deploy e o badge da CI
2. **Tecnologias**, e **por que** escolheu algumas (ex.: "SQL puro com `pg` para dominar SQL e prevenir injection")
3. **Como rodar:** com Docker (um comando) e sem Docker
4. **Endpoints:** tabela com método, rota, se exige auth, e exemplo de body e resposta
5. **Segurança:** o que você implementou (bcrypt, rotação de refresh token, rate limit, CORS, Helmet)
6. **Testes:** como rodar e o que cobrem
7. **Próximos passos:** o que você faria com mais tempo (mostra maturidade)

📖 [Make a README](https://www.makeareadme.com/)

---

## 10. Erros comuns

| Sintoma | Causa provável |
|---|---|
| `typescript-eslint does not support TS 7.0` | TypeScript 7 (seção 2) |
| `Cannot find module '/app/dist/server.js'` | `outDir`/`rootDir` diferentes do caminho no `CMD` |
| API no compose dá `ECONNREFUSED 127.0.0.1:5432` | Usou `localhost` em vez do nome do serviço |
| API sobe antes do banco e quebra | `depends_on` sem `healthcheck` |
| CI passa local e falha no GitHub | Falta variável de ambiente, ou o banco não foi criado na CI |
| Imagem Docker com mais de 1 GB | Sem multi-stage, imagem base cheia ou `node_modules` copiado |
| Deploy funciona mas o login sempre dá 429 | `trust proxy` não configurado |
| `no pg_hba.conf entry... SSL off` | Banco gerenciado exige SSL |

---

## 11. Perguntas-guia (sem resposta)

1. Qual a diferença entre **CI** e **CD**? O seu projeto tem os dois?
2. Por que rodar lint e testes na CI se você já roda na sua máquina?
3. O que acontece com o seu deploy se um push quebrar os testes? Deveria acontecer isso?
4. Se um recrutador tiver **2 minutos** para olhar o seu repositório, o que ele precisa ver primeiro?

## Checklist
- [ ] Repositório próprio no GitHub, público
- [ ] `pnpm lint`, `pnpm build` e `pnpm test` passam
- [ ] Dockerfile multi-stage, não-root, com `.dockerignore`
- [ ] `docker compose up` sobe tudo, e a API espera o banco
- [ ] CI verde no GitHub (lint + typecheck + testes com Postgres)
- [ ] API no ar, com `/health` respondendo publicamente
- [ ] README completo, com link e badge
- [ ] Nenhum segredo no repositório (confira o histórico também!)

## 🎤 Na revisão, prepare-se para explicar
- Como resolveu o conflito TypeScript 7 × typescript-eslint, e por quê.
- Os problemas do Dockerfile "ruim" e como o seu resolve cada um.
- O caminho de um `git push` até a CI ficar verde (ou vermelha).

---

## 📋 Enunciado completo da missão

> **Contexto:** um recrutador pediu para ver a sua API **funcionando**. Hoje ela só roda no seu computador, depende de passos que só você sabe fazer, e nada garante que um commit novo não quebrou algo. É o clássico "na minha máquina funciona".
>
> **Por que fazer assim:** Docker faz a API rodar igual em qualquer lugar, a CI confere qualidade e testes a cada push sem depender de você lembrar, e o deploy coloca a API onde qualquer pessoa pode testar. Juntos, eles transformam um exercício num **projeto profissional de portfólio**.

**Sua tarefa:** publicar a API da Missão 7 como um **projeto completo**: repositório próprio, padrão de código, imagem Docker, CI no GitHub Actions e deploy público.

### O que entregar

| Peça | Requisito | Como provar |
|---|---|---|
| Repositório | público e próprio (ex.: `tasks-api`), commits no seu padrão | link do GitHub |
| Qualidade | ESLint + Prettier configurados (resolvendo o conflito TS 7 × typescript-eslint) | `pnpm lint` sem erros |
| Build | `pnpm build` gera o `dist/`, e `pnpm start` roda o JS compilado | rodar sem `tsx` |
| Docker | Dockerfile multi-stage, só dependências de produção, usuário não-root, e `.dockerignore` | `docker images` mostra uma imagem enxuta |
| Compose | API + banco sobem com um comando, e a API espera o banco ficar pronto | `docker compose up` numa máquina "limpa" |
| CI | a cada push e PR: lint, typecheck e testes, com Postgres | badge verde no README |
| Deploy | API e banco num serviço gratuito, com segredos de produção diferentes dos de desenvolvimento | `GET https://<sua-url>/health` → 200 |
| README | sobre, tecnologias, como rodar, endpoints, segurança, testes, link e badge | um recrutador entende o projeto em 2 minutos |

### Regras
- Nenhum segredo no repositório, nem no histórico de commits.
- O deploy usa `trust proxy` (Missão 7) e SSL na conexão com o banco, se o serviço exigir.

### Entrega
- O link do repositório e o link da API no ar.
- Um commit de teste que quebra um teste, para mostrar a CI ficando vermelha (depois, reverta).
- O checklist da seção 11 completo.
