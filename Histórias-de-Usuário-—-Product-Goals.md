# Histórias de Usuário — Product Goals

Histórias derivadas do cruzamento entre [[Objetivos do Produto]] e [[Personas]] (Juscélio, Raimundo Nonato, Dra. Helena e Ana Beatriz), contendo a descrição funcional e os critérios de aceitação verificáveis para implementação.

---

### Juscélio × Acompanhamento Médico
**Prioridade:** Acompanhamento Médico (Maior Prioridade ←)

**Funcionalidade — Lembretes de Retorno Periódico (PB-011):** Agendamento e emissão de alertas automáticos de retorno conforme a periodicidade clínica definida para a condição crônica do paciente (ex: 30, 90 ou 180 dias após a última consulta).

**História:** Como paciente com condição crônica que exige acompanhamento mensal, quero **receber no meu painel um alerta automático indicando a data prevista do meu próximo retorno com base na minha última consulta**, para **agendar a consulta dentro do prazo e não interromper meu tratamento por esquecimento**.

**Critérios de Aceitação:**
- O sistema deve registrar a periodicidade de retorno recomendada (em dias) no atendimento do paciente crônico.
- O painel do paciente deve exibir um aviso destacado quando faltarem 7 dias ou menos para a data de retorno, ou quando o retorno estiver em atraso.

---

### Juscélio × Amenizar Esperas
**Prioridade:** Amenizar Esperas (Média Prioridade ↔)

**Funcionalidade — Fila por Gravidade para Crônicos (PB-012):** Cálculo de prioridade na fila que incorpora o agravamento de condição crônica pré-existente do paciente no score de atendimento.

**História:** Como paciente com condição crônica cadastrada, quero **que o cálculo da minha posição na fila considere minha condição crônica pré-existente junto aos sintomas relatados**, para **ter prioridade adequada quando houver sinais de descompensação do meu quadro**.

**Critérios de Aceitação:**
- O motor de priorização deve verificar se o paciente possui `condicao_cronica` cadastrada ao calcular o score da fila.
- Pacientes crônicos com sintomas correlatos à sua condição devem receber bonificação de prioridade no score de atendimento.

---

### Juscélio × Facilitar Consultas
**Prioridade:** Facilitar Consultas (Menor Prioridade →)

**Funcionalidade — Triagem Automatizada por Relato em Texto Livre (PB-013):** Formulário de relato de sintomas integrado ao classificador automatizado que identifica urgência e especialidade médica sem formulários extensos.

**História:** Como paciente familiarizado com tecnologia, quero **descrever meus sintomas em um campo de texto livre e receber instantaneamente a urgência estimada e a especialidade médica indicada**, para **ser encaminhado diretamente à fila correta sem preencher múltiplos formulários manuais**.

**Critérios de Aceitação:**
- O paciente deve poder submeter um texto livre descrevendo seus sintomas (`POST /triagens`).
- O sistema deve exibir imediatamente na tela o card de resultado contendo: nível de urgência colorido, especialidade sugerida e justificativa dos termos identificados.

---

### Raimundo Nonato × Acompanhamento Médico
**Prioridade:** Acompanhamento Médico (Maior Prioridade ←)

**Funcionalidade — Histórico Clínico Unificado em Linha do Tempo (PB-001):** Centralização cronológica de todas as triagens, registros de consultas e alertas anteriores do paciente em uma visualização única.

**História:** Como paciente cardiopata em acompanhamento periódico, quero **visualizar uma linha do tempo cronológica contendo todas as minhas triagens e consultas passadas com data, especialidade, urgência e observações**, para **que eu e os médicos consultemos minha evolução clínica sem depender da minha memória**.

**Critérios de Aceitação:**
- A API deve disponibilizar o endpoint `GET /pacientes/{id}/historico` retornando os eventos do paciente do mais recente para o mais antigo.
- A tela de histórico deve listar cada evento exibindo data/hora, tipo do evento (triagem/consulta), especialidade, nível de urgência e descrição.

---

