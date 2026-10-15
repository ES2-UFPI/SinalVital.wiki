# Iteração 1

## Informações do Sprint

| Tópicos | Informações |
|---|---|
| Data de Início | 15/10/2026 |
| Data de Término | 29/10/2026 |
| Total de Pontos | 29 pontos |
| Duração | 15 dias |

## História do Sprint

| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| Setup e Infraestrutura | [SETUP-01] Estruturar projeto base da API (FastAPI + SQLAlchemy + pytest) | 2 | #1 | Backend | [ ] Sim |
| PB-010 — Interface Simplificada | [PB010-01] Criar folha de estilos base (CSS) para acessibilidade e alto contraste | 1 | #2 | Frontend | [ ] Sim |
| PB-010 — Interface Simplificada | [PB010-02] Desenvolver layout simplificado do painel do paciente | 2 | #3 | Frontend | [ ] Sim |
| PB-010 — Interface Simplificada | [PB010-03] Implementar componentes de feedback visual e alertas de carregamento | 2 | #4 | Frontend | [ ] Sim |
| PB-001 — Histórico Clínico Unificado | [PB001-01] Modelar entidade Paciente no SQLAlchemy com schemas Pydantic | 2 | #5 | Backend | [ ] Sim |
| PB-001 — Histórico Clínico Unificado | [PB001-02] Criar endpoint POST /pacientes e script de seed com pacientes demo | 1 | #6 | Backend | [ ] Sim |
| PB-001 — Histórico Clínico Unificado | [PB001-03] Implementar endpoint GET /pacientes/{id}/historico com testes pytest | 3 | #7 | Backend | [ ] Sim |
| PB-001 — Histórico Clínico Unificado | [PB001-04] Desenvolver tela de linha do tempo do histórico no painel do paciente | 3 | #8 | Frontend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | [PB005-01] Modelar tabela de Triagem e schemas Pydantic de entrada/saída | 2 | #9 | Backend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | [PB005-02] Implementar padrão Strategy + Factory (Classificador, MockClassificador, Factory) | 3 | #10 | Backend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | [PB005-03] Expandir regras do MockClassificador por palavras-chave com testes pytest | 2 | #11 | Backend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | [PB005-04] Criar endpoint POST /triagens integrado à persistência e testes automatizados | 3 | #12 | Backend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | [PB005-05] Desenvolver formulário de relato de sintomas e card com urgência e aviso SAMU 192 | 3 | #13 | Frontend | [ ] Sim |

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
| Data de Início | 30/10/2026 |
| Data de Término | 13/11/2026 |
| Total de Pontos | A estimar |
| Duração | 15 dias |

## História do Sprint

| Casos de Uso | Tarefa | Pontos | Issues | Responsável | Finalizada |
|---|---|:---:|:---:|---|:---:|
| PB-006 — Fila por Gravidade | Implementar Motor de Priorização calculando score por gravidade e tempo | - | - | Backend | [ ] Sim |
| PB-006 — Fila por Gravidade | Tela de visualização da fila reordenada dinamicamente | - | - | Frontend | [ ] Sim |
| PB-008 — Matching por Demanda | Algoritmo de escolha de médico ativo por especialidade e menor carga | - | - | Backend | [ ] Sim |
| PB-002 — Prontuário Digital Cumulativo | Modelar entidade de evolução clínica e endpoints de gravação do prontuário | - | - | Backend | [ ] Sim |
| PB-002 — Prontuário Digital Cumulativo | Painel médico da Dra. Helena com formulário de consulta e registro clínico | - | - | Frontend | [ ] Sim |
| PB-005 — Triagem Imediata via IA | Implementar ClaudeClassificador (IA real) via API da Anthropic quando `MODO_IA=real` | 3 | - | Backend | [ ] Sim |