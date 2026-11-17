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

**Limitações para continuidade:** a seleção do médico, isoladamente, não reserva vagas; a integração deve controlar a carga no momento da alocação. Os testes de estrutura HTML/JavaScript e de API não substituem a validação das interações no navegador. Credenciais da IA real devem permanecer fora do repositório; o CI usa modo mock.
 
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

O quadro registra ao menos uma atividade com testes para cada integrante. Os commits e arquivos são indícios verificáveis de autoria e cobertura; não se presume TDD apenas pela existência de testes, nem execução bem-sucedida sem consultar o respectivo check.

| Integrante | Nome — issue | Exemplo de teste desenvolvido | Evidência verificável |
|---|---|---|---|
| Pablo Carvalho Magalhães | Pablo — [#41](https://github.com/ES2-UFPI/SinalVital/issues/41) | Seleção de médico ativo, especialidade, capacidade, menor carga, desempate e ausência de vaga. | Testes primeiro: [9edbffc](https://github.com/ES2-UFPI/SinalVital/commit/9edbffc); implementação: [a19570f](https://github.com/ES2-UFPI/SinalVital/commit/a19570f); [arquivo dos testes](https://github.com/ES2-UFPI/SinalVital/blob/a19570f/tests/unit/test_escolher_medico.py). |
| Lucas Almeida Monteiro | Lucas — [#44](https://github.com/ES2-UFPI/SinalVital/issues/44) | Integração dos endpoints de inclusão e listagem da fila com priorização e matching. | Commit de Lucas contendo implementação e testes: [2c4685a](https://github.com/ES2-UFPI/SinalVital/commit/2c4685a); [testes da fila](https://github.com/ES2-UFPI/SinalVital/blob/2c4685a/tests/integration/test_fila.py). |
| Arthur Magno Rodrigues Sampaio | Arthur — [#46](https://github.com/ES2-UFPI/SinalVital/issues/46) | Registro de consulta, validações e inclusão do evento no prontuário cumulativo. | Testes primeiro: [924d4b0](https://github.com/ES2-UFPI/SinalVital/commit/924d4b0); implementação: [d307b23](https://github.com/ES2-UFPI/SinalVital/commit/d307b23); [testes de consultas](https://github.com/ES2-UFPI/SinalVital/blob/d307b23/tests/integration/test_consultas.py). |
| Otávio da Conceição França | Otávio — [#48](https://github.com/ES2-UFPI/SinalVital/issues/48) | Classificação via Claude e cenários de fallback seguro, sem depender de uma chamada real nos testes. | Commit de Otávio contendo implementação e testes: [4460608](https://github.com/ES2-UFPI/SinalVital/commit/4460608); [testes do classificador](https://github.com/ES2-UFPI/SinalVital/blob/4460608/tests/unit/test_claude_classificador.py). |
