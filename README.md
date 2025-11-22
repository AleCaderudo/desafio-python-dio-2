# Workout API

API completa para gerenciamento de atletas, categorias e centros de
treinamento, construída com **FastAPI**, **SQLAlchemy** e **FastAPI
Pagination**.

## 🚀 Funcionalidades

-   Cadastro de atletas com categoria e centro de treinamento
-   Filtros por nome e CPF
-   Paginação avançada com `fastapi-pagination`
-   Tratamento customizado de erros (ex.: CPF duplicado)
-   Endpoints organizados em módulos
-   Schemas detalhados com Pydantic
-   Documentação automática via Swagger e Redoc

------------------------------------------------------------------------

## 📦 Tecnologias Utilizadas

-   **Python 3.11+**
-   **FastAPI**
-   **SQLAlchemy**
-   **Pydantic**
-   **FastAPI Pagination**
-   **Uvicorn**
-   Banco relacional (Postgres/MySQL/SQLite)

------------------------------------------------------------------------

## 📁 Estrutura do Projeto

    workout_api/
    │
    ├── atleta/
    │   ├── controller.py
    │   ├── models.py
    │   └── schemas.py
    │
    ├── categorias/
    ├── centro_treinamento/
    ├── contrib/
    ├── routers.py
    ├── main.py

------------------------------------------------------------------------

## ▶️ Como Executar o Projeto

### 1️⃣ Instale as dependências:

``` bash
pip install -r requirements.txt
```

### 2️⃣ Execute a aplicação:

``` bash
uvicorn workout_api.main:app --reload
```

### 3️⃣ Acesse a documentação:

-   Swagger UI: http://127.0.0.1:8000/docs\
-   Redoc: http://127.0.0.1:8000/redoc

------------------------------------------------------------------------

## 🔎 Endpoints Principais

### 📌 Atletas

  -----------------------------------------------------------------------
  Método              Rota                Descrição
  ------------------- ------------------- -------------------------------
  POST                `/atletas/`         Criar atleta

  GET                 `/atletas/`         Listar atletas com filtros e
                                          paginação

  GET                 `/atletas/custom`   Resposta customizada (nome,
                                          categoria, centro)

  GET                 `/atletas/{id}`     Consultar por ID

  PATCH               `/atletas/{id}`     Atualizar

  DELETE              `/atletas/{id}`     Excluir
  -----------------------------------------------------------------------

### 🔍 Filtros disponíveis:

-   `?nome=Joao`
-   `?cpf=12345678900`

### 🔄 Paginação:

    /atletas?page=1&size=10

------------------------------------------------------------------------

## ❗ Tratamento de Erros Personalizado

CPF duplicado gera:

    Status: 303 See Other
    Mensagem: “Já existe um atleta cadastrado com o cpf: X”

------------------------------------------------------------------------

## 🧪 Exemplo de Requisição (POST)

``` json
{
  "nome": "Joao Silva",
  "cpf": "12345678900",
  "idade": 25,
  "peso": 80.5,
  "altura": 1.80,
  "sexo": "M",
  "categoria": { "nome": "Avançado" },
  "centro_treinamento": { "nome": "CT Fênix" }
}
```

------------------------------------------------------------------------

## 👨‍💻 Autor

Desenvolvido como parte de estudos e prática com **FastAPI** e
arquitetura limpa em Python.

------------------------------------------------------------------------


## 👨‍💻 Autor
Projeto desenvolvido por **Carlos Alexandre da Motta (mhps.com.br)**  
📧 Contato: [mhps@mhps.com.br]

[MHPS](https://www.mhps.com.br) – Soluções em automação e sistemas inteligentes.