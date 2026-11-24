## Navegação

- [Iteração 1 — 15/10 a 27/10/2026](#user-content-itera%C3%A7%C3%A3o-1)
- [Iteração 2 — 05/11 a 17/11/2026](#user-content-itera%C3%A7%C3%A3o-2)
- [Iteração 3 — Protótipo Inicial (18/11 a 24/11/2026)](https://github.com/ES2-UFPI/SinalVital/wiki/Plano-de-Itera%C3%A7%C3%B5es#itera%C3%A7%C3%A3o-3--prot%C3%B3tipo-inicial)

---

# Iteração 1
 
## Informações do Sprint
 
| Tópicos | Informações |
|---|---|
| Data de Início | 15/10/2026 |
| Data de Término | 27/10/2026 |
| Total de Pontos | 27 pontos¹ |
| Duração | 12 dias |
 
¹ Soma dos pontos das 12 tarefas da tabela abaixo. O planejamento inicial (versão de 14/10) informava 29 pontos, mas a soma das tarefas já era 27; por isso o total foi corrigido.
 
## História do Sprint
 
| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-010 — Interface Simplificada | [PB010-01] Criar folha de estilos base (CSS) | 1 | #22 | Frontend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-010 — Interface Simplificada | [PB010-02] Desenvolver layout simplificado | 2 | #21 | Frontend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-010 — Interface Simplificada | [PB010-03] Implementar componentes de feedback | 2 | #20 | Frontend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-01] Modelar entidade Paciente | 2 | #19 | Backend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-02] Criar endpoint POST /pacientes e seed | 1 | #11 | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-03] Implementar endpoint GET /pacientes/{id}/historico | 3 | #18 | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-04] Desenvolver tela de linha do tempo | 3 | #16 | Frontend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-01] Modelar tabela de Triagem e schemas | 2 | #17 | Backend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-02] Implementar padrão Strategy + Factory | 3 | #15 | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-03] Expandir regras do MockClassificador | 2 | #14 | Backend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-04] Criar endpoint POST /triagens | 3 | #13 | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-05] Desenvolver formulário de sintomas | 3 | #12 | Frontend — Lucas | <ul><li>[x] Sim</li></ul> |
 
## Sprint Review
 
### Atividades planejadas
1. Estruturação inicial do repositório com ambiente modular FastAPI, SQLite e testes automatizados pytest.
2. Criação do Design System base em CSS puro focado em acessibilidade para idosos (persona Raimundo Nonato).
3. Implementação da entidade de Paciente com endpoint de cadastro e seed de demonstração.
4. Consulta e exibição da linha do tempo do histórico de triagens do paciente.
5. Implementação da arquitetura extensível de classificação de sintomas com os padrões Strategy e Factory Method.
6. Construção do motor de triagem por regras com justificativa textual e aviso de urgência clínica.
7. Formulário de relato de sintomas e feedback assíncrono no frontend.
### Implementado
Todas as 12 tarefas planejadas foram entregues e integradas na branch `dev` (marco **SPRINT 1** no GitHub: 12 issues fechadas, 0 abertas).
 
- **Cadastro de pacientes** (`POST /pacientes`) e seed com pacientes de demonstração.
- **Triagem por relato de sintomas** (`POST /pacientes/{id}/triagens`) com os padrões Strategy e Factory Method e a variável `MODO_IA` (modo `mock` por padrão): urgência, especialidade sugerida e justificativa com os termos encontrados, busca sem diferença de acentos e tratamento de negação.
- **Histórico em linha do tempo** (`GET /pacientes/{id}/historico`) e a tela correspondente.
- **Interface acessível** em HTML/CSS/JS puro: A+/A−, alto contraste, atalhos de sintomas, modal de carregamento e banners de sucesso/erro.
- **Qualidade:** 94 testes automatizados (pytest) passando, com 95% de cobertura em `app/`.
- **Release:** v0.1.0 — *https://github.com/ES2-UFPI/SinalVital/releases/tag/v0.1.0*.
**Desvios e débitos técnicos transferidos para a próxima iteração**
- O endpoint de triagem implementado é `POST /pacientes/{id}/triagens` com corpo `{relato, estrategia}`; a arquitetura previa `POST /triagens` com `{texto_sintomas}`.
- Convivem duas formas de classificar a urgência: cores com prioridade de 1 a 5 e os níveis emergência, alta, média e baixa (os da Wiki). A unificação do vocabulário está pendente de decisão do grupo.
- Sem autenticação nesta versão (cadastro simples, como definido na issue #11), e a triagem é simulada por regras.
## Sprint Retrospective
 
### Problemas
- **Sincronia entre front e back:** telas e API foram desenvolvidas em paralelo; entregas feitas antes da reestruturação de pastas tiveram de ser adaptadas ou refeitas.
- **Dois vocabulários de classificação** convivendo (cores e níveis de urgência), com pequenas divergências entre o resultado da triagem e o histórico.
- **Revisão de código:** poucos PRs tiveram revisão registrada no GitHub antes do merge.
- **Documentação defasada** em relação ao código em alguns pontos (endpoint de triagem, numeração das issues, total de pontos).
- **Relato mínimo de 5 caracteres** impede o envio de termos curtos de alerta, como "avc".
### Ações
- Definir **um** vocabulário oficial de urgência (os níveis da Wiki) e derivar qualquer cor a partir dele, eliminando o classificador duplicado.
- Exigir a revisão de ao menos um colega antes de mesclar PRs na `dev`.
- Fazer a atribuição de cada commit com sua respectiva issue alvo (rastreabilidade).
- Atualizar README e Wiki sempre que um endpoint ou contrato mudar.
- Reduzir o tamanho mínimo do relato para 3 caracteres.
- Registrar a limitação de ausência de autenticação e planejar o controle de acesso aos dados de saúde.
- Iniciar os itens previstos para a Iteração 2: Fila por Gravidade, Matching por Demanda, Prontuário Digital Cumulativo e `ClaudeClassificador` (`MODO_IA=real`).
### Avaliação
Pontuação total da equipe: **4 pontos** (um por integrante). Quando todos trabalharam de forma equivalente, cada um recebe 1 ponto.
 
| Integrante | Atividades desenvolvidas | Pontuação |
|---|---|:---:|
| Otávio da Conceição França | #14 regras do MockClassificador (PR #26); #20 componentes de feedback visual (PR #33); #16 tela de linha do tempo do histórico; unificação da busca de termos da triagem (PR #34); criação do marco SPRINT 1 e organização do quadro | 1 |
| Pablo Carvalho Magalhães | #11 `POST /pacientes` e seed (PR #24); #15 Strategy + Factory (PRs #25 e #30); #22 CSS base e estrutura do frontend (PR #32) | 1 |
| Lucas Almeida Monteiro | #18 `GET /pacientes/{id}/historico` (PR #28); #13 endpoint de triagem; #12 formulário de sintomas e card de resultado (PR #35); estrutura arquitetural (PR #29) | 1 |
| Arthur Magno Rodrigues Sampaio | #17 tabela e schemas de triagem (PR #27); #19 entidades Paciente e Histórico; #21 layout do painel; correções finais e coerência arquitetural (PR #36); rascunho da release v0.1.0 | 1 |
| **Total** | | **4** |
 
---
 
# Iteração 2
 
## Informações do Sprint
 
| Tópicos | Informações |
|---|---|
| Data de Início | 05/11/2026 |
| Data de Término | 17/11/2026 |
| Total de Pontos | 27 pontos |
| Duração | 12 dias |
 
## História do Sprint
 
| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-008 — Matching por Demanda | [008-01] Modelar tabela `Medico`, criar `GET /medicos` e popular médicos no `seed.py` | 2 | #40 | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-008 — Matching por Demanda | [008-02] Implementar `escolherMedico()` por especialidade e menor carga no `MotorPriorizacao` (TDD) | 3 | #41 | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-01] Modelar tabela `ItemFila` (vínculo com `Paciente`, `Triagem` e `Medico`) e schemas Pydantic | 2 | #42 | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-02] Implementar `calcularScore()` por urgência e tempo de espera no `MotorPriorizacao` (TDD) | 3 | #43 | Backend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-03] Criar endpoints da fila (`POST /fila`, `GET /fila` ordenado por score) integrados ao Matching | 3 | #44 | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-006 / PB-008 — Fila e Matching | [006-04] Desenvolver tela da fila dinâmica com score, posição, motivo do encaminhamento e médico alocado | 3 | #45 | Frontend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-01] Modelar a consulta/evolução clínica e criar o endpoint de gravação que alimenta o histórico (TDD) | 3 | #46 | Backend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-02] Desenvolver o painel médico da Dra. Helena com formulário de atendimento e registro clínico | 3 | #47 | Frontend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA (Claude) | [005-06] Implementar `ClaudeClassificador` via API da Anthropic (`MODO_IA=real`) com fallback seguro (TDD) | 3 | #48 | Backend — Otávio | <ul><li>[x] Sim</li></ul> |
| Integração Contínua | [CI-01] Criar workflow do GitHub Actions que roda o `pytest` a cada PR e push na `dev` e exibir o status no README | 2 | #39 | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
 
## Sprint Review
 
### Atividades planejadas
1. Modelagem da entidade Médico com seed de especialistas de demonstração e escolha automática do médico por especialidade e menor carga (Matching por Demanda).
2. Cálculo do score de prioridade por urgência e tempo de espera no `MotorPriorizacao` e fila ordenada por gravidade, com endpoints e tela dinâmica.
3. Registro da evolução clínica pelo painel médico, alimentando o histórico do paciente (Prontuário Digital Cumulativo).
4. Implementação do `ClaudeClassificador` (`MODO_IA=real`) com fallback seguro para o classificador simulado.
5. Integração contínua com GitHub Actions executando o `pytest` a cada PR, com testes desenvolvidos em TDD (teste primeiro).
### Implementado
As dez tarefas planejadas foram implementadas e integradas, abrangendo matching, fila por gravidade, prontuário, painel médico, IA real com fallback e integração contínua. Os links abaixo registram as entregas e permitem conferir seu histórico.

| Entrega | Resultado | Evidências |
|---|---|---|
| Médicos e matching | Modelo `Medico`, listagem, seed repetível e seleção por especialidade, disponibilidade e menor carga. | [#40](https://github.com/ES2-UFPI/SinalVital/issues/40), [#41](https://github.com/ES2-UFPI/SinalVital/issues/41), [PR #51](https://github.com/ES2-UFPI/SinalVital/pull/51), [PR #52](https://github.com/ES2-UFPI/SinalVital/pull/52) |
| Fila por gravidade | Modelo `ItemFila`, score por urgência e tempo de espera, endpoints de fila e tela dinâmica. | [#42](https://github.com/ES2-UFPI/SinalVital/issues/42), [#43](https://github.com/ES2-UFPI/SinalVital/issues/43), [#44](https://github.com/ES2-UFPI/SinalVital/issues/44), [#45](https://github.com/ES2-UFPI/SinalVital/issues/45), [PR #61](https://github.com/ES2-UFPI/SinalVital/pull/61), [PR #62](https://github.com/ES2-UFPI/SinalVital/pull/62) |
| Consulta e painel médico | Gravação de anamnese, diagnóstico e conduta, consulta no histórico e painel integrado à fila. | [#46](https://github.com/ES2-UFPI/SinalVital/issues/46), [#47](https://github.com/ES2-UFPI/SinalVital/issues/47), [PR #53](https://github.com/ES2-UFPI/SinalVital/pull/53), [PR #59](https://github.com/ES2-UFPI/SinalVital/pull/59) |
| Classificação via Claude | `ClaudeClassificador` com `MODO_IA=real` e fallback seguro; adicionalmente, exemplos few-shot e script de avaliação. | [#48](https://github.com/ES2-UFPI/SinalVital/issues/48), [PR #57](https://github.com/ES2-UFPI/SinalVital/pull/57), [PR #63](https://github.com/ES2-UFPI/SinalVital/pull/63) |
| Integração contínua | Instalação das dependências e execução automatizada do pytest em pushes e PRs para `dev` e `main`. | [#39](https://github.com/ES2-UFPI/SinalVital/issues/39), [PR #50](https://github.com/ES2-UFPI/SinalVital/pull/50), [PR #60](https://github.com/ES2-UFPI/SinalVital/pull/60) |

**Versão da entrega:** tag [v0.2.0](https://github.com/ES2-UFPI/SinalVital/tree/v0.2.0), com integração da entrega no [PR #65](https://github.com/ES2-UFPI/SinalVital/pull/65). A página de release correspondente, quando publicada, é [v0.2.0](https://github.com/ES2-UFPI/SinalVital/releases/tag/v0.2.0).
 
## Sprint Retrospective
 
### Problemas
A principal dificuldade relatada foi a escolha da API de IA para o classificador. A equipe considerou a disponibilidade de acesso gratuito ao Gemini e o custo da API do Claude. Após discussão, decidiu utilizar o Claude. Fora essa decisão, o líder relatou que a iteração transcorreu de forma tranquila.
 
### Ações
Dar continuidade às práticas adotadas nesta iteração: testes automatizados durante o desenvolvimento, integração contínua e revisão dos PRs. Manter a rastreabilidade entre issues, commits, testes e documentação nas próximas entregas.

Nas próximas integrações, comparar previamente custo, limites de uso e adequação técnica das APIs, registrando a decisão antes da implementação. 
 
### Avaliação
Pontuação total da equipe: **4 pontos** (um por integrante). Quando todos trabalharam de forma equivalente, cada um recebe 1 ponto.

| Integrante | Atividades desenvolvidas e evidências | Atividades não desenvolvidas | Pontuação |
|---|---|---|:---:|
| Pablo Carvalho Magalhães | #39: workflow de CI e ajustes para `dev`/`main` (PRs #50 e #60); #40: modelo, listagem e seed de médicos (PR #51); #41: escolha por especialidade e menor carga com TDD (PR #52); liderança da Sprint 2 e organização desta avaliação. | Nenhuma pendência individual relatada pelo líder nas atividades atribuídas. | 1 |
| Lucas Almeida Monteiro | #42: modelo `ItemFila` e schemas (PR #54); #44: endpoints de fila integrados ao matching (PR #55); #45: tela dinâmica da fila, ajustes de carregamento e posição global (PR #61). | Nenhuma pendência individual relatada pelo líder nas atividades atribuídas. | 1 |
| Arthur Magno Rodrigues Sampaio | #46: modelo e gravação da consulta com evento no histórico (PR #53); #47: painel médico e testes de liberação de vaga (PR #59); correções de integração e navegação da fila (PR #62). | Nenhuma pendência individual relatada pelo líder nas atividades atribuídas. | 1 |
| Otávio da Conceição França | #43: score por urgência e espera com TDD (PR #49); #48: `ClaudeClassificador`, fallback e testes (PR #57); few-shot prompting e script de avaliação (PR #63). | Nenhuma pendência individual relatada pelo líder nas atividades atribuídas. | 1 |
| **Total** | **4 integrantes** | | **4** |

### Integração contínua e evidências de testes por integrante

O [workflow de CI](https://github.com/ES2-UFPI/SinalVital/blob/dev/.github/workflows/ci.yml) utiliza Ubuntu e Python 3.12, instala `requirements-dev.txt` e executa `python -m pytest -q`. Ele é acionado em pushes na `dev`/`main` e em PRs destinados a essas branches, com `MODO_IA=mock` e SQLite em memória. Os resultados de cada execução podem ser consultados na aba [Actions](https://github.com/ES2-UFPI/SinalVital/actions). A aprovação obrigatória do check depende das regras de proteção da branch.

O quadro registra ao menos uma atividade com testes para cada integrante. Os commits e arquivos são indícios verificáveis de autoria e cobertura.

| Integrante | Nome — issue | Exemplo de teste desenvolvido | Evidência verificável |
|---|---|---|---|
| Pablo Carvalho Magalhães | Pablo — [#41](https://github.com/ES2-UFPI/SinalVital/issues/41) | Seleção de médico ativo, especialidade, capacidade, menor carga, desempate e ausência de vaga. | Testes primeiro: [9edbffc](https://github.com/ES2-UFPI/SinalVital/commit/9edbffc); implementação: [a19570f](https://github.com/ES2-UFPI/SinalVital/commit/a19570f); [arquivo dos testes](https://github.com/ES2-UFPI/SinalVital/blob/a19570f/tests/unit/test_escolher_medico.py). |
| Lucas Almeida Monteiro | Lucas — [#44](https://github.com/ES2-UFPI/SinalVital/issues/44) | Integração dos endpoints de inclusão e listagem da fila com priorização e matching. | Commit de Lucas contendo implementação e testes: [2c4685a](https://github.com/ES2-UFPI/SinalVital/commit/2c4685a); [testes da fila](https://github.com/ES2-UFPI/SinalVital/blob/2c4685a/tests/integration/test_fila.py). |
| Arthur Magno Rodrigues Sampaio | Arthur — [#46](https://github.com/ES2-UFPI/SinalVital/issues/46) | Registro de consulta, validações e inclusão do evento no prontuário cumulativo. | Testes primeiro: [924d4b0](https://github.com/ES2-UFPI/SinalVital/commit/924d4b0); implementação: [d307b23](https://github.com/ES2-UFPI/SinalVital/commit/d307b23); [testes de consultas](https://github.com/ES2-UFPI/SinalVital/blob/d307b23/tests/integration/test_consultas.py). |
| Otávio da Conceição França | Otávio — [#48](https://github.com/ES2-UFPI/SinalVital/issues/48) | Classificação via Claude e cenários de fallback seguro, sem depender de uma chamada real nos testes. | Commit de Otávio contendo implementação e testes: [4460608](https://github.com/ES2-UFPI/SinalVital/commit/4460608); [testes do classificador](https://github.com/ES2-UFPI/SinalVital/blob/4460608/tests/unit/test_claude_classificador.py). |

---

# Iteração 3 — Protótipo Inicial

## Informações do Sprint

| Tópicos | Informações |
|---|---|
| Líder | Arthur Magno Rodrigues Sampaio |
| Data de Início | 18/11/2026 |
| Data de Término | 24/11/2026 |
| Total de Pontos | 32 pontos¹ |
| Duração | 7 dias |
| Versão alvo | `v1.0.0` — Protótipo Inicial |

¹ Soma exata dos pontos das 15 tarefas entregues na tabela abaixo: 23 pontos das issues planejadas para o protótipo (`#69`–`#72` e `#74`–`#78`) somados a 9 pontos referentes às refatorações da Sprint 2/3 ([PR #66](https://github.com/ES2-UFPI/SinalVital/pull/66), [PR #67](https://github.com/ES2-UFPI/SinalVital/pull/67), [PR #81](https://github.com/ES2-UFPI/SinalVital/pull/81) e [PR #84](https://github.com/ES2-UFPI/SinalVital/pull/84)), ao painel administrativo protegido e redesign responsivo ([#73](https://github.com/ES2-UFPI/SinalVital/issues/73)) e aos ajustes finais de estabilização E2E pré-release `v1.0.0`.

## História do Sprint

| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-005 / PB-013 — Triagem Imediata via IA | [005-07] Incluir sugestão de encaminhamento da IA (`sugestao_fluxo` e `recomendacao`) no retorno da triagem (TDD) | 2 | [#69](https://github.com/ES2-UFPI/SinalVital/issues/69) (parte de [#68](https://github.com/ES2-UFPI/SinalVital/issues/68)) | Backend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-005 / PB-013 — Triagem com Escolha do Paciente | [005-08] Remover entrada automática no `POST /fila` e exibir botões de escolha na tela de triagem (TDD) | 3 | [#70](https://github.com/ES2-UFPI/SinalVital/issues/70) (parte de [#68](https://github.com/ES2-UFPI/SinalVital/issues/68)) | Frontend — Otávio | <ul><li>[x] Sim</li></ul> |
| Refatoração — Módulo Triagem | [REF-01] Extrair `_enviar()` em `ClaudeClassificador` e renomear `classificador_detalhado` em `TriagemService` | 1 | [PR #66](https://github.com/ES2-UFPI/SinalVital/pull/66) | Backend — Otávio | <ul><li>[x] Sim</li></ul> |
| PB-004 / PB-012 — Agendamento e Prioridade Fixa | [004-01] Separar médicos de urgência vs. agendamento, controlar lotação diária, calcular prioridade fixa e analisar motivo como triagem única (TDD) | 3 | [#71](https://github.com/ES2-UFPI/SinalVital/issues/71) (parte de [#5](https://github.com/ES2-UFPI/SinalVital/issues/5)) | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-004 / PB-012 — Consultas Online Acessíveis | [004-02] Desenvolver painel acessível (`agendamento.html`, `agendamento.js`) com escolha de especialidade, datas por médico, recomendação da IA e Fila de Consultas Agendadas | 3 | [#72](https://github.com/ES2-UFPI/SinalVital/issues/72) (parte de [#5](https://github.com/ES2-UFPI/SinalVital/issues/5)) | Frontend — Lucas | <ul><li>[x] Sim</li></ul> |
| Refatoração — Fila e Rotas | [REF-02] Extrair `_consultar_cargas_medicos()` em `fila.py` e centralizar `all_routers` em `routes/__init__.py` e `main.py` | 1 | [PR #67](https://github.com/ES2-UFPI/SinalVital/pull/67) | Backend — Lucas | <ul><li>[x] Sim</li></ul> |
| PB-010 — Interface Simplificada e Acesso | [010-04] Criar endpoint `POST /auth/login` e tela acessível `login.html` para Paciente e Médico (TDD) | 2 | [#74](https://github.com/ES2-UFPI/SinalVital/issues/74) (parte de [#73](https://github.com/ES2-UFPI/SinalVital/issues/73)) | Backend / Frontend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-010 — Isolamento de Perfis e Meus Dados | [010-05] Isolar navegação e visualização por perfil (`auth.js`), saudação personalizada e tela `meus-dados.html` | 3 | [#75](https://github.com/ES2-UFPI/SinalVital/issues/75) (parte de [#73](https://github.com/ES2-UFPI/SinalVital/issues/73)) | Backend / Frontend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-010 — Painel Administrativo e Redesign | [ADMIN-01] Implementar painel administrativo protegido (`/admin`, filtros combinados de tipo/etapa, auto-refresh a cada 10s) e redesign responsivo por perfil | 3 | [#73](https://github.com/ES2-UFPI/SinalVital/issues/73) | Backend / Frontend — Pablo | <ul><li>[x] Sim</li></ul> |
| Refatoração — Seed e Priorização | [REF-03] Extrair `_popular_registros()` em `seed.py` e `_medico_elegivel()` em `MotorPriorizacao` | 1 | [PR #81](https://github.com/ES2-UFPI/SinalVital/pull/81) | Backend — Pablo | <ul><li>[x] Sim</li></ul> |
| PB-003 / PB-002 — Prontuário Evolutivo | [003-01] Expor idade, condições crônicas, relato do paciente e justificativa da IA em `ItemFilaResponse` / `GET /fila` (TDD) | 2 | [#76](https://github.com/ES2-UFPI/SinalVital/issues/76) (parte de [#6](https://github.com/ES2-UFPI/SinalVital/issues/6)) | Backend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-003 / PB-002 — Prontuário Evolutivo | [003-02] Desenvolver visualização do Prontuário Evolutivo e histórico de triagens/consultas no `medico.html` (TDD) | 3 | [#77](https://github.com/ES2-UFPI/SinalVital/issues/77) (parte de [#6](https://github.com/ES2-UFPI/SinalVital/issues/6)) | Frontend — Arthur | <ul><li>[x] Sim</li></ul> |
| PB-003 / PB-002 — Painel Médico Unificado | [003-03] Integrar atendimento da Fila de Consultas Agendadas e Fila de Urgência no Painel Médico e concluir o épico #6 (TDD) | 2 | [#78](https://github.com/ES2-UFPI/SinalVital/issues/78), [#6](https://github.com/ES2-UFPI/SinalVital/issues/6) | Backend / Frontend — Arthur | <ul><li>[x] Sim</li></ul> |
| Refatoração — Consultas e Formulário Clínico | [REF-04] Extrair `_encerrar_vinculo_ativo()` e `_validar_e_encerrar_alocacao_paciente()` em `consultas.py` e limpeza clínica em `app.js` | 1 | [PR #84](https://github.com/ES2-UFPI/SinalVital/pull/84) | Backend / Frontend — Arthur | <ul><li>[x] Sim</li></ul> |
| Estabilização E2E — Protótipo Inicial | [FIX-E2E] Ajustes pós-validação E2E: bloqueio `409` de duplicidade na fila, cancelamento de agendamento migrado, filtro `?status=agendado`, travamento de modalidade médica e repasse do relato na triagem | 2 | Branch `fixes-bugs-fluxo-de-funcionamento` | Backend / Frontend — Arthur | <ul><li>[x] Sim</li></ul> |

## Sprint Review

### Atividades planejadas
1. Consolidar a qualidade estrutural herdada da Sprint 2 por meio de refatorações pontuais (extração de métodos, eliminação de duplicação e centralização de registro de rotas) sem regressão de comportamento.
2. Tornar o paciente autônomo após a triagem, retornando a sugestão de encaminhamento da IA (`sugestao_fluxo` e `recomendacao`) tanto em `MODO_IA=mock` quanto em `MODO_IA=real`, removendo o `POST /fila` automático e exibindo os dois botões de escolha.
3. Implementar o fluxo completo de **Consultas Agendadas** separado da **Fila de Urgência**: divisão de médicos (urgência vs. agendamento), dias de atendimento e controle de lotação diária, cálculo de prioridade fixa sem evolução temporal e análise do motivo como triagem única para evitar consumo duplo de tokens.
4. Criar identificação simples por perfil (Paciente e Médico) com isolamento de navegação e visualização, consulta aos dados cadastrais (**Meus dados**), painel administrativo protegido por senha configurável e modernização responsiva das interfaces.
5. Evoluir o Painel Médico para um dashboard unificado com **Prontuário Evolutivo** (idade, condições crônicas, relato original, justificativa da IA e histórico cumulativo completo) e suporte integrado ao atendimento de pacientes da Fila de Urgência e da Fila de Consultas Agendadas.
6. Validar os fluxos ponta a ponta no navegador e estabilizar eventuais inconsistências de integração antes da entrega do Protótipo Inicial (`v1.0.0`).

### Implementado
Todas as entregas planejadas para o Protótipo Inicial foram implementadas, testadas em ciclos TDD e integradas à branch `dev` por meio de 16 Pull Requests ([PR #66](https://github.com/ES2-UFPI/SinalVital/pull/66), [PR #67](https://github.com/ES2-UFPI/SinalVital/pull/67) e [PRs #79–#92](https://github.com/ES2-UFPI/SinalVital/pulls?q=is%3Apr)), com estabilização final E2E aplicada na branch `fixes-bugs-fluxo-de-funcionamento` para consolidação da release `v1.0.0`.

| Entrega | Resultado | Evidências |
|---|---|---|
| Refatorações pós-Sprint 2 | Extração de `_enviar()` e renomeação de `classificador_detalhado`; extração de `_consultar_cargas_medicos()` e centralização em `all_routers`; extração de `_popular_registros()` no seed e `_medico_elegivel()` no matching; extração de `_encerrar_vinculo_ativo()` / `_validar_e_encerrar_alocacao_paciente()` em `consultas.py` e limpeza do formulário clínico em `app.js`. | [PR #66](https://github.com/ES2-UFPI/SinalVital/pull/66), [PR #67](https://github.com/ES2-UFPI/SinalVital/pull/67), [PR #81](https://github.com/ES2-UFPI/SinalVital/pull/81), [PR #84](https://github.com/ES2-UFPI/SinalVital/pull/84) |
| Autonomia na triagem com sugestão da IA | `app/triagem/encaminhamento.py` (`sugerir_encaminhamento`), propriedades derivadas `sugestao_fluxo` e `recomendacao` em `Triagem` e `TriagemResponse` (compatível com Mock, Claude e fallback), remoção da inserção automática na fila, alerta SAMU 192 e botões de escolha no `triagem.html` com proteção contra clique duplo. | [#68](https://github.com/ES2-UFPI/SinalVital/issues/68), [#69](https://github.com/ES2-UFPI/SinalVital/issues/69), [#70](https://github.com/ES2-UFPI/SinalVital/issues/70), [PR #91](https://github.com/ES2-UFPI/SinalVital/pull/91), [PR #92](https://github.com/ES2-UFPI/SinalVital/pull/92) |
| Agendamento acessível, lotação diária e prioridade fixa | Separação de médicos (`tipo_atendimento`, `dias_atendimento`, `limite_diario`), tabela `Agendamento`, endpoints `GET /agendamentos/medicos`, `GET /agendamentos/disponibilidade`, `POST /agendamentos` e `GET /agendamentos`, `calcular_prioridade_agendamento()` sem tempo de espera, triagem única reaproveitada e tela `agendamento.html` com fila agendada separada. | [#5](https://github.com/ES2-UFPI/SinalVital/issues/5), [#71](https://github.com/ES2-UFPI/SinalVital/issues/71), [#72](https://github.com/ES2-UFPI/SinalVital/issues/72), [PR #79](https://github.com/ES2-UFPI/SinalVital/pull/79), [PR #80](https://github.com/ES2-UFPI/SinalVital/pull/80) |
| Login por perfil, isolamento, Meus dados, Admin e Redesign | `POST /auth/login` e `login.html`, gerenciamento de sessão e isolamento de telas/respostas em `auth.js`, saudação personalizada e consulta cadastral em `meus-dados.html` (`GET /pacientes/{id}`), painel administrativo protegido por `X-Admin-Password` (`/admin/medicos`, `/admin/pacientes` com filtros combinados e atualização a cada 10s sem expor prontuário) e redesign responsivo com CSS modularizado (`admin.css`, `auth.css`, `medico.css`, `paciente.css`). | [#73](https://github.com/ES2-UFPI/SinalVital/issues/73), [#74](https://github.com/ES2-UFPI/SinalVital/issues/74), [#75](https://github.com/ES2-UFPI/SinalVital/issues/75), [PR #85](https://github.com/ES2-UFPI/SinalVital/pull/85), [PR #86](https://github.com/ES2-UFPI/SinalVital/pull/86), [PR #87](https://github.com/ES2-UFPI/SinalVital/pull/87), [PR #88](https://github.com/ES2-UFPI/SinalVital/pull/88), [PR #89](https://github.com/ES2-UFPI/SinalVital/pull/89), [PR #90](https://github.com/ES2-UFPI/SinalVital/pull/90) |
| Prontuário Evolutivo e Painel Médico Unificado | Enriquecimento de `ItemFilaResponse` e `AgendamentoResponse` com idade, condições crônicas, relato do paciente e justificativa da IA; bloco de Prontuário Evolutivo com histórico cumulativo (inclusive de outros médicos) em `medico.html`; alternância entre Fila de Urgência e Fila de Consultas Agendadas e conclusão unificada em `POST /consultas`. | [#6](https://github.com/ES2-UFPI/SinalVital/issues/6), [#76](https://github.com/ES2-UFPI/SinalVital/issues/76), [#77](https://github.com/ES2-UFPI/SinalVital/issues/77), [#78](https://github.com/ES2-UFPI/SinalVital/issues/78), [PR #82](https://github.com/ES2-UFPI/SinalVital/pull/82), [PR #83](https://github.com/ES2-UFPI/SinalVital/pull/83) |

**Estabilização final (`fixes-bugs-fluxo-de-funcionamento`) e Release:**
Após o merge do [PR #92](https://github.com/ES2-UFPI/SinalVital/pull/92) na `dev`, uma bateria de testes manuais ponta a ponta no navegador motivou a criação da branch `fixes-bugs-fluxo-de-funcionamento` para corrigir cinco falhas de fluxo integrado antes do fechamento da release:
1. **`app/api/routes/fila.py` (`POST /fila`)**: bloqueio com HTTP `409 Conflict` quando o paciente já possui item ativo (`aguardando` ou `em_atendimento`) na fila de urgência, e cancelamento automático (`status="cancelado"`) de `Agendamento` pendente vinculado à mesma `triagem_id` quando o paciente migra para a urgência.
2. **`frontend/assets/js/app.js` (tratamento de `409` e caches de alocação)**: preservação da mensagem `detail` do servidor em erros `409` não relacionados a e-mail duplicado; cache não filtrado (`filaCompletaCache` e `agendamentosCompletosCache`) para que `validarAlocacaoPacienteParaMedico()` consulte vínculos completos antes da filtragem por perfil; e repasse do `relato` original do paciente no parâmetro `motivo` do botão *"Ir para Agendamento de Consulta"*.
3. **`frontend/assets/js/app.js` (`sincronizarModalidadeComMedicoSelecionado`)**: uso da flag `medicosAgendamentoCarregados` e bloqueio do seletor de modalidade (`selectModalidade.disabled = true`) quando o usuário está autenticado como médico, evitando troca cruzada entre fila de urgência e fila agendada.
4. **`frontend/assets/js/agendamento.js` (`carregarFilaAgendamentos`)**: filtragem explícita em `GET /agendamentos?status=agendado` para exibir apenas consultas agendadas ativas na fila de agendados.
5. **Testes atualizados**: inclusão de `test_post_fila_paciente_ja_ativo_retorna_409` e `test_post_fila_cancela_agendamento_pendente_da_mesma_triagem` em `tests/integration/test_fila.py` e atualização da asserção de `motivo` em `tests/frontend/triagem.test.cjs`.

A versão consolidada do protótipo corresponde à tag/release **[v1.0.0](https://github.com/ES2-UFPI/SinalVital/releases/tag/v1.0.0)** após a integração dos ajustes da branch `fixes-bugs-fluxo-de-funcionamento`.

### Padrões de projeto e arquitetura aplicados

Esta seção distingue **padrões de projeto** das **práticas de arquitetura e organização**. Para cada item, indica o problema resolvido, como a implementação demonstra seu uso e onde conferir o código e os testes.

**Versão verificada:** release [v1.0.0](https://github.com/ES2-UFPI/SinalVital/releases/tag/v1.0.0), commit [`9418031`](https://github.com/ES2-UFPI/SinalVital/commit/941803122849ab8de9e8a7cd3baf37cd2dd80217). Os links abaixo apontam para essa versão e para a linha relevante, evitando mudanças de referência quando a `dev` avançar.

#### 1. Padrões de projeto

| Padrão | Para que foi utilizado | Como aparece no SinalVital | Evidências verificáveis |
|---|---|---|---|
| **Strategy — comportamental (GoF)** | Permitir trocar a forma de classificar sintomas mantendo a mesma operação para quem utiliza o resultado. | `Classificador` define `classificar()`. `MockClassificador` e `ClaudeClassificador` implementam esse contrato. O serviço obtém a estratégia e chama `classificar(relato)`, sem implementar as regras locais ou a comunicação com Claude. | **Código:** [Contrato Classificador](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/domain/triagem/strategies/classificador.py#L18), [estratégia local](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/domain/triagem/strategies/classificador.py#L27), [estratégia Claude](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/domain/triagem/strategies/claude_classificador.py#L88) e [uso no serviço de triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/services/triagem_service.py#L31). **Testes:** [teste do contrato da estratégia Claude](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/unit/test_claude_classificador.py#L62) e [teste do resultado da estratégia local](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/test_ia_service.py#L57). |
| **Simple Factory — criação de objetos** | Concentrar a escolha da implementação a ser criada. | `ClassificadorFactory.criar()` lê `MODO_IA` e devolve a estratégia local ou a estratégia Claude. `TriageClassifierFactory` também cria estratégias pelo nome registrado. A fábrica escolhe o objeto; a Strategy define o comportamento que esse objeto executa. | **Código:** [fábrica por configuração](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/domain/triagem/strategies/classificador.py#L38) e [fábrica com registro de estratégias](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/domain/triagem/factory.py#L9). **Testes:** [teste da escolha mock](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/test_ia_service.py#L23) e [teste da escolha real e fallback](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/test_ia_service.py#L32). |

**Precisão da classificação:** a implementação documentada é uma **Simple Factory**. Não a apresentamos como o padrão GoF **Factory Method**, pois a criação não é delegada a subclasses de uma hierarquia de criadores. O fallback para o classificador local é um comportamento de contingência da estratégia Claude; não é contabilizado aqui como outro padrão GoF.

#### 2. Práticas de arquitetura e organização

| Prática | Para que foi utilizada | Como aparece no SinalVital | Evidências verificáveis |
|---|---|---|---|
| **Arquitetura em camadas** | Separar entrada HTTP, execução do caso de uso e persistência. | No fluxo de triagem, a rota recebe a solicitação, o serviço executa a classificação e o repositório salva o resultado. Esse é um exemplo concreto do percurso entre camadas. | **Código:** [entrada HTTP da triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/api/routes/triagens.py#L22) → [serviço de triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/services/triagem_service.py#L19) → [repositório de triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/repositories/triagem_repository.py#L7). **Teste:** [teste do fluxo até a persistência](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/integration/test_triagens.py#L4). |
| **Service Layer e Repository** | Concentrar o caso de uso em um serviço e reunir as operações de acesso ao banco em um repositório. | `TriagemService.realizar_triagem()` verifica o paciente, utiliza os classificadores e solicita a gravação. `TriagemRepository` implementa `paciente_existe()` e `salvar()`, incluindo as operações de persistência. Essa separação está explícita na triagem; não significa que todas as rotas do projeto utilizem repositórios. | **Código:** [serviço de triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/services/triagem_service.py#L19) e [repositório de triagem](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/repositories/triagem_repository.py#L7). **Teste:** [teste do fluxo até a persistência](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/integration/test_triagens.py#L4), que verifica a resposta e o registro salvo no banco. |
| **DTO — objetos de transferência de dados** | Definir quais informações podem compor uma resposta, sem retornar diretamente toda a entidade persistida. | `PacienteAdminResposta` e `AtendimentoAdminResposta` limitam a consulta administrativa a dados cadastrais e metadados dos vínculos. Diagnóstico, conduta e relato não fazem parte dessa resposta. | **Código:** [contratos de resposta administrativa](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/api/schemas/admin.py#L48) e [uso do contrato na rota](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/api/routes/admin.py#L50). **Teste:** [teste que verifica os vínculos e a ausência de conteúdo clínico](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/integration/test_admin.py#L66), que inclui conteúdo clínico no banco e verifica que ele não aparece na resposta administrativa. |
| **Injeção de dependências** | Fornecer colaboradores ao código e permitir substituí-los em testes. | O FastAPI fornece a sessão de banco ao montador do serviço, que entrega o repositório ao `TriagemService`. Nos testes, o banco é substituído por uma sessão de teste; o classificador Claude também aceita um cliente HTTP simulado. | **Código:** [montagem e injeção das dependências](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/app/api/routes/triagens.py#L13). **Evidências em testes:** [substituição do banco nos testes](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/conftest.py#L90) e [cliente HTTP simulado injetado nos testes](https://github.com/ES2-UFPI/SinalVital/blob/941803122849ab8de9e8a7cd3baf37cd2dd80217/tests/unit/test_claude_classificador.py#L41). |

#### 3. Histórico verificável da implementação

Os links de **código e testes** acima mostram o estado entregue na `v1.0.0`. O quadro abaixo complementa essas evidências com os **PRs e commits que introduziram as implementações**: o PR permite consultar a entrega e sua discussão; o commit permite conferir a alteração específica.

| Padrões ou práticas relacionados | O que foi implementado nessa entrega | PR e commit verificáveis |
|---|---|---|
| **Strategy e Simple Factory — classificação local** | Integração do contrato `Classificador`, da estratégia `MockClassificador` e da fábrica por configuração na estrutura de domínio. | [PR #30](https://github.com/ES2-UFPI/SinalVital/pull/30); commit de integração [`65d13c4`](https://github.com/ES2-UFPI/SinalVital/commit/65d13c422dce6bdd87182a62f660984878c9a21e). |
| **Strategy, Simple Factory e injeção do cliente HTTP — integração Claude** | Inclusão de `ClaudeClassificador` como implementação do mesmo contrato, escolha do modo real na fábrica, fallback local e recebimento de cliente HTTP para testes isolados. | [PR #57](https://github.com/ES2-UFPI/SinalVital/pull/57); commit de implementação [`4460608`](https://github.com/ES2-UFPI/SinalVital/commit/44606088a0eaf346f4154d9266d3c5b1becbc67b). |
| **Camadas, Service Layer, Repository e injeção de dependências — triagem** | Inclusão da rota de triagem, de `TriagemService`, de `TriagemRepository` e da montagem do serviço com a sessão fornecida pelo FastAPI. Também introduz a fábrica de estratégias por nome. | [PR #28](https://github.com/ES2-UFPI/SinalVital/pull/28); commit de implementação [`d47385e`](https://github.com/ES2-UFPI/SinalVital/commit/d47385e55f2956e5f2a8beb227694eef398c41e9). |
| **DTO — resposta administrativa** | Inclusão dos contratos `PacienteAdminResposta` e `AtendimentoAdminResposta` e uso desses contratos nas rotas administrativas, limitando as informações retornadas. | [PR #88](https://github.com/ES2-UFPI/SinalVital/pull/88); commit de implementação [`3c4bad1`](https://github.com/ES2-UFPI/SinalVital/commit/3c4bad104723c3f4320d40611cc272399ea6ee7b). |

**Recorte da iteração:** nem todos esses padrões foram criados na Iteração 3. Os PRs #28 e #30 pertencem à Iteração 1, o PR #57 à Iteração 2 e o PR #88 à Iteração 3. A seção documenta os padrões **efetivamente presentes no produto entregue**, preservando a origem de cada implementação.

**Como verificar:** abra primeiro o código da release para localizar a estrutura e as chamadas descritas; consulte o teste para conferir o comportamento; depois abra o PR e o commit para acompanhar a mudança que introduziu a implementação. O teste comprova o comportamento exercitado, enquanto o código permite avaliar a aplicação do padrão.

**Exemplo para explicar na apresentação:** ao enviar um relato, a rota recebe a solicitação e utiliza o serviço de triagem. A fábrica escolhe o classificador, a estratégia executa a classificação e o repositório persiste o resultado. A resposta segue um contrato definido. Assim, cada padrão pode ser identificado pela responsabilidade que exerce e pelas chamadas efetivas entre os componentes, além do nome das classes.

## Sprint Retrospective

### Problemas
- **Separação e coexistência dos fluxos de Urgência vs. Agendamento:** diferenciar médicos exclusivos de plantão dos médicos com agenda semanal e limite diário, calcular dois modelos distintos de prioridade (score crescente com o tempo na urgência vs. score fixo por idade, gestação e condição crônica no agendamento) e reaproveitar a análise de IA em `Triagem` única exigiu cuidado extra para não quebrar contratos de `Medico`, `Triagem` e `POST /consultas`.
- **Adaptação do frontend e dos testes ao isolamento por perfil e ao redesign:** após o PR `#86` (isolamento por perfil em `auth.js`) e o PR `#90` (reorganização de layouts e CSS dedicados para `medico`, `paciente`, `auth` e `admin`), foi necessário adaptar seletores, redirecionamentos e ampliar a cobertura de JavaScript executável em Node.js (`tests/frontend/*.test.cjs`) para evitar regressões silenciosas no DOM.
- **Bugs de fluxo identificados apenas em testes E2E reais de navegador:** embora a suíte unitária e de integração estivesse verde após o PR `#92`, a validação ponta a ponta no navegador revelou cenários de interação cruzada não cobertos inicialmente — duplicidade ativa do mesmo paciente em `POST /fila` (e mensagem de erro `409` mascarada como e-mail duplicado no `app.js`), manutenção de agendamento pendente após migração para a urgência com a mesma `triagem_id`, exibição de agendamentos já atendidos/cancelados na fila agendada, travamento do filtro de modalidade no painel médico antes do carregamento completo dos médicos de agendamento e envio da justificativa da IA no lugar do relato original do paciente ao redirecionar para o agendamento.

### Ações
- **Incluir verificação E2E orientada a jornadas críticas antes de cada tag de release:** executar o roteiro completo das jornadas (Urgência, Consulta Agendada, Migração de Agendamento para Urgência e Acompanhamento Administrativo) em navegador real com `app.seed`, registrando casos de regressão correspondentes na suíte automatizada (`pytest` + `node --test`).
- **Planejar autenticação real com tokens e controle de acesso no backend:** registrar como débito técnico conhecido que a identificação de demonstração em `POST /auth/login` e o isolamento em `auth.js` ocorrem sem senha nem autorização por endpoint para pacientes/médicos, devendo evoluir para JWT/sessão autenticada antes de implantação em produção.
- **Formalizar migrações de esquema (Alembic):** ao evoluir colunas como `tipo_atendimento`, `dias_atendimento` e `limite_diario` em `Medico` ou novas tabelas como `Agendamento`, acompanhar scripts de atualização/migração compatíveis para bancos SQLite/PostgreSQL existentes.
- **Manter revisão cruzada e CI rigoroso em `dev` e `main`:** preservar a exigência de revisão por pares em Pull Requests e garantir que tanto os testes Python quanto os testes JavaScript executados via Node.js (`tests/test_auth_javascript.py`) passem integralmente antes do merge.

### Avaliação
Pontuação total da equipe: **4 pontos** (um por integrante). Todos os integrantes entregaram as funcionalidades, refatorações, documentações e testes atribuídos nesta iteração.

| Integrante | Atividades desenvolvidas e evidências | Atividades não desenvolvidas | Pontuação |
|---|---|---|:---:|
| Otávio da Conceição França | `#69` (`[005-07]`): sugestão de encaminhamento `sugestao_fluxo`/`recomendacao` em `app/triagem/encaminhamento.py`, `Triagem` e `TriagemResponse` com TDD ([PR #91](https://github.com/ES2-UFPI/SinalVital/pull/91)); `#70` (`[005-08]`): remoção do `POST /fila` automático e botões de escolha no frontend com testes JS em Node.js ([PR #92](https://github.com/ES2-UFPI/SinalVital/pull/92)); refatoração da Sprint 2 em `ClaudeClassificador._enviar()` e `TriagemService` ([PR #66](https://github.com/ES2-UFPI/SinalVital/pull/66)). | Nenhuma pendência individual relatada nas atividades atribuídas. | 1 |
| Pablo Carvalho Magalhães | `#74` (`[010-04]`): `POST /auth/login` e tela `login.html` com TDD ([PR #85](https://github.com/ES2-UFPI/SinalVital/pull/85)); `#75` (`[010-05]`): isolamento de navegação e adaptação por perfil em `auth.js`, saudação e consulta `meus-dados.html` ([PR #86](https://github.com/ES2-UFPI/SinalVital/pull/86), [PR #87](https://github.com/ES2-UFPI/SinalVital/pull/87)); `#73`: painel administrativo protegido `/admin` com filtros combinados e atualização automática ([PR #88](https://github.com/ES2-UFPI/SinalVital/pull/88), [PR #89](https://github.com/ES2-UFPI/SinalVital/pull/89)) + redesign responsivo completo e reestruturação do `README.md` ([PR #90](https://github.com/ES2-UFPI/SinalVital/pull/90)); refatoração de `seed.py` e `MotorPriorizacao._medico_elegivel()` ([PR #81](https://github.com/ES2-UFPI/SinalVital/pull/81)). | Nenhuma pendência individual relatada nas atividades atribuídas. | 1 |
| Lucas Almeida Monteiro | `#71` (`[004-01]`): divisão de médicos urgência vs. agendamento, modelo `Agendamento`, controle de lotação diária, `calcular_prioridade_agendamento()` sem tempo de espera, `GET /agendamentos/disponibilidade`, `POST /agendamentos` (triagem única) e `GET /agendamentos` com TDD ([PR #79](https://github.com/ES2-UFPI/SinalVital/pull/79)); `#72` (`[004-02]`): tela acessível `agendamento.html`, `agendamento.js`, bloqueio visual `dia-lotado` e Fila de Consultas Agendadas separada ([PR #80](https://github.com/ES2-UFPI/SinalVital/pull/80)); refatoração de `_consultar_cargas_medicos()` em `fila.py` e centralização de `all_routers` ([PR #67](https://github.com/ES2-UFPI/SinalVital/pull/67)). | Nenhuma pendência individual relatada nas atividades atribuídas. | 1 |
| Arthur Magno Rodrigues Sampaio | `#76` (`[003-01]`): exposição de idade, condições crônicas, relato original e justificativa da IA em `ItemFilaResponse` com TDD; `#77` (`[003-02]`): visualização do Prontuário Evolutivo e histórico cumulativo no `medico.html` ([PR #82](https://github.com/ES2-UFPI/SinalVital/pull/82)); `#78` e fechamento de `#6`: atendimento unificado de Consultas Agendadas e Urgência em `medico.html` e `POST /consultas` ([PR #83](https://github.com/ES2-UFPI/SinalVital/pull/83)); refatoração de `consultas.py` e limpeza do formulário clínico em `app.js` ([PR #84](https://github.com/ES2-UFPI/SinalVital/pull/84)); ajustes finais E2E pós-validação em navegador na branch `fixes-bugs-fluxo-de-funcionamento`. | Nenhuma pendência individual relatada nas atividades atribuídas. | 1 |
| **Total** | **4 integrantes** | | **4** |

### Integração contínua e evidências de testes por integrante

O [workflow de CI](https://github.com/ES2-UFPI/SinalVital/blob/dev/.github/workflows/ci.yml) (`.github/workflows/ci.yml`) executa em Ubuntu com Python 3.12 (`MODO_IA=mock` e `DATABASE_URL="sqlite:///:memory:"`), instalando `requirements-dev.txt` e rodando `python -m pytest -q` em pushes e Pull Requests para `dev` e `main`.

Nesta iteração, a suíte automatizada deu um salto de **258 testes** (na tag [`v0.2.0`](https://github.com/ES2-UFPI/SinalVital/tree/v0.2.0)) para **358 testes** aprovados no `pytest` (`358 passed` na validação final: **356 testes** integrados até o [PR #92](https://github.com/ES2-UFPI/SinalVital/pull/92) na `dev` + **2 novos testes** de regressão em `tests/integration/test_fila.py` na branch `fixes-bugs-fluxo-de-funcionamento`). Além das verificações em Python (unitárias e de integração com FastAPI `TestClient`), o arquivo [`tests/test_auth_javascript.py`](https://github.com/ES2-UFPI/SinalVital/blob/dev/tests/test_auth_javascript.py) integra ao `pytest` a execução em **Node.js** (`node --test`) de **6 scripts de frontend** (`auth.test.cjs` [24], `triagem.test.cjs` [19], `admin-refresh.test.cjs` [14], `admin-api.test.cjs` [4], `login-profile.test.cjs` [1] e `medico-layout.test.cjs` [1]), totalizando **63 casos de teste JavaScript** executando código real de `frontend/assets/js/` em `vm`.

| Integrante | Nome — issue | Exemplo de teste desenvolvido | Evidência verificável |
|---|---|---|---|
| Otávio da Conceição França | Otávio — [#69](https://github.com/ES2-UFPI/SinalVital/issues/69), [#70](https://github.com/ES2-UFPI/SinalVital/issues/70) | Regra de encaminhamento por nível de urgência, escalonamento seguro para urgência desconhecida, integração em `POST /pacientes/{id}/triagens` com `MockClassificador` e `ClaudeClassificador` via `httpx.MockTransport` + fallback (33 testes Python), e comportamento real em JS da tela de triagem sem `POST /fila` automático (19 testes Node.js). | Commit [#69]: [a69647d](https://github.com/ES2-UFPI/SinalVital/commit/a69647d) ([test_sugestao_encaminhamento.py](https://github.com/ES2-UFPI/SinalVital/blob/a69647d/tests/unit/test_sugestao_encaminhamento.py) e [test_triagens_sugestao.py](https://github.com/ES2-UFPI/SinalVital/blob/a69647d/tests/integration/test_triagens_sugestao.py)); commit [#70]: [1d2de13](https://github.com/ES2-UFPI/SinalVital/commit/1d2de13) ([triagem.test.cjs](https://github.com/ES2-UFPI/SinalVital/blob/1d2de13/tests/frontend/triagem.test.cjs)). |
| Lucas Almeida Monteiro | Lucas — [#71](https://github.com/ES2-UFPI/SinalVital/issues/71), [#72](https://github.com/ES2-UFPI/SinalVital/issues/72) | Prioridade fixa sem bônus temporal (idade, gestante, condição crônica e urgência), rejeição de médico exclusivo de urgência no agendamento, bloqueio de dia lotado em `POST /agendamentos` e `GET /agendamentos/disponibilidade`, reaproveitamento de triagem única e estrutura acessível de `agendamento.html` / `agendamento.js`. | Commit [#71]: [cfd31aa](https://github.com/ES2-UFPI/SinalVital/commit/cfd31aa) ([test_prioridade_agendamento.py](https://github.com/ES2-UFPI/SinalVital/blob/cfd31aa/tests/unit/test_prioridade_agendamento.py) e [test_agendamentos.py](https://github.com/ES2-UFPI/SinalVital/blob/cfd31aa/tests/integration/test_agendamentos.py)); commit [#72]: [d149f62](https://github.com/ES2-UFPI/SinalVital/commit/d149f62) ([test_frontend.py](https://github.com/ES2-UFPI/SinalVital/blob/d149f62/tests/test_frontend.py)). |
| Pablo Carvalho Magalhães | Pablo — [#74](https://github.com/ES2-UFPI/SinalVital/issues/74), [#75](https://github.com/ES2-UFPI/SinalVital/issues/75), [#73](https://github.com/ES2-UFPI/SinalVital/issues/73) | Autenticação de paciente (ID/e-mail) e médico ativo (`POST /auth/login`), isolamento de navegação/filas/meus dados em `auth.js` (via Node.js no `pytest`), proteção por `X-Admin-Password`, filtros combinados sem expor prontuário e auto-refresh do painel administrativo, além de preservação do seed de agenda. | Testes [#74]: [2fff81f](https://github.com/ES2-UFPI/SinalVital/commit/2fff81f) ([test_auth.py](https://github.com/ES2-UFPI/SinalVital/blob/2fff81f/tests/integration/test_auth.py)); [#75]: [08d3211](https://github.com/ES2-UFPI/SinalVital/commit/08d3211) / [7f89c5e](https://github.com/ES2-UFPI/SinalVital/commit/7f89c5e) ([auth.test.cjs](https://github.com/ES2-UFPI/SinalVital/blob/7f89c5e/tests/frontend/auth.test.cjs)) e [92f84c3](https://github.com/ES2-UFPI/SinalVital/commit/92f84c3) ([test_meus_dados.py](https://github.com/ES2-UFPI/SinalVital/blob/92f84c3/tests/integration/test_meus_dados.py)); [#73]: [d42d380](https://github.com/ES2-UFPI/SinalVital/commit/d42d380) / [3c37f10](https://github.com/ES2-UFPI/SinalVital/commit/3c37f10) ([test_admin.py](https://github.com/ES2-UFPI/SinalVital/blob/3c37f10/tests/integration/test_admin.py) e [admin-refresh.test.cjs](https://github.com/ES2-UFPI/SinalVital/blob/3c37f10/tests/frontend/admin-refresh.test.cjs)); [#81]: [a0ea272](https://github.com/ES2-UFPI/SinalVital/commit/a0ea272) ([test_medicos.py](https://github.com/ES2-UFPI/SinalVital/blob/a0ea272/tests/integration/test_medicos.py)). |
| Arthur Magno Rodrigues Sampaio | Arthur — [#76](https://github.com/ES2-UFPI/SinalVital/issues/76), [#77](https://github.com/ES2-UFPI/SinalVital/issues/77), [#78](https://github.com/ES2-UFPI/SinalVital/issues/78), [#6](https://github.com/ES2-UFPI/SinalVital/issues/6) | Exposição de idade, condições crônicas e relato em `ItemFilaResponse` e `AgendamentoResponse`, visualização do Prontuário Evolutivo com histórico de outros médicos, atendimento unificado (urgência e agendamento) em `POST /consultas`, bloqueio `409` de duplicidade na fila e cancelamento de agendamento migrado na branch final. | Ciclo TDD em [test_painel_medico.py](https://github.com/ES2-UFPI/SinalVital/blob/afbb771/tests/test_painel_medico.py) — `#77`: testes [7a0bc08](https://github.com/ES2-UFPI/SinalVital/commit/7a0bc08) / impl. [2284580](https://github.com/ES2-UFPI/SinalVital/commit/2284580); `#76`: testes [93e11d6](https://github.com/ES2-UFPI/SinalVital/commit/93e11d6) / impl. [9a4d3b4](https://github.com/ES2-UFPI/SinalVital/commit/9a4d3b4); `#78`/`#6`: testes [afbb771](https://github.com/ES2-UFPI/SinalVital/commit/afbb771) / impl. [1aa39bd](https://github.com/ES2-UFPI/SinalVital/commit/1aa39bd) e fix [e5177a7](https://github.com/ES2-UFPI/SinalVital/commit/e5177a7); testes finais de regressão E2E em `tests/integration/test_fila.py` e `tests/frontend/triagem.test.cjs` na branch `fixes-bugs-fluxo-de-funcionamento`. |
