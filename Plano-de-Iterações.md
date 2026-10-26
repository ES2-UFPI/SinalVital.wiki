# Iteração 1

## Informações do Sprint

| Tópicos | Informações |
|---|---|
| Data de Início | 15/10/2026 |
| Data de Término | 27/10/2026 |
| Total de Pontos | 29 pontos |
| Duração | 12 dias |

## História do Sprint

| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-010 — Interface Simplificada | [PB010-01] Criar folha de estilos base (CSS) | 1 | #22 | Frontend | <ul><li>- [x] Sim </li></ul> |
| PB-010 — Interface Simplificada | [PB010-02] Desenvolver layout simplificado | 2 | #21 | Frontend | <ul><li>- [x] Sim </li></ul> |
| PB-010 — Interface Simplificada | [PB010-03] Implementar componentes de feedback | 2 | #20 | Frontend | <ul><li>- [x] Sim </li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-01] Modelar entidade Paciente | 2 | #19 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-02] Criar endpoint POST /pacientes e seed | 1 | #18 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-03] Implementar endpoint GET /pacientes/{id}/historico | 3 | #17 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-001 — Histórico Clínico Unificado | [PB001-04] Desenvolver tela de linha do tempo | 3 | #16 | Frontend | <ul><li>- [x] Sim </li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-01] Modelar tabela de Triagem e schemas | 2 | #15 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-02] Implementar padrão Strategy + Factory | 3 | #14 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-03] Expandir regras do MockClassificador | 2 | #13 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-04] Criar endpoint POST /triagens | 3 | #12 | Backend | <ul><li>- [x] Sim </li></ul> |
| PB-005 — Triagem Imediata via IA | [PB005-05] Desenvolver formulário de sintomas | 3 | #11 | Frontend | <ul><li>- [x] Sim </li></ul> |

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
*(Esta seção deve ser preenchida ao final da Sprint, listando as entregas concluídas e eventuais débitos técnicos transferidos para a próxima iteração).*

## Sprint Retrospective

### Problemas
*(A preencher na retrospectiva: dificuldades de sincronia entre front e back, desafios com testes automatizados, etc).*

### Ações
*(A preencher na retrospectiva: melhorias para a Sprint 2, redistribuição de tarefas).*

### Avaliação
*(Link da planilha ou formulário de avaliação interna da sprint da equipe).*

---

# Iteração 2 (Planejamento Preliminar)

## Informações do Sprint

| Tópicos | Informações |
|---|---|
| Data de Início | --/10/2026 |
| Data de Término | --/11/2026 |
| Total de Pontos | A estimar |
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