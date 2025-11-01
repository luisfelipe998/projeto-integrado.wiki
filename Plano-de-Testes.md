# Plano de Testes — Modelo V

## 1. Objetivo
Estabelecer as etapas e os tipos de teste necessários para garantir que o sistema seja desenvolvido corretamente (**verificação**) e atenda aos requisitos e expectativas do usuário (**validação**), conforme o modelo em “V”.

Os testes se encontram na pagina `/tests` do projeto, com cada um apresentando um README.md apropriado.

## 1.1 Dentro do Escopo

Validação dos **requisitos funcionais** definidos.

## 1.2 Fora do Escopo
Validação de **requisitos não funcionais**, que serão tratados posteriormente, tais como:
- **Desempenho e capacidade**: latência, throughput, carga
- **Segurança**: autenticação, autorização, vulnerabilidades
- **Disponibilidade e continuidade**: resiliência, recuperação
- **Confiabilidade**: erros, retries, idempotência
- **Escalabilidade**: horizontal evertical

---

## 2. Estrutura do Modelo V

```mermaid
flowchart TB
  subgraph Verificação
    A[Levantamento de Requisitos] --> B[Análise de Sistema]
    B --> C[Design de Software]
    C --> D[Design de Módulos]
  end

  D --> E[Codificação]

  subgraph Validação
    H[Teste de Unidade] --> I[Teste de Integração]
    I --> J[Teste de Sistema]
    J --> K[Teste de Aceitação]
  end

  A --- K
  B --- J
  C --- I
  D --- H
```

## 3. Fases do Modelo V

### 3.1 Levantamento de Requisitos ↔ Teste de Aceitação
**Objetivo:** Garantir que o produto final atenda às necessidades e expectativas do usuário.  
**Atividades:**
- Documentar e validar requisitos de negócio e critérios de aceitação.
- Definir e executar casos de teste de aceitação.  
**Responsável:** Product Owner.  
**Evidências:** Plano de testes de aceitação e registros de aprovação.

### 3.2 Análise de Sistema ↔ Teste de Sistema
**Objetivo:** Verificar se o sistema completo cumpre os requisitos funcionais e não funcionais definidos.  
**Atividades:**
- Analisar especificações técnicas e fluxos do sistema.
- Executar testes ponta a ponta, cobrindo funcionalidade, desempenho e segurança.  
**Responsável:** QA Líder.  
**Evidências:** Relatórios de execução e registros de resultados.

### 3.3 Design de Software ↔ Teste de Integração
**Objetivo:** Validar a comunicação e interação entre os módulos ou componentes do sistema.  
**Atividades:**
- Desenvolver e executar casos de teste de integração.
- Verificar interfaces, APIs e troca de dados entre componentes.  
**Responsável:** Líder Técnico de Integração.  
**Evidências:** Relatórios de integração e validação de contratos.

### 3.4 Design de Módulos ↔ Teste de Unidade
**Objetivo:** Garantir que cada módulo funcione corretamente de forma isolada.  
**Atividades:**
- Criar e executar testes de unidade automatizados.
- Validar funções, métodos e cálculos individuais.  
**Responsável:** Desenvolvedor Líder do Módulo.  
**Evidências:** Resultados dos testes de unidade e relatórios de cobertura.

### 3.5 Codificação
**Objetivo:** Implementar o código conforme o design, os requisitos e os padrões estabelecidos.  
**Atividades:**
- Programação, revisão de código e integração contínua.
- Execução dos testes automatizados definidos nas fases anteriores.  
**Responsável:** Líder de Desenvolvimento.  
**Evidências:** Código versionado, histórico de builds e registros de execução de testes.

---

## 4. Governança e Papéis (Matriz RACI Simplificada)

