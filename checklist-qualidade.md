# Checklist de qualidade antes de executar

Use esta lista antes de dar ao agente o ok para começar.

Cinco minutos agora. Horas economizadas depois.

---

## Checklist do PRD

**Problem Statement**
- [ ] Descreve o problema, não a solução
- [ ] Tem menos de 3 frases
- [ ] Diz por que importa agora (urgência, consequência, contexto)

**Solution**
- [ ] Descreve comportamento, não implementação
- [ ] Não menciona tecnologias específicas (a menos que sejam restrições reais)
- [ ] Alguém não técnico consegue entendê-la

**User Stories**
- [ ] Têm o formato: Como / Quando / Então
- [ ] Há 6 ou menos (se houver mais, provavelmente são duas features)
- [ ] Cada uma descreve uma ação concreta, não um estado vago

**Constraints**
- [ ] São restrições reais, não preferências
- [ ] Se uma for violada, o resultado é inválido independentemente do resto
- [ ] Se não houver restrições reais, a seção está vazia (não preencha com obviedades)

**Acceptance Criteria**
- [ ] Cada critério pode passar ou falhar — há uma ação e um resultado observável
- [ ] Não há critérios vagos: "funciona corretamente", "é intuitivo", "é rápido"
- [ ] Cobrem os fluxos principais E os fluxos de erro
- [ ] São verificáveis manualmente sem precisar ler o código

**Out of Scope**
- [ ] Tem pelo menos 3 entradas
- [ ] Inclui as coisas mais óbvias que alguém poderia assumir que entram
- [ ] Cada entrada especifica quando ou onde vai (fase 2, issue separado, fora do escopo)

**Assumptions**
- [ ] Refletem o estado real do sistema que o agente vai encontrar
- [ ] Cobrem: tecnologias existentes, esquemas de dados, presença/ausência de testes
- [ ] Não são obviedades — são coisas que, se o agente as assumir errado, o resultado está errado
- [ ] Alguém que não conheça o projeto as entenderia

**Implementation Notes**
- [ ] Estão marcadas como sugestões ("considere", "avalie"), não como instruções
- [ ] Se não houver sugestões relevantes, a seção não existe (não se preenche por preencher)

**Comprimento total**
- [ ] O PRD completo tem menos de 500 palavras
- [ ] Se tiver mais: há duas features misturadas? há implementação em vez de comportamento?

---

## Checklist dos issues

**Cada issue tem:**
- [ ] Referência ao PRD pai (número do issue ou link)
- [ ] Descrição de comportamento, não de implementação
- [ ] Critérios de aceitação específicos do issue (subconjunto do PRD ou mais específicos)
- [ ] Assumptions relevantes para este issue concreto
- [ ] Blocking relationships documentadas (o que o bloqueia, o que ele bloqueia)
- [ ] Instrução de fechamento: "Quando terminar, comente com um resumo de decisões e feche o issue"

**O board tem:**
- [ ] O tracer bullet (o mais incerto) identificado e primeiro na fila
- [ ] Issues ordenados conforme blocking relationships
- [ ] Issues que podem ser executados em paralelo identificados

---

## Checklist da constitution

- [ ] Technology Standards: todas as tecnologias ativas do projeto estão listadas
- [ ] Security Requirements: as restrições de segurança inegociáveis estão explícitas
- [ ] Performance & Scalability: há pelo menos um requisito de desempenho com número concreto
- [ ] Coding Standards: as convenções mais importantes estão capturadas
- [ ] Compliance & Governance: se há usuários reais, os requisitos legais estão aqui

**Validação:**
- [ ] O agente consegue gerar uma spec sem contradizer a constitution
- [ ] Se o agente propõe algo que viola a constitution, é detectado antes de executar

---

## Checklist pré-QA

Antes de executar o plano de QA, verifique:

- [ ] Todos os issues do board estão fechados com comentário de resumo
- [ ] O código produzido foi lido (não auditado — lido) por pelo menos uma pessoa
- [ ] Os critérios de aceitação do PRD estão todos contemplados em pelo menos um issue
- [ ] As decisões técnicas inesperadas do agente foram revisadas e aceitas

---

## Checklist pós-QA

- [ ] Todos os critérios de aceitação do PRD passam
- [ ] Os fluxos de erro funcionam como especificado
- [ ] Os casos limite identificados durante o grilling estão verificados
- [ ] O que está em Out of Scope continua sem ser implementado
- [ ] Os novos issues gerados no QA estão no board para o próximo ciclo

---

## A pergunta mais importante

Antes de qualquer checklist, uma única pergunta:

**Se o agente lesse apenas este documento, saberia o que precisa ser verdade quando terminar, e saberia quando terminou?**

Se a resposta for não — se houver ambiguidade sobre o comportamento esperado ou sobre os critérios de finalização — o documento não está pronto.

Não há checklist que substitua essa pergunta.

---

*Recurso do ebook [Spec-Driven Development](https://dominicode.com/spec-driven-development) — DominiCode*