### Raimundo Nonato × Amenizar Esperas
**Prioridade:** Amenizar Esperas (Média Prioridade ↔)

**Funcionalidade — Fila Dinâmica por Score de Gravidade e Tempo (PB-006):** Ordenação automática da fila de espera através de algoritmo que combina o peso da urgência clínica (`emergencia`, `alta`, `media`, `baixa`) com o tempo de espera acumulado.

**História:** Como paciente cardiopata apresentando sintomas agudos, quero **ser posicionado automaticamente no topo da fila de atendimento quando minha triagem indicar urgência alta ou emergência**, para **ser atendido rapidamente antes de casos leves e reduzir o risco de complicações graves**.

**Critérios de Aceitação:**
- O `MotorPriorizacao` deve calcular um `score` numérico combinando o peso da urgência com os minutos de espera (`calcularScore(urgencia, criadoEm)`).
- Um paciente classificado como `emergencia` ou `alta` deve ficar posicionado à frente de pacientes de urgência `baixa`, mesmo tendo chegado depois.
- Em caso de classificação `emergencia`, a interface deve exibir alerta imediato orientando acionamento do SAMU (192).

---

### Raimundo Nonato × Facilitar Consultas
**Prioridade:** Facilitar Consultas (Menor Prioridade →)

**Funcionalidade — Painel Acessível com Atalhos de Sintomas e Ajuste de Leitura (PB-010 / PB-004):** Interface adaptada para idosos com controles de ampliação de fonte (`A+`/`A-`), modo de alto contraste e botões de toque rápido para seleção de sintomas frequentes sem necessidade de digitação.

**História:** Como paciente idoso com pouca afinidade tecnológica, quero **contar com botões de ajuste de tamanho de letra/contraste e atalhos clicáveis com os sintomas mais comuns (ex: "Dor no peito", "Falta de ar", "Tontura")**, para **solicitar minha triagem e consultar meu histórico com poucos toques, sem precisar digitar textos longos**.

**Critérios de Aceitação:**
- A interface deve possuir controles visíveis no cabeçalho para aumentar a fonte (`A+`) e ativar o modo de Alto Contraste (padrão WCAG).
- O formulário de triagem deve oferecer botões rápidos (*chips*) de sintomas frequentes que, ao serem clicados, preenchem o relato automaticamente para o paciente.
- Todas as ações (enviar triagem, carregar histórico) devem exibir banners de confirmação ou carregamento em fonte ampliada e linguagem clara.

---

### Dra. Helena × Acompanhamento Médico
**Prioridade:** Acompanhamento Médico (Maior Prioridade ←)

**Funcionalidade — Monitoramento de Sinais Vitais e Detecção de Anomalias (PB-003):** Registro seriado de sinais vitais (ex: pressão arterial, frequência cardíaca, glicemia) com comparação estatística contra o histórico individual do paciente e geração automática de alerta.

**História:** Como médica cardiologista, quero **visualizar a série histórica de leituras de sinais vitais do paciente com destaque automático para valores que fujam do padrão habitual dele**, para **identificar pioras silenciosas e intervir precocemente**.

**Critérios de Aceitação:**
- O sistema deve permitir registrar leituras de sinais vitais (`tipo`, `valor`, `paciente_id`).
- O `MotorMonitoramento` deve comparar a nova leitura com o histórico do paciente e, se detectar anomalia, gerar um `Alerta` e inserir o paciente na fila prioritária.

---

### Dra. Helena × Amenizar Esperas
**Prioridade:** Amenizar Esperas (Média Prioridade ↔)

**Funcionalidade — Matching Inteligente de Médico por Especialidade e Carga (PB-008):** Algoritmo de alocação que vincula o paciente triado ao médico ativo da especialidade correspondente que possua o menor número de atendimentos simultâneos.

**História:** Como médica especialista, quero **que o sistema atribua a mim apenas pacientes triados para a minha especialidade e respeitando meu limite de capacidade simultânea**, para **manter a fila equilibrada entre a equipe e não receber casos fora da minha área**.

