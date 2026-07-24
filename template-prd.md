# Template PRD completo

Copie isto. Preencha. Apague as instruções em itálico quando tiver completado cada seção.

Target: menos de 500 palavras para uma feature de tamanho médio.

---

```markdown
# PRD: [Nome da feature]
> Issue #N | Data: YYYY-MM-DD | Estado: draft / aprovado

## Problem Statement
[1-2 frases. O que está quebrado ou o que falta. Por que importa agora.
Não é a solução. É o problema.]

Exemplo:
"O módulo de auth guarda session tokens no localStorage. O Jurídico sinalizou
como risco de compliance. É preciso migrar para httpOnly cookies antes do Q2."

---

## Solution
[O destino, não o caminho. O que precisa ser verdade quando o trabalho
estiver feito, do ponto de vista do usuário ou do sistema.
Sem mencionar tecnologias nem implementação.]

Exemplo:
"Os usuários poderão se autenticar. As sessões persistirão entre recarregamentos.
Um logout invalida a sessão no servidor e no cliente. Os tokens nunca tocam
o JavaScript do frontend."

---

## User Stories
[3-4 histórias no máximo. Formato: Como [papel], quando [ação], então [resultado].
Se você precisar de mais de 6, provavelmente tem duas features misturadas.]

Como [papel],
quando [ação],
então [resultado esperado].

Como [papel],
quando [ação],
então [resultado esperado].

---

## Constraints
[Restrições inegociáveis. Se forem violadas, o resultado é inválido
independentemente do resto. Se você não tiver restrições reais, deixe vazio.]

- [Restrição concreta]
- [Restrição concreta]

---

## Acceptance Criteria
[Cada critério deve poder passar ou falhar. Se não pode falhar, não é um critério.
Formato: ação → resultado observável.]

- [ ] [Input / condição] → [output / comportamento esperado]
- [ ] [Input / condição] → [output / comportamento esperado]
- [ ] [Input / condição] → [output / comportamento esperado]

---

## Out of Scope
[O que explicitamente NÃO entra neste PRD. Mínimo 3 entradas.
Sem isto, o agente implementa tudo o que for relacionado.]

- [Feature relacionada que não entra] — [quando / onde vai]
- [Feature relacionada que não entra] — [quando / onde vai]
- [Feature relacionada que não entra] — [quando / onde vai]

---

## Assumptions ⚠️
[A seção mais crítica. O que você assume sobre o estado atual do sistema.
Se uma assumption estiver errada, todo o downstream está errado.]

- [Estado atual da parte do sistema que vamos tocar]
- [Tecnologias ou bibliotecas que já existem]
- [Esquemas de banco de dados relevantes]
- [Presença ou ausência de testes]

---

## Implementation Notes
[Opcional. Sugestões, não instruções. O agente pode ignorá-las
se tiver uma razão melhor. Use "considere" em vez de "use".]

- Considere [opção A] vs [opção B] conforme [critério]
```

---

## Checklist rápido antes de aprovar

- [ ] Tem menos de 500 palavras?
- [ ] A seção Solution descreve comportamento, não implementação?
- [ ] Os Acceptance Criteria podem passar ou falhar?
- [ ] O Out of Scope tem pelo menos 3 entradas?
- [ ] As Assumptions refletem o estado real do sistema?
- [ ] As Implementation Notes estão marcadas como sugestões?

---

## Notas de uso

**Problem Statement vs Solution**
O Problem Statement descreve o presente. A Solution descreve o futuro. Se a sua Solution menciona por que o problema existe, está na seção errada.

**Constraints vs Acceptance Criteria**
As Constraints são as regras do jogo — o que não pode ser violado sob nenhuma circunstância. Os Acceptance Criteria são a verificação — como você sabe que o trabalho está feito. Não são a mesma coisa.

**O grilling antes de escrever**
Antes de completar este template, peça ao agente que faça perguntas a você:
*"Vou construir [X]. Antes de escrever o PRD, me faça todas as perguntas que precisar para entender o comportamento esperado. Mínimo 10 perguntas."*
Responda as perguntas e depois complete o template. A qualidade do PRD melhora notavelmente.

**Onde guardar o PRD**
GitHub Issues: um issue por PRD, título `[PRD] Nome da feature`.
SpecKit: `specs/nome-feature/spec.md`.
openSpec: onde fizer sentido para o seu projeto, de forma consistente.

---

*Recurso do ebook [Spec-Driven Development](https://dominicode.com/spec-driven-development) — DominiCode*
