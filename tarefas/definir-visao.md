# Tarefa: Definir a Visão (Passos)

**Descrição:**  
Definir a visão da explicabilidade, em alto nível, e os problemas relacionados à compreensão das decisões do sistema de Inteligência Artificial, os stakeholders afetados, os objetivos da explicabilidade e os limites iniciais que guiarão as iterações futuras.

Observação:
- o problema de explicabilidade já foi reconhecido fora do OpenUP4RE (escopo do projeto)
- o OpenUPExp começa quando há a necessidade explícita de explicabilidade
- o foco inicial é alinhamento entre stakeholders, necessidades explicativas e contexto.

[Disciplina: Requisitos](requisitos.md)

**Objetivo**

A solução é proposta para abordar o problema de falta de confiança, transparência e compreensibilidade nas decisões produzidas pelo sistema de AM. Os Stakeholders colaboram com a equipe de desenvolvimento para expressar e documentar suas necessidades de explicação, seus critérios de confiança e os tipos de informações que precisam compreender. Esse alinhamento permite que a equipe do projeto obtenha uma visão clara sobre como a explicabilidade deve ser integrada ao sistema e quais mecanismos devem ser implementados para atendê-los.

## Relacionamentos

**Papéis**  
- **Executor Principal:** [Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md)  
- **Executores Adicionais:** [Arquiteto de Software](../papeis/arquiteto-software.md), [Gerente de Projetos](../papeis/gerente-projeto.md), 
[Especialista Ética](../papeis/especialista-etica-regulacao) e [Stakeholders](../papeis/stakeholders)

**Entradas**  
- **Obrigatório:**  
  - Escopo do Projeto
  - Necessidade da Explicabilidade Reconhecida
