# Tarefa: Especificar os Requisitos de Explicabilidade (Passos)

**Descrição:** 

Esta tarefa descreve como especificar os requisitos de explicabilidade analisados, documentando-os por meio de Histórias de Usuário (HU), características da explicação e critérios de aceitação, de forma estruturada, rastreável e verificável.

Observação:
- A Visão da Explicabilidade está consolidada e estabelece o direcionamento estratégico da explicabilidade no projeto.
- Os requisitos de explicabilidade foram elicitados (DRE, Parte 3) e analisados quanto aos aspectos de qualidade, tipos de explicação, conflitos, dependências, viabilidade e prioridade (DRE, Parte 4, versão aprovada).
- Nesta tarefa, os requisitos selecionados para a iteração são especificados em nível suficiente para orientar a implementação e a validação dos mecanismos de explicação.
- A especificação utiliza HU como principal técnica de representação, complementadas pelas características da explicação e por critérios de aceitação.
- O resultado desta tarefa é a Parte 5 do Documento de Requisitos de Explicabilidade (DRE).

[Disciplina: Requisitos](../disciplina/requisitos.md)

**Objetivo**

Transformar os requisitos de explicabilidade analisados em requisitos claros, completos, consistentes, rastreáveis e verificáveis, que orientem a implementação e a validação dos mecanismos de explicação do sistema de IA.

## Relacionamentos

**Papéis**  
- **Executor Principal:** [Engenheiro de Requisitos](../papeis/engenheiro-requisitos.md)
- **Executores Adicionais:** [Stakeholders](../papeis/stakeholders.md), [Especialista de Domínio](../papeis/especialista-dominio.md), [Especialista em IA](../papeis/especialista-IA.md), [Especialista em Ética e Regulação](../papeis/especialista-regulação.md), [Arquiteto de Software](../papeis/arquiteto-software.md), [Desenvolvedor](../papeis/desenvolvedor.md), [Testador](../papeis/testador.md), [Gerente de Projeto](../papeis/gerente-projeto.md)

**Entradas**  
- **Obrigatório:**  
  - [Documento de Requisitos de Explicabilidade - DRE](../artefatos/DRE.md) → Parte 4, Análise dos Requisitos (versão aprovada)
- **Opcional:**  
  - [Visão da Explicabilidade](../artefatos/visao-explicabilidade.md)
  - [Glossário](../artefatos/glossario.md)
- **Saídas:**  
   - [Documento de Requisitos de Explicabilidade - DRE](../artefatos/DRE.md) → Parte 5, Especificação dos Requisitos (versão aprovada)
   - Matriz de rastreabilidade (DRE, seção 5.5)
   - [Glossário](../artefatos/glossario.md) (atualizado)
   - Review Findings (quando a especificação não é aprovada)

---
## Passos

Os passos correspondem às atividades do processo de Especificação no BPMN do OpenUPExp: os passos 1 e 2 correspondem ao subprocesso 4.1, os passos 3 a 7 ao subprocesso 4.2 e o passo 8 ao subprocesso 4.3.

***1. Revisar os requisitos analisados (4.1.1)***

**O que fazer**

Revisar a Parte 4 do DRE (versão aprovada) para compreender, de cada requisito, o aspecto de qualidade associado, o tipo e a forma de explicação definidos, os conflitos resolvidos, as dependências, a viabilidade e a prioridade. Essas informações são a base da especificação.

**Quem**

Engenheiro de Requisitos.

**Onde registrar**

Não há registro próprio. Dúvidas ou inconsistências encontradas na Parte 4 devem ser registradas na seção 5.6 Decisões e pendências (opcional).

**Boas Práticas**

- Verificar se todos os requisitos aprovados na análise possuem tipo de explicação, viabilidade e prioridade registrados.
- Consultar o Glossário para manter a mesma terminologia usada na análise.

---

***2. Selecionar os requisitos para especificação (4.1.2)***

**O que fazer**

Selecionar os requisitos que serão especificados na iteração atual, com base na priorização MoSCoW (DRE, seção 4.7), na viabilidade (seção 4.6) e nas dependências (seção 4.5). Requisitos classificados como Won't Have (for now) não são especificados nesta iteração.

**Quem**

ngenheiro de Requisitos, com apoio do Gerente de Projeto.

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.1 Requisitos selecionados para especificação

**Boas Práticas**
- Iniciar pelos requisitos Must Have.
- Incluir na seleção os requisitos dos quais um requisito selecionado depende.
- Registrar a justificativa quando um requisito priorizado não for selecionado. 
---


***3. Especificar requisitos utilizando Histórias de Usuário (4.2.1)***

**O que fazer**

Especificar cada requisito selecionado utilizando HU, descrevendo quem necessita da explicação, qual necessidade deve ser atendida e qual benefício é esperado.