**Critérios de Aceitação:**
- A função `escolherMedico(especialidade, medicos, cargaAtual)` deve filtrar apenas médicos ativos da especialidade exigida pela triagem.
- Entre os médicos elegíveis que ainda não atingiram a `capacidadeSimultanea`, o sistema deve selecionar o de menor carga atual.

---

### Dra. Helena × Facilitar Consultas
**Prioridade:** Facilitar Consultas (Menor Prioridade →)

**Funcionalidade — Painel de Atendimento Médico com Resumo Pré-Consulta (PB-009 / PB-002):** Tela da médica que lista sua fila de pacientes atribuídos e, ao selecionar um paciente, exibe lado a lado o resumo da triagem atual, o histórico anterior e o formulário de registro do prontuário cumulativo.

**História:** Como médica em plantão de telemedicina, quero **abrir o atendimento do próximo paciente da minha fila visualizando na mesma tela a justificativa da triagem, o histórico clínico anterior e o campo de anotação do prontuário**, para **iniciar a conduta clínica imediatamente sem alternar entre várias telas**.

**Critérios de Aceitação:**
- Ao selecionar um paciente da fila, o painel médico deve carregar os dados da triagem atual (`urgencia`, `texto_sintomas`, `justificativa`) e os registros anteriores do prontuário.
- A médica deve poder salvar uma nova evolução clínica (`POST /pacientes/{id}/prontuario`) que é adicionada cumulativamente ao histórico do paciente.

---

### Ana Beatriz × Acompanhamento Médico
**Prioridade:** Acompanhamento Médico (Maior Prioridade ←)

**Funcionalidade — Prontuário Digital Cumulativo (PB-002):** Persistência estruturada e não destrutiva de cada atendimento médico (diagnóstico, conduta/prescrição e observações) vinculada ao histórico do paciente.

**História:** Como paciente que realiza consultas pontuais, quero **que o registro médico de cada consulta (diagnóstico, orientações e prescrição) fique salvo de forma cumulativa no meu prontuário digital**, para **consultar as orientações recebidas e manter uma base clínica estruturada para atendimentos futuros**.

**Critérios de Aceitação:**
- Cada novo registro de prontuário deve ser persistido com data/hora, médico responsável, diagnóstico e conduta sem sobrescrever atendimentos anteriores.

---

### Ana Beatriz × Amenizar Esperas
**Prioridade:** Amenizar Esperas (Média Prioridade ↔)

**Funcionalidade — Transparência de Posição e Justificativa na Fila (PB-007):** Exibição para o paciente da sua posição atual na fila, da especialidade para a qual foi encaminhado e da justificativa gerada pela triagem.

**História:** Como paciente aguardando atendimento, quero **visualizar na tela minha posição atual na fila, a especialidade designada e a justificativa da minha classificação de urgência**, para **compreender o critério de prioridade adotado pelo sistema enquanto aguardo**.

**Critérios de Aceitação:**
- Após a triagem, o painel do paciente deve mostrar o nível de urgência atribuído, a especialidade médica sugerida, a explicação textual da classificação e sua posição na fila daquela especialidade.

---

### Ana Beatriz × Facilitar Consultas
**Prioridade:** Facilitar Consultas (Menor Prioridade →)

**Funcionalidade — Classificação Imediata de Urgência por IA (PB-005):** Motor de classificação (com suporte a estratégia baseada em regras e LLM Claude) que analisa o relato de sintomas e retorna urgência, especialidade e justificativa clínica.

**História:** Como paciente com um sintoma agudo pontual, quero **submeter o relato do que estou sentindo e receber na mesma hora o nível de gravidade e a recomendação de atendimento**, para **saber rapidamente se meu caso requer atendimento de urgência ou consulta clínica padrão**.

**Critérios de Aceitação:**
- O classificador deve categorizar o relato em um dos níveis (`emergencia`, `alta`, `media`, `baixa`), indicar a `especialidade` e fornecer uma `justificativa` baseada nos sintomas informados.

Veja também: [[Objetivos do Produto]] · [[Brainstorming de Funcionalidades]] · [[Personas]]
