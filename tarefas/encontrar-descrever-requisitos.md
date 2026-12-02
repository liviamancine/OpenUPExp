# Tarefa: Encontrar e Descrever Requisitos de Explicabilidade (Passos)

**Descrição:** 

Esta tarefa descreve como planejar e conduzir a elicitação dos requisitos de explicabilidade de um sistema baseado em Inteligência Artificial, a partir da Visão da Explicabilidade aprovada.

Observação:

A Visão da Explicabilidade já foi aprovada e define o porquê e até onde vai a explicabilidade.
Nesta tarefa, as necessidades da Visão são detalhadas em requisitos de explicabilidade: o que precisa ser explicado, para quem e em que contexto.
Conteúdo, formato e mecanismos das explicações não são definidos aqui; eles são tratados nas tarefas Analisar os Requisitos de Explicabilidade e Especificar os Requisitos de Explicabilidade.

[Disciplina: Requisitos](../disciplina/requisitos.md)

**Objetivo**

O propósito desta tarefa é identificar e descrever os requisitos de explicabilidade do sistema e os requisitos complementares que os influenciam, de forma que stakeholders e equipe de desenvolvimento compartilhem o mesmo entendimento sobre o que deve ser explicado, para quem e em quais contextos. Os requisitos elicitados e aprovados são a entrada da tarefa Analisar os Requisitos de Explicabilidade.

## Relacionamentos

**Papéis**  
- **Executor Principal:** [Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md)  
- **Executores Adicionais:** [Stakeholders](../papeis/stakeholders.md), [Especialista de Domínio](../papeis/especialista-dominio.md),  [Especialista em Ética e Regulação](../papeis/especialista-etica-regulacao.md), [Arquiteto de Software](../papeis/arquiteto-software.md) e [Gerente de Projetos](../papeis/gerente-projeto).

**Entradas**  
- **Obrigatório:**  
   - [Visão da Explicabilidade - Versão Aprovada](../artefatos/visao-explicabilidade.md)
- **Opcional:**  
  - Base de Leis e Normas (apoio à identificação de requisitos complementares)
  - Glossário
- **Saídas:**  
  - Plano de Elicitação da Explicabilidade
  - Glossário (atualizado)
  - Documento de Requisitos de Explicabilidade - DRE → seção 3, Requisitos Elicitados (versão aprovada)
  - Review Findings (quando os requisitos não são aprovados)
---
## Passos

Os passos correspondem às atividades do processo de Elicitação no BPMN do OpenUPExp: o passo 1 corresponde ao subprocesso 2.1, os passos 2 a 6 ao subprocesso 2.2 e o passo 7 ao subprocesso 2.3.

***1. Planejar a elicitação da explicabilidade (2.1.1)***

**O que fazer**

A partir da Visão da Explicabilidade aprovada, preparar a elicitação:

- definir o objetivo e o escopo da elicitação: quais necessidades da Visão serão detalhadas e quais decisões do sistema serão investigadas;
- identificar as fontes de requisitos: classes de stakeholders e outras fontes (documentação, outros sistemas, contexto de negócio, normas);
- escolher e justificar as técnicas de elicitação para cada fonte;
- definir as perguntas norteadoras;
- planejar as sessões.

**Quem**

Engenheiro de Requisitos, com apoio do Gerente de Projeto

**Onde registrar**
[Plano de Elicitação da Explicabilidade](../artefatos/plano_elicitação.md)

**Boas Práticas**
- Identificar stakeholders com diferentes perspectivas e responsabilidades.
- Considerar requisitos legais, regulatórios e organizacionais relacionados ao uso de IA.
- Evitar discutir soluções de explicabilidade neste momento; o foco deve permanecer na compreensão das necessidades.
- Escolher técnicas de elicitação adequadas a cada stakeholder.

*Técnicas sugeridas*
- Entrevistas, questionários e workshops com os stakeholders.
- Card-sorting e protótipos de baixa fidelidade para explorar as necessidades de explicação.

*Perguntas úteis*
- Que informação o usuário precisa para confiar em um resultado automático?
- Quais informações o usuário precisa para entender os fatores mais relevantes envolvidos na decisão?



***2. Obter as necessidades de explicabilidade (2.2.1)***

**O que fazer**
Conduzir as sessões previstas no plano e coletar, junto aos stakeholders e às demais fontes, as necessidades de explicabilidade. A elicitação busca responder:

- O que precisa ser explicado?
- Quem precisa das explicações?
- Quando, ou em que contexto, as explicações são necessárias?
- Quais requisitos complementares influenciam a explicabilidade?

Registrar cada necessidade com a sua fonte e a técnica utilizada.

**Quem**

[Engenheiro de Requisitos (facilitador)](../papeis/engenheiro-requisitos.md), [Stakeholders](../papeis/stakeholders.md)e [Especialistas de Domínio](../papeis/especialista-dominio.md).

**Onde registrar**

[DRE - seção 3.1 - Necessidades levantadas](../artefatos/DRE.md)

**Boas Práticas**
- Investigar situações em que explicações serão necessárias para apoiar decisões.
- Registrar as necessidades nas palavras dos stakeholders.
- Registrar dúvidas, conflitos e riscos identificados durante a elicitação.
- Atualizar o glossário com os termos do domínio e da explicabilidade que surgirem.

***3. Identificar os requisitos de explicabilidade (2.2.2)***

Transformar as necessidades levantadas em requisitos de explicabilidade. Cada requisito deve indicar:

- o que precisa ser explicado (exemplo: decisão, recomendação, previsão ou outro);
- para quem (stakeholder);
- em que contexto a explicação é necessária.

