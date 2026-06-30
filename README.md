# Via Certa Seguros & Consórcios

Site institucional desenvolvido como Trabalho de Conclusão de Curso (TCC) — Análise e Desenvolvimento de Sistemas.

## Sobre o Projeto

Sistema web completo para uma corretora de seguros fictícia, com foco na integração de Inteligência Artificial para atendimento ao cliente via chatbot.

## Tecnologias Utilizadas

| Camada        | Tecnologia                    |
|---------------|-------------------------------|
| Frontend      | HTML5, CSS3, JavaScript       |
| Backend       | Node.js + Express             |
| Banco         | SQLite (via better-sqlite3)   |
| IA            | Groq API — Llama 3.3 70B      |
| Autenticação  | JWT (JSON Web Token)          |

## Funcionalidades

- **Página inicial** — apresentação dos produtos (seguros e consórcios)
- **Formulário de cotação** — salva os dados no banco com validação de campos
- **Chatbot com IA** — assistente virtual "Sofia" integrado ao modelo Llama 3.3 (Groq)
- **Painel administrativo** — visualização das cotações recebidas, com login protegido por JWT

## Como Executar

### Pré-requisitos
- Node.js instalado (versão 18 ou superior)

### Passos

```bash
# 1. Entre na pasta do backend
cd backend

# 2. Instale as dependências
npm install

# 3. Configure as variáveis de ambiente
copy .env.example .env
# Edite o .env com seus dados

# 4. Inicie o servidor
npm run dev
```

Acesse: **http://localhost:3001**

## Variáveis de Ambiente (`backend/.env`)

```
GROQ_API_KEY=sua_chave_groq_aqui
JWT_SECRET=string_secreta
ADMIN_EMAIL=admin@viacerta.com.br
ADMIN_PASSWORD=admin123
PORT=3001
```

## Estrutura de Pastas

```
Site_Tcc/
├── frontend/
│   ├── index.html          # Página inicial
│   ├── cotacao.html        # Formulário de cotação
│   ├── admin.html          # Painel administrativo
│   ├── css/                # Estilos
│   └── js/                 # Scripts
│
└── backend/
    ├── src/
    │   ├── index.js        # Servidor Express
    │   ├── db/             # Banco de dados SQLite
    │   ├── routes/         # Rotas da API
    │   └── controllers/    # Lógica de negócio
    └── package.json
```

## Painel Admin

Acesse `http://localhost:3001/admin.html` com as credenciais do `.env`.
