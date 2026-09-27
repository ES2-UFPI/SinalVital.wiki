# Arquitetura do Software — SinalVital

Esta página documenta o projeto arquitetural do SinalVital, plataforma de telemedicina com três motores de decisão automatizados (triagem por IA, fila inteligente e monitoramento contínuo).

Páginas relacionadas: [[Arquitetura — Detalhamento dos Módulos]]

---

## 1. Visão Geral

### 1.1 Padrão arquitetural adotado

O sistema segue uma **arquitetura em camadas (layered architecture)**, adaptada para uma API REST:

- **Camada de apresentação (API)** — rotas HTTP, validação de entrada/saída (FastAPI + Pydantic).
- **Camada de domínio (motores)** — regras de negócio puras: triagem, priorização/matching e detecção de anomalias.
- **Camada de persistência** — acesso ao banco de dados via ORM (SQLAlchemy).
- **Serviços externos** — API de IA (Anthropic Claude), consumida apenas pela camada de domínio, nunca diretamente pela API.

A regra de comunicação entre camadas é **unidirecional**: a camada de apresentação depende do domínio, o domínio depende da persistência — nunca o inverso. Isso mantém a lógica de negócio (os três motores) isolada de detalhes de HTTP ou de banco de dados, podendo ser testada de forma independente (ver `tests/` no repositório).

### 1.2 Organização em módulos (visão top-down)

```mermaid
graph TD
    subgraph Cliente
        UI[Painel Web / App]
    end

    subgraph "API — Camada de Apresentação"
        Routers[Routers FastAPI<br/>cadastro / atendimento / monitoramento]
    end

    subgraph "Domínio — Motores de Decisão"
        Triagem[Motor de Triagem<br/>ia_service]
        Fila[Motor de Fila e Matching<br/>priorizacao]
        Monitor[Motor de Monitoramento<br/>monitoramento]
    end

    subgraph "Persistência"
        ORM[SQLAlchemy Models]
        DB[(Banco de Dados)]
    end

    subgraph "Serviços Externos"
        LLM[API Anthropic Claude]
    end

    UI -->|HTTP/JSON| Routers
    Routers --> Triagem
    Routers --> Fila
    Routers --> Monitor
    Triagem -->|modo real| LLM
    Triagem --> ORM
    Fila --> ORM
    Monitor --> ORM
    ORM --> DB
```

### 1.3 Regras de comunicação entre módulos

- Cliente ⇄ API: **HTTP/JSON**, síncrono, seguindo convenções REST (recursos como `/pacientes`, `/triagens`, `/fila`, `/leituras`).
- API ⇄ Domínio: chamadas diretas de função (mesmo processo — não há barreira de rede entre essas camadas).
- Domínio ⇄ Persistência: via ORM (SQLAlchemy), nunca SQL cru na camada de domínio.
- Domínio ⇄ Serviço externo: o motor de triagem consome a API da Anthropic via HTTP apenas quando `MODO_IA=real`; em `MODO_IA=mock`, nenhuma chamada externa ocorre — essa alternância é resolvida pelo padrão **Strategy** (detalhado na página de módulos).

### 1.4 Bibliotecas e módulos de terceiros

| Categoria | Biblioteca | Uso |
|---|---|---|
| Framework web | FastAPI | Definição das rotas REST, validação automática |
| Validação de dados | Pydantic | Schemas de entrada/saída da API |
| ORM | SQLAlchemy | Mapeamento objeto-relacional |
| Cliente HTTP | httpx | Chamadas à API da Anthropic |
| Configuração | python-dotenv | Leitura de variáveis de ambiente (`.env`) |
| Testes | pytest | Testes unitários dos motores de priorização e monitoramento |
| IA (externa) | Anthropic API (Claude) | Classificação de urgência/especialidade a partir de texto livre |

### 1.5 Comunicação com sistemas externos

