# Tutoriais de Tecnologias — SinalVital

Este tutorial cobre o básico necessário para qualquer integrante da equipe começar a desenvolver no SinalVital, usando a stack definida em [[Arquitetura do Software]]: **Python + FastAPI + SQLAlchemy + Anthropic Claude API**.

Todos os exemplos usam o **projeto mínimo de demonstração** que está na pasta `tutorial-demo/` do repositório. Vídeo-aulas correspondentes: ver a seção [6. Vídeo-aulas](#6-vídeo-aulas-mínimo-1-por-integrante) ao final desta página.

---

## 1. Preparação do Ambiente de Trabalho

### 1.1 Instalar o Python

Verifique se já tem o Python 3.11 ou superior:

```bash
python3 --version
```

Se não tiver, baixe em [python.org/downloads](https://www.python.org/downloads/) (no Windows, marque "Add Python to PATH" durante a instalação).

### 1.2 Clonar o repositório e criar o ambiente virtual

```bash
git clone https://github.com/otaviofranca/SinalVital.git
cd SinalVital/tutorial-demo

python3 -m venv venv
```

> A pasta `tutorial-demo/` contém o **projeto mínimo** usado em todos os exemplos e vídeos deste tutorial (rota de saudação, cadastro de pacientes, painel web e classificação por IA). Ela é independente do backend completo do SinalVital, que está sendo desenvolvido separadamente.

Ativar o ambiente virtual:
- **Windows:** `venv\Scripts\activate`
- **Mac/Linux:** `source venv/bin/activate`

Você deve ver `(venv)` aparecer no início da linha do terminal — isso confirma que está ativo. **Sempre ative antes de trabalhar no projeto.**

### 1.3 Instalar as dependências

```bash
pip install -r requirements.txt
```

Principais bibliotecas instaladas:

| Biblioteca | Para que serve |
|---|---|
| `fastapi` | Framework web (define as rotas da API). Instala junto o `pydantic`, usado na validação dos dados |
| `uvicorn` | Servidor que executa a aplicação FastAPI |
| `sqlalchemy` | ORM (mapeia classes Python para tabelas do banco) |
| `httpx` | Cliente HTTP (usado para chamar a API da Anthropic) |
| `python-dotenv` | Lê variáveis de ambiente do arquivo `.env` |

### 1.4 Configurar variáveis de ambiente

Copie `.env.example` para `.env` (Windows: `copy .env.example .env`; Mac/Linux: `cp .env.example .env`) e preencha:

```
MODO_IA=mock
ANTHROPIC_API_KEY=
DATABASE_URL=sqlite:///./sinalvital.db
```

- `MODO_IA=mock` não exige chave de API — ótimo para começar a desenvolver sem gastar créditos.
- Para obter uma chave de API da Anthropic (só necessário se quiser testar `MODO_IA=real`): crie uma conta em [console.anthropic.com](https://console.anthropic.com), vá em **Settings → API Keys → Create Key**.

### 1.5 Rodar o projeto

```bash
uvicorn app.main:app --reload
```

- `http://127.0.0.1:8000/docs` — o FastAPI gera automaticamente uma documentação interativa (Swagger UI) de todas as rotas, onde dá pra testar a API direto do navegador, sem precisar de Postman ou código adicional.
- `http://127.0.0.1:8000/painel/` — painel web simples que usa a API (cliente HTML/JS).

---

## 2. Exemplo Básico (Hello World funcional)

Em vez de um "Hello World" que só imprime texto, um exemplo mais útil: uma rota que recebe dados validados e devolve uma resposta processada — já mostrando os três pilares do FastAPI (rota, validação, resposta tipada).

```python
from fastapi import FastAPI
from pydantic import BaseModel

app = FastAPI()

class SaudacaoEntrada(BaseModel):
    nome: str

class SaudacaoResposta(BaseModel):
    mensagem: str

@app.post("/saudacao", response_model=SaudacaoResposta)
def saudacao(dados: SaudacaoEntrada):
    return {"mensagem": f"Olá, {dados.nome}! Bem-vindo ao SinalVital."}
```

O que acontece aqui:
1. `SaudacaoEntrada` define o formato esperado do corpo da requisição — se o cliente mandar algo sem o campo `nome`, o FastAPI **recusa automaticamente** com erro 422, sem precisar escrever validação manual.
2. `response_model` garante que a resposta sempre siga o formato declarado.
3. Testando: `POST /saudacao` com `{"nome": "Maria"}` retorna `{"mensagem": "Olá, Maria! Bem-vindo ao SinalVital."}`.

Pode testar direto pelo `/docs`, sem escrever nenhum código de cliente.

---

## 3. Exemplo de Persistência (local e servidor)

### 3.1 Definindo um modelo (tabela)

```python
from sqlalchemy import Column, Integer, String
from app.database import Base

class Paciente(Base):
    __tablename__ = "pacientes"

    id = Column(Integer, primary_key=True, index=True)
    nome = Column(String, nullable=False)
    email = Column(String, unique=True, nullable=False)
```

### 3.2 Salvando e consultando dados

Com o ambiente virtual ativo e dentro da pasta `tutorial-demo`, rode `python` e digite:

```python
from app.database import SessionLocal, Base, engine
from app.models import Paciente

Base.metadata.create_all(bind=engine)  # cria as tabelas, se ainda não existirem
db = SessionLocal()

# Criar e salvar
novo_paciente = Paciente(nome="Ana Beatriz", email="ana@email.com")
db.add(novo_paciente)
db.commit()

# Consultar
pacientes = db.query(Paciente).all()
for p in pacientes:
    print(p.nome, p.email)
```

### 3.3 Local (SQLite) vs. Servidor (PostgreSQL)

O SQLAlchemy não muda — só a `DATABASE_URL` no `.env`:

```bash
# Persistência local (desenvolvimento) — não exige instalar nada, é um arquivo
DATABASE_URL=sqlite:///./sinalvital.db

# Persistência em servidor (produção) — banco PostgreSQL gerenciado
DATABASE_URL=postgresql://usuario:senha@host:5432/sinalvital
```

Todo o resto do código (`models.py`, as rotas) continua idêntico — essa é a vantagem de usar um ORM em vez de SQL específico de cada banco. Mais detalhes da motivação dessa escolha em [[Arquitetura do Software]], seção 3.

---

## 4. Exemplo de Comunicação com Servidor

O SinalVital é uma aplicação web (não mobile), mas o princípio é o mesmo pedido no enunciado: o **cliente** (painel web, em HTML/JS) busca e envia dados para a **API central** via HTTP.

### 4.1 Buscando dados da API (GET)

```javascript
async function carregarPacientes() {
  const resposta = await fetch("http://127.0.0.1:8000/pacientes");
  const pacientes = await resposta.json();
  console.log(pacientes); // lista de pacientes cadastrados
}
```

### 4.2 Enviando dados para a API (POST)

```javascript
async function cadastrarPaciente(nome, email) {
  const resposta = await fetch("http://127.0.0.1:8000/pacientes", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ nome: nome, email: email }),
  });

  if (!resposta.ok) {
    const erro = await resposta.json();
    throw new Error(erro.detail);
  }

  return await resposta.json();
}
```

Pontos importantes:
- `Content-Type: application/json` avisa o servidor que o corpo da requisição é JSON.
- Sempre checar `resposta.ok` antes de assumir sucesso — erros vêm com detalhes em `erro.detail`.
- Essa é exatamente a comunicação usada no painel web do projeto (`/painel/`). Se tentar cadastrar o mesmo e-mail duas vezes, o servidor responde **400** e a mensagem aparece em `erro.detail`.

---

## 5. Exemplo de Tecnologia Específica — API Anthropic Claude

Tecnologia específica do SinalVital: um modelo de linguagem (LLM) para classificar a urgência de sintomas relatados em texto livre.

### 5.1 Chamada mínima à API

```python
import httpx

API_KEY = "sua_chave_aqui"

resposta = httpx.post(
    "https://api.anthropic.com/v1/messages",
    headers={
        "x-api-key": API_KEY,
        "anthropic-version": "2023-06-01",
        "content-type": "application/json",
    },
    json={
        "model": "claude-sonnet-4-6",
        "max_tokens": 300,
        "messages": [
            {"role": "user", "content": "Classifique a urgência (baixa/média/alta/emergência) destes sintomas: dor no peito e falta de ar."}
        ],
    },
)

print(resposta.json())
```

### 5.2 Pedindo resposta estruturada (JSON)

Para o sistema conseguir usar a resposta automaticamente, o prompt deve pedir explicitamente um formato de saída:

```python
prompt = """Responda APENAS com um JSON válido, sem texto antes ou depois, no formato:
{"urgencia": "baixa|media|alta|emergencia", "especialidade_sugerida": "..."}

Sintomas: dor no peito e falta de ar há 2 horas.
"""
```

O restante do código (extrair o JSON da resposta, tratar erros de formatação) está implementado em `app/ia_service.py` (pasta `tutorial-demo`), e a rota `POST /classificar` o expõe para teste. A arquitetura completa do módulo de triagem está em [[Arquitetura — Detalhamento dos Módulos]].

> **Dica de custo:** para testar sem gastar créditos de API, use `MODO_IA=mock` (ver seção 1.4) — o sistema simula essa classificação com regras locais, sem chamar a Anthropic.

---

## 6. Vídeo-aulas (mínimo 1 por integrante)

Cada integrante grava um vídeo curto (5-8 min), com **tela gravada + narração**, seguindo o roteiro específico abaixo. A ideia é: você mostra o passo, fala o que está fazendo e por quê, mostra o resultado na tela.

### 🎥 Otávio — Preparação do Ambiente + Exemplo Básico

**Pré-requisito:** a pasta `tutorial-demo/` já está no repositório, mas o `venv` ainda não foi criado — grave o processo do zero.

1. Mostrar o terminal vazio, rodar `python3 --version` (confirmar que tem Python instalado)
2. `git clone` do repositório e `cd SinalVital/tutorial-demo`
3. Criar o ambiente virtual: `python3 -m venv venv` e ativar
4. Rodar `pip install -r requirements.txt`, mostrando as bibliotecas sendo instaladas
5. Abrir o `.env.example`, explicar cada variável, copiar para `.env`
6. Rodar `uvicorn app.main:app --reload`
7. Abrir `http://127.0.0.1:8000/docs` no navegador
8. Testar a rota `/saudacao` direto pela interface do Swagger, mostrando o corpo da requisição e a resposta
9. **Fechar falando:** por que usar `venv` (isolamento de dependências) e por que `/docs` é gerado automaticamente (vantagem do FastAPI)

### 🎥 Pablo — Persistência (local e servidor)

**Pré-requisito:** ambiente já configurado (pode partir de onde o vídeo do Otávio parou).

1. Abrir o arquivo de modelos (`app/models.py`), mostrar a classe `Paciente` e explicar cada `Column`
2. Abrir um terminal Python e, ao vivo, criar e salvar um paciente novo (`db.add()` + `db.commit()`), usando o código da seção 3.2
3. Consultar os pacientes salvos (`db.query(Paciente).all()`) e mostrar o resultado
4. Abrir o arquivo `.env`, mostrar a linha `DATABASE_URL=sqlite:///./sinalvital.db`
5. Explicar (sem precisar executar de verdade) como ficaria a troca pra PostgreSQL, mudando só essa linha
6. **Fechar falando:** por que o SQLAlchemy permite trocar de banco sem mudar o resto do código (o papel do ORM)

### 🎥 Lucas — Comunicação Cliente-Servidor

**Pré-requisito:** servidor rodando (`uvicorn`) e o painel web (`/painel/`) aberto no navegador.

1. Abrir o painel web no navegador
2. Abrir o **DevTools** (F12) → aba **Network**
3. Cadastrar um paciente pelo painel (`/painel/`), e mostrar ao vivo a requisição `POST /pacientes` aparecendo na aba Network
4. Clicar na requisição e mostrar: **Headers** (o `Content-Type`), **Payload** (o JSON enviado) e **Response** (o JSON recebido de volta)
5. Repetir o processo com uma requisição `GET` (clicar em "Atualizar lista" e mostrar `GET /pacientes`)
6. Provocar um erro de propósito (cadastrar o mesmo e-mail duas vezes) e mostrar o erro 400 aparecendo na aba Network
7. **Fechar falando:** por que checar `resposta.ok` no JavaScript antes de assumir sucesso

### 🎥 Arthur — API Anthropic Claude

**Pré-requisito:** decidir entre usar o crédito de teste gratuito da conta Anthropic ou fazer a versão sem custo (explicando o código sem executar a chamada real).

1. Abrir `console.anthropic.com`, mostrar (sem revelar a chave completa na tela) onde se cria uma API Key
2. Abrir o arquivo `app/ia_service.py`, mostrar a função `_classificar_real()` e explicar o prompt que pede resposta em JSON
3. Classificar um sintoma pelo painel (ou por `POST /classificar` no `/docs`) com `MODO_IA=real` (ou, se optar por não gastar nada, narrar o código explicando o que aconteceria)
4. Mostrar a resposta da API chegando e sendo convertida em `urgencia` / `especialidade_sugerida`
5. Trocar de volta para `MODO_IA=mock`, reiniciar o servidor e classificar o mesmo sintoma, comparando as duas respostas
6. **Fechar falando:** por que o sistema tem os dois modos, e o cuidado de nunca expor a `API_KEY` no código do cliente (frontend)

### Entrega dos vídeos

Depois de gravados, subam os vídeos (YouTube não-listado, Google Drive com link público, ou direto no GitHub via Release/Issue) e colem os 4 links nesta seção antes de enviar a tarefa:

| Integrante | Link do vídeo |
|---|---|
| Otávio | [Assistir](https://drive.google.com/file/d/1_ljabx5I9GNM5xSaZ2mBClaAbx7fNDKO/view?usp=sharing)|
| Pablo | [Assistir](https://drive.google.com/file/d/1MlqUu9AsDLBcCJQE_NVO6p90ssOal49X/view?usp=sharing) |
| Lucas | [Assistir](https://drive.google.com/file/d/17N9_K_WEzf4OfFVoO3iO0ricxYfAYB5L/view?usp=sharing) |
| Arthur | [Assistir](https://drive.google.com/drive/folders/14LZT4r5rN_m9-l9ULjQ__owf6y5n0NQV?usp=sharing)  |

---

Veja também: [[Arquitetura do Software]] · [[Arquitetura — Detalhamento dos Módulos]] · [[Product Backlog]]
