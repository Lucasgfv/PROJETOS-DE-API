# Missão 7: segurança da API, parte 2 (headers, CORS, rate limit, refresh token)

> **Como usar:** os exemplos usam uma **loja** e **livros**, e a missão é proteger a **sua API de tarefas**. Esta missão **evolui a Missão 6**: copie o seu código para esta pasta. **Todo requisito novo ganha teste** (você já tem a estrutura da Missão 6).
>
> Esta missão fecha as perguntas que ficaram abertas na Missão 5: "o que impede força bruta?" e "como revogar um token?".

---

## 0. A missão

| # | Requisito | Como verificar |
|---|---|---|
| 1 | **Headers de segurança** com Helmet; a resposta não revela que é Express | `curl -I` não mostra `X-Powered-By` |
| 2 | **CORS** liberado só para as origens listadas em `CORS_ORIGINS` no `.env` | uma página em outra porta é bloqueada (seção 3) |
| 3 | **Rate limit no login:** no máximo 5 tentativas a cada 15 min por IP | a 6ª tentativa dá **429** |
| 4 | **Rate limit geral**, mais folgado, para a API toda | você decide o número e justifica |
| 5 | **Limite de tamanho do body** (ex.: 10 kb) | body gigante dá **413**, em JSON |
| 6 | **Access token curto** (15 min) + **refresh token** longo (7 dias) | ver seção 5 |
| 7 | `POST /auth/refresh` troca um refresh token válido por um par novo (**rotação**) | o refresh antigo para de funcionar |
| 8 | `POST /auth/logout` revoga o refresh token | depois do logout, o refresh dá 401 |
| 9 | Refresh tokens ficam no banco **como hash**, com data de expiração | olhe a tabela: nenhum token legível |

### Setup
```bash
pnpm add helmet cors express-rate-limit
pnpm add -D @types/cors
```

---

## 1. Exemplo A: headers de segurança com Helmet

```bash
# Antes: olhe os headers que a sua API devolve hoje (Git Bash)
curl -I http://localhost:3000/health
```

```ts
import express from "express";
import helmet from "helmet";

const app = express();
app.use(helmet()); // deve vir cedo, antes das rotas

app.get("/products", (req, res) => {
  res.json([{ id: 1, name: "Caneta" }]);
});

app.listen(3000);
```

🧪 **Experimente:** rode o `curl -I` com e sem o Helmet e compare. Quais headers apareceram? Qual sumiu?

🤔 **Pense:**
- Por que esconder o `X-Powered-By: Express` ajuda? Isso é segurança de verdade ou só "dificultar o reconhecimento"? (Pense na fase de *reconnaissance* de um pentest.)
- Escolha **dois** headers que o Helmet adicionou e explique, com suas palavras, contra o que cada um protege.

