# 🏀 NBA Data Analytics & AI Agent

Projeto de dados da NBA que integra automação de workflows, SQL Server, Machine Learning, Power BI e um bot de inteligência artificial via Telegram.

A solução automatiza a coleta e o processamento de dados da NBA, realiza previsões de placares, disponibiliza dashboards interativos e permite consultar informações por meio de um assistente conversacional.

## Visão Geral

O projeto está estruturado em três componentes principais:

- **Automação de Dados:** workflows desenvolvidos no n8n para coleta, processamento e atualização de dados da NBA no SQL Server.
- **AI Agent:** bot integrado ao Telegram, Google Gemini e SQL Server, permitindo consultas sobre a NBA em linguagem natural.
- **Machine Learning:** modelos desenvolvidos em Python e XGBoost para previsão dos placares dos jogos com base no histórico de desempenho das equipes.

## Arquitetura

```text
Fontes de Dados da NBA
          |
          v
      Workflows n8n
          |
          v
       SQL Server
          |
          +----------------------+
          |                      |
          v                      v
 Machine Learning             Power BI
 Python + XGBoost             Dashboard
          |                      |
          v                      |
 Previsão de Placares            |
          |                      |
          +----------+-----------+
                     |
                     v
                  AI Agent
               Google Gemini
                     |
                     v
                  Telegram
```

## 1. Automação de Dados — n8n

Cinco workflows são responsáveis por orquestrar a coleta e a integração dos dados:

| Workflow | Responsabilidade |
|---|---|
| `TB_DADOS_JOGOS` | Coleta e atualização dos dados dos jogos da NBA. |
| `tb_jogos_hoje` | Atualização da programação diária dos jogos. |
| `tb_NBA_estatistica` | Coleta de estatísticas dos times e partidas. |
| `tb_classificacao` | Atualização da classificação da NBA. |
| `AGENT` | Integração do AI Agent e interações via Telegram. |

Os dados são coletados de fontes externas, processados pelo n8n e armazenados no SQL Server para análises e utilização pelos demais componentes.

## 2. AI Agent — Bot Telegram

Assistente de inteligência artificial que permite consultar informações da NBA diretamente pelo Telegram.

**Como funciona:**
- Recebe perguntas enviadas pelo Telegram.
- Utiliza o Google Gemini para interpretar as solicitações.
- Interage com o SQL Server para recuperar as informações necessárias.
- Retorna as respostas diretamente na conversa do Telegram.

O agente permite consultar informações sobre jogos, resultados, estatísticas e classificação com base nos dados armazenados no banco.

## 3. Machine Learning — Previsão de Placares

Pipeline preditivo desenvolvido em Python utilizando XGBoost para estimar os placares dos jogos da NBA.

- Dados históricos extraídos do SQL Server.
- Engenharia de atributos baseada no desempenho anterior das equipes.
- Dois modelos de regressão: total de pontos (`TOTAL_PTS`) e diferença de pontos (`SPREAD`).
- Treinamento e teste respeitando a ordem cronológica dos jogos.
- Previsões armazenadas na tabela `TB_machine_learning` do SQL Server.

## 4. Dashboard Power BI

Dashboard interativo para análise dos dados da NBA e acompanhamento das previsões dos modelos.

**Páginas do dashboard:**
- Jogos
- Previsão dos Jogos
- Resultados
- Resultados das Previsões
- Classificação
- Estatística

## Tecnologias Utilizadas

| Área | Tecnologias |
|---|---|
| Automação de Workflows | n8n |
| Programação | Python, JavaScript, SQL |
| Banco de Dados | Microsoft SQL Server |
| Inteligência Artificial | Google Gemini |
| Mensageria | Telegram Bot API |
| Machine Learning | XGBoost, Scikit-learn |
| Processamento de Dados | Pandas, NumPy |
| Visualização de Dados | Power BI |
| Fontes de Dados | ESPN, BallDontLie API, NBA API |

## Estrutura do Repositório

```text
ia-da-nba-n8n/
├── README.md
├── README.pt-BR.md
├── docs/
├── workflows/
├── database/
└── machine-learning/
```

## Principais Entregas

- Pipelines automatizados de dados da NBA utilizando n8n.
- Integração de múltiplas fontes externas de dados.
- Armazenamento centralizado no SQL Server.
- Assistente de IA via Telegram integrado a dados estruturados.
- Previsão de placares da NBA utilizando XGBoost.
- Dashboard interativo desenvolvido no Power BI.

**Projeto de portfólio pessoal com foco em Data Analytics, Automação de Dados, Machine Learning e Inteligência Artificial.**

## Visualização do Dashboard

O dashboard desenvolvido no Power BI apresenta uma visão geral dos jogos da NBA, previsões, resultados, classificação e estatísticas das equipes.

**Arquivo Power BI:** [Acessar a pasta do dashboard](power-bi/)

## Demonstração do Agente de IA

[Assista à demonstração do agente de IA da NBA funcionando pelo Telegram, integrado ao Google Gemini e SQL Server.](https://youtube.com/shorts/jnVzSEef4MM)

[Assistir à demonstração do AI Agent](docs/images/telegram-ai-agent-demo.mp4)

## Workflows n8n

Este diretório contém os arquivos JSON dos workflows desenvolvidos no n8n para o projeto da NBA.

- [AGENT](./workflow/AGENT.json)
- [TB_DADOS_JOGOS](./workflow/TB_DADOS_JOGOS.json)
- [TB_NBA_ESTATISTICA](./workflow/tb_NBA_estatistica.json)
- [TB_CLASSIFICACAO](./workflow/tb_classificacao.json)
- [TB_JOGOS_HOJE](./workflow/tb_jogos_hoje.json)

## Workflows n8n

As imagens abaixo apresentam os workflows de automação desenvolvidos com n8n para coleta e processamento de dados da NBA, integração com o banco de dados e funcionamento do Agente de IA no Telegram.

### TB_DADOS_JOGOS
![TB_DADOS_JOGOS](docs/images/n8n_images/TB_DADOS_JOGOS.png)

### TB_JOGOS_HOJE
![TB_JOGOS_HOJE](docs/images/n8n_images/TB_JOGOS_HOJE.png)

### TB_NBA_ESTATISTICA
![TB_NBA_ESTATISTICA](docs/images/n8n_images/TB_NBA_ESTATISTICA.png)

### TB_CLASSIFICACAO
![TB_CLASSIFICACAO](docs/images/n8n_images/TB_CLASSIFICACAO.png)

### Agente de IA
![Agente de IA](docs/images/n8n_images/AGENT.png)
