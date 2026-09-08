# Brainstorming de Funcionalidades

Lista bruta de funcionalidades levantadas no workshop, sem filtro ou priorização.

- Cadastro e perfil de saúde do paciente (histórico, alergias, medicações)
- Histórico de triagens anteriores
- Upload de exames e documentos
- Chamada de vídeo com chat de texto paralelo
- Sala de espera virtual com posição estimada na fila
- Prontuário digital gerado automaticamente após a consulta
- Prescrição digital
- Avaliação do atendimento pelo paciente
- Lembretes automáticos de retorno
- Registro guiado de sinais vitais (pressão, glicose, peso)
- Metas e lembretes de medição definidos pelo médico
- Painel de fila priorizada (médico)
- Painel de alertas de monitoramento (médico)
- Agenda e disponibilidade do médico
- Histórico completo do paciente antes da chamada
- Anotações privadas do médico
- Dashboard de carga de trabalho do médico
- Gestão de especialidades e médicos cadastrados (admin)
- Notificações (push / e-mail / SMS)
- Autenticação por perfil (paciente, médico, admin)
- Log de auditoria de acesso a prontuários
- Encaminhamento entre médicos sem nova triagem
- Chat assíncrono pós-consulta
- Relatório de saúde exportável em PDF

---

## Funcionalidades detalhadas (derivadas do cruzamento Objetivos × Personas)

Essas surgiram da atividade de cruzamento (veja [[Objetivos do Produto]]) e já têm redação mais próxima de especificação:

| Funcionalidade | Descrição |
|---|---|
| **Histórico Clínico Unificado** | Centralização dos dados de consultas periódicas (a cada 3 ou 6 meses), garantindo que os especialistas acessem toda a evolução clínica de forma sequencial, sem depender da memória do paciente. |
| **Dashboard de Prontuário Evolutivo** | Painel que exibe a série temporal dos dados registrados nas consultas passadas, permitindo à médica comparar resultados e identificar desvios do padrão individual do paciente. |
| **Prontuário Digital Cumulativo** | Armazenamento organizado dos relatos de triagem e consultas pontuais, estruturando uma base de dados para uso futuro. |
| **Fila por Gravidade** | Alocação automática no topo da fila através do algoritmo de urgência, reduzindo o tempo de espera. |
| **Matching por Demanda** | Direcionamento inteligente de pacientes baseado na carga de trabalho disponível, urgência e área de especialidade médica. |
| **Transparência de Triagem** | Demonstração clara da posição na fila de gravidade e do motivo do encaminhamento, aliviando o receio de perder tempo. |
| **Acessibilidade e Usabilidade** | Consultas totalmente online, sem necessidade de deslocamento, com interface simplificada para quem tem pouca afinidade tecnológica. |
| **Facilitador de Contato** | Consultas a poucos cliques de distância, já que os pacientes chegam encaminhados para a especialidade e diretamente para o médico certo. |
| **Triagem Imediata via IA** | Plataforma de fácil utilização com modelo de linguagem que interpreta os sintomas relatados em texto livre para classificar a urgência do quadro rapidamente. |
| **Lembretes de Retorno Periódico** | Notificação automática da próxima consulta de acompanhamento, conforme a periodicidade definida para a condição do paciente, mantendo a continuidade mesmo quando há troca de profissional. |

As histórias de usuário completas (formato *Como/Quero/Para*, com critérios de aceitação) para cada uma dessas estão em [[Histórias de Usuário — Product Goals]].

---

Veja também: [[Objetivos do Produto]] · [[Personas]]
