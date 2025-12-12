# Pizzaria Delivery API -- Backend com FastAPI

![Diagrama de Fluxo](./diagramaDeliveryAPI.png)

Este é um projeto pessoal desenvolvido com **FastAPI**, **SQLAlchemy** e **JWT Authentication**, representando o backend de um sistema de **delivery de pizzaria**. A aplicação permite criação de usuários, autenticação, criação e manipulação de pedidos, inclusão e remoção de itens, além de controle de acesso por tipo de usuário (admin ou cliente).

## 🚀 Tecnologias Utilizadas
- **FastAPI**
- **SQLAlchemy**
- **SQLite**
- **Passlib (bcrypt)**
- **Python-Jose**
- **Pydantic**
- **Uvicorn**

## 📁 Estrutura do Projeto
```
.
├── auth_routes.py
├── order_routes.py
├── dependencies.py
├── main.py
├── models.py
├── schemas.py
├── requirements.txt
└── .env
```

## 🔐 Autenticação e Autorização
A API utiliza **JWT** para autenticação.
- Criação de conta (`/auth/criar_conta`)
- Login com tokens
- Refresh de token (`/auth/refresh`)
- Proteção de rotas com `Depends(verificar_token)`
- Permissões por tipo de usuário (admin/cliente)

## 🧩 Funcionalidades da API

### 👤 Usuários (Auth)
| Método | Endpoint | Descrição |
|--------|-------------------------|---------------------------|
| GET    | `/auth/`                | Rota padrão |
| POST   | `/auth/criar_conta`     | Cria novo usuário |
| POST   | `/auth/login`           | Login via JSON |
| POST   | `/auth/login-form`      | Login via formulário OAuth2 |
| GET    | `/auth/refresh`         | Gera novo access token |

---
### 🍕 Pedidos
> Rotas protegidas, exigem autenticação.

| Método | Endpoint | Descrição |
|--------|---------------------------------------------|-------------------------------|
| GET    | `/pedidos/`                                 | Rota padrão |
| POST   | `/pedidos/pedido`                           | Cria pedido |
| POST   | `/pedidos/pedido/cancelar/{id}`             | Cancela pedido |
| POST   | `/pedidos/pedido/finalizar/{id}`            | Finaliza pedido |
| GET    | `/pedidos/listar`                           | Lista todos pedidos (admin) |
| GET    | `/pedidos/listar/pedidos-usuario`           | Lista pedidos do usuário |
| POST   | `/pedidos/pedido/adicionar-item/{id}`       | Adiciona item |
| POST   | `/pedidos/pedido/remover-item/{id}`         | Remove item |
| GET    | `/pedidos/pedido/{id}`                      | Visualiza pedido |

## 🗃️ Modelos do Banco
### Usuario
- id, nome, email, senha, ativo, admin

### Pedido
- id, status, usuario, preco, itens

### ItemPedido
- quantidade, sabor, tamanho, preço unitário

## 📦 Instalação
### 1️⃣ Clonar repositório
```bash
git clone <seu-repositorio>
cd <pasta>
```

### 2️⃣ Ambiente virtual
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
venv\Scripts\activate     # Windows
```

### 3️⃣ Instalar dependências
```bash
pip install -r requirements.txt
```

## 🔧 Configuração
Arquivo `.env`:
```
SECRET_KEY=xxxxxx
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

## ▶️ Executar
```bash
uvicorn main:app --reload
```
Documentação:
- Swagger → `/docs`
- ReDoc → `/redoc`

## 📝 Observações
- Banco SQLite
- Fácil migração para outros bancos
- Código simples e extensível

