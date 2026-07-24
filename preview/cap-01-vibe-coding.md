# Capítulo 1: Vibe coding: funciona até que não funciona

> Este é um capítulo de amostra do livro **[Spec-Driven Development: Construa com IA sem Perder o Controle](https://leanpub.com/sdd-spec-driven-development)** — de Bezael Pérez (DominiCode).

---

A primeira vez que você pediu a uma IA que escrevesse código para você, aconteceu algo estranho.

Funcionou.

Não pela metade. Não com erros esquisitos que você leva horas para depurar. Funcionou de verdade. Você colou o resultado, executou, e lá estava: fazendo exatamente o que você pediu.

Esse momento muda algo na sua cabeça.

Porque você passou anos programando com o mesmo ritual: buscar no Stack Overflow, ler documentação que ninguém atualiza, copiar um snippet que quase encaixa mas não totalmente, adaptá-lo, quebrar algo, consertar, quebrar outra coisa. Horas para o que deveria ser trivial.

E de repente você tem uma ferramenta que lê a sua mente.

O que veio depois você conhece. Você começou a pedir mais. Funcionalidades completas. Módulos inteiros. Refatorações que davam preguiça. E o agente as fazia. Com uma velocidade que ainda te parece irreal.

Isso tem um nome: vibe coding.

Foi cunhado por Andrej Karpathy em 2025. A ideia é simples: você descreve o que quer, o agente constrói, você revisa o resultado no olho. Sem especificar demais. Sem planejar demais. Sem documentar nada. Você confia no modelo e no seu instinto.

E funciona.

O problema é quando deixa de funcionar.

---

## O projeto que vai bem até que não vai bem

Imagine que você está construindo uma aplicação web. Algo razoável: autenticação, um dashboard, conexão a uma API externa, alguma lógica de negócio.

As primeiras duas semanas são mágicas.

Cada sessão com o agente produz código real. Você vê o projeto crescer. O que antes levava dias, agora você tem em horas. Você pensa: isto é o futuro.

Terceira semana.

Você pede uma mudança no módulo de autenticação. O agente faz. Mas algo no dashboard deixa de funcionar. Você conserta. Agora há um erro na API. Você conserta. Aparece outro em um lugar diferente.

Não é um bug. É uma cadeia.

Quarta semana.

Você pergunta ao agente por que ele escolheu certa arquitetura no módulo de pagamentos. Ele não lembra. Cada sessão começa do zero. As decisões que você tomou dez dias atrás não existem para ele.

Você pede que adicione uma funcionalidade nova. Ele adiciona. Mas contradiz algo que vocês já tinham decidido. O agente não sabe. Você sabe, mas já não tem certeza de onde isso está escrito.

Quinta semana.

O projeto tem quarenta arquivos. O agente começa a alucinar dependências que não existem. Propõe soluções que assumem uma arquitetura diferente da que você tem. Cada prompt precisa de mais contexto para que ele entenda o que está acontecendo.

O que antes levava uma hora, agora leva três.

E o mais frustrante: o código funciona. Mas só você sabe por que está assim. E nem tem certeza de lembrar de tudo.

---

## Os três sintomas

Nem todos os projetos morrem igual. Mas o vibe coding que sai de controle tem três sintomas quase universais.

**O primeiro: o agente contradiz o agente.**

Você pede algo hoje e ele faz de um jeito. Você pede amanhã, com outro contexto, e ele faz diferente. Não porque o modelo mudou. Porque não há nada que ancore as decisões dele. Cada sessão é uma folha em branco.

O resultado é um código que parece escrito por cinco pessoas diferentes que nunca conversaram entre si.

**O segundo: você é o único que sabe o que acontece.**

Todo o conhecimento do projeto vive na sua cabeça. Por que você decidiu usar aquela biblioteca e não outra. Por que o módulo de usuários está separado assim. Por que há aquele workaround na função de exportação.

Isso não é um problema até que te perguntem. Ou até que você mesmo se pergunte três semanas depois e não lembre da resposta.

**O terceiro: o contexto devora as sessões.**

Quando o projeto era pequeno, o agente entendia tudo. Agora você tem que explicar cada vez o que existe, como está estruturado, o que você já tentou, o que não deve tocar.

Você passa mais tempo preparando o contexto do que recebendo código útil.

Se você reconhece algum desses três sintomas, não está fazendo as coisas erradas. Você está chegando ao limite natural de uma forma de trabalhar que não foi projetada para crescer.

---

## Por que isso acontece

O vibe coding tem um problema de raiz.

Não há artefato de referência.

No desenvolvimento tradicional, quando alguém da equipe não sabe o que uma função faz, pode ler o código. Quando não entende por que certa arquitetura foi escolhida, pode ler os commits, as decisões técnicas documentadas, os comentários.

O código é feio, mas é a verdade.

Com vibe coding, você tem código mas não tem contexto. Você tem resultados mas não tem decisões. O agente produz, você aceita, e ninguém escreve em lugar nenhum por que as coisas são como são.

Quando o projeto é pequeno, isso não importa. Cabe tudo na cabeça: a sua e a do agente.

Quando cresce, tudo desmorona.

Porque o agente não tem memória entre sessões. Cada vez que você abre uma conversa nova, ele começa do zero. O que construiu ontem não faz parte do conhecimento dele hoje. Você tem que contar. E se não tem onde procurar, você inventa. Ou omite. E ele preenche as lacunas com suas melhores suposições.

Suas melhores suposições são boas. Mas não são as suas.

---

## O erro que quase todo mundo comete

Quando o projeto começa a dar problemas, a reação habitual é uma destas duas:

A primeira: tentar escrever prompts mais longos e detalhados. Explicar ao agente todo o contexto em cada sessão. Resultado: sessões que levam o dobro e um agente que continua sem entender totalmente.

A segunda: desistir e voltar a programar na mão. "A IA não serve para projetos grandes." Resultado: você perde a velocidade que tinha ganhado e não resolve o problema de fundo.

Nenhuma das duas é a resposta.

O problema não é o agente. O problema é que você não tem um artefato que lhe diga, a qualquer momento, o que está sendo construído, por quê, e o que é permitido e o que não é.

O agente é bom em executar instruções claras.

O que falta são as instruções claras.

---

## Não é um problema de IA

Antes de existir a IA generativa, as equipes de software tinham exatamente o mesmo problema.

Um desenvolvedor novo entra no projeto. Ninguém explica nada a ele. O código está ali, mas as decisões por trás do código não estão em lugar nenhum. Ele começa a fazer mudanças que fazem sentido isoladamente mas quebram coisas que não deveria quebrar.

A solução? Documentação. Especificações. Decisões de arquitetura escritas. Critérios de aceitação.

Não porque os desenvolvedores sejam ruins. Mas porque projetos complexos precisam de um artefato de referência que exista fora das cabeças de quem os constrói.

Com a IA, o problema é idêntico. Só que mais rápido.

O agente consegue construir em horas o que antes levava dias. Mas se não há um artefato de referência, os erros também se acumulam mais rápido. O caos chega antes.

A solução não é menos IA.

É mais estrutura.

---

## O que vem a seguir

Este livro trata dessa estrutura.

Ela se chama Spec-Driven Development. SDD para abreviar.

Não é uma metodologia complexa. Você não precisa de certificações nem consultores. Não é o contrário do vibe coding: é o upgrade.

A ideia central é simples: antes de o agente escrever uma única linha de código, existe um documento que descreve o que vai ser construído, por quê, e o que precisa ser verdade quando estiver terminado.

Esse documento é a spec.

A spec é o artefato de referência que faltava no seu projeto.

Com ela, o agente não preenche lacunas. Ele executa instruções. E quando termina, você pode verificar se o que ele fez coincide com o que você pediu.

Não é voltar ao passado. É usar a IA pelo que ela é: uma ferramenta extraordinária para executar. Não para decidir.

As decisões você toma. Escritas. Antes.

Isso muda tudo.

---

## Continue lendo

O capítulo 1 descreve o problema. Os 12 capítulos seguintes são o método completo.

**Capítulo 2:** O que é SDD (e o que não é) — a definição exata, de onde vem, e por que agora.

**Capítulo 3:** A spec como artefato primário — o que tem, o que não tem, e como escrevê-la em menos de uma hora.

**[Adquira o livro completo → leanpub.com/sdd-spec-driven-development](https://leanpub.com/sdd-spec-driven-development)**

_13 capítulos. As 7 fases do desenvolvimento com IA. Os templates prontos para usar._

---

*[← Voltar ao índice de capítulos](../README.md)*
