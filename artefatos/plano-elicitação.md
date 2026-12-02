# Plano de Elicitação — Requisito de Explicabilidade
> **Projeto:** *Nome do Projeto*  
> **Data:** dd/mm/aaaa  
> **Versão:** 1.0  

---
Este plano prepara a elicitação dos requisitos de explicabilidade. Ele é elaborado a partir da Visão da Explicabilidade aprovada e define
o que será elicitado, de quais fontes e com quais técnicas.

No OpenUP, a tarefa Encontrar e Descrever os Requisitos recomenda preparar as reuniões com os stakeholders para que sejam produtivas, 
usando as informações da Visão. O OpenUPExp torna essa preparação explícita neste plano. A estrutura das seções 2 e 3 segue o SWEBOK v4.0 
(cap. 1, seção 2 – Requirements Elicitation).

A elicitação busca responder a quatro perguntas:

- O que precisa ser explicado?
- Quem precisa das explicações?
- Quando, ou em que contexto, as explicações são necessárias?
- Quais requisitos complementares influenciam a explicabilidade?

Mantenha o plano no nível da Elicitação: concentre-se nas necessidades de explicabilidade. Conteúdo, formato e mecanismos das explicações
são tratados na Análise e na Especificação.

Os resultados das sessões são registrados na seção 3 (Requisitos Elicitados) do Documento de Requisitos de Explicabilidade - DRE.

---
## 1. Objetivo e escopo da elicitação

Descreva o que esta elicitação deve cobrir, com base nas necessidades e no escopo definidos na Visão.

|Necessidade (Visão, seção 4.1)| Elicitada nesta iteração?|Resultados a investigar (Visão, seção 6)|
|----------------------|------------------------------------------------------|---------------------------|
|ex.: Entender por que o sistema chegou a uma decisão|Sim (Versão 1)|ex.: recusa ou aprovação de crédito
|ex.: Justificar decisões aos clientes| Sim (Versão 1)|ex.: recusa de crédito |
|ex.: Permitir que auditores verifiquem decisões passadas| Não (Versão 2) | --|

## 2. Fontes de requisitos

Identifique todas as fontes potenciais, humanas e não humanas.

### 2.1 Stakeholders

Faça uma análise de stakeholders para identificar o maior número possível de classes de stakeholders, evitando privilegiar apenas as mais representadas. Parta da seção 3.1 da Visão.

Classes a considerar: clientes; usuários (separados em classes de usuários); especialistas no domínio; equipe de operação e de suporte; órgãos reguladores; pessoas que podem ser afetadas pelas decisões do sistema; desenvolvedores.

|Classe de stakeholder| 	Relação com a explicabilidade| Disponibilidade para as sessões  |
|----------------------|------------------------------------------------------|---------------------------|
|ex.: analistas de crédito (usuários)|usam a recomendação do sistema e precisam justificá-la ao cliente|alta|
|ex.: solicitantes de crédito (afetados)| recebem a decisão e podem contestá-la | baixa |
|ex.: auditores (reguladores)|verificam decisões passadas|baixa|

### 2.2 Outras fontes

|Tipo de fonte| 	Fonte| O que se espera encontrar |
|----------------------|------------------------------------------------------|---------------------------|
|Documentação|ex.: requisitos de versões anteriores, manuais de processo|em que momento a decisão do sistema é usada|
|Outros sistemas|ex.: sistemas que fornecem dados ao modelo|informações disponíveis para explicar as decisões|
|Contexto de negócio|ex.: políticas e processos da organização|regras internas sobre justificativa de decisões|
|Ambiente computacional|ex.: plataformas em que o sistema opera|onde as explicações poderão ser apresentadas|

Normas e regulamentos aplicáveis vêm da seção 5.1 da Visão.