O único sistema externo integrado atualmente é a **API da Anthropic (Claude)**, consumida pelo motor de triagem para classificar os sintomas relatados pelo paciente. Essa comunicação é opcional em tempo de execução (controlada pela variável `MODO_IA`), o que permite desenvolver e testar o sistema sem depender de credenciais externas nem gerar custo de API durante o desenvolvimento.

---

## 2. Diagrama de Implantação

```mermaid
flowchart LR
    subgraph "Dispositivo do Usuário"
        Browser["Navegador\n(Painel Web / futuro app)"]
    end

    subgraph "Servidor de Aplicação (Cloud)"
        direction TB
        API["Container: API SinalVital\n(Uvicorn + FastAPI)"]
        DBServer[("Banco de Dados\nPostgreSQL")]
        API --- DBServer
    end

    subgraph "Serviço Externo"
        Anthropic["API Anthropic Claude\n(HTTPS)"]
    end

    Browser <-->|HTTPS / JSON| API
    API <-->|HTTPS / JSON, apenas se MODO_IA=real| Anthropic
```

### Descrição textual

- **Dispositivo do usuário**: qualquer navegador moderno acessa o painel web via HTTPS. Não há processamento de regras de negócio no cliente — ele é apenas apresentação.
- **Servidor de aplicação**: um único container executa a API (Uvicorn servindo a aplicação FastAPI). Em desenvolvimento, o banco de dados é um arquivo SQLite local, colocado no mesmo container; em produção, recomenda-se um **PostgreSQL gerenciado** (ex: Supabase, Neon ou RDS) em um nó separado, para permitir escalar a API horizontalmente sem perder dados.
- **Requisitos não funcionais atendidos por essa distribuição**:
  - *Disponibilidade*: separar banco de dados do servidor de aplicação permite reiniciar/escalar a API sem perda de dados.
  - *Segurança*: a chave da API Anthropic fica armazenada como variável de ambiente no servidor, nunca exposta ao cliente.
  - *Custo/simplicidade* (adequado ao escopo acadêmico do projeto): um único container de aplicação é suficiente para a carga esperada (poucos usuários simultâneos durante testes/demonstração).
- **Comunicação externa**: a chamada à API da Anthropic só acontece a partir do servidor (nunca do navegador), evitando exposição da chave de API.

---

## 3. Definição Tecnológica

| Camada | Tecnologia escolhida | Motivação |
|---|---|---|
| Linguagem (backend) | **Python 3.11+** | Curva de aprendizado baixa para a equipe, boa integração com bibliotecas de IA/dados, tipagem opcional via type hints |
| Framework web | **FastAPI** | Geração automática de documentação interativa (Swagger/OpenAPI), validação de dados nativa via Pydantic, suporte assíncrono, curva de aprendizado curta |
| Validação de dados | **Pydantic** | Integrado ao FastAPI; reduz código boilerplate de validação manual |
| ORM / Banco de dados | **SQLAlchemy** + **SQLite** (dev) / **PostgreSQL** (produção) | SQLite não exige instalação para desenvolver localmente; PostgreSQL é robusto o suficiente para produção e amplamente suportado por provedores gratuitos/baratos |
| IA para triagem | **Anthropic Claude API** | Modelo de linguagem com boa capacidade de seguir instruções estruturadas (classificação em JSON), essencial para extrair urgência/especialidade de texto livre |
| Testes | **pytest** | Padrão de mercado para testes em Python, sintaxe simples, boa integração com CI |
| Frontend (protótipo atual) | **HTML/CSS/JS puro** | Suficiente para validar o fluxo fim-a-fim sem introduzir complexidade de build; candidato a evoluir para **React** em iterações futuras, caso a interface cresça em complexidade de estado |
| Controle de versão | **Git / GitHub** | Exigência da disciplina; also permite Issues, Projects (Kanban) e Wiki integrados |

---

Veja também: [[Arquitetura — Detalhamento dos Módulos]] · [[Product Backlog]] · [[Visão do Produto]]
