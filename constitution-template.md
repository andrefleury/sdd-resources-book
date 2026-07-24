# Constitution — Template e exemplo real

A constitution vive em `.specify/memory/constitution.md` se você usa SpecKit.
Se não, pode viver em qualquer lugar do repositório — o importante é que o agente a leia no início de cada sessão.

---

## O template

```markdown
# Constitution — [Nome do projeto]

## Technology Standards
[As plataformas, frameworks e stacks aprovados para o projeto.
O agente não propõe alternativas a estas tecnologias sem justificativa explícita.]

- Backend: [runtime + versão]
- Frontend: [framework + bibliotecas principais]
- Banco de dados: [sistema + ORM se aplicável]
- Auth: [sistema de autenticação]
- Deploy: [plataforma + ambiente]
- Outros serviços: [email, pagamentos, storage, etc.]

---

## Security Requirements
[Restrições de segurança sem exceção. Se a constitution disser,
o agente não pode violá-lo mesmo que seja mais simples.]

- [Restrição de tokens / sessões]
- [Restrição de dados sensíveis / PII]
- [Restrição de segredos no código]
- [Outras restrições de segurança]

---

## Performance & Scalability
[Requisitos de desempenho que o sistema tem que cumprir.
O agente os leva em conta ao desenhar a arquitetura de cada feature.]

- [Tempo de resposta máximo nas operações principais]
- [Usuários concorrentes esperados]
- [Outras restrições de desempenho]

---

## Coding Standards
[Convenções de código do projeto.
Determinam a consistência do código que o agente produz entre sessões.]

- [Cobertura mínima de testes]
- [Convenções de nomenclatura]
- [Restrições de complexidade / tamanho de funções]
- [Regras da linguagem: tipos, null safety, etc.]
- [Outras convenções]

---

## Compliance & Governance
[Regulações, acessibilidade, auditoria.
Para projetos pessoais pode ser mínimo. Para projetos com usuários reais, aqui vão os requisitos legais.]

- [Acessibilidade]
- [Regulações de dados (LGPD, GDPR, CCPA, etc.)]
- [Auditoria]
```

---

## Exemplo real: projeto web moderno

Este é um exemplo de constitution para uma aplicação web com Node.js, Next.js e PostgreSQL. Adapte ao seu stack.

```markdown
# Constitution — AI Spec Builder

## Technology Standards
- Backend: Node.js 20 ou superior
- Frontend: Next.js 16 + React 19 + Tailwind CSS
- Banco de dados: PostgreSQL via Prisma ORM
- Auth: Clerk — não implementar sistemas de auth próprios
- Deploy: Vercel (frontend + API routes) — sem Docker em produção
- Email: SendGrid para emails transacionais
- IA: Anthropic SDK (Claude) — sem OpenAI nem outros modelos sem aprovação

## Security Requirements
- Tokens de sessão exclusivamente em httpOnly cookies — nunca localStorage
- API keys exclusivamente em variáveis de ambiente — nunca no código
- Nunca logar PII (emails, nomes, IPs de usuários)
- Validar e sanitizar todo input de usuário antes de passá-lo ao banco de dados
- As rotas de API que acessam dados de usuário exigem autenticação Clerk

## Performance & Scalability
- As páginas têm que carregar em menos de 2 segundos em conexão 4G
- Os endpoints de API devem responder em menos de 500ms no percentil 95
- As queries ao banco de dados devem incluir índices para os campos de busca
- O sistema tem que suportar 500 usuários concorrentes sem degradação

## Coding Standards
- TypeScript estrito — não usar `any`, sempre tipos explícitos
- Cobertura de testes mínima de 80% na lógica de negócio crítica
- Nomenclatura de variáveis e funções em inglês
- Comentários em português quando o código não é autoexplicativo
- Funções com mais de 40 linhas exigem justificativa ou refactor
- Não criar abstrações para uso único — três usos no mínimo antes de abstrair
- Commits em inglês com formato convencional (feat:, fix:, chore:)

## Compliance & Governance
- WCAG 2.1 nível AA para todos os componentes de interface
- Consentimento explícito antes de coletar qualquer dado de usuário
- Os usuários podem solicitar a exclusão dos seus dados — o sistema tem que suportar
- Logs de auditoria para ações sobre dados sensíveis (criar, modificar, excluir)
```

---

## Como escrever a constitution para um projeto existente

Se o projeto já existe, não invente restrições novas. Documente as que você já tem implicitamente.

Pergunte ao agente:

*"Leia o código deste projeto e gere um rascunho da constitution capturando as decisões técnicas que já existem: quais tecnologias são usadas, quais padrões são seguidos, quais restrições existem implícitas no código atual."*

O agente produz um rascunho. Você o revisa, corrige o que está errado e adiciona o que falta.

Não vai ser perfeito na primeira tentativa. Vai melhorando a cada iteração.

---

## O que NÃO vai na constitution

A constitution captura princípios. Não procedimentos.

**Não vai:**
- Instruções sobre como o agente deve se comportar (isso vai no CLAUDE.md)
- Decisões específicas de features (isso vai nas specs)
- Código de exemplo de como implementar algo
- Preferências pessoais que não são restrições reais do projeto

**Vai sim:**
- Qualquer coisa que, se violada, faz com que o resultado seja incorreto independentemente da qualidade da implementação

---

*Recurso do ebook [Spec-Driven Development](https://dominicode.com/spec-driven-development) — DominiCode*
