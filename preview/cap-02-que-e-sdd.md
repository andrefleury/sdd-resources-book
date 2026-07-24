# Capítulo 2: O que é SDD (e o que não é)

> Este é um capítulo de amostra do livro **[Spec-Driven Development: Construa com IA sem Perder o Controle](https://leanpub.com/sdd-spec-driven-development)** — de Bezael Pérez (DominiCode).

---

Há uma frase que resume tudo o que você vai ler neste livro.

Ela foi dita pela IBM Technology em um dos vídeos sobre o tema que mais acumulou visualizações nos últimos meses:

*"A spec se torna o artefato primário que dirige todo o trabalho posterior: implementação, testes, documentação, verificação."*

Uma frase. Mas muda a ordem de tudo.

No desenvolvimento tradicional, o código é a fonte de verdade. A spec, se existe, serve ao código. É escrita antes, esquecida depois, e ninguém a atualiza quando as coisas mudam. No final do projeto, a documentação descreve uma versão do sistema que já não existe.

O Spec-Driven Development inverte essa relação.

A spec não serve ao código. O código serve à spec.

O código é o output. A spec é o artefato. E quando você termina de construir, pode verificar se o que construiu coincide com o que especificou. Não no olho. De verdade.

Isso é SDD.

---

## O que não é

Antes de seguir, é preciso limpar alguns mal-entendidos. Porque quando as pessoas ouvem "especificações" pensam em certas coisas. E quase todas são incorretas.

**Não é documentação que ninguém lê.**

Todos nós já vimos esse tipo de documentação. Cem páginas no Confluence que alguém escreveu em 2021 e que ninguém abriu desde então. Desatualizada, redundante, desconectada do código real.

Isso não é uma spec. Isso é burocracia disfarçada de processo.

Uma spec de SDD vive com o código. É versionada com o código. Quando o projeto muda, a spec muda. Não o contrário.

**Não é waterfall.**

Waterfall significa que você planeja tudo no início e depois executa sem desviar. O plano é o contrato e qualquer mudança é um problema.

SDD não diz isso.

A spec descreve o destino, não o caminho. E o destino pode mudar. O que não muda é o princípio: antes de o agente executar, alguém tem que ter pensado o que se quer alcançar.

**Não é o contrário do vibe coding.**

Aqui está o mal-entendido mais comum.

SDD não é a alternativa séria e chata ao vibe coding divertido e ágil. Ele não pede que você abandone a velocidade que a IA te deu. Ele pede que você a use no lugar certo.

O vibe coding tem um problema de direção. SDD coloca a direção.

A velocidade fica.

---

## Como chegamos até aqui

SDD não apareceu do nada.

Vem de uma tradição que há décadas tenta resolver o mesmo problema: como fazer com que o software seja verificável antes de estar terminado.

A primeira tentativa séria foi o TDD. Test-Driven Development. A ideia: escreva o teste antes do código. Se o teste passa, o código está correto.

Funcionou. Mas os testes descrevem implementação, não comportamento. Um teste que verifica que a função `getUserById` retorna um objeto não te diz se o usuário consegue fazer login ou não. Descreve o mecanismo, não a experiência.

Então chegou o BDD. Behavior-Driven Development. O teste descreve comportamento do ponto de vista do usuário:

*"Dado que sou um usuário registrado, quando insiro minhas credenciais corretas, então acesso o dashboard."*

Melhor. Mas o BDD continua centrado no teste como artefato principal. E escrever testes de comportamento para um agente de IA é complexo e frágil.

SDD dá um passo além.

A spec descreve comportamento. O código a implementa. Os testes a verificam. Mas o artefato central não é o teste. É a spec.

E a spec pode ser escrita por alguém que não sabe programar.

Isso muda tudo.

---

## Por que agora

A Thoughtworks, em seu radar tecnológico de 2025, descreveu o SDD como "uma das práticas mais importantes que emergiram com a IA generativa."

Não é uma opinião marginal.

O GitHub SpecKit, uma das ferramentas mais conhecidas para implementar SDD, tem mais de 72.000 estrelas no GitHub e suporte para mais de vinte plataformas: Claude Code, GitHub Copilot, Amazon Q, Gemini CLI.

Não é um projeto de nicho. É infraestrutura.

A Augment Code, um dos agentes de IA para programadores mais avançados do mercado, construiu todo o seu fluxo de trabalho sobre SDD. Seu staff engineer diz sem rodeios: a seção de assumptions da spec é onde eles passam mais tempo iterando, porque é a que tem mais impacto na qualidade do código gerado.

Por que agora e não antes?

Porque antes, as specs eram lidas por desenvolvedores humanos. Um desenvolvedor pode preencher lacunas, fazer perguntas, pedir esclarecimentos. Um agente não pode. Um agente preenche as lacunas com o que lhe parece mais provável.

E o que lhe parece mais provável nem sempre é o que você queria.

Quando o executor é uma IA, a qualidade das instruções importa mais do que nunca. SDD é a resposta a isso.

---

## A tabela que resume tudo

Há muitas formas de explicar a diferença entre vibe coding e SDD. Esta é a mais direta:

| | Vibe Coding | Spec-Driven Development |
|---|---|---|
| Ponto de partida | Prompt de implementação | Spec de comportamento |
| O agente decide | O que construir e como | Só como. O quê já está definido. |
| Resultado | Variável. Depende do prompt. | Verificável contra a spec. |
| Falha quando | O projeto cresce | As assumptions são incorretas |
| Conhecimento do projeto | Na sua cabeça | Na spec |
| Mudança de decisão | Você reimplementa do zero | Você atualiza a spec, o agente reimplementa |

A última linha é a que a maioria ignora.

Quando você trabalha com vibe coding e uma decisão de arquitetura muda, normalmente é preciso reescrever. Não porque o código seja ruim. Mas porque o código reflete uma decisão que já não é válida e ninguém sabe exatamente onde.

Com SDD, você atualiza a spec. O agente reimplementa o que mudou. O resto não se toca.

---

## O que SDD não resolve

Seria desonesto não dizer.

SDD tem um pré-requisito que as pessoas costumam ignorar: você tem que saber o que quer construir.

Se você tem uma ideia vaga, uma spec não a converte em algo concreto. Só a encapsula de forma mais formal. Você continua sem saber o que quer. Mas agora está escrito em um documento bonito.

Uma spec mal escrita produz código perfeitamente executado de algo que você não queria.

O garbage in, garbage out de sempre.

SDD não substitui o pensamento. Ele o organiza.

Se você está explorando, se ainda não sabe qual é a solução correta, se precisa construir para entender o que quer construir, use o protótipo. Essa é a fase 3 do método, e existe precisamente para isso.

Mas quando você já sabe o destino, escreva-o. Não guarde na sua cabeça. Não dê como certo.

Escreva.

---

## Uma definição para levar com você

No fim das contas, SDD é isto:

Você define o comportamento esperado antes de a implementação começar. Esse comportamento está escrito em um artefato que o agente pode ler, seguir e contra o qual pode verificar seu trabalho.

O agente executa.

Você pensa.

Cada um no seu lugar.

O que vem no próximo capítulo é como esse artefato se parece. O que tem, o que não tem, e por que a maioria das pessoas o confunde com documentação quando é exatamente o contrário.

---

## Continue lendo

**[→ Capítulo 3: A spec como artefato primário](cap-03-spec-como-artefato.md)**

Ou adquira o livro completo com os 13 capítulos, as 7 fases do método, e os templates prontos para usar:

**[Adquira o livro completo → leanpub.com/sdd-spec-driven-development](https://leanpub.com/sdd-spec-driven-development)**

---

*[← Capítulo 1](cap-01-vibe-coding.md) · [Índice](../README.md)*
