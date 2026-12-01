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



***2. Identifique e capture os termos do domínio***

**O que fazer**
Identificar, documentar e manter um vocabulário comum entre os stakeholders e a equipe de desenvolvimento. Os termos devem representar conceitos relevantes do domínio da aplicação, do sistema de Inteligência Artificial e das necessidades de explicabilidade. A atividade busca reduzir ambiguidades e promover um entendimento compartilhado dos conceitos utilizados durante a elicitação e especificação dos requisitos.

Além dos termos do domínio do negócio, recomenda-se identificar conceitos relacionados à explicabilidade, transparência, rastreabilidade, interpretação, explicação, recomendação, confiança, viés e outros conceitos relevantes para o contexto do sistema.

**Quem**

Engenheiro de Requisitos, Stakeholders, Especialistas de Domínio e Especialistas em IA/AM (quando aplicável)

**Onde registrar**

[Glossário](../artefatos/glossario.md)

**Boas Práticas**
- Definir termos utilizando linguagem clara e objetiva.
- Registrar sinônimos, siglas e acrônimos relevantes.
- Evitar definições excessivamente técnicas quando o termo for utilizado por stakeholders não especialistas.
- Validar os significados junto aos especialistas do domínio.
- Atualizar o glossário continuamente à medida que novos termos forem identificados.
- Garantir consistência entre os termos utilizados nos artefatos do projeto.

***3. Identificar os stakeholders e suas necessidades de explicabilidade***

**O que fazer**

Identificar os stakeholders que interagem, utilizam, supervisionam ou são impactados pelas decisões apoiadas pelo sistema baseado em Inteligência Artificial.
Para cada stakeholder, identificar quais informações precisam ser explicadas, os objetivos dessas explicações, o contexto de uso e as expectativas relacionadas à compreensão das decisões do sistema.
Esta atividade auxilia na definição do escopo inicial da explicabilidade e na identificação dos aspectos que deverão ser posteriormente detalhados.

**Quem**

Engenheiro de Requisitos, Especialistas de Domínio e Stakeholders.

**Onde registrar**

[Visão da Explicabilidade](../artefatos/ERD.md)

**Boas Práticas**
- Considerar usuários finais, operadores, gestores, reguladores e demais partes interessadas.
- Identificar diferentes níveis de conhecimento técnico entre os stakeholders.
- Registrar objetivos distintos para as explicações, como compreensão, confiança, auditoria ou conformidade.
- Evitar assumir que todos os stakeholders possuem as mesmas necessidades de explicabilidade.
- Validar as necessidades identificadas diretamente com os stakeholders???
 

***4. Refinar necessidades de explicabilidade dos stakeholders***

**O que fazer**

Identificar quais necessidades de explicabilidade são relevantes para o sistema e para seus stakeholders. O objetivo é compreender quais aspectos das decisões, recomendações ou previsões produzidas pelo sistema precisam ser explicados. Os requisitos identificados podem estar relacionados à compreensão, justificativa, transparência, rastreabilidade, auditoria, conformidade regulatória, confiança ou outros objetivos associados à explicabilidade.
Esta atividade auxilia na definição do escopo inicial da explicabilidade e na identificação dos aspectos que deverão ser posteriormente detalhados.

**Quem**

Engenheiro de Requisitos, Especialistas de Domínio e Especialistas em IA (quando aplicável)

**Onde registrar**

[[Visão da Explicabilidade](../artefatos/ERD.md)

[Glossário](../artefatos/glossario.md)

**Boas Práticas**
- Focar inicialmente nos objetivos da explicabilidade, e não nas técnicas de explicação.
- Identificar diferentes necessidades para diferentes perfis de stakeholders.
- Considerar requisitos regulatórios, éticos e organizacionais relacionados à transparência.
- Avaliar quais decisões possuem maior impacto e demandam maior nível de explicação.
- Registrar conflitos ou divergências entre expectativas dos stakeholders.


***5. Identificar e capturar requisitos adicionais relacionados à explicabilidade***

**O que fazer**

Identificar restrições, dependências, pressupostos e requisitos complementares que possam influenciar a disponibilização das explicações.
Esses requisitos podem estar relacionados a aspectos de desempenho, segurança, privacidade, rastreabilidade, auditoria, conformidade regulatória, documentação ou limitações técnicas do sistema de Inteligência Artificial.

**Quem**
Engenheiro de Requisitos, Stakeholders, Especialistas de Domínio e Especialistas em IA/AM (quando aplicável)

**Onde registrar**
[Visão da Explicabilidade](../artefatos/ERD.md)

[Lista de Itens de Trabalho] (Fora do escopo atual)

**Boas práticas**
- Considerar requisitos legais e regulatórios aplicáveis ao domínio.
- Avaliar impactos da explicabilidade sobre desempenho e experiência do usuário.
- Registrar pressupostos que possam afetar a geração das explicações.
- Identificar limitações técnicas dos modelos de IA/AM utilizados.
- Considerar necessidades de auditoria e rastreabilidade desde o início do projeto.

***6. Obter consenso***

**O que fazer**

Revisar os requisitos de explicabilidade identificados junto aos stakeholders e à equipe do projeto para assegurar entendimento comum, consistência e alinhamento com os objetivos do sistema. O objetivo é validar se as necessidades identificadas representam adequadamente as expectativas dos stakeholders e se o escopo inicial da explicabilidade está devidamente definido.

**Quem**

Engenheiro de Requisitos, Stakeholders, Equipe do Projeto

**Onde registrar**
[Visão da Explicabilidade](../artefatos/ERD.md)

[Lista de Itens de Trabalho] (Fora do escopo atual)

**Boas práticas**
- Realizar revisões colaborativas.
- Resolver ambiguidades e inconsistências identificadas.
- Registrar decisões e justificativas relevantes.
- Garantir alinhamento entre objetivos de negócio e necessidades de explicabilidade.
- Validar os requisitos antes do detalhamento.

***7. Atualizar a Lista de Itens de Trabalho (Fora do escopo atual)***

**O que fazer**

Registrar os requisitos de explicabilidade identificados para que possam ser acompanhados, priorizados, refinados e detalhados ao longo do projeto.
Esses registros servirão como base para o planejamento das próximas atividades da Engenharia de Requisitos.

**Quem**
Engenheiro de Requisitos

**Onde registrar**
Lista de Itens de Trabalho

**Boas práticas**
- Registrar cada requisito de forma clara e rastreável.
- Associar requisitos aos stakeholders correspondentes.
- Manter histórico de alterações e refinamentos.
- Priorizar requisitos de acordo com os objetivos do projeto.
- Garantir alinhamento entre a Lista de Itens de Trabalho e os artefatos produzidos.

## Principais considerações
A colaboração com os Stakeholders nesta tarefa é crítica para o sucesso da implementação do requisito de explicabilidade. Veja o princípio [Colaborar para alinhar os interesses e compartilhar o entendimento???] para mais informações.



## Informações Adicionais

**Listas de Verificação:**  
- [Qualidade de Bons Requisitos de Explicabilidade](???)
- [Requisitos Adicionais](???)

**Conceitos:**  
- [Requisitos](#)

  **Diretrizes:**  
- [O que considerar](???)
---
**Referências:**  
- [Link para o OpenUP Original](file:///C:/Users/Livia%20Mancine/Downloads/OpenUP/Publish/openup/tasks/find_and_outline_requirements_90D272B9.html)

🧩 **OpenUP4ER — Framework de Engenharia de Requisitos para Explicabilidade em Sistemas de IA**

