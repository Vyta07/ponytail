# Padrão de Segurança — régua portátil

> Régua de revisão de segurança usada pelo agente `revisor-seguranca` e pela
> skill `/qualidade`. Vale para QUALQUER projeto (web TS/Next, Python/RAG, etc.).
> Princípios universais primeiro; notas por stack no fim.
>
> **Severidade:** 🔴 crítico (bloqueia deploy) · 🟠 importante (corrigir antes
> de entregar) · 🟢 boa prática (dívida aceitável, registrar).
>
> Esta régua nasceu das lições reais do dono dos projetos (ver histórico do
> `SEGURANCA.md` do Novaflix). É a fonte da verdade — mexer aqui muda o
> comportamento dos revisores. Atualize quando aprender algo novo.

## Princípios universais

### 1. Segredos e variáveis de ambiente
- 🔴 Nenhuma chave/segredo/token hardcoded no código. Só `process.env` /
  `os.environ`. Chave de serviço (service-role, secret key) **nunca** no bundle
  do client — só no servidor.
- 🔴 Segredo que vazou (colado em chat, commit, log) está comprometido:
  rotacionar e revogar o antigo, não só remover do código.
- 🔴 `.env*` no `.gitignore`. Conferir que nenhum `.env` real está versionado.
- 🟠 Separar chave pública (anon/publishable) da privada (service/secret). O
  client só enxerga a pública.

### 2. Autenticação e autorização
- 🔴 Toda rota/ação que lê ou grava dado do usuário valida **login no
  servidor** — nunca confie em gate só no client.
- 🔴 **Posse (ownership):** o usuário só acessa o próprio dado
  (`.eq('user_id', user.id)` no Supabase; filtro equivalente em qualquer ORM).
  Um usuário não pode ler/editar recurso de outro.
- 🔴 Row-Level Security (RLS) ativa nas tabelas sensíveis; `anon` não lê/grava
  dado de todos. Leitura pública (se houver) via service-role no servidor, com
  RLS fechada pro client.
- 🟠 Gate de admin server-side em TODA rota/ação admin (não só na UI). Para
  escala, role/flag no banco em vez de lista de e-mails em env.

### 3. Validação server-side (nunca confie no client)
- 🔴 Validação que protege regra de negócio ou custo TEM que existir no
  servidor. Só no client é burlável:
  - Preço de compra: definido no servidor, não vem do client.
  - Limite de plano: imposto no servidor/webhook.
  - Tipo/tamanho de upload: limite real nas políticas do storage/servidor (a
    checagem no client é só UX).
- 🟠 Sanitizar/validar todo input que vira query, comando, caminho de arquivo
  ou HTML (SQL injection, command injection, path traversal, XSS).

### 4. Rate-limiting e abuso
- 🔴 Endpoint força-brutável (senha, login, token curto) precisa de limite de
  tentativas + lockout. Token longo (32 bytes) ajuda, mas não substitui o
  limite.
- 🟠 Endpoint que gera custo (chamada de LLM/IA, e-mail, processamento pesado)
  precisa de teto por usuário/IP — senão um logado dispara custo ilimitado.

### 5. Logs
- 🔴 Nenhum `console.log`/`print`/logger imprimindo chave, token, senha ou dado
  sensível. Senha nunca em texto plano em log.

### 6. Superfície pública e exposição de dados
- 🔴 Dado sensível só chega ao client **depois** da autorização. Ex: não enviar
  o objeto de config inteiro (que contém a senha) antes do desbloqueio.
- 🟠 Rotas privadas/admin com `noindex`. Não servir ferramental/lixo de dev em
  `public/`.

### 7. Integrações e webhooks
- 🔴 Webhook valida a **assinatura** do remetente antes de processar.
- 🟠 Webhook **idempotente** — ignora evento já processado (por `event.id` ou id
  da transação) pra não duplicar efeito.
- 🟠 Job agendado/cron protegido por segredo (`CRON_SECRET` + `Authorization:
  Bearer`); sem ele → 401/503. Cron costuma disparar ação destrutiva.

### 8. Headers de segurança (apps web)
- 🟠 Definir CSP, HSTS, `X-Content-Type-Options`, `Referrer-Policy`,
  `X-Frame-Options`/`frame-ancestors`. ⚠️ Ao montar CSP, não quebrar iframes
  legítimos (YouTube, preview, etc.).
- 🟢 Evitar `access_token` em query string (vaza em histórico, `Referer`, logs);
  preferir cookie assinado quando der.

### 9. Privacidade / LGPD
- 🟠 Mapear dado pessoal armazenado (nome, foto, e-mail, dado clínico). Definir
  retenção e garantir que a exclusão (de conta/recurso) apague tudo: linha,
  assets no storage, dados de pagamento.
- 🟢 Aviso de privacidade/consentimento ao coletar dado pessoal.

### 10. Dependências
- 🟢 `npm audit` / `pip-audit` sem vulnerabilidade crítica conhecida; manter
  dependências atualizadas, sobretudo ao adicionar uma nova.

## Notas por stack

### Next.js + Supabase (TS)
- Cliente service-role marcado server-only (`import 'server-only'` ou só em
  route handlers/server actions) — nunca importado por componente client.
- RLS + políticas de bucket aplicadas no projeto real (não só no SQL local).
- Headers via `headers()` no `next.config.ts`.
- Em Next 16 o middleware é `proxy.ts` (não `middleware.ts`).

### Python / RAG / IA
- Chave de API (Gemini/Groq/OpenAI) só em env, carregada no servidor; nunca no
  código nem em notebook commitado.
- Prompt injection: input do usuário que entra no prompt do LLM pode tentar
  sequestrar instruções — não dar ao LLM poder de executar ação destrutiva sem
  validação.
- Arquivo enviado pra RAG: validar tipo/tamanho; cuidado com path traversal ao
  salvar.

## Como o revisor deve reportar
Para cada achado: **severidade**, **arquivo:linha**, **o que é**, **por que é
risco**, **como corrigir**. Separe achados NOVOS (introduzidos na mudança) dos
PRÉ-EXISTENTES. Não invente risco — se está seguro, diga que está limpo.