| Atividade / Etapa                                   | Product Owner | QA Líder | Líder Técnico de Integração | Líder de Desenvolvimento | Dev(s) do Módulo | DevOps/CI |
|-----------------------------------------------------|:-------------:|:--------:|:----------------------------:|:------------------------:|:----------------:|:---------:|
| Definir requisitos e critérios de aceitação         | RA             | C        | I                            | I                        | I                | I         |
| Planejar estratégia de testes (Modelo V)            | C             | RA        | C                            | C                        | I                | C         |
| Casos de teste de aceitação (UAT)                   | A             | R        | I                            | I                        | I                | I         |
| Casos de teste de sistema                           | C             | R        | C                            | C                        | I                | I         |
| Casos de teste de integração                        | I             | C        | R                            | C                        | C                | I         |
| Casos de teste de unidade                           | I             | C        | C                            | R                        | R                | I         |
| Execução de testes (por fase)                       | I             | R        | R (integração)                | R (unidade)              | R                | C         |
| Gestão de defeitos (triagem e priorização)          | A             | R        | C                            | C                        | I                | I         |
| Aprovação de release / aceite final                 | A             | C        | I                            | C                        | I                | C         |

Legenda: **R** = Responsável · **A** = Aprovador · **C** = Consultado · **I** = Informado

## 5. Ferramentas e Ambientes (Projeto JS/TS)

| Tipo de Teste   | Ferramenta                 | Finalidade resumida                                   |
|-----------------|------------------------------------|--------------------------------------------------------|
| **Unidade**     | Jest                 | Testes isolados de funções/módulos + cobertura         |
| **Integração**  | Testcontainers    | Exercitar contratos e dependências (HTTP/DB)           |
| **Sistema (API)** | Bru CLI          | Execução de coleções da API (ponta a ponta via HTTP)   |
| **Aceitação**   | Gherkin | Validação contra critérios de aceite      |

---

## 6. Critérios de Aceitação
- Todos os requisitos devem possuir pelo menos um caso de teste associado.  
- 100% dos testes críticos devem ser executados e aprovados.  
- Nenhuma falha de alta severidade deve permanecer aberta.  
- Evidências de teste devem ser registradas e armazenadas junto à documentação.

---

## 7. Rastreabilidade

### 7.1 Estratégia
A rastreabilidade será garantida por meio de um arquivo gerado durante o processo de build, consolidando os vínculos entre requisitos, casos de teste e resultados obtidos.

### 7.2 Geração e Estrutura
- O pipeline de build consolidará relatórios de testes (por exemplo, resultados em formato JSON).
- Um script automatizado será responsável por gerar o arquivo de rastreabilidade, contendo:
  - Identificador do build;
  - Lista de requisitos e seus respectivos casos de teste;
  - Status de execução (aprovado ou reprovado);
  - Links ou referências para evidências (se aplicável).

### 7.3 Armazenamento
O artefato de execução dos testes será salvo em artefato atrelado ao build na github action e armazenado por 90 dias.

---

## 8. Gestão de Defeitos

### 8.1 Objetivo

Padronizar a identificação, registro, triagem, correção, verificação e encerramento de defeitos encontrados nas fases de teste.

### 8.2 Fluxo
1. **Registro**: abrir item com título claro, passos para reproduzir, resultado obtido/esperado, evidências (logs/prints), ambiente e versão.
2. **Classificação**: atribuir **severidade** (Crítica/Alta/Média/Baixa) e **prioridade** (P1–P4).
3. **Triagem**: avaliar impacto/escopo, responsável técnico e plano de correção.
4. **Correção**: implementação e revisão de código, com referência ao defeito.
5. **Validação**: reexecutar cenário, **teste de regressão** relacionado e atualizar evidências.
6. **Encerramento/Reabertura**: encerrar quando validado; reabrir se o problema persistir ou houver efeitos colaterais.

### 8.3 Regras gerais:
- Defeitos **Críticos/Altos** bloqueiam avanço da fase/entrega.
- Toda correção exige **evidência** e, quando aplicável, **teste automatizado** associado.
- Métricas mínimas: defeitos por severidade, tempo médio de correção (MTTR), taxa de reabertura.

**Ferramenta de rastreio:** utilizar o rastreador oficial do projeto. Criar uma "Issue" que após análise será promovida para uma atividade (task) na aba Projects do repositório.