Agrupar necessidades semelhantes e manter a rastreabilidade de cada requisito às necessidades de origem.
  
**Quem**

[Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md), [Especialistas de Domínio](../papeis/especialista-dominio.md) e [Stakeholders](../papeis/stakeholders.md).

**Onde registrar**

[DRE - seção 3.2 - Requisitos de Explicabilidade elicitados](../artefatos/DRE.md)

**Boas Práticas**
- Manter os requisitos no nível da necessidade (o quê, para quem, quando); o como é tratado na Análise e na Especificação.
- Identificar diferentes níveis de conhecimento técnico entre os stakeholders.
- Evitar assumir que todos os stakeholders têm as mesmas necessidades de explicação.
 
***4. Identificar os requisitos complementares (2.2.3)***

**O que fazer**

Identificar quais necessidades de explicabilidade são relevantes para o sistema e para seus stakeholders. O objetivo é compreender quais aspectos das decisões, recomendações ou previsões produzidas pelo sistema precisam ser explicados. Os requisitos identificados podem estar relacionados à compreensão, justificativa, transparência, rastreabilidade, auditoria, conformidade regulatória, confiança ou outros objetivos associados à explicabilidade.
Esta atividade auxilia na definição do escopo inicial da explicabilidade e na identificação dos aspectos que deverão ser posteriormente detalhados.

**Quem**

[Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md), [Especialistas em Ética e Regulação](../papeis/especialista-regulação.md) e [Arquiteto de Software](../papeis/arquiteto-software.md).

**Onde registrar**

[DRE - seção 3.3 - Requisitos Complementares](../artefatos/DRE.md)

**Boas Práticas**
- Considerar as leis e normas aplicáveis ao domínio do sistema.
- Registrar pressupostos e limitações técnicas do modelo de IA que possam afetar as explicações.


***5. Elaborar os requisitos de explicabilidade***

**O que fazer**

Consolidar na seção 3 do DRE os requisitos de explicabilidade e os requisitos complementares: redigir cada requisito de forma clara, eliminar duplicidades e verificar se todos estão ligados às necessidades de origem. O resultado é a versão preliminar dos requisitos elicitados.

**Quem**
[Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md)

**Onde registrar**
[DRE - seção 3 - Requisitos Elicitados (versão preliminar)](../artefatos/DRE.md)

[Glossário](../artefatos/glossario.md)

**Boas práticas**
- Usar os termos definidos no glossário.
- Garantir consistência com a Visão: cada requisito deve estar dentro do escopo definido na seção 6 (Definição do Escopo e Limites da Explicabilidade) da Visão.

***6. Obter consenso (2.2.5) - opcional***

**O que fazer**

Apresentar os requisitos elicitados aos stakeholders, resolver divergências entre as necessidades de diferentes stakeholders e negociar os pontos em conflito. Registrar as decisões tomadas e as pendências.

**Quem**

[Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md), [Stakeholders](../papeis/stakeholders.md), [Gerente de Projetos](../papeis/gerente-projeto.md)

**Onde registrar**
[DRE - seção 3.4 - Decisões e pendências](../artefatos/DRE.md)

**Boas práticas**
- Realizar sessões colaborativas de revisão com os stakeholders envolvidos.
- Registrar a justificativa de cada decisão.

***7. Revisar e aprovar os requisitos elicitados (2.3)***

**O que fazer**

- Fazer a revisão formal dos requisitos elicitados com stakeholders e equipe técnica, verificando se estão corretos, completos, consistentes, dentro do escopo da Visão e rastreáveis às necessidades de origem.
- Se os requisitos forem aprovados, consolidar a seção 3 do DRE. A versão aprovada é a entrada da tarefa Analisar os Requisitos de Explicabilidade.
- Se os requisitos não forem aprovados, registrar os problemas identificados (Review Findings) e indicar qual parte do trabalho deve ser revista: o planejamento (2.1) ou a elicitação (2.2).

**Quem**
[Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md), [Stakeholders](../papeis/stakeholders.md), [Gerente de Projetos](../papeis/gerente-projeto.md) e [Arquiteto de Software](../papeis/arquiteto-software.md)


**Onde registrar**
[DRE - seção 3 - Requisitos elicitados](../artefatos/DRE.md)

Review Findings (quando não aprovados)

**Boas práticas**
- Verificar se todas as classes de stakeholders previstas no plano foram consultadas.
- Verificar se todas as necessidades da seção 4.1 da Visão dentro do escopo da elicitação geraram pelo menos um requisito.

## Principais considerações
A colaboração com os Stakeholders nesta tarefa é crítica para o sucesso da implementação do requisito de explicabilidade. A elicitação deve permanecer no nível das necessidades: decisões sobre conteúdo, formato e mecanismos das explicações são tomadas nas tarefas seguintes.


## Informações Adicionais

**Artefatos:**  
- [Plano de Elicitação da Explicabilidade](../artefatos/plano-elicitação.md)
- [Documento de Requisitos de Explicabilidade - DRE](../artefatos/DRE.md)

---
**Referências:**  
- [Link para o OpenUP Original](file:///C:/Users/Livia%20Mancine/Downloads/OpenUP/Publish/openup/tasks/find_and_outline_requirements_90D272B9.html)
- Washizaki, H. (ed.). Guide to the Software Engineering Body of Knowledge (SWEBOK Guide), version 4.0. IEEE Computer Society, 2024. Cap. 1, seção 2 – Requirements Elicitation.

🧩 **OpenUP4ER — Framework de Engenharia de Requisitos para Explicabilidade em Sistemas de IA**