As HU representam o comportamento esperado do sistema sob a perspectiva do stakeholder e servem como principal meio de comunicação entre stakeholders, equipe de desenvolvimento e demais participantes do projeto.

**Quem**

Engenheiro de Requisitos, Stakeholders, Especialista de Domínio e Especialista em IA (quando aplicável).

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.2 Histórias de Usuário

**Boas Práticas**
 Escrever as histórias em linguagem simples, clara e orientada ao valor para o stakeholder.
- Utilizar um padrão consistente para todas as histórias.
- Especificar apenas uma necessidade principal por história.
- Evitar detalhes de implementação ou da técnica de explicabilidade.
- Expressar no benefício ("Para") o efeito ligado ao aspecto de qualidade associado na análise (DRE, seção 4.2).
- Formato recomendado:

  Como <stakeholder>
  Quero <necessidade de explicabilidade>
  Para <benefício esperado>

Exemplo:

Como analista de crédito
Quero ver os casos anteriores mais semelhantes à solicitação e o resultado de cada um
Para entender e justificar ao cliente por que a solicitação foi aprovada ou negada
---

***4. Especificar as características da explicação (4.2.2)***

**O que fazer**

Especificar as características esperadas da explicação associada a cada HU, a partir do tipo e da forma de explicação definidos na análise (DRE, seção 4.3). O objetivo é complementar a HU com o que a equipe precisa saber sobre a explicação, sem definir algoritmos ou técnicas de implementação.

As características podem incluir:

- público-alvo;
- tipo de explicação (por exemplo, Example-based Explanation);
- conteúdo (elementos de informação apresentados, por exemplo, fatores, evidências, limitações);
- forma de apresentação (textual, visual, numérica ou combinada);
- nível de detalhamento e linguagem (técnica ou acessível);
- momento (antes, durante ou após a decisão; sob demanda ou automática);
- restrições aplicáveis (por exemplo, resolução de conflito registrada na seção 4.4).

**Quem**

Engenheiro de Requisitos, Especialista de Domínio, Especialista em IA e Stakeholders.

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.3 Características da explicação

**Boas Práticas**
- Descrever as características sob a perspectiva do stakeholder.
- Manter consistência com o tipo e a forma definidos na análise; alterações devem ser justificadas.
- Incorporar as resoluções de conflito (por exemplo, apresentar casos anonimizados quando houver restrição de privacidade).
- Registrar somente informações relevantes para a implementação e a validação.

---

***5. Definir critérios de aceitação (4.2.3)***

**O que fazer**

Definir critérios de aceitação para cada HU, estabelecendo condições objetivas que permitam verificar se a explicação foi implementada conforme especificado. Os critérios devem cobrir as características definidas no passo 4.

**Quem**

Engenheiro de Requisitos, Stakeholders, Especialista de Domínio e Testador (quando necessário).

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.4 Critérios de aceitação

**Boas Práticas**
- Especificar critérios claros, objetivos e verificáveis.
- Definir critérios independentes da tecnologia utilizada.
- Evitar critérios vagos ou subjetivos (por exemplo, "a explicação deve ser clara"); preferir condições observáveis.
- Validar os critérios com os stakeholders.
- Formato recomendado: Dado–Quando–Então (Given–When–Then).

  Exemplo:

Dado que uma solicitação de crédito foi avaliada pelo sistema
Quando o analista solicitar a explicação do resultado
Então o sistema apresenta os casos anteriores mais semelhantes, com o resultado de cada um, sem exibir dados pessoais de outros clientes
---

***6. Estabelecer rastreabilidade (4.2.4)***

**O que fazer**
Relacionar cada requisito especificado aos artefatos das etapas anteriores, permitindo acompanhar sua origem e evolução e apoiar análises de impacto.

Cada linha da matriz deve relacionar, quando aplicável:

- necessidade da Visão (nome) e necessidade levantada (NEC);
- requisito elicitado (REQ ou RC);
- requisito do catálogo e aspecto de qualidade (DRE, seção 4.2);
- prioridade;
- HU e critérios de aceitação.

**Quem**

Engenheiro de Requisitos

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.5 Matriz de rastreabilidade

**Boas Práticas**
- Manter identificadores únicos e convenções consistentes (por exemplo, HU-01, CA-01.1).
- Garantir rastreabilidade bidirecional.
- Atualizar a matriz sempre que houver alterações.
- Evitar registros duplicados.

---

***7. Obter consenso (4.2.5)***

**O que fazer**

Conduzir uma revisão colaborativa da especificação com os stakeholders e a equipe do projeto, confirmando que as HU, as características da explicação e os critérios de aceitação representam corretamente as necessidades identificadas na elicitação e na análise.

**Quem**

Engenheiro de Requisitos (facilitador), Stakeholders, Gerente de Projeto, Arquiteto de Software, Especialista de Domínio e Especialista em IA.

**Onde registrar**

[DRE](../artefatos/DRE.md) → seção 5.6 Decisões e pendências (opcional)
