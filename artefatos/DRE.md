# Documento de Requisitos de Explicabilidade (DRE)

> **Projeto:** *Nome do Projeto*  
> **Data:** dd/mm/aaaa  
> **Versão:** 1.0  
---
O DRE reúne os resultados das tarefas do OpenUPExp. Cada parte é preenchida por uma tarefa:

|Parte| Conteúdo                  | Tarefa responsável                                 |
|-----|---------------------------|----------------------------------------------------|
|1    | Visão da Explicabilidade  |Definir a Visão                                    |
|2    |Glossário                  |Definir a Visão, atualizado nas demais tarefas      |
|3    |Requisitos Elicitados      |Encontrar e Descrever Requisitos de Explicabilidade|
|4    |Análise de Requisitos      |Analisar Requisitos de Explicabilidade              |
|5    |Especificação de Requisitos|Especificar Requisitos de Explicabilidade           |

O [Plano de Elicitação](plano-elicitação.md) é um artefato separado: ele prepara a elicitação, e os resultados são registrados na Parte 3.


# Parte 1 — Visão da Explicabilidade

## 1. Definição da Explicabilidade
Este documento apresenta uma visão geral do requisito de explicabilidade.

Sugestão:
O problema da falta de explicabilidade nas decisões do sistema de IA aplicado a [tarefa/objetivo do sistema] afeta diretamente [stakeholders impactados], pois gera [dificuldades observadas na prática, ex.: analistas não conseguem justificar uma recusa ao cliente; decisões são refeitas manualmente].

Uma solução bem-sucedida deve permitir que [stakeholder] consiga [ação esperada, ex.: entender os critérios usados em uma decisão, justificar a decisão a terceiros, identificar quando não seguir a recomendação].

---

## 2. Posicionamento

### 2.1 Declaração do Problema
Apresente uma declaração que resuma o problema que este projeto visa resolver. O seguinte formato pode ser utilizado:

| Elemento                     | Descrição                                                                                         |
|------------------------------|---------------------------------------------------------------------------------------------------|
| **O problema da**            | falta de explicabilidade em sistemas de IA                                    |
| **afeta**                    | Stakeholders impactados: clientes, usuários finais, reguladores, administradores                  |
| **cujo o impacto é**         | consequências observadas (exemplo: dificuldade de justificar decisões aos clientes, questionamentos em auditorias, usuários deixam de usar as recomendações do sistema, dificuldade de validação e retrabalho)|
| **uma solução bem sucedida seria**| o que a solução deve permitir (ex.: que o analista entenda e justifique cada recomendação) |

### 2.2 Declaração de Posicionamento da Explicabilidade (fazer para cada perfil de usuário que necessita de explicabilidade)

| Elemento | Descrição |
|----------|-----------|
| **Para quem** | público-alvo do sistema |
| **Para que** | necessitam compreender, auditar ou confiar nas decisões do sistema |
| **O (nome do produto)** | é um(a) *[categoria do produto]* |
| **Que** | O que o produto faz, seu benefício principal. |
| **Unlike** | *[principal alternativa concorrente]* |
| **Our product** | *[principal diferencial do produto]* |

Uma declaração de posicionamento comunica a intenção do produto e sua importância para todos os envolvidos no projeto.

## 3. Descrição dos stakeholders que necessitam de explicabilidade

### 3.1 Resumo dos stakeholders 

- descricao - Breve descrição do stakeholder e de sua relação com o sistema e/ou com a explicabilidade, conforme sustentado pelas informações disponíveis.

- responsabilidade - Síntese das principais responsabilidades, interesses ou expectativas do stakeholder em relação à explicabilidade do sistema, derivada das informações produzidas nas atividades anteriores.


| Stakeholders                     | Descrição                                      | Responsabilidade                                        |
|------------------------------|------------------------------------------------|---------------------------------------------------------|
| **Cliente**                  | representa a organização que financia o projeto| Garante que os requisitos de explicabilidade estejam alinhados com metas de negócio|
| **Usuário final**            | interage diretamente com o sistema             | Compreender e confiar nas explicações fornecidas                                   |
| **Regulador**                | Órgão de auditoria ou legislação               | Garantir conformidade legal e ética |


### 3.2 Ambiente do usuário
Descreva como os usuários trabalham e em que situações interagem com as decisões do sistema e com as explicações.

**Exemplos:**
- Em que momento da atividade o usuário recebe a decisão ou recomendação do sistema.
- Se a interação ocorre sob pressão de tempo ou em situações críticas.
- Se o usuário trabalha sozinho ou precisa justificar a decisão a outras pessoas (clientes, gestores, auditores).
- Com que frequência o usuário interage com o sistema.

As plataformas e os ambientes que limitam a solução são registrados na seção 5.2.

## 4. Visão Geral da Explicabilidade 

### 4.1 Necessidades 

Evite detalhes de design. Mantenha as descrições das funcionalidades em um nível geral. Concentre-se nas capacidades necessárias e no porquê (não em como) elas devem ser implementadas. Registre a prioridade das partes interessadas e o lançamento planejado para cada funcionalidade.

| Necessidade                     | Prioridade            |   Planned Release|
|---------------------------------|-----------------------|-------------------------------------------|
| **Entender por que o sistema chegou a uma decisão**     | Alta|   Versão 1  |
| **Justificar decisões aos clientes**                    | Alta |  Versão 1|
| **Permitir que auditores verifiquem decisões passadas** | Alta | Versão 2|
| **Receber explicações adequadas ao próprio perfil**     | Média |  Versão 1|

## 5. Restrições da Explicabilidade

Esta seção descreve as restrições que impactam a explicabilidade do sistema: normas e regulamentos aplicáveis, plataformas e ambientes de uso, dependências e assunções. Mantenha as restrições em alto nível; parâmetros detalhados, como tempos de resposta e critérios de qualidade das explicações, são definidos na Especificação.

---

### 5.1 Padrões, Normas e Regulamentos Aplicáveis

Liste normas técnicas, diretrizes regulatórias e regras organizacionais que impactam a explicabilidade.

**Exemplos:**
- Normas de transparência e auditabilidade aplicáveis ao domínio.
- Políticas internas de governança algorítmica.
- Diretrizes éticas que exigem explicações compreensíveis.

---

### 5.2 Plataforma e Ambientes

Descreva as plataformas e os ambientes em que as explicações serão disponibilizadas.

**Exemplos:**
- Plataformas web e desktop.
- Ambientes com baixa conectividade.
- Integração com sistemas já utilizados pelos usuários.

---

### 5.3 Dependências e Assunções

Identifica fatores externos que influenciam a viabilidade da explicabilidade.

**Exemplos:**
- A arquitetura deve permitir o registro de informações para auditoria posterior.
- O módulo de explicabilidade depende da disponibilidade de uma API de inferência estável.

> **Nota:** Se qualquer dependência ou assunção mudar, esta Visão deverá ser revisada.

---

### 5.4 Priorização das Restrições

| Requisito | Prioridade | Planned Release | 
|-----------|------------|--------------|
| Conformidade com normas e regulamentos aplicáveis | Alta | Versão 1 | 
| Operação em plataformas web e desktops | Alta | Versão 1 | 

---

## 6. Definição do Escopo e Limites da Explicabilidade

Especifique até onde a explicabilidade deve chegar, distinguindo os elementos do sistema que exigem explicação daqueles que não fazem parte do requisito.

| Elemento | Descrição |
|----------|-----------|
| **Resultados que requerem explicação** | decisões, recomendações ou previsões do sistema que devem ser explicadas |
| **Stakeholders que recebem explicações** | perfis que receberão explicações (ex.: usuários finais, especialistas de domínio, auditores) |
| **Pontos de interação** | onde a explicação será apresentada (ex.: interface, API, relatórios) |
| **Informações envolvidas** | dados, atributos e resultados do modelo envolvidos no processo explicativo |
| **Fora do escopo** | decisões, módulos ou stakeholders que não serão contemplados |

---
# Parte 2 — Glossário

Registre os termos do domínio e da explicabilidade usados no projeto, em ordem alfabética.

| Termo | Definição | Sinônimos e siglas |
|-------|-----------|--------------------|
| *ex.: explicação local* | *explicação de uma decisão específica do sistema* | *—* |


---

# Parte 3 — Requisitos Elicitados

Esta parte registra o resultado da tarefa [Encontrar e Descrever Requisitos de Explicabilidade](../tarefas/encontrar-descrever-requisitos.md). Os requisitos ficam no nível da necessidade: o que precisa ser explicado, para quem e em que contexto. Conteúdo, formato e mecanismos das explicações são definidos na Análise e na Especificação.

---

## 3.1 Necessidades levantadas

Registre cada necessidade nas palavras do stakeholder, com a fonte e a técnica utilizada (ver [Plano de Elicitação](plano-elicitação.md)).

| ID | Necessidade | Stakeholder / fonte | Técnica / sessão | Necessidade da Visão (seção 4.1) |
|----|-------------|---------------------|------------------|----------------------------------|
| *NEC-01* | *"Quando o sistema nega o crédito, não sei o que dizer ao cliente."* | *analista de crédito* | *entrevista, sessão 1* | Justificar decisões aos clientes |

---

## 3.2 Requisitos de explicabilidade elicitados

| ID | Requisito | O que explicar | Para quem | Contexto | Necessidades de origem |
|----|-----------|----------------|-----------|----------|------------------------|
| *REQ-01* | *O sistema deve explicar ao analista de crédito por que uma solicitação foi aprovada ou negada* | *decisão de aprovar ou negar o crédito* | *analista de crédito* | *atendimento ao cliente após a decisão* | *NEC-01* |

---
## 3.3 Requisitos complementares

| ID | Requisito complementar | Tipo | Fonte | Requisitos de explicabilidade afetados |
|----|------------------------|------|-------|----------------------------------------|
| *RC-01* | *As explicações não devem expor dados pessoais de outros clientes.* | *privacidade* | *LGPD* | *REQ-01* |

Exemplo de tipos possíveis: privacidade, segurança, desempenho, auditoria e rastreabilidade, conformidade legal e regulatória, limitação técnica do modelo.

---

## 3.4 Decisões e pendências (opcional)

Use esta seção quando houver decisões ou pendências relevantes a registrar durante a obtenção de consenso.

| Data | Decisão ou pendência | Requisitos envolvidos | Responsável |
|------|----------------------|-----------------------|-------------|
| *dd/mm/aaaa* | *ex.: necessidades divergentes entre analistas e auditores resolvidas em reunião* | *REQ-01* | *Engenheiro de Requisitos* |

---
# Parte 4 — Análise dos Requisitos

Esta parte registra o resultado da tarefa [Analisar Requisitos de Explicabilidade](../tarefas/analisar-requisito.md). Os IDs dos requisitos (REQ) são os mesmos da Parte 3.

## 4.1 Caracterização dos requisitos

| Requisito | Contexto de uso | Impacto da decisão | Obrigações regulatórias, éticas ou organizacionais | Aspecto explicativo |
|-----------|-----------------|--------------------|----------------------------------------------------|---------------------|
| *REQ-01* | *atendimento ao cliente após a decisão* | *alto: afeta o acesso ao crédito* | *LGPD, art. 20* | *Justificativa* |

---

## 4.2 Mapa de contribuições meio-fim

Registre a contribuição principal e as contribuições secundárias de cada requisito. Requisitos não cobertos pela taxonomia são registrados com o aspecto "Não coberto" e a decisão tomada.

| Requisito | Requisito do catálogo | Aspecto de qualidade | Contribuição | Rótulo | Justificativa |
|-----------|-----------------------|----------------------|--------------|--------|---------------|
| *REQ-01* | *ER01* | *Trustworthiness* | *principal* | *Help (+)* | *[o que a explicação disponibiliza] permite [quem] [efeito no aspecto]* |
| *REQ-01* | *ER01* | *Transparency* | *secundária (limitações, com ER02)* | *Some+* | *…* |

---
## 4.3 Tipos de explicação

| Requisito | Tipo(s) de explicação | Forma de apresentação | Justificativa |
|-----------|-----------------------|-----------------------|---------------|
| *REQ-01* | *Example-based Explanation* | *textual: lista dos casos anteriores mais semelhantes e o resultado de cada um* | *o analista entende a decisão comparando a solicitação com casos semelhantes já avaliados, sem precisar de detalhes técnicos do modelo* |

---
## 4.4 Conflitos e resoluções

| ID | Requisitos envolvidos | Conflito | Resolução proposta |
|----|-----------------------|----------|--------------------|
| *CF-01* | *REQ-01, RC-01* | *detalhar fatores da decisão x não expor dados pessoais* | *apresentar fatores agregados* |

---

## 4.5 Dependências e restrições

| Requisito | Depende de | Restrição | Origem da restrição | Impacto |
|-----------|------------|-----------|---------------------|---------|
| *REQ-01* | *rastreabilidade das decisões* | *proteção de dados pessoais* | *LGPD* | *limita os atributos exibidos* |

---

## 4.6 Viabilidade

| Requisito | Técnica | Regulatória | Operacional | Econômica | Observações |
|-----------|---------|-------------|-------------|-----------|-------------|
| *REQ-01* | *Sim* | *Sim* | *Sim* | *Sim* | *o modelo suporta explicações locais* |

