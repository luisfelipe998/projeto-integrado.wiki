# Plano de Testes — Modelo V

## 1. Objetivo
Estabelecer as etapas e os tipos de teste necessários para garantir que o sistema seja desenvolvido corretamente (**verificação**) e atenda aos requisitos e expectativas do usuário (**validação**), conforme o modelo em “V”.

---

## 2. Estrutura do Modelo V

```mermaid
flowchart TB
  subgraph Verificação
    A[Levantamento de Requisitos] --> B[Análise de Sistema]
    B --> C[Desenho de Software]
    C --> D[Desenho de Módulos]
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

### 3.3 Desenho de Software ↔ Teste de Integração
**Objetivo:** Validar a comunicação e interação entre os módulos ou componentes do sistema.  
**Atividades:**
- Desenvolver e executar casos de teste de integração.
- Verificar interfaces, APIs e troca de dados entre componentes.  
**Responsável:** Líder Técnico de Integração.  
**Evidências:** Relatórios de integração e validação de contratos.

### 3.4 Desenho de Módulos ↔ Teste de Unidade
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

## 4. Ferramentas e Ambientes (Projeto JS/TS)

| Tipo de Teste   | Ferramenta                 | Finalidade resumida                                   |
|-----------------|------------------------------------|--------------------------------------------------------|
| **Unidade**     | Jest                 | Testes isolados de funções/módulos + cobertura         |
| **Integração**  | Supertest    | Exercitar contratos e dependências (HTTP/DB)           |
| **Sistema (API)** | Newman          | Execução de coleções da API (ponta a ponta via HTTP)   |
| **Aceitação**   | Gherkin | Validação contra critérios de aceite      |

---

## 5. Critérios de Aceitação
- Todos os requisitos devem possuir pelo menos um caso de teste associado.  
- 100% dos testes críticos devem ser executados e aprovados.  
- Nenhuma falha de alta severidade deve permanecer aberta.  
- Evidências de teste devem ser registradas e armazenadas junto à documentação.

---

## 6. Rastreabilidade

### 6.1 Estratégia
A rastreabilidade será garantida por meio de um arquivo gerado durante o processo de build, consolidando os vínculos entre requisitos, casos de teste e resultados obtidos.

### 6.2 Geração e Estrutura
- O pipeline de build consolidará relatórios de testes (por exemplo, resultados em formato JSON).
- Um script automatizado será responsável por gerar o arquivo de rastreabilidade, contendo:
  - Identificador do build;
  - Lista de requisitos e seus respectivos casos de teste;
  - Status de execução (aprovado ou reprovado);
  - Links ou referências para evidências (se aplicável).

### 6.3 Armazenamento
O artefato de execução dos testes será salvo em pasta específica do projeto.

