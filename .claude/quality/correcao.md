# Padrão de Correção (bugs & robustez) — régua portátil

> Régua usada pelo agente `revisor-qualidade` e pela skill `/qualidade`. Foca em
> CORRETUDE: bugs, casos não tratados, robustez. Não é sobre estilo nem
> segurança (essa é a `seguranca.md`).
>
> **Severidade:** 🔴 quebra/erro em produção · 🟠 bug em caso de borda ·
> 🟢 fragilidade/risco futuro.
>
> Régua extraída das armadilhas reais do projeto Vyta (skill
> `detectar-problemas`), generalizada para qualquer stack.

## Princípios universais

### 1. Tratamento de erro
- 🔴 Chamada externa (API, banco, fetch, arquivo) sem `try/catch` ou sem tratar
  o `error`/`null` da resposta. Resposta de Supabase/fetch com `error` ignorado.
- 🔴 Rota de API sem `try/catch` devolvendo status adequado em falha.
- 🟠 Erro engolido silenciosamente (catch vazio) — ou loga, ou trata, não some.

### 2. Null / undefined safety
- 🔴 Acesso encadeado (`data.x.y`) sem garantir que o caminho existe. Resposta
  de API/banco usada antes de checar `null`/`error`.
- 🟠 Índice de array, `.find()`, `JSON.parse`, conversão numérica sem tratar o
  caso de falha/vazio.

### 3. Assíncrono
- 🔴 `await` faltando em chamada assíncrona; `Promise` criada e não aguardada
  nem tratada (`.catch`).
- 🟠 Condição de corrida: estado atualizado por duas operações concorrentes sem
  ordenação.

### 4. Estados de UI: carregando / vazio / erro
- 🟠 Toda tela/fluxo que busca dado precisa dos três estados: carregando, vazio
  e erro. Faltar um é bug de UX.

### 5. Casos de borda
- 🟠 Entrada vazia, lista de zero itens, número 0/negativo, string muito longa,
  unicode, divisão por zero, off-by-one em paginação/loop.

### 6. Recursos
- 🟠 Recurso aberto e não fechado (arquivo, conexão, listener, timer,
  `URL.createObjectURL`). Em React, efeito sem cleanup quando precisa.

### 7. Tipos
- 🟠 `any` mascarando bug (projetos TS proíbem `any` — usar `unknown` +
  narrowing ou tipo próprio).

## Notas por stack

### React / Next.js (TS)
- `useEffect` sem array de deps, ou com dep faltando.
- `setState` síncrono dentro de `useEffect` (`react-hooks/set-state-in-effect`)
  — re-disparar animação via `key`/CSS, não `setState` no efeito.
- `key` de lista ausente ou usando índice de forma instável.
- Os portões (têm que passar): `npx tsc --noEmit` limpo · `npx eslint src`
  (NUNCA `eslint .` — varre `.next/` e gera milhares de falsos positivos) ·
  `npm run build` exit 0 (é o que o Vercel roda) · `npm audit`.
- Build local antes de commit seletivo: import transitivo de arquivo untracked
  quebra o build remoto com `Module not found`.

### Python
- Exceção genérica (`except Exception: pass`) que esconde erro.
- Mutável como default de argumento (`def f(x=[])`).
- Recurso sem `with` (arquivo/conexão).
- Portões: o linter/typechecker do projeto (ruff/flake8, mypy se houver) e os
  testes (`pytest`) passando.

## Como o revisor deve reportar
Para cada achado: **severidade**, **arquivo:linha**, **o que é**, **a correção
sugerida**. Separe achados NOVOS dos PRÉ-EXISTENTES (dívida antiga) e priorize
os novos. Não proponha varrer toda a dívida de uma vez. Se está limpo, diga —
não invente problema.
