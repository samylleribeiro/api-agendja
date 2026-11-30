# AgendJá Backend

Backend desenvolvido em equipe para o projeto acadêmico AgendJá, como parte da construção do Projeto Integrador (PI2) - Tecnologia em Sistemas para Internet.

## Tecnologias Utilizadas
- Node.js (Ambiente de execução)
- Express (Framework para criação de rotas e servidor)
- SQLite (Banco de dados relacional leve)
- better-sqlite3 (Biblioteca para conexão e manipulação do banco de dados)
- bcrypt (Biblioteca para hash e verificação de senhas)
- crypto (Módulo nativo do Node.js utilizado para gerar o hash do CPF)

## Funcionalidades
A API permite o gerenciamento de:

- Clientes
- Profissionais
- Agendamentos
- Disponibilidade e orçamento
- Avaliações de serviços
- Redefinição de senha
- Cadastro e autenticação de clientes e profissionais, com senhas e CPFs protegidos por hash

## 🔗 Rotas Disponíveis

### 👤 Clientes

| Método | Rota | Descrição |
|---|---|---|
| GET | `/clientes` | Retorna a lista de clientes |
| GET | `/clientes/:id` | Retorna um cliente específico |
| POST | `/clientes` | Cadastra um novo cliente |
| POST | `/clientes/login` | Realiza a  autenticação de um cliente |
| PUT | `/clientes/:id` | Atualiza os dados de um cliente |
| PUT | `/clientes/:id/senha` | Atualiza a senha de um cliente |
| DELETE | `/clientes/:id` | Remove um cliente |

### 👷 Profissionais

| Método | Rota | Descrição |
|---|---|---|
| GET | `/profissionais` | Retorna a lista de profissionais |
| GET | `/profissionais/:id` | Retorna um profissional específico |
| POST | `/profissionais` | Cadastra um novo profissional |
| POST | `/profissionais/login` | Realiza a autenticação de um profissional |
| PUT | `/profissionais/:id` | Atualiza os dados de um profissional |
| PUT | `/profissionais/:id/senha` | Atualiza a senha de um profissional |
| DELETE | `/profissionais/:id` | Remove um profissional |

### 🔐 Recuperação de senha

| Método | Rota | Descrição |
|---|---|---|
| POST | `/redefinir-senha` | Redefine a senha de um cliente ou profissional que esqueceu sua senha |

### 📅 Agendamentos

| Método | Rota | Descrição |
|---|---|---|
| GET | `/agendamentos` | Retorna a lista de agendamentos |
| GET | `/agendamentos/:id` | Retorna um agendamento específico |
| GET | `/agendamentos/cliente/:cliente_id` | Retorna os serviços agendados por cliente específico |
| GET | `/agendamentos/profissional/:profissional_id` | Retorna os serviços agendados para um profissional específico |
| POST | `/agendamentos` | Cadastra um novo agendamento |
| PUT | `/agendamentos/:id` | Atualiza um agendamento |
| DELETE | `/agendamentos/:id` | Remove um agendamento |

### 🕐 Disponibilidade e Orçamento

| Método | Rota | Descrição |
|---|---|---|
| GET | `/disponibilidade` | Retorna todas as disponibilidades |
| GET | `/disponibilidade/:profissional_id` | Retorna as disponibilidades de um profissional |
| POST | `/disponibilidade` | Cadastra uma nova disponibilidade e orçamento |

### ⭐ Avaliações

| Método | Rota | Descrição |
|---|---|---|
| GET | `/avaliacoes` | Retorna todas as avaliações |
| GET | `/avaliacoes/:profissional_id` | Retorna as avaliações de um profissional |
| POST | `/avaliacoes` | Registra uma nova avaliação |

## Validações implementadas
- validarCPF(): Verifica se o CPF possui 11 dígitos numéricos,bloqueia sequências de números repetidos e calcula se o CPF digitado é matematicamente válido.
- validarTelefone(): Verifica se o telefone possui 10 ou 11 dígitos numéricos, aceitando formatação.
- validarCamposVazios(): Verifica se os campos obrigatórios foram preenchidos.
- validarNome(): Permite somente letras e espaços no nome.
- validarAgendamentoID(): Verifica se o ID digitado perterce a algum agendamento cadastrado no banco de dados.
- validarClienteID(): Verifica se o ID digitado pertence a algum cliente cadastrado no banco de dados.
- validarProfissionalID(): Verifica se o ID digitado pertence a algum profissional cadastrado no banco de dados.
- validarVinculoAgendamento(): Verifica se o agendamento pertence ao cliente e profissional informados.
- validação de senha: Mínimo 6 caracteres.

## 📝 Exemplos de JSON

### Cadastro de cliente

Para a rota `POST /clientes`:

```json
{
    "nome": "Maria Silva",
    "cpf": "01234567890",
    "telefone": "88999998888",
    "senha": "123456"
}
```
### Cadastro de profissional
Para a rota `POST /profissionais`:
```json
{
    "nome": "Carlos Sousa",
    "cpf": "01234567890",
    "telefone": "88999997777",
    "profissao": "Pedreiro",
    "senha": "123456"
}
```

### Redefinição de senha caso tenha esquecido
Para a rota `POST /redefinir-senha`:
```json
{
    "nome": "Maria Silva",
    "cpf": "01234567890",
    "tipo": "cliente",
    "novaSenha": "123456"
}
```
para redefinir a senha de um profissional troque "cliente" por "profissional", no campo "tipo".

### Cadastro de agendamento
Para a rota `POST /agendamentos`:
```json
{
    "cliente_id": 2,
    "profissional_id": 2,
    "servico": "Pedreiro",
    "data": "31/08/2026",
    "horario": "08:00h",
    "orcamento": "R$ 150,00",
    "status": "Agendado"
}
```
### Cadastro de disponibilidade
Para a rota `POST /disponibilidade`:
```json
{
    "profissional_id": 2,
    "data": "05/09/2026",
    "horario": "14:00h",
    "orcamento": "R$ 150,00"
}
```

### Cadastro de avaliação
Para a rota `POST /avaliacoes`:
```json
{
    "cliente_id": 2,
    "profissional_id": 2,
    "agendamento_id": 2,
    "avaliacao": "Excelente"
}
```

## ▶️ Como executar o projeto?
1. Instale as dependências:

     npm install

2. Depois, execute o servidor:

     node server.js 

3. A API estará disponível em:

    http://localhost:3000


## As tabelas utilizadas são:
- clientes
- profissionais
- agendamentos
- disponibilidade
- avaliacoes

## Observações importantes:
- Os dados utilizados nos exemplos são fictícios, utilizados nos testes de funcionamento da API.
- Esse backend está integrado ao front-end do AgendJá.
- A API está publicada na plataforma Render.