# IA da NBA | n8n, Google Gemini, SQL Server e Telegram

Um assistente de inteligência artificial focado na NBA, desenvolvido com **n8n**, **Google Gemini**, **Microsoft SQL Server** e **Telegram**. O projeto automatiza a coleta e a organização de dados da NBA e disponibiliza essas informações por meio de um agente conversacional.

> Este repositório documenta a arquitetura do projeto e reúne exportações dos workflows do n8n. Credenciais, chaves de API, tokens e configurações da infraestrutura local devem ser configurados separadamente.

## Visão geral

A solução combina a ingestão automatizada de dados com um assistente de IA acessível pelo Telegram. Workflows agendados consultam fontes de dados de basquete, transformam e padronizam as respostas e armazenam os resultados no SQL Server. O AI Agent utiliza ferramentas conectadas ao banco de dados para responder a perguntas relacionadas à NBA.

## Principais funcionalidades

- Consultar jogos e calendários da NBA.
- Organizar jogos por data, incluindo partidas anteriores e jogos do dia.
- Coletar estatísticas de equipes e partidas.
- Consultar a classificação por conferência e divisão.
- Atualizar tabelas no SQL Server por meio de operações de inserção e atualização.
- Responder a perguntas sobre a NBA por meio de um bot do Telegram integrado ao Google Gemini.

## Arquitetura

```text
Fontes de dados da NBA
  ├── API BallDontLie
  ├── Endpoints ESPN
  └── Endpoint de estatísticas da NBA
          |
          v
     Workflows n8n
  ├── Requisições às APIs
  ├── Transformação com JavaScript
  └── Operações de inserção / atualização
          |
          v
     Microsoft SQL Server
          |
          v
     n8n AI Agent <----> Google Gemini
          |
          v
        Telegram
```

Consulte [`docs/arquitetura.md`](docs/arquitetura.md) para mais detalhes.

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| n8n | Orquestração de workflows e automações |
| JavaScript | Processamento e transformação dos dados das APIs |
| Microsoft SQL Server | Armazenamento relacional e consultas |
| Google Gemini | Interpretação de linguagem natural e respostas com IA |
| Telegram Bot API | Interface conversacional |
| BallDontLie, ESPN e endpoints de dados da NBA | Fontes de dados |

## Estrutura do repositório

```text
.
├── README.md
├── README.pt-BR.md
├── workflows/
│   ├── README.md
│   └── (arquivos JSON exportados do n8n)
├── database/
│   └── README.md
└── docs/
    ├── architecture.md
    └── arquitetura.md
```

## Como executar

1. Instale ou acesse uma instância do n8n.
2. Configure o Microsoft SQL Server e crie o banco e as tabelas exigidos pelos workflows.
3. Importe os arquivos JSON da pasta `workflows/`.
4. Configure suas próprias credenciais de API e conexões de serviços no n8n.
5. Configure a conexão com o SQL Server.
6. Configure o bot do Telegram e as credenciais do Google Gemini para o AI Agent.
7. Revise os nós e os nomes das tabelas e teste os workflows em um ambiente controlado.

Revise as dependências dos workflows e os objetos do banco de dados antes de importar o projeto em outro ambiente.

## Segurança

**Nunca publique credenciais.** Não inclua chaves de API, tokens do Telegram, senhas de banco, strings de conexão com credenciais ou identificadores privados de conversas. Configure as credenciais diretamente no n8n após importar os workflows. Substitua nomes de servidores, bancos e outros valores específicos do ambiente pelos seus próprios.

## Documentação em inglês

- [English documentation](README.md)

## Autor

**Sidney Junior**  
GitHub: [@sidneyjunior0811](https://github.com/sidneyjunior0811)
