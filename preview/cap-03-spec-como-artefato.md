# Capítulo 3: A spec como artefato primário

> Este é um capítulo de amostra do livro **[Spec-Driven Development: Construa com IA sem Perder o Controle](https://leanpub.com/sdd-spec-driven-development)** — de Bezael Pérez (DominiCode).

---

Há uma palavra no título deste capítulo que merece um momento.

Artefato.

Não documento. Não arquivo. Não entregável.

Artefato.

Em engenharia, um artefato é algo que existe de forma independente do processo que o criou. O código é um artefato. Os testes são artefatos. O executável que é implantado em produção é um artefato.

Todos têm algo em comum: sobrevivem à conversa que os gerou.

Você pode fechar o chat com o agente. Pode viajar de férias por duas semanas. Pode integrar alguém novo ao projeto. O artefato continua ali. Diz o mesmo que dizia antes. Não depende de você lembrar.

A spec, quando está bem feita, é isso.

Não é um resumo do que você pensa em fazer. É a fonte de verdade do que você está construindo.

---

## Por que as specs tradicionais falham

Se as specs são tão úteis, por que têm uma reputação tão ruim?

Por uma razão simples: quase sempre chegam tarde.

No desenvolvimento tradicional, a spec é escrita antes do código como requisito do processo. Alguém da equipe de negócio redige um documento de requisitos. A equipe técnica lê, concorda, e começa a programar.

No meio do projeto, os requisitos mudam. Como sempre mudam.

Alguém atualiza a spec? Raramente. Há código para escrever. A spec fica obsoleta em semanas. Ninguém a lê porque ninguém confia que ela reflita a realidade.

No final, a spec descreve um sistema que não existe. O código descreve o sistema real. E ninguém sabe muito bem como você foi de um ao outro.

Isso não é um problema das specs.

É um problema de quando são escritas e de quem é responsável por mantê-las vivas.

---

## A spec viva

Uma spec de SDD não é um documento de requisitos.

É um contrato ativo.

Vive no mesmo repositório que o código. É versionada com git. Quando o comportamento esperado muda, a spec muda primeiro. Depois o código. Nunca o contrário.

Isso tem uma consequência que parece pequena mas não é: qualquer pessoa que abra o repositório pode entender o que está sendo construído sem falar com ninguém.

O agente também pode.

Na verdade, para o agente é ainda mais valioso. Porque o agente não tem contexto histórico. Não esteve na reunião de segunda. Não lembra da conversa da semana passada. Cada sessão começa do zero.

A spec é o que dá continuidade a ele.

Sem spec, o agente trabalha com o que tem: o código atual e o que você contar no prompt. Com spec, o agente trabalha com o código atual, o que você contar no prompt, e a descrição completa do que precisa ser verdade quando ele terminar.

A diferença na qualidade do output é imediata.

---

## Comportamento, não arquitetura

Aqui está o erro mais frequente quando alguém começa a escrever specs.

Descrever como algo vai ser construído em vez do que precisa fazer.

Há uma diferença enorme entre estas duas frases:

*"O sistema usará JWT com RS256 e Redis para a invalidação de tokens."*

*"Quando um usuário faz logout, não pode voltar a usar o token anterior para acessar o sistema."*

A primeira descreve arquitetura. A segunda descreve comportamento.

A primeira diz ao agente como implementar. A segunda diz o que precisa ser verdade.

Qual é o problema da primeira?

Que se o agente seguir a instrução ao pé da letra e acontecer de JWT com Redis ser overengineering para o seu caso, ninguém vai questionar. A spec pedia. O agente fez.

Com a segunda, o agente escolhe como implementá-lo. Pode escolher JWT, pode escolher sessões no banco de dados, pode escolher algo mais simples. O que ele não pode fazer é pular o requisito: o token anterior tem que ficar invalidado.

Uma spec de comportamento deixa espaço para que o agente tome boas decisões técnicas.

Uma spec de arquitetura transforma o agente em um executor cego das suas instruções, mesmo que essas instruções sejam ruins.

---

## O que uma spec tem e o que não tem

Uma spec tem seis coisas.

**Quem.** Quem usa o sistema e o que quer alcançar. Não um diagrama de atores. Uma descrição de pessoa real com um problema real.

**O quê.** O que o usuário pode fazer. O que o sistema faz automaticamente. O que acontece quando algo falha. Verbos concretos: criar, excluir, exportar, buscar.

**Quando.** O fluxo. Os passos exatos de cada ação principal. Não a nível de código, mas a nível de experiência. "O usuário clica em exportar. O sistema gera o arquivo. O usuário faz o download."

**O que não.** O que está fora do escopo. Esta seção é a mais ignorada e a mais importante. Sem ela, o agente implementa tudo o que for relacionado com o tema. Com ela, os limites são claros.

**O que deve ser verdade.** Os critérios de aceitação. Cada um tem que ser verificável. Não "o sistema funciona corretamente". Sim "o arquivo exportado contém todos os registros do período selecionado".

**O que você assume.** As assumptions. O que você dá por certo sobre o estado atual do sistema. Quais tecnologias já existem. O que você não vai mudar neste ciclo.

Uma spec não tem estimativas de tempo. Não tem diagramas de sequência. Não tem pseudocódigo. Não tem decisões de arquitetura a menos que sejam restrições reais de negócio.

Se você se encontrar escrevendo "vamos usar a tecnologia X", pare.

Pergunte-se se é uma restrição de negócio ou uma preferência técnica.

Se é uma preferência, tire-a da spec. Coloque-a em notas de implementação, marcada claramente como sugestão. O agente pode ignorá-la se tiver uma razão melhor.

---

## O contrato entre você e o agente

Há uma forma de pensar na spec que esclarece tudo.

É um contrato.

Você define o comportamento esperado. O agente implementa algo que cumpra esse comportamento. Quando termina, você verifica se o que ele construiu coincide com o que você especificou.

Se coincide: feito.

Se não coincide: o agente não entendeu a spec, a spec tinha uma lacuna, ou as assumptions eram incorretas. Em qualquer caso, há algo concreto para revisar. Não é "não gostei do resultado". É "o critério X não é cumprido".

Essa diferença importa.

Com vibe coding, quando o resultado não te convence, a conversa é vaga. "Não era exatamente o que eu queria." "Falta algo." "Não funciona como eu esperava."

Com uma spec, a conversa é precisa. "O critério de aceitação número três diz que o usuário pode exportar até dez anos de dados. O sistema só exporta um ano."

O agente pode trabalhar com isso. Com o outro não pode.

---

## Quanto tempo leva para escrever uma spec

Menos do que você pensa.

Uma spec bem escrita para uma feature de tamanho médio: entre vinte minutos e uma hora.

Isso é o que custa escrevê-la do zero.

Mas há um truque que multiplica a velocidade: o grilling.

Não se sente para escrever a spec sozinho. Primeiro você pede ao agente que faça perguntas a você. Você diz: "Vou construir X. Antes de escrevermos a spec, me faça todas as perguntas que precisar para entender bem o comportamento esperado. Mínimo dez perguntas."

O agente pergunta. Você responde. E nessa conversa, a spec já está tomando forma.

Quando você termina o interrogatório, tem tudo o que precisa para escrevê-la. Ou o agente a escreve com base nas suas respostas e você a corrige.

O grilling não é um passo opcional.

É onde se descobrem as lacunas antes de o agente as preencher com suas suposições.

Matt Pocock, um dos desenvolvedores com maior público no ecossistema TypeScript, chegou a fazer sessões de quarenta e cinco minutos e cinquenta perguntas para features complexas. O resultado era uma spec sem ambiguidade. O agente a executava sem desviar.

Tempo economizado no grilling: quarenta e cinco minutos.

Tempo economizado em correções posteriores: dias.

---

## A spec mais curta que você pode escrever

Uma spec tem que ter o suficiente para que o agente não tome decisões que não lhe cabem.

Nada mais.

O erro oposto também existe: a spec quilométrica que tenta antecipar cada caso, cada exceção, cada detalhe de implementação.

Há dados sobre isso. Um estudo publicado no arXiv em 2026 analisou o impacto do comprimento das especificações na taxa de sucesso dos agentes de IA. Os documentos longos reduziam o task success rate em mais de vinte por cento em relação a documentos concisos que cobriam o essencial.

Mais longo não é mais claro.

Mais longo é mais ruído.

O target é em torno de quinhentas palavras para uma feature de tamanho médio. Os detalhes que não cabem em quinhentas palavras vão nos issues filhos, cada um com seu contexto específico.

A spec é o mapa. Os issues são o GPS passo a passo.

Ambos são necessários. Nenhum substitui o outro.

---

## Antes de seguir

Até aqui, a teoria.

Você sabe o que é SDD. Sabe o que é uma spec e o que não é. Sabe que descreve comportamento, não arquitetura. Que vive com o código. Que tem seis partes. Que mede quinhentas palavras, não cinco mil.

A partir do próximo capítulo, começa o método.

---

## O livro completo

Este capítulo encerra a Parte I. O que vem a seguir são as **7 fases do desenvolvimento com IA** — o método completo, com exemplos reais e os templates prontos para usar.

Os 10 capítulos restantes cobrem:

- As 7 fases: ideia → investigação → protótipo → PRD → kanban → execução → QA
- Como escrever um PRD que a IA não interprete errado (com as 8 seções exatas)
- De PRD a issues: vertical slices e tracer bullets
- O loop de execução: quando você supervisiona e quando o agente vai sozinho
- GitHub SpecKit, openSpec e fluxos agnósticos de ferramenta
- Greenfield vs brownfield: o que muda em projetos existentes
- Os 5 antipadrões que destroem uma spec (e como evitá-los)
- SDD em equipe

Mais os apêndices: template PRD completo, constitution template, checklist de qualidade, glossário.

**[Adquira o livro completo → leanpub.com/sdd-spec-driven-development](https://leanpub.com/sdd-spec-driven-development)**

---

*[← Capítulo 2](cap-02-que-e-sdd.md) · [Índice](../README.md)*