---

## 4.7 Priorização

| Requisito | Prioridade (MoSCoW) | Justificativa |
|-----------|---------------------|---------------|
| *REQ-01* | *Must Have* | *necessidade de alta prioridade na Visão; contribui para Trustworthiness e Transparency* |

---

## 4.8 Decisões e pendências (opcional)

| Data | Decisão ou pendência | Requisitos envolvidos | Responsável |
|------|----------------------|-----------------------|-------------|
| *dd/mm/aaaa* | *…* | *REQ-01* | *Engenheiro de Requisitos* |




# Parte 5 — Especificação dos Requisitos

Esta parte registra o resultado da tarefa [Especificar os Requisitos de Explicabilidade](../tarefas/especificar-requisitos.md). Os IDs dos requisitos (REQ, RC) são os mesmos das Partes 3 e 4.

---
## 5.1 Requisitos selecionados para especificação

Registre os requisitos especificados nesta iteração, com base na priorização (seção 4.7), na viabilidade (seção 4.6) e nas dependências (seção 4.5).

| Requisito | Prioridade (MoSCoW) | Selecionado nesta iteração? | Justificativa |
|-----------|---------------------|-----------------------------|---------------|
| *REQ-01* | *Must Have* | *Sim* | *requisito essencial; viável e sem dependências pendentes* |

---

## 5.2 Histórias de Usuário

Formato: Como <stakeholder>, Quero <necessidade de explicabilidade>, Para <benefício esperado>.

| ID | Requisito | História de Usuário |
|----|-----------|---------------------|
| *HU-01* | *REQ-01* | *Como analista de crédito, quero ver os casos anteriores mais semelhantes à solicitação e o resultado de cada um, para entender e justificar ao cliente por que a solicitação foi aprovada ou negada.* |

---

## 5.3 Características da explicação

Parta do tipo e da forma de explicação definidos na seção 4.3. Alterações em relação à análise devem ser justificadas.

| HU | Característica | Especificação |
|----|----------------|---------------|
| *HU-01* | *Público-alvo* | *analista de crédito* |
| *HU-01* | *Tipo de explicação* | *Example-based Explanation* |
| *HU-01* | *Conteúdo* | *casos anteriores mais semelhantes, o resultado de cada um e o grau de semelhança com a solicitação* |
| *HU-01* | *Forma de apresentação* | *textual (lista de casos)* |
| *HU-01* | *Nível de detalhamento e linguagem* | *linguagem acessível, sem termos técnicos do modelo* |
| *HU-01* | *Momento* | *após a decisão, sob demanda* |
| *HU-01* | *Restrições* | *os casos são apresentados sem dados pessoais de outros clientes (CF-01, RC-01)* |

---

## 5.4 Critérios de aceitação

Formato: Dado–Quando–Então (Given–When–Then). Cada característica da seção 5.3 deve ser coberta por pelo menos um critério.

| ID | HU | Critério de aceitação |
|----|----|-----------------------|
| *CA-01.1* | *HU-01* | *Dado que uma solicitação de crédito foi avaliada pelo sistema, quando o analista solicitar a explicação do resultado, então o sistema apresenta os casos anteriores mais semelhantes, com o resultado de cada um.* |
| *CA-01.2* | *HU-01* | *Dado que a explicação foi apresentada, quando o analista consultar os casos semelhantes, então nenhum dado pessoal de outros clientes é exibido.* |

---

## 5.5 Matriz de rastreabilidade

| Necessidade da Visão (seção 4.1) | Necessidade | Requisito | Requisito do catálogo | Aspecto de qualidade | Prioridade | HU | Critérios de aceitação |
|----------------------------------|-------------|-----------|-----------------------|----------------------|------------|----|------------------------|
| *Justificar decisões aos clientes* | *NEC-01* | *REQ-01* | *ER01* | *Trustworthiness* | *Must Have* | *HU-01* | *CA-01.1, CA-01.2* |
| *—* | *—* | *RC-01* | *—* | *—* | *—* | *HU-01* | *CA-01.2* |

---

## 5.6 Decisões e pendências (opcional)

| Data | Decisão ou pendência | Requisitos envolvidos | Responsável |
|------|----------------------|-----------------------|-------------|
| *dd/mm/aaaa* | *ex.: grau de semelhança exibido como percentual, acordado com os analistas* | *REQ-01* | *Engenheiro de Requisitos* |

                                      























