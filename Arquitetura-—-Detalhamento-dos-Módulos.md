# Arquitetura — Detalhamento dos Módulos

Esta página detalha os três módulos de domínio do SinalVital (Triagem, Fila/Matching e Monitoramento), suas classes principais e os padrões de projeto aplicados.

Página relacionada: [[Arquitetura do Software]]

---

## Módulo 1 — Triagem

**Responsabilidade:** classificar a urgência e a especialidade sugerida a partir do texto livre relatado pelo paciente.

Esse é o módulo onde aplicamos **dois padrões de projeto**, descritos logo abaixo do diagrama.

### Diagrama de classes

```mermaid
classDiagram
    class Classificador {
        <<interface>>
        +classificar(texto) ResultadoClassificacao
    }
    class MockClassificador {
        +classificar(texto) ResultadoClassificacao
    }
    class ClaudeClassificador {
        -apiKey
        -modelo
        +classificar(texto) ResultadoClassificacao
    }
    class ClassificadorFactory {
        +obterClassificador() Classificador
    }
    class TriagemService {
        -classificador : Classificador
        +criarTriagem(pacienteId, texto)
    }
    class ResultadoClassificacao {
        +urgencia
        +especialidadeSugerida
        +justificativa
    }

    Classificador <|.. MockClassificador
    Classificador <|.. ClaudeClassificador
    ClassificadorFactory ..> Classificador : cria
    TriagemService --> Classificador : usa
    TriagemService ..> ClassificadorFactory : obtém instância
    Classificador ..> ResultadoClassificacao : retorna
```

### Diagrama de sequência — `POST /triagens`

```mermaid
sequenceDiagram
    participant C as Cliente
    participant R as Router /triagens
    participant F as ClassificadorFactory
    participant S as Classificador (Strategy)
    participant P as Motor de Priorização
    participant DB as Banco de Dados

    C->>R: POST /triagens {texto_sintomas}
    R->>F: obterClassificador()
    F-->>R: instância concreta (Mock ou Claude)
    R->>S: classificar(texto)
    S-->>R: {urgencia, especialidade}
    R->>P: calcularScore(urgencia, criadoEm)
    P-->>R: score
    R->>DB: salvar Triagem + ItemFila
    DB-->>R: ok
    R-->>C: 200 {triagem}
```

### Padrões de projeto identificados neste módulo

**1. Strategy** — a interface `Classificador` define um contrato único (`classificar`), implementado de duas formas intercambiáveis: `MockClassificador` (classificação por palavras-chave, sem custo, usada em desenvolvimento) e `ClaudeClassificador` (classificação via LLM, usada em produção). O `TriagemService` depende apenas da abstração `Classificador` — a estratégia concreta usada é decidida em tempo de execução, sem alterar o código que a consome.

**2. Factory Method** — a `ClassificadorFactory` centraliza a decisão de **qual** implementação de `Classificador` instanciar, com base na variável de configuração `MODO_IA`. Isso evita espalhar `if MODO_IA == "real"` por várias partes do código: qualquer novo tipo de classificador (por exemplo, um `OpenAIClassificador` no futuro) exigiria apenas uma nova classe e um ajuste na fábrica — o `TriagemService` não precisa ser tocado.

---

## Módulo 2 — Fila e Matching

**Responsabilidade:** decidir a ordem de atendimento (priorização) e qual médico atende cada paciente (matching), com base em urgência, tempo de espera e carga de trabalho.

### Diagrama de classes

```mermaid
classDiagram
    class ItemFila {
        +id
        +pacienteId
        +medicoId
        +especialidade
        +urgencia
        +score
        +status
    }
    class Medico {
        +id
        +nome
        +especialidade
        +capacidadeSimultanea
        +ativo
    }
    class MotorPriorizacao {
        +calcularScore(urgencia, criadoEm) float
        +escolherMedico(especialidade, medicos, cargaAtual) Medico
    }

    MotorPriorizacao ..> ItemFila : calcula score de
    MotorPriorizacao ..> Medico : seleciona
```

### Regra de negócio central

- `calcularScore` combina o peso da urgência (emergência > alta > média > baixa) com o tempo de espera acumulado, garantindo que nenhum paciente fique esquecido indefinidamente na fila.
- `escolherMedico` filtra médicos ativos da especialidade necessária e escolhe o de menor carga atual, distribuindo o atendimento de forma equilibrada.

Esse módulo é coberto por testes unitários automatizados (`tests/test_priorizacao.py`), validando cenários como "emergência tem score maior que baixa urgência" e "não escolhe médico lotado".

---

## Módulo 3 — Monitoramento

**Responsabilidade:** detectar quando um sinal vital registrado por um paciente crônico foge do padrão individual dele, gerando um alerta e reabrindo o ciclo de atendimento automaticamente.

### Diagrama de classes

```mermaid
classDiagram
    class LeituraSinalVital {
        +id
        +pacienteId
        +tipo
        +valor
        +criadoEm
    }
    class Alerta {
        +id
        +pacienteId
        +leituraId
        +nivel
        +descricao
        +resolvido
    }
    class MotorMonitoramento {
        +detectarAnomalia(tipo, valor, historico) ResultadoAnomalia
    }

    MotorMonitoramento ..> LeituraSinalVital : analisa
    MotorMonitoramento ..> Alerta : pode gerar
```

### Diagrama de atividades — reabertura automática do ciclo

```mermaid
flowchart TD
    A[Paciente registra leitura] --> B{Anomalia detectada?}
    B -- Não --> C[Leitura arquivada normalmente]
    B -- Sim --> D[Gerar Alerta]
    D --> E[Criar nova Triagem automática]
    E --> F[Inserir na Fila com prioridade]
```

A detecção usa o histórico individual do próprio paciente (z-score sobre leituras anteriores), evitando comparações com limiares genéricos de população — dois pacientes com a "mesma" pressão arterial podem ter padrões individuais bem diferentes.

---

Veja também: [[Arquitetura do Software]] · [[Product Backlog]] · [[Objetivos do Produto]]
