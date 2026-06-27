---
name: qualidade
description: >-
  Esquadrão de Qualidade — roda uma revisão multi-agente padronizada da mudança
  atual (ou de um alvo dado) em QUALQUER projeto do usuário. Dispara revisores
  especialistas em paralelo (segurança, corretude) contra réguas portáteis e
  sintetiza um relatório único com severidade. Use SEMPRE que o usuário pedir
  para "revisar qualidade", "revisão completa", "está pronto pra entregar /
  deploy?", "passa o esquadrão", ou antes de um commit / entrega importante.
  Acione mesmo sem a palavra "skill".
---

# Esquadrão de Qualidade

Revisão de qualidade consistente entre todos os projetos do dono. Em vez de cada
projeto reinventar "o que é bom", esta skill aplica a mesma régua portátil em
qualquer um, via revisores especialistas que rodam em paralelo.

As réguas (fonte da verdade) ficam em `.claude/quality/`:
- `seguranca.md` — risco de segurança
- `correcao.md` — bugs e robustez

Os revisores são agentes do projeto em `.claude/agents/`:
- `revisor-seguranca`
- `revisor-qualidade`

## Como rodar

### 1. Defina o escopo
Padrão: a **mudança atual** (working tree). Rode `git status` / `git diff HEAD`
para ver o que mudou. Se o usuário apontar um arquivo, pasta ou branch, use isso.
Se não houver git ou mudança, pergunte o alvo (ou reveja o projeto inteiro se
ele pedir).

### 2. Detecte a stack
Olhe os arquivos do alvo para saber a stack (Next/TS, Python/RAG, etc.). Isso
decide as notas por stack que cada revisor aplica — e, no futuro, quais
revisores fazem sentido (ex: design só em projeto com UI).

### 3. Dispare os revisores EM PARALELO
Use a ferramenta Agent para chamar `revisor-seguranca` e `revisor-qualidade`
**na mesma mensagem** (rodam concorrentes). Passe a cada um o escopo definido
(o diff ou o caminho). Cada um lê sua régua, audita e devolve achados
estruturados.

> Se os agentes nomeados ainda não estiverem registrados nesta sessão (skill /
> agentes recém-criados exigem reiniciar o Claude Code), use `general-purpose` e
> instrua cada um a ler a régua correspondente e seguir o mesmo formato.

### 4. Sintetize um relatório único
Junte os achados num relatório padronizado — a MESMA cara em todo projeto:

```
# Esquadrão de Qualidade — <projeto> (<escopo>)

Segurança   🔴 X  🟠 Y  🟢 Z
Corretude   🔴 X  🟠 Y  🟢 Z
─────────────────────────────
Veredito: PRONTO ✅ / AJUSTAR ⚠️ / NÃO ENTREGAR ❌

## 🔴 Bloqueadores (corrigir antes de seguir)
- [seção] arquivo:linha — o que é → correção

## 🟠 Importantes
- ...

## 🟢 Boas práticas (opcional)
- ...

## A verificar fora do código
- ...
```

Regras do veredito:
- Qualquer 🔴 → NÃO ENTREGAR.
- Só 🟠 → AJUSTAR (liste o que falta).
- Só 🟢 ou nada → PRONTO.
- Sempre separe achados NOVOS dos PRÉ-EXISTENTES. Priorize os novos.
- Não invente problema pra parecer útil. Se está limpo, diga com clareza.

## Crescer o esquadrão (depois do piloto)
Próximos revisores a adicionar como agente + régua: `revisor-design`
(consistência de UI/UX), `revisor-docs` (README/docs), `revisor-testes`
(cobertura), `revisor-entrega-fiap` (requisitos de entrega acadêmica). Cada um
segue o mesmo molde: uma régua em `quality/`, um agente em `agents/`, e entra no
passo 3 desta skill conforme a stack.
