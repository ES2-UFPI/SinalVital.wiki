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

# Iteração 2 (Planejamento Preliminar)

## Informações do Sprint

| Tópicos | Informações |
|---|---|
| Data de Início | 05/10/2026 |
| Data de Término | 17/11/2026 |
| Total de Pontos | 27 |
| Duração | 12 dias |

## História do Sprint

| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-008 — Matching por Demanda | [008-01] Modelar tabela `Medico` no SQLAlchemy, criar `GET /medicos` e popular médicos no `seed.py` | - | #2 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-008 — Matching por Demanda | [008-02] Implementar `escolherMedico()` por especialidade e menor carga no `MotorPriorizacao` com testes pytest | - | #2 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-01] Modelar tabela `ItemFila` (com vínculo para `Paciente`, `Triagem` e `Medico`) e schemas Pydantic | - | #1 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-02] Implementar `calcularScore()` por urgência e tempo de espera no `MotorPriorizacao` com testes pytest | - | #1 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-03] Criar endpoints da fila (`POST /fila`, `GET /fila` ordenado por score) integrados ao Matching | - | #1 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-006 / PB-008 — Fila e Matching | [006-04] Desenvolver tela de visualização da fila dinâmica exibindo score de prioridade e médico alocado | - | #1, #2 | Frontend | <ul><li>[ ] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-01] Modelar entidade de consulta/evolução clínica e endpoint de gravação no prontuário e histórico | - | #7 | Backend | <ul><li>[ ] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-02] Desenvolver painel médico da Dra. Helena com formulário de atendimento e registro clínico | -| #7 | Frontend | <ul><li>[ ] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA (Claude) | [005-06] Implementar `ClaudeClassificador` via API da Anthropic (`MODO_IA=real`) com fallback seguro e testes | - | #3 | Backend | <ul><li>[ ] Sim</li></ul> |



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
| PB-008 — Matching por Demanda | [008-01] Modelar tabela `Medico`, criar `GET /medicos` e popular médicos no `seed.py` | 2 | #2 | Backend — Pablo | <ul><li>[ ] Sim</li></ul> |
| PB-008 — Matching por Demanda | [008-02] Implementar `escolherMedico()` por especialidade e menor carga no `MotorPriorizacao` (TDD) | 3 | #2 | Backend — Pablo | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-01] Modelar tabela `ItemFila` (vínculo com `Paciente`, `Triagem` e `Medico`) e schemas Pydantic | 2 | #1 | Backend — Lucas | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-02] Implementar `calcularScore()` por urgência e tempo de espera no `MotorPriorizacao` (TDD) | 3 | #1 | Backend — Otávio | <ul><li>[ ] Sim</li></ul> |
| PB-006 — Fila por Gravidade | [006-03] Criar endpoints da fila (`POST /fila`, `GET /fila` ordenado por score) integrados ao Matching | 3 | #1 | Backend — Lucas | <ul><li>[ ] Sim</li></ul> |
| PB-006 / PB-008 — Fila e Matching | [006-04] Desenvolver tela da fila dinâmica com score, posição, motivo do encaminhamento e médico alocado | 3 | #1, #2 | Frontend — Lucas | <ul><li>[ ] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-01] Modelar a consulta/evolução clínica e criar o endpoint de gravação que alimenta o histórico (TDD) | 3 | #7 | Backend — Arthur | <ul><li>[ ] Sim</li></ul> |
| PB-002 — Prontuário Digital Cumulativo | [002-02] Desenvolver o painel médico da Dra. Helena com formulário de atendimento e registro clínico | 3 | #7 | Frontend — Arthur | <ul><li>[ ] Sim</li></ul> |
| PB-005 — Triagem Imediata via IA (Claude) | [005-06] Implementar `ClaudeClassificador` via API da Anthropic (`MODO_IA=real`) com fallback seguro (TDD) | 3 | #3 | Backend — Otávio | <ul><li>[ ] Sim</li></ul> |
| Integração Contínua | [CI-01] Criar workflow do GitHub Actions que roda o `pytest` a cada PR e push na `dev` e exibir o status no README | 2 | a criar | DevOps — Pablo | <ul><li>[ ] Sim</li></ul> |
 
## Sprint Review
 
### Atividades planejadas
1. Modelagem da entidade Médico com seed de especialistas de demonstração e escolha automática do médico por especialidade e menor carga (Matching por Demanda).
2. Cálculo do score de prioridade por urgência e tempo de espera no `MotorPriorizacao` e fila ordenada por gravidade, com endpoints e tela dinâmica.
3. Registro da evolução clínica pelo painel médico, alimentando o histórico do paciente (Prontuário Digital Cumulativo).
4. Implementação do `ClaudeClassificador` (`MODO_IA=real`) com fallback seguro para o classificador simulado.
5. Integração contínua com GitHub Actions executando o `pytest` a cada PR, com testes desenvolvidos em TDD (teste primeiro).
### Implementado
*(Esta seção deve ser preenchida ao final da Sprint, listando as entregas concluídas e eventuais débitos técnicos transferidos para a próxima iteração).*
 
## Sprint Retrospective
 
### Problemas
*(A preencher na retrospectiva: dificuldades de sincronia entre front e back, desafios com testes automatizados, etc).*
 
### Ações
*(A preencher na retrospectiva: melhorias para a próxima Sprint, redistribuição de tarefas).*
 
### Avaliação
*(Link da planilha ou formulário de avaliação interna da sprint da equipe).*
 