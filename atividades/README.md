# Trilha: API REST com Node.js + TypeScript

Cada pasta é uma missão com um `GUIA.md`: requisitos, exemplos de **outro assunto**, perguntas-guia, leituras e checklist. Nenhum guia traz a solução. Cada missão evolui o código da anterior.

**Ambiente:** esta pasta faz parte do monorepo **pnpm** do repositório (`pnpm-workspace.yaml` inclui `atividades/*`). O TypeScript, o `tsx` e o `@types/node` ficam na raiz, e o `tsconfig.json` desta pasta vale para todas as missões.
- Instalar tudo: `pnpm install` (na raiz)
- Rodar um arquivo: `pnpm exec tsx watch caminho/do/arquivo.ts`
- Lib numa missão: dentro da pasta da missão, `pnpm init` (uma vez) e depois `pnpm add <lib>`

## Missões e tempo estimado

| # | Missão | Conceitos principais | Tempo estimado |
|---|---|---|---|
| 1 | [Servidor HTTP puro](01-servidor-http/GUIA.md) | HTTP, `node:http`, streams, JSON | 4–6 h |
| 2 | [CRUD com Express](02-express-crud/GUIA.md) | rotas, middlewares, camadas | 6–10 h |
| 3 | [Validação e erros](03-validacao-erros/GUIA.md) | Zod, middleware de erro | 6–8 h |
| 4 | [PostgreSQL](04-postgres/GUIA.md) | Docker, SQL, `pg`, SQL injection | 8–12 h |
| 5 | [Autenticação JWT](05-auth-jwt/GUIA.md) | bcrypt, JWT, autorização, IDOR | 10–14 h |
| 6 | [Testes](06-testes/GUIA.md) | Vitest, Supertest, banco de testes | 8–12 h |
| 7 | [Segurança, parte 2](07-seguranca/GUIA.md) | Helmet, CORS, rate limit, refresh token | 10–14 h |
| 8 | [Deploy e CI](08-deploy-ci/GUIA.md) | ESLint, Docker multi-stage, GitHub Actions, deploy | 12–18 h |
| | **Total** | | **~64–94 h** |

**Em semanas:** com uns 10 h por semana (cerca de 1h30 a 2h por dia útil), dá **7 a 9 semanas**. Com 5 h por semana, de 13 a 19 semanas.

### Como as estimativas foram feitas
- Incluem **ler as leituras indicadas, rodar os exemplos, resolver e testar**. Não incluem a revisão estilo entrevista (some ~1 h por missão).
- Consideram o seu nível atual: JS e Node intermediário-iniciante, e TypeScript novo para você.
- As missões 1 e 2 podem demorar **mais** do que o previsto. Isso é normal: é onde os fundamentos se formam, e as seguintes ficam mais rápidas.
- Se uma missão passar de **1,5×** o tempo máximo, é sinal para pedir uma dica, não para desistir.

## Como estudar cada missão
1. Leia o guia inteiro antes de codar.
2. Rode os exemplos num arquivo de rascunho e faça os "🧪 Experimente".
3. Responda as perguntas-guia (de cabeça ou por escrito).
4. Resolva seguindo o **📋 Enunciado completo** no fim do guia (contexto, rotas, casos de erro e entrega), conferindo o checklist.
5. Peça a revisão estilo entrevista e prepare-se usando a seção "🎤".
