# Operação Retenção Preditiva: ConnectLink

## 🏢 Contexto do Cliente

A **ConnectLink** é uma das maiores empresas de telecomunicações do setor,
oferecendo serviços de telefonia, internet e entretenimento [Source history].
Recentemente, a diretoria identificou uma instabilidade na base de assinantes,
exigindo uma abordagem baseada em dados para prever e mitigar a perda de
clientes.

## 🎯 Desafio de Negócio

O objetivo central deste projeto é desenvolver um modelo de **Inteligência
Artificial** capaz de identificar clientes com alta probabilidade de
cancelamento (_Churn_) antes que o evento ocorra [Source history]. Através desta
análise preditiva, a equipe de marketing da ConnectLink poderá realizar
intervenções personalizadas, otimizando o orçamento de retenção e aumentando o
LTV (_Lifetime Value_) da base.

## 🛠️ Escopo Técnico

O projeto utiliza o dataset integral **Telco Customer Churn**, focado em
aprendizado supervisionado para **Classificação Binária** [16, Source history].

- **Target (Alvo):** `Churn` (Sim/Não).
- **Features Principais:** Perfil demográfico, serviços assinados (Fibra, DSL),
  tempo de contrato (`tenure`) e métricas financeiras.
- **Metodologia:** Seguiremos o padrão CRISP-DM, iniciando pela ingestão
  automatizada e análise exploratória (EDA) [Artifact 1].

## 📂 Estrutura do Projeto

```text
PROJETO_01_CHURN_CONNECTLINK/
├── data/               # Armazenamento de dados (Raw e Processed) [Source history]
├── notebooks/          # Experimentos e análises Jupyter
│   ├── 00_ingestion.ipynb
│   └── 01_eda.ipynb
├── src/                # Scripts Python para automação e produção
├── models/             # Artefatos de modelos treinados (.pkl)
├── reports/            # Gráficos e relatórios de performance
└── README.md           # Documentação do contrato e governança [Source history]
```

## 🚦 Status do Contrato

- **Sprint Atual:** Sprint 1 - Ingestão e Setup [Source history].
- **Fase:** Homologação do Notebook 00 (Ingestão) e Início da Análise
  Exploratória (EDA).
- **Liderança CAI:** Nexus (CEO) [Source history].
- **Execução:** Especialista Bruno [Source history].

---

_Este é um projeto de consultoria simulada realizado pela Corrêa Analytics
Intelligence (CAI)._