- **Opcional:**  
  - [Lista de Item de Trabalho](#) 
  - [Visão Explicabilidade](../artefatos/TEMPLATE-definir.visao.md)
- **Saídas Intermediárias:**  
  - [Glossário](#)
  - [Lista de Item de Trabalhos](#)
  - [Visão Explicabilidade](../artefatos/TEMPLATE-definir.visao.md)
- **Saída Principal**
  - [Documento de Requisitos de Explicabilidade - DRE](../artefatos/DRE.md)
---
## Passos
***1. Identificar Stakeholders e Necessidades de Explicabilidade***

**O que fazer**

Formalizar e alinhar a necessidade de explicabilidade já reconhecida no projeto, identificando quais stakeholders precisam de explicações, por que precisam, e que tipo de explicação é necessária no contexto do sistema de Inteligência Artificial.

Nesta etapa, o objetivo não é descobrir o problema do projeto, mas:
- consolidar o problema de explicabilidade associado ao uso do sistema
- identificar os stakeholders que necessitam compreender, auditar ou validar as decisões do modelo
- caracterizar as necessidades explicativas iniciais, que irão orientar a Visão da Explicabilidade

**Quem**

- Engenheiro de Requisitos (líder), com apoio do Gerente de Projeto e validação dos stakholders-chave.

**Onde registrar**

[Documento de Visão de Explicabilidade](../artefatos/TEMPLATE-definir.visao.md):
- Seção 2.2 — Declaração de Posicionamento da Explicabilidade
- Seção 3.1 — Resumo dos Stakeholders

**Boas Práticas**

- Tratar esta atividade como ponto de partida do OpenUP4RE, assumindo que a necessidade de explicabilidade já existe.
- Evite propor solução antes de concordar sobre o problema.
- Trabalhe com exemplos reais do domínio para aumentar clareza.
- Garantir alinhamento terminológico com o glossário de explicabilidade ([relacionar ao glossário](TEMPLATE-glossario.md)).
- Revisar a declaração do problema ao final de cada iteração, se necessário.

  *Perguntas úteis*
- Quem precisa entender as decisões do sistema?
- Para qual finalidade (uso operacional, validação, auditoria, pesquisa, conformidade)?
- Em quais situações a falta de explicabilidade causa problemas?


***2. Adquirir consenso sobre o problema (não pule para soluções)***

**O que fazer**

- Conduzir workshops, entrevistas para definir qual é o problema de explicabilidade (p. ex. “não entendemos porque o modelo me fornece um resultado positivo”).
- Trabalhar o “problema por trás do problema” — identificar consequências (confiança, retrabalho, não conformidade).

**Quem**

- Engenheiro de Requisitos (facilitador), Stakeholders.

**Onde registrar**

- [Documento de Visão da Explicabilidade](../artefatos/TEMPLATE-definir.visao.md) → seção 4.1 Necessidades e Funcionalidades 
- [Itens gerados para Lista de Itens de Trabalho](Verificar)

**Boas Práticas**

-  [Guidaline: Técnica para obtenção de requisitos de explicabilidade](VERIFICAR)
---
***3. Capturar um vocabulário comum (glossário)***

**O que fazer**

Cada projeto envolvendo sistemas de Aprendizado de Máquina possui um conjunto de termos específicos relacionados à explicabilidade que precisam ser compreendidos por todos os stakeholders. Um glossário de explicabilidade garante uma comunicação clara ao longo do projeto e evita interpretações divergentes sobre conceitos técnicos, éticos e funcionais.

Trabalhe com os stakeholders para criar e manter um glossário que defina termos utilizados no contexto de explicabilidade, incluindo técnicas de interpretação, métricas, tipos de explicações, conceitos regulatórios e terminologia do domínio. Este glossário deve ser expandido e refinado continuamente durante todo o ciclo de vida do projeto, acompanhando a evolução do entendimento sobre o comportamento do modelo e das necessidades de explicação dos usuários.

- Construir um glossário com termos centrais: explicabilidade, interpretabilidade, local/global, saliência, confiança, rastreabilidade, mapa de calor, etc.
- Validar termos com stakeholders para evitar ambiguidade.

**Quem**

Engenheiro de Requisitos

**Onde registrar**

[Glossário](../artefatos/TEMPLATE-glossario.md) 

**Boas práticas**

O glossário é uma lista simples em ordem alfabética dos termos do domínio e suas definições. É importante cobrir três dimensões fundamentais:
- Terminologia técnica da área de explicabilidade - técnicas, métricas, tipos de explicação
- Terminologia de stakeholders e papéis explicáveis - quem recebe explicações e como usa
- Terminologia do domínio do problema: específica ao contexto de aplicação

---

***4. Consolidar as necessidades de explicabilidade***

**O que fazer**

Reunir as necessidades de explicabilidade identificadas para os diferentes stakeholders, eliminar repetições e atribuir a cada necessidade uma prioridade e uma versão planejada. Manter as necessidades em alto nível, concentrando-se no porquê, e não no como.

**Quem**

Engenheiro de Requisitos (facilitador), Stakeholders e Gerente de Projeto.

**Onde registrar**

[Documento de Visão da Explicabilidade](../artefatos/visao-explicabilidade.md) → seção 4.1 Necessidades

---

***5. Identificar as restrições no sistema (impactos para explicabilidade)***

**O que fazer**

Levantar restrições: regulatórias (LGPD, requisitos de auditoria), técnicas (modelo utilizados), qualidade (qualidade esperada para as explicações), econômicas (custo de geração de explicações), temporais (latência aceitável), compatibilidade (plataformas).

**Quem**

Engenheiro de Requisitos, Gerente de Projeto, Arquiteto e especialista em ética e regulação (se houver).

**Onde registrar**

[Documento de Visão da Explicabilidade](../tarefas/documento-requisito.md) → seção 4.1 Necessidades e Funcionalidade e 5. Outros Requisitos do Produto (Explicabilidade)

---
***6. Definir os limites da Explicabilidade***

**O que fazer**

Especificar até onde a explicabilidade deve chegar: quais decisões, quais módulos, para quais stakeholders.
Identificar interfaces onde as explicações aparecem (UI, API, relatórios) e entradas/saídas relacionadas.
Essa delimitação estabelece o escopo da explicabilidade, distinguindo os elementos do sistema que exigem mecanismos explicativos daqueles que não fazem parte do requisito.

Devem ser identificadas:
- As decisões, recomendações ou previsões do sistema que requerem explicação
- Os perfis de stakeholders que receberão explicações (por exemplo, usuários finais, especialistas de domínio, auditores)
- Os pontos de interação onde a explicação será apresentada

As informações de entrada e saída envolvidas no processo explicativo, incluindo dados, atributos relevantes e resultados do modelo.

**Quem**

Engenheiro de Requisitos, Arquiteto de Software e Gerente de Projeto.

**Onde registrar**

- Use o Checklist para Delimitar a Explicabilidade e registre as respostas na seção 6 da Visão da Explicabilidade.
- Tarefa: [Checklist para delimitar explicabilidade](../orientacoes/checklist-explicabilidade.md)

---

***7. Elaborar a Visão da Explicabilidade***

**O que fazer**

Consolidar no Documento de Visão da Explicabilidade as informações produzidas nos passos anteriores: declaração do problema, posicionamento, stakeholders e ambiente do usuário, necessidades, restrições, escopo e limites. O resultado é a versão preliminar da Visão, que será validada no passo seguinte.

**Quem**

Engenheiro de Requisitos.

**Onde registrar**

[Documento de Visão da Explicabilidade](../artefatos/visao-explicabilidade.md) (versão preliminar)

---
***8. Obter consenso (revisão da Visão)***

**O que fazer**

- Fazer revisão formal da Visão da Explicabilidade com stakeholders e time técnico; coletar aprovações, feedbacks e registrar decisões.
- Ajustar o [Documento de Visão da Explicabilidade](../artefatos/visao-explicabilidade.md), conforme consenso.
- Se a Visão não for aprovada, registrar os problemas identificados (Review Findings) e indicar qual parte do trabalho deve ser revista: a preparação (1.1) ou o desenvolvimento (1.2) da Visão.

**Quem**

Engenheiro de Requisitos (facilitador), Stakeholders, Gerente de Projeto, Arquiteto.

**Onde registrar**

- [Documento de Visão de Explicabilidade](../tarefas/definir-visao.md) (versão aprovada)

**Boas Práticas**

- [VAMOS TER UM DOCUMENTO INDICANDO BOAS PRÁTICAS?](#)

---

## Informações Adicionais

**Listas de Verificação:**  
- [Documento de Visão de Explicabilidade](../tarefas/documento-requisito.md) 

**Conceitos:**  
- [Requisitos](#)

  **Diretrizes:**  
- [Revisão eficaz de Requisitos](#)
- [Técnicas Para Obtenção de Requisitos de Explicabilidade](#)
---
**Referências:**  
- [Link para o OpenUP Original](file:///C:/Users/Livia%20Mancine/Downloads/OpenUP/Publish/openup/tasks/define_vision_9D36CF2F.html)

