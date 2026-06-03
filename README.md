# ☁️ Caderno Temático: Cloud Computing Avançado (AWS · Azure · GCP)
> Projeto desenvolvido como parte do desafio prático da [DIO](https://www.dio.me/) — explorando o NotebookLM como ferramenta de aprendizagem ativa.

---

## 📌 Contexto e Objetivos

### Por que Cloud Computing Avançado?
O mercado de nuvem continua em expansão acelerada, com demanda crescente por profissionais capazes de projetar arquiteturas resilientes, seguras e com otimização de custos em ambientes multicloud. Este caderno temático foi criado para consolidar conhecimentos além do nível de certificação básica, explorando padrões arquiteturais, estratégias de governança e comparações técnicas entre os três principais provedores.

### Objetivos de Estudo
- [ ] Compreender padrões arquiteturais avançados (Well-Architected Framework nas três clouds)
- [ ] Dominar estratégias de multicloud e hybrid cloud com foco em interoperabilidade
- [ ] Aprofundar conhecimentos em segurança, IAM e compliance nas três plataformas
- [ ] Comparar serviços equivalentes entre AWS, Azure e GCP para tomada de decisão técnica
- [ ] Explorar FinOps: otimização de custos e governança financeira em nuvem
- [ ] Entender padrões de observabilidade e SRE aplicados a ambientes cloud-native

---

## 📚 Curadoria de Fontes

As fontes abaixo foram selecionadas por serem **abertas, oficiais e de alta credibilidade técnica**, adequadas para upload no NotebookLM.

| # | Fonte | Tipo | Link |
|---|-------|------|------|
| 1 | **AWS Well-Architected Framework** — Whitepaper oficial da Amazon com os 6 pilares de arquitetura em nuvem | PDF / Web | [aws.amazon.com/architecture/well-architected](https://aws.amazon.com/architecture/well-architected/) |
| 2 | **Microsoft Azure Architecture Center** — Guias de padrões de design e boas práticas para Azure | Web | [learn.microsoft.com/azure/architecture](https://learn.microsoft.com/en-us/azure/architecture/) |
| 3 | **Google Cloud Architecture Framework** — Framework de arquitetura com foco em confiabilidade, segurança e eficiência | Web / PDF | [cloud.google.com/architecture/framework](https://cloud.google.com/architecture/framework) |
| 4 | **NIST Cloud Computing Definition (SP 800-145)** — Definição técnica e formal de cloud computing pelo instituto americano de padrões | PDF | [nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf](https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-145.pdf) |
| 5 | **FinOps Foundation — Cloud FinOps Open Book** — Guia aberto sobre gestão financeira de nuvem, práticas de otimização e cultura FinOps | Web | [finops.org/introduction/what-is-finops](https://www.finops.org/introduction/what-is-finops/) |

> 💡 **Dica de upload no NotebookLM:** Para fontes em formato web, use a opção "Website URL" diretamente. Para PDFs, faça o download e suba o arquivo. O NotebookLM indexa melhor documentos com estrutura clara de seções.

---

## 🧪 Engenharia de Prompts e Cicatrizes

Esta seção documenta as perguntas estratégicas elaboradas, variações testadas e as lições aprendidas no processo de extração de conhecimento com a IA.

---

### Prompt 1 — Comparação de Serviços Equivalentes

**Objetivo:** Criar uma tabela comparativa de serviços entre as três clouds.

**Prompt inicial (v1):**
```
Compare os serviços de computação serverless da AWS, Azure e GCP.
```
**Problema:** A resposta foi genérica demais, sem profundidade técnica.

**Prompt refinado (v2):**
```
Você é um arquiteto de soluções cloud sênior. Com base nas fontes carregadas,
crie uma tabela comparativa detalhada entre AWS Lambda, Azure Functions e
Google Cloud Functions, abordando: limites de execução, cold start,
integrações nativas com outros serviços, modelo de precificação e casos de uso
ideais para cada um. Indique as fontes utilizadas.
```
**Resultado:** Tabela estruturada com 6 dimensões de comparação, com referências cruzadas entre os whitepapers da AWS e do GCP. ✅

**Lição aprendida (cicatriz):** Especificar o **papel da IA** ("arquiteto sênior") e pedir **estrutura de saída** ("tabela") + **dimensões específicas** aumentou drasticamente a qualidade da resposta.

---

### Prompt 2 — Well-Architected: Pilares Comparados

**Objetivo:** Entender as diferenças filosóficas entre os frameworks das três clouds.

**Prompt (v1):**
```
Quais são as diferenças entre o Well-Architected Framework da AWS e o
equivalente do GCP?
```
**Problema:** O NotebookLM mesclou informações sem distinguir claramente as fontes.

**Prompt refinado (v2):**
```
Com base exclusivamente nos documentos das fontes 1 (AWS Well-Architected)
e 3 (Google Cloud Architecture Framework), liste lado a lado os pilares/
dimensões de cada framework. Para cada par, explique: (a) onde há alinhamento
conceitual, (b) onde há divergência de abordagem e (c) qual deles trata o tema
com maior profundidade técnica nas fontes disponíveis.
```
**Resultado:** Análise comparativa com citações diretas de cada documento. ✅

**Lição aprendida:** Referenciar as fontes **pelo número** ("fonte 1", "fonte 3") no prompt ajuda o NotebookLM a não misturar informações entre documentos.

---

### Prompt 3 — FinOps e Otimização de Custos

**Objetivo:** Extrair práticas acionáveis de FinOps para ambientes multicloud.

**Prompt (v1):**
```
Como otimizar custos em cloud?
```
**Problema:** Resposta superficial, repetiu o que qualquer blog básico diria.

**Prompt refinado (v2):**
```
Com base no Cloud FinOps Open Book (fonte 5), descreva as três fases de
maturidade do FinOps e, para cada fase, liste: as principais métricas
monitoradas, os papéis organizacionais envolvidos e dois exemplos de ações
técnicas concretas em AWS ou GCP. Formate como um roadmap progressivo.
```
**Resultado:** Roadmap em três etapas (Crawl → Walk → Run) com métricas específicas como Unit Economics e Committed Use Coverage. ✅

**Lição aprendida:** Pedir **estrutura de roadmap** e **exemplos concretos** por fase evita respostas genéricas em temas de gestão/governança.

---

### Prompt 4 — Troubleshooting de Extração

**Problema encontrado:** O NotebookLM às vezes responde "Não encontrei essa informação nas fontes" mesmo quando o dado está presente no PDF.

**Solução descoberta:**
```
Busque na fonte [número] especificamente na seção "[nome da seção do documento]"
informações sobre [tópico]. Se não encontrar, diga qual é o tema mais próximo
abordado nessa seção.
```
**Resultado:** Direcionar para a seção específica do documento aumentou significativamente a taxa de recuperação da informação. ✅

---

## 📖 Miniguia de Estudo — Entrega Final

### 🗂️ Resumos Estruturados

#### 1. Computação Serverless — Tabela Comparativa

| Característica | AWS Lambda | Azure Functions | Google Cloud Functions |
|---|---|---|---|
| **Limites de Execução** | Até 15 min por invocação | Até 10 min (Plano Consumo); ilimitado em planos Premium/Dedicados | Até 9 min (1ª Ger) ou 60 min (2ª Ger — Cloud Run) |
| **Cold Start** | Presente em VPCs e runtimes pesados (Java/C#). Mitigado com Provisioned Concurrency | Presente. Mitigado com plano Premium (instâncias pré-aquecidas) | Presente. Mitigado com instâncias mínimas (Min instances) na 2ª geração |
| **Integrações Nativas** | S3, DynamoDB, Kinesis, SQS, SNS, EventBridge | Blob Storage, CosmosDB, Event Grid, Service Bus | Cloud Storage, Pub/Sub, Firestore, BigQuery |
| **Modelo de Precificação** | Pay-per-use: nº de solicitações + duração (GB-segundo) | Pay-per-use: execuções + consumo de recursos (+ planos Premium/Dedicados) | Pay-per-use: nº de solicitações + tempo de processamento + rede |
| **Casos de Uso Ideais** | Processamento de eventos em tempo real, backends de APIs e automação de infraestrutura | Processamento de dados em lote, integração de sistemas corporativos e web apps serverless | Webhooks, processamento de streams de dados e microsserviços leves |

**Insights Arquiteturais:**
- **Simplicidade e Gestão:** As três clouds recomendam serviços gerenciados para reduzir sobrecarga operacional e focar em valor de negócio.
- **Arquitetura Stateless:** O GCP enfatiza design sem estado para maximizar escalabilidade e permitir reinicializações rápidas sob carga.
- **Otimização de Custos:** O modelo serverless é fundamental para o pilar de custo nos três frameworks — escala conforme demanda, sem recursos ociosos.
- **Segurança Compartilhada:** Mesmo em serviços gerenciados, é essencial aplicar o princípio do menor privilégio nas permissões IAM de cada função.

---

#### 2. Well-Architected Frameworks — Comparativo AWS vs. GCP por Pilar

| # | Pilar | Alinhamento | Divergência | Maior Profundidade Técnica |
|---|-------|-------------|-------------|---------------------------|
| 1 | **Excelência Operacional** | Ambos focam em execução, monitoramento e melhoria contínua de processos | AWS enfatiza automação de mudanças e resposta a eventos; GCP expande para CloudOps, gestão de incidentes e problemas | **GCP** — detalha subcategorias como gestão de incidentes e otimização de recursos explicitamente |
| 2 | **Segurança** | Proteção de dados e sistemas contra ameaças | AWS foca em confidencialidade, integridade e controle de permissões; GCP integra Privacidade e Conformidade no pilar, com Zero Trust e shift-left | **GCP** — aborda defesa cibernética preemptiva e o modelo de "shared fate" |
| 3 | **Confiabilidade** | Recuperação rápida de falhas e execução da função pretendida | AWS destaca sistemas distribuídos e adaptação a requisitos mutáveis; GCP baseia confiabilidade em metas de experiência do usuário e degradação graciosa | **GCP** — detalha testes de recuperação de dados e uso de observabilidade para detecção de falhas |
| 4 | **Otimização de Custos** | Evitar gastos desnecessários e maximizar valor do investimento | AWS foca em alocação de fundos e seleção correta de recursos; GCP enfatiza cultura de conscientização e alinhamento dos gastos ao valor de negócio | **Equivalentes** — GCP especifica "otimização contínua" como processo cíclico |
| 5 | **Eficiência de Performance** | Alocação estruturada de recursos e ajuste conforme evolução da demanda | AWS foca em seleção e monitoramento de tipos de recursos; GCP destaca elasticidade, design modular e planejamento de alocação | **GCP** — visão mais técnica sobre como design modular impacta diretamente a performance |
| 6 | **Sustentabilidade** | Minimização de impactos ambientais das cargas de trabalho | AWS foca em responsabilidade compartilhada e maximização da utilização; GCP recomenda regiões de baixo carbono, software eficiente em energia e otimização para IA/ML | **GCP** — lista métodos diretos de redução de impacto, incluindo escolha de região baseada em carbono |

> 💡 **Nota do Arquiteto:** O GCP introduz Princípios de Core adicionais que não aparecem como pilares formais na AWS: Design para mudança, Documentação da arquitetura, Simplicidade via serviços gerenciados, Desacoplamento e Arquitetura Stateless. A AWS complementa seu framework com **Lenses** para domínios específicos (Serverless, ML) e **Guidance** para cenários de implementação.

---

#### 3. FinOps — Roadmap de Maturidade (Crawl → Walk → Run)

O framework da FinOps Foundation estrutura a jornada de maturidade em três fases progressivas, onde custo passa de problema reativo a fator de design arquitetural.

**Fase 1 — Crawl (Engatinhar) 🐛**

> Organização reativa, focada em visibilidade básica e resolução de problemas após ocorrência.

| Elemento | Detalhes |
|----------|----------|
| **Métricas-chave** | Gasto total por conta/projeto; % de recursos tagueados |
| **Papéis envolvidos** | Engenheiros, Finanças e Operações |
| **Ação AWS** | Implementar estratégia de tagueamento (AWS Tags) e habilitar AWS Cost Explorer |
| **Ação GCP** | Configurar Cloud Billing Budgets com alertas por percentual de limite |

**Fase 2 — Walk (Caminhar) 🚶**

> Escala e eficiência ganham protagonismo. Foco em alocação correta e otimização proativa.

| Elemento | Detalhes |
|----------|----------|
| **Métricas-chave** | Taxa de cobertura de compromissos (RIs/Savings Plans); custo unitário básico; economia de rightsizing |
| **Papéis envolvidos** | FinOps Practitioners, Procurement e Gestores de Produto |
| **Ação AWS** | Usar AWS Compute Optimizer para rightsizing de instâncias EC2 e volumes EBS |
| **Ação GCP** | Usar Recomenders do console para instâncias ociosas e adquirir CUDs para cargas estáveis |

**Fase 3 — Run (Correr) 🏃**

> Prática proativa e madura. Custo é fator de design (Design for Cost); foco em valor por dólar gasto.

| Elemento | Detalhes |
|----------|----------|
| **Métricas-chave** | Unit Economics (custo/transação, custo/usuário ativo); % Spot vs. On-Demand |
| **Papéis envolvidos** | C-Level, Arquitetos de Nuvem e todos os stakeholders em responsabilidade compartilhada |
| **Ação AWS** | Migrar cargas sazonais para Serverless (Lambda) e adotar Spot Instances para processamento em lote |
| **Ação GCP** | Arquiteturas Stateless com Cloud Run ou GKE + autoscaling agressivo para liberar recursos com a queda de demanda |

> ⚠️ **Observação Arquitetural:** O sucesso nesse roadmap depende da transição de uma visão de **"redução de custos"** para **"geração de valor"**, onde equipes têm autonomia para decidir rapidamente entre velocidade, custo e qualidade.

---

### 📘 Glossário de Conceitos-Chave

| Termo | Definição |
|-------|-----------|
| **FinOps** | Prática cultural e operacional que une finanças, tecnologia e negócio para maximizar o valor do investimento em nuvem |
| **Well-Architected Review** | Processo formal de avaliação de uma arquitetura cloud contra um conjunto de boas práticas documentadas |
| **Cold Start** | Latência adicional na primeira invocação de uma função serverless, causada pela inicialização do ambiente de execução |
| **Blast Radius** | Escopo máximo de impacto de uma falha em um sistema; reduzir o blast radius é princípio central de resiliência |
| **RI / CUD / CUDs** | Reserved Instances (AWS), Committed Use Discounts (GCP) — modelos de compromisso de uso em troca de desconto |
| **SLI / SLO / SLA** | Service Level Indicator (métrica), Objective (meta interna) e Agreement (contrato externo) — tripé do SRE |
| **CSPM** | Cloud Security Posture Management — categoria de ferramentas para identificar misconfigurações em ambientes cloud |
| **IaC** | Infrastructure as Code — prática de provisionar infraestrutura via código versionável (Terraform, Pulumi, CDK) |
| **Egress Cost** | Custo cobrado pelos provedores ao transferir dados para fora da nuvem; frequentemente subestimado em arquiteturas multicloud |
| **Service Mesh** | Camada de infraestrutura (ex: Istio, Linkerd) que gerencia comunicação entre microserviços com observabilidade e segurança |
| **Landing Zone** | Ambiente cloud pré-configurado e governado que serve como base segura para receber novas cargas de trabalho |
| **Shared Responsibility Model** | Modelo que define o que é responsabilidade do provedor vs. do cliente em termos de segurança e compliance |

---

### 🔁 Prompts Reutilizáveis para Revisões Futuras

Salve estes prompts para usar em futuras sessões no NotebookLM ou em qualquer LLM:

```
# PROMPT 1 — Comparação técnica de serviços
"Você é um arquiteto cloud sênior. Compare [serviço A] da AWS com [serviço B]
do Azure e [serviço C] do GCP nas seguintes dimensões: limites técnicos,
modelo de precificação, integrações nativas e melhor caso de uso para cada um.
Use somente as fontes carregadas e indique de qual documento cada informação
foi extraída."

# PROMPT 2 — Geração de estudo de caso
"Com base nas boas práticas do Well-Architected Framework, analise o seguinte
cenário: [descreva sua arquitetura]. Identifique os riscos nos pilares de
Segurança, Confiabilidade e Otimização de Custos e sugira melhorias concretas
com referência às fontes disponíveis."

# PROMPT 3 — Revisão espaçada
"Liste 10 perguntas de revisão de nível avançado sobre [tópico específico],
baseadas nas fontes carregadas. Para cada pergunta, forneça a resposta esperada
e indique em qual documento a evidência está presente."

# PROMPT 4 — Glossário dinâmico
"Extraia das fontes os 15 termos técnicos mais relevantes sobre [tema] que
um profissional avançado deve dominar. Para cada um: definição técnica,
contexto de uso e diferença de implementação entre os provedores, se aplicável."

# PROMPT 5 — Roadmap de aprofundamento
"Com base no conteúdo das fontes, monte um plano de estudo de 4 semanas para
aprofundar meu conhecimento em [subtema]. Inclua: tópicos por semana, conceitos
pré-requisitos e perguntas de auto-avaliação ao final de cada semana."
```

---

## 🛠️ Tecnologias e Ferramentas Utilizadas

![NotebookLM](https://img.shields.io/badge/NotebookLM-Google-4285F4?style=flat&logo=google)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?style=flat&logo=amazonaws)
![Azure](https://img.shields.io/badge/Azure-Cloud-0078D4?style=flat&logo=microsoftazure)
![GCP](https://img.shields.io/badge/GCP-Cloud-4285F4?style=flat&logo=googlecloud)
![Markdown](https://img.shields.io/badge/Markdown-Docs-000000?style=flat&logo=markdown)

---

## 🤝 Contribuições

Este repositório é parte do meu portfólio de estudos. Sugestões de fontes adicionais ou correções técnicas são bem-vindas via Issues ou Pull Requests.


---

*Projeto desenvolvido para o Desafio de Projeto da [DIO](https://www.dio.me/) — Caderno Temático com NotebookLM* 🚀