📖 [Helmet: documentação](https://helmetjs.github.io/) e [OWASP: HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)

---

## 2. Conceito: o que é CORS (e o que ele NÃO é)

**Same-Origin Policy:** o **navegador** impede que o JavaScript de um site (origem A) leia respostas de outra origem (B). Origem = protocolo + domínio + porta: `http://localhost:5500` e `http://localhost:3000` são origens **diferentes**.

**CORS** é o servidor B dizendo ao navegador: "pode deixar a origem A ler minhas respostas".

⚠️ **O mal-entendido mais comum:** CORS **não protege a sua API** contra `curl`, Thunder Client, Postman ou scripts. Quem aplica o CORS é o **navegador**. Ele protege os **usuários** contra sites maliciosos que tentam usar a sessão deles.

📖 [MDN: CORS](https://developer.mozilla.org/pt-BR/docs/Web/HTTP/CORS) (leia também sobre *preflight* e o método `OPTIONS`)

---

## 3. Exemplo B: vendo o CORS acontecer

Crie uma pasta fora do projeto com este `index.html`:

```html
<!doctype html>
<button onclick="callApi()">Chamar API</button>
<pre id="out"></pre>
<script>
  async function callApi() {
    try {
      const res = await fetch("http://localhost:3000/health");
      document.getElementById("out").textContent = await res.text();
    } catch (err) {
      document.getElementById("out").textContent = "Bloqueado: " + err;
    }
  }
</script>
```

Sirva a página em **outra porta** (o Python já está instalado):
```bash
python -m http.server 5500
```
Abra `http://localhost:5500`, clique no botão e abra o **DevTools (F12) → Console e Network**.

Configuração do pacote `cors` (exemplo com origens fixas):
```ts
import cors from "cors";

app.use(cors({ origin: ["http://localhost:5173"] })); // só essa origem pode ler as respostas
```

🧪 **Experimente:**
- Sem o pacote `cors`: o que aparece no console? A requisição **chegou** na sua API? (Olhe o log da Missão 2!) O que isso revela sobre quem bloqueia?
- Coloque `http://localhost:5500` na lista. Funciona?
- Teste `cors()` sem opções. Quem passa a poder ler? Por que isso é perigoso numa API com login?

🤔 **Pense:** `CORS_ORIGINS` vem do `.env` como **uma string**. Como transformar `"http://a.com,http://b.com"` numa lista? E se tiver espaço depois da vírgula?

📖 [cors no npm](https://www.npmjs.com/package/cors) (seção *Configuration Options*)

---

## 4. Exemplo C: rate limiting

```ts
import express from "express";
import { rateLimit } from "express-rate-limit";

const app = express();

const searchLimiter = rateLimit({
  windowMs: 60 * 1000, // janela de 1 minuto
  limit: 3,            // 3 requisições por janela, por IP
  standardHeaders: "draft-8",
  legacyHeaders: false,
});

app.get("/search", searchLimiter, (req, res) => {
  // ☝️ middleware aplicado em UMA rota só
  res.json({ results: [] });
});

app.listen(3000);
```

🧪 **Experimente:** chame `/search` 4 vezes seguidas. Qual o status da 4ª? Quais headers novos aparecem na resposta? Como o cliente sabe **quando** pode tentar de novo?

🤔 **Pense:**
- A resposta padrão do 429 é texto. Como fazer ela sair no **mesmo formato de erro JSON** da Missão 3? (Procure a opção `handler` ou `message`.)
- O limitador guarda as contagens **na memória** do processo. O que acontece se a API reiniciar? E se rodarem 3 cópias da API ao mesmo tempo? (Pesquise *store* e Redis. Só precisa saber explicar.)
- ⚠️ Atrás de um proxy (como no deploy da Missão 8), o IP que chega pode ser **o do proxy**, igual para todo mundo. Procure `trust proxy` em 📖 [Express: behind proxies](https://expressjs.com/en/guide/behind-proxies.html).
- Nos **testes**, o rate limit vai atrapalhar (você faz muitos logins). Como resolver sem desligar a proteção em produção?

📖 [express-rate-limit: documentação](https://express-rate-limit.mintlify.app/) e [OWASP: Blocking Brute Force Attacks](https://owasp.org/www-community/controls/Blocking_Brute_Force_Attacks)

---

## 5. Conceito: por que access token + refresh token?

O problema da Missão 5: um JWT roubado vale até **expirar**, e você não tem como cancelá-lo, porque o servidor não guarda nada.

| | Access token (JWT) | Refresh token |
|---|---|---|
| Duração | curta (15 min) | longa (7 dias) |
| Para que serve | chamar `/tasks` etc. | **só** para pedir um par novo em `/auth/refresh` |
| Servidor guarda? | não (verifica a assinatura) | **sim, no banco**, e pode revogar |
| Se for roubado | dano por no máximo 15 min | dá para revogar, e a rotação ajuda a detectar |

**Rotação:** a cada `/auth/refresh`, o refresh token usado é **invalidado** e um novo é emitido. Assim, um token roubado só funciona **uma** vez.

📖 [OWASP: JSON Web Token Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_Cheat_Sheet.html) e [Auth0: Refresh Token Rotation](https://auth0.com/docs/secure/tokens/refresh-tokens/refresh-token-rotation)

---

## 6. Exemplo D: gerando um token aleatório e guardando o hash

O refresh token **não precisa** ser JWT. Pode ser só um valor aleatório forte:

```ts
import { randomBytes, createHash } from "node:crypto";

// Exemplo: código de convite de uma loja
const inviteCode = randomBytes(32).toString("hex"); // vai para o cliente
const inviteHash = createHash("sha256").update(inviteCode).digest("hex"); // vai para o banco

console.log({ inviteCode, inviteHash });

// Para conferir depois: recalcula o hash do que o cliente mandou e procura no banco
const received = inviteCode;
const receivedHash = createHash("sha256").update(received).digest("hex");
console.log(receivedHash === inviteHash); // true
```

🤔 **Pense:**
- Na Missão 5 eu disse que SHA-256 é **ruim** para senha. Por que aqui ele é **aceitável**? (Dica: compare a "adivinhabilidade" de `minhaSenha123` com 32 bytes aleatórios. Pesquise **entropia**.)
- Se alguém roubar a tabela `refresh_tokens`, o que consegue fazer com os hashes?
- Que colunas a tabela precisa? Pense em: dono, hash, quando expira e se já foi usado ou revogado.
- O logout deve apagar a linha ou marcar como revogada? O que cada opção permite investigar depois de um incidente?

📖 [Node.js: crypto.randomBytes](https://nodejs.org/api/crypto.html#cryptorandombytessize-callback)

---

## 7. Exemplo E: limite de tamanho do body

```ts
app.use(express.json({ limit: "1kb" })); // exemplo bem pequeno para testar
```

🧪 **Experimente:** mande um JSON com um texto de 2 mil caracteres. Qual status volta? Ele sai no seu formato JSON de erro? Dê `console.log(err)` no errorHandler e procure o `type`.

🤔 **Pense:** contra que tipo de ataque esse limite protege? (Pesquise *DoS* e *resource exhaustion*. Pense em memória e CPU do servidor.)

---

## 8. Erros comuns

| Sintoma | Causa provável |
|---|---|
| CORS bloqueado mesmo com a origem na lista | Barra no final (`http://localhost:5500/`), porta diferente, ou `http` × `https` |
| CORS "funciona" no Thunder Client e não no navegador | Normal: só o navegador aplica CORS |
| Todo mundo leva 429 ao mesmo tempo (no deploy) | Atrás de proxy, sem `trust proxy` configurado |
| Testes falham com 429 | O rate limit está contando os logins dos testes |
| Refresh antigo ainda funciona depois do refresh | Faltou invalidar o token usado (rotação) |
| Logout "não funciona" | Você revogou o refresh, mas o access token ainda vale até expirar (isso é esperado!) |

---

## 9. Perguntas-guia (sem resposta)

1. Por que o rate limit do login é mais rígido que o geral?
2. Depois do logout, o access token ainda funciona por alguns minutos. Isso é um bug ou uma troca consciente? Como explicaria isso numa entrevista?
3. O que acontece se alguém usar um refresh token **já usado**? Isso pode indicar roubo? O que seria uma reação segura? (Pesquise *refresh token reuse detection*.)
4. Onde o **frontend** deveria guardar cada token? (Pesquise `localStorage` × cookie `httpOnly` e o risco de XSS. Só precisa saber discutir.)

## Checklist
- [ ] Helmet ativo e `X-Powered-By` sumiu
- [ ] CORS lendo as origens do `.env`; testado com a página na porta 5500
- [ ] Login: 6ª tentativa em 15 min → 429 em JSON
- [ ] Rate limit geral configurado e justificado
- [ ] Body grande → 413 em JSON
- [ ] Access token de 15 min + refresh token de 7 dias
- [ ] `/auth/refresh` com rotação, e refresh reutilizado → 401
- [ ] `/auth/logout` revoga
- [ ] Refresh tokens salvos só como hash
- [ ] Testes novos para cada item acima, e `pnpm test` passando

## 🎤 Na revisão, prepare-se para explicar
- O que é CORS, quem o aplica, e por que ele não protege contra `curl`.
- O fluxo completo: login → token expira → refresh → logout.
- Por que SHA-256 serve para o refresh token mas não para a senha.

---

## 📋 Enunciado completo da missão

> **Contexto:** antes do lançamento, uma auditoria de segurança analisou a API e entregou um relatório com **5 achados**. A missão é corrigir cada um e **provar** a correção com um teste.
>
> **Por que fazer assim:** cada achado é um problema real e comum em APIs. Corrigir e explicar esses pontos é exatamente o que se espera de alguém que estuda desenvolvimento e cybersecurity ao mesmo tempo.

**Sua tarefa:** corrigir os achados abaixo na API da Missão 6, com um teste automatizado para cada correção.

### Relatório da auditoria

| # | Achado | Risco | Correção esperada |
|---|---|---|---|
| 1 | A resposta revela `X-Powered-By: Express` e não tem headers de segurança | facilita o reconhecimento e ataques no navegador | Helmet ativo; o `X-Powered-By` some |
| 2 | O frontend web (outra origem) não consegue chamar a API, e alguém sugeriu "liberar tudo" no CORS | liberar todas as origens expõe os usuários | CORS liberado **só** para as origens de `CORS_ORIGINS` (`.env`) |
| 3 | O login aceita tentativas ilimitadas | força bruta de senhas | no máximo 5 tentativas a cada 15 min por IP, e a 6ª dá **429** em JSON; mais um limite geral, mais folgado, para a API toda |
| 4 | A API aceita corpos de qualquer tamanho | consumo de memória (DoS) | limite de tamanho (ex.: 10 kb), e acima disso **413** em JSON |
| 5 | O token dura muito e não pode ser revogado | um token roubado vale até expirar | access token de 15 min + refresh token de 7 dias, com rotação e logout |

### Rotas novas (achado 5)

| Método e rota | Corpo enviado | Resposta de sucesso |
|---|---|---|
| `POST /auth/login` (alterada) | igual à Missão 5 | **200** `{ "accessToken": "...", "refreshToken": "..." }` |
| `POST /auth/refresh` | `{ "refreshToken": "..." }` | **200** com um **par novo**; o refresh usado deixa de valer |
| `POST /auth/logout` | `{ "refreshToken": "..." }` | **204**; o refresh é revogado |

| Situação | Resposta esperada |
|---|---|
| Refresh inexistente, expirado, revogado ou **já usado** | **401** |
| Access token expirado | **401** (o cliente usa o refresh para conseguir outro) |

### Regras
- O refresh token é um valor aleatório forte, guardado no banco **só como hash**, com data de expiração.
- O rate limit não pode quebrar a suíte de testes, e também não pode ser desligado em produção.

### Entrega
- Cada achado corrigido, com pelo menos um teste novo, e `pnpm test` passando.
- O teste do CORS na página servida na porta 5500 (seção 3), antes e depois da correção.
- O checklist da seção 9 completo.
