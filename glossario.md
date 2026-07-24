# Glossário SDD

Os termos que aparecem no ebook, em ordem de aparição lógica.

---

**Vibe Coding**
Forma de trabalhar com IA em que você descreve o que quer em linhas gerais e o agente decide o quê e como construir. Eficaz para projetos pequenos ou exploração inicial. Se degrada quando o projeto cresce e não há um artefato de referência compartilhado.

---

**Spec-Driven Development (SDD)**
Metodologia em que a especificação de comportamento é o artefato primário do projeto. O código implementa a spec. Os testes verificam a spec. A spec descreve o que precisa ser verdade, não como implementá-lo.

---

**Spec**
Documento que descreve o comportamento esperado de uma feature ou componente. Descreve o que o sistema faz e o que precisa ser verdade quando o trabalho estiver feito. Não descreve como implementá-lo. Vive no repositório, é versionada com git, e é mantida atualizada com o projeto.

---

**PRD (Product Requirements Document)**
O nome formal da spec no contexto de SDD. Tem oito seções: Problem Statement, Solution, User Stories, Constraints, Acceptance Criteria, Out of Scope, Assumptions e Implementation Notes. Target de comprimento: ~500 palavras.

---

**Artefato**
Algo que existe de forma independente do processo que o gerou e que sobrevive à conversa. O código é um artefato. A spec é um artefato. Os artefatos não dependem da memória de ninguém para manter seu valor.

---

**Grilling**
Sessão de perguntas antes de escrever o PRD. O agente faz perguntas sobre o comportamento esperado da feature. O humano responde. O objetivo é descobrir as lacunas antes de que o agente as preencha com suas suposições durante a implementação.

---

**Acceptance Criteria**
Os critérios que definem quando o trabalho está feito. Cada um tem que poder passar ou falhar. Descrevem um input ou condição e um output ou comportamento observável. "Funciona corretamente" não é um critério de aceitação — não pode falhar.

---

**Out of Scope**
Seção do PRD que lista explicitamente o que não entra nesta spec. Sem esta seção, o agente implementa tudo o que for razoavelmente relacionado com a feature. Com ela, os limites são claros e verificáveis.

---

**Assumptions**
Seção do PRD que documenta o que se dá por certo sobre o estado atual do sistema: tecnologias existentes, esquemas de dados, presença ou ausência de testes. Se uma assumption é incorreta, todo o código gerado pode estar mal alinhado com o sistema real.

---

**Constitution**
Arquivo que captura os princípios técnicos do projeto: quais tecnologias estão aprovadas, quais restrições de segurança são inegociáveis, quais padrões de código devem ser seguidos. O agente a aplica automaticamente em tudo o que gera. Não confundir com CLAUDE.md, que contém instruções de comportamento.

---

**Vertical Slice**
Issue que implementa algo completo de ponta a ponta: interface, lógica e dados, se aplicável. Quando está feito, há algo verificável. Contraste com a divisão por camadas (issue de frontend + issue de backend), onde nada é verificável até que todos estejam feitos.

---

**Tracer Bullet**
O primeiro issue do board. Corresponde ao unknown mais arriscado ou incerto do projeto: o que tem mais probabilidade de mudar o plano se acabar não sendo tecnicamente viável da forma imaginada. Se algo vai quebrar as assumptions do PRD, é melhor descobrir no issue número um.

---

**Blocking Relationship**
Dependência de sequência entre issues: um issue não pode começar até que outro esteja concluído. Documentar blocking relationships permite identificar quais issues podem ser executados em paralelo e quais não.

---

**Ralph Loop**
Padrão de execution loop em que o agente circula por todos os issues do board de forma autônoma até que não sobrem mais. Eficaz para issues bem definidos em domínios conhecidos. Arriscado para issues com lógica de negócio complexa ou assumptions difíceis de articular.

---

**GSD (Get Shit Done)**
Padrão de gestão de contexto entre sessões. Ao final de cada sessão, o agente documenta o estado: o que foi concluído, o que está em progresso, o que está pendente, quais decisões foram tomadas. No início da próxima sessão, o agente lê esse estado e continua de onde parou.

---

**BMAD (Boilerplate-Minimum Agentic Development)**
Framework de orquestração para projetos com múltiplos agentes especializados trabalhando em paralelo. Cada agente tem um papel definido (research, especificação, implementação, QA) e um formato de artefato que produz para o próximo agente na cadeia.

---

**Greenfield**
Projeto que começa do zero. Sem código existente, sem decisões tomadas, sem dívida técnica. O contexto ideal para aplicar SDD desde o primeiro dia com constitution, specs e issues antes de escrever uma linha de código.

---

**Brownfield**
Projeto existente ao qual se adiciona SDD. A abordagem correta é adoção gradual: especificar para frente (as features novas) e documentar o existente quando se toca, não tentar especificar tudo o que já existe antes de começar.

---

**Living Spec**
Spec que o sistema atualiza automaticamente à medida que o código muda. Contraste com a spec estática, que é atualizada manualmente. Plataformas como Intent (Augment Code) e Kiro implementam este modelo. Representa a direção futura do ecossistema SDD.

---

**Spec Theater**
Antipadrão em que os artefatos SDD existem mas ninguém os usa como ferramenta de pensamento. Os PRDs são escritos para cumprir o processo, não para pensar. Os issues são fechados sem verificar os critérios. O resultado é uma equipe com processo mas sem o benefício do processo.

---

**openSpec**
Formato leve de spec para projetos existentes ou contextos onde o SpecKit é overhead desnecessário. Quatro seções mínimas: O que faz, O que não faz, Critérios de aceitação, Assumptions. Sem instalação, sem estrutura de diretórios nova. O mesmo método, menos cerimônia.

---

**GitHub SpecKit**
Ferramenta open source para implementar SDD com estrutura formal. Inclui comandos (`/speckit.specify`, `/speckit.plan`, `/speckit.task`, `/speckit.implement`, `/speckit.validate`) e comandos de qualidade (`/speckit.clarify`, `/speckit.analyze`, `/speckit.checklist`). Suporte para mais de 20 plataformas de agentes.

---

*Recurso do ebook [Spec-Driven Development](https://dominicode.com/spec-driven-development) — DominiCode*
