[README.md](https://github.com/user-attachments/files/27802968/README.md)
# 🍰 Sistema Web de Controle de Pedidos - Loja de Doces

> **Sistema web completo para gerenciamento de pedidos, pagamentos e rastreamento de produção em pequenas confeitarias.**

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![Flask 3.0.0](https://img.shields.io/badge/Flask-3.0.0-orange.svg)](https://flask.palletsprojects.com/)
[![SQLite](https://img.shields.io/badge/Database-SQLite-lightblue.svg)](https://www.sqlite.org/)
[![License MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📋 Sumário

- [Visão Geral](#visão-geral)
- [Características](#características)
- [Pré-requisitos](#pré-requisitos)
- [Instalação](#instalação)
- [Como Usar](#como-usar)
- [Estrutura do Projeto](#estrutura-do-projeto)
- [API REST](#api-rest)
- [Contribuições](#contribuições)
- [Autores](#autores)
- [Licença](#licença)

## 🎯 Visão Geral

Este projeto foi desenvolvido para resolver problemas reais de pequenas confeitarias que precisam gerenciar:

- 📝 **Pedidos** - Registrar pedidos com múltiplos itens e personalizações
- 💰 **Pagamentos** - Controlar pagamentos parciais e saldos devedores
- 🔄 **Rastreamento** - Acompanhar etapas de produção (5 fases)
- 👥 **Clientes** - Manter histórico de clientes e seus pedidos
- 📊 **Relatórios** - Gerar análises para planejamento

### O Problema
Uma loja de doces enfrentava:
- Pedidos anotados em cadernos (desorganização)
- Sem controle de pagamentos (perda de dinheiro)
- Informações de personalização perdidas
- Impossibilidade de rastrear produção
- Sem dados para planejamento

### A Solução
Sistema web centralizado que:
- ✅ Organiza todos os pedidos em um local
- ✅ Controla pagamentos automaticamente
- ✅ Registra personalizações de cada item
- ✅ Mostra em qual etapa cada pedido está
- ✅ Gera relatórios para auxiliar decisões

## ✨ Características

### 📱 Interface Web
- Dashboard com resumo de vendas
- Formulários intuitivos para criar pedidos
- Lista de pedidos com filtros por status
- Visualização de detalhes com timeline

### 🛒 Gerenciamento de Pedidos
- **Criar** pedidos com múltiplos itens
- **Personalizar** cada item (sabor, recheio, cobertura, decoração)
- **Rastrear** em 5 etapas (Recebido → Confirmado → Produção → Pronto → Entregue)
- **Atualizar** status com histórico automático
- **Deletar** pedidos se necessário

### 💳 Controle de Pagamentos
- Registrar múltiplos pagamentos por pedido
- Cálculo automático de saldo devedor
- Status de pagamento (Pendente, Parcial, Pago)
- Histórico de transações

### 👥 Gerenciamento de Clientes
- Cadastro com contato completo
- Histórico de pedidos
- Relatório de compras

### 📦 Gerenciamento de Produtos
- Cadastro de tipos de doces
- Preço base e tempo de produção
- Ativar/desativar produtos

### 📊 Relatórios e Análises
- Dashboard com KPIs principais
- Distribuição de pedidos por status
- Produto mais vendido
- Taxa de recebimento
- API JSON para integração

## 🔧 Pré-requisitos

- Python 3.8 ou superior
- pip (gerenciador de pacotes Python)
- Git (opcional, para clonar o repositório)

## 📦 Instalação

### 1. Clonar o Repositório

```bash
git clone https://github.com/seu-usuario/sistema-doces.git
cd sistema-doces
```

### 2. Criar Ambiente Virtual

**Windows:**
```bash
python -m venv venv
venv\Scripts\activate
```

**macOS/Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar Dependências

```bash
pip install -r requirements.txt
```

### 4. Executar a Aplicação

```bash
python app.py
```

A aplicação estará disponível em: **[http://localhost:5000](https://sistema-web-de-controle-de-pedidos.vercel.app/)**

## 🚀 Como Usar

### Primeiro Acesso

1. **Abrir no navegador:**[ http://localhost:5000](https://sistema-web-de-controle-de-pedidos.vercel.app/)
2. **Você verá o Dashboard** com resumo das vendas

### Criar um Cliente

1. Clique em **"Clientes"** no menu
2. Clique em **"Novo Cliente"**
3. Preencha os dados:
   - Nome completo
   - Email
   - Telefone
   - Endereço
4. Clique em **"Cadastrar"**

### Criar um Pedido

1. Clique em **"Pedidos"** no menu
2. Clique em **"Novo Pedido"**
3. Selecione um **cliente**
4. Selecione um **produto**
5. Escolha a **quantidade**
6. Preencha **personalização:**
   - Sabor
   - Recheio
   - Cobertura
   - Decoração
7. Clique em **"Criar Pedido"**

### Rastrear um Pedido

1. Clique em **"Pedidos"** no menu
2. Clique em um pedido da lista
3. Veja a **timeline** com as 5 etapas
4. Clique em um status para **atualizar** para a próxima etapa
5. O histórico é **atualizado automaticamente**

### Registrar um Pagamento

1. No detalhe do pedido, role até **"Pagamento"**
2. Preencha o **valor** do pagamento
3. Selecione o **método** (Dinheiro, PIX, Cartão, etc)
4. Clique em **"Registrar Pagamento"**
5. O saldo devedor é **calculado automaticamente**

### Ver Relatórios

1. Clique em **"Relatórios"** no menu
2. Veja estatísticas:
   - Total de clientes
   - Total de pedidos
   - Valor total vendido
   - Distribuição por status
   - Produto mais vendido

## 📁 Estrutura do Projeto

```
sistema-doces/
├── app.py                          # Aplicação principal Flask
├── requirements.txt                # Dependências Python
├── .gitignore                      # Arquivos ignorados pelo Git
├── README.md                       # Este arquivo
├── LICENSE                         # Licença MIT
│
├── templates/                      # Templates HTML (Jinja2)
│   ├── base.html                   # Template base com navegação
│   ├── index.html                  # Dashboard principal
│   ├── erro.html                   # Página de erro
│   ├── relatorios.html             # Relatórios e análises
│   │
│   ├── clientes/
│   │   ├── lista.html              # Lista de clientes
│   │   ├── novo.html               # Formulário novo cliente
│   │   └── detalhes.html           # Detalhes do cliente
│   │
│   ├── pedidos/
│   │   ├── lista.html              # Lista de pedidos
│   │   ├── novo.html               # Formulário novo pedido
│   │   └── detalhes.html           # Detalhes com timeline
│   │
│   └── produtos/
│       ├── lista.html              # Lista de produtos
│       └── novo.html               # Formulário novo produto
│
└── static/                         # Arquivos estáticos (CSS, JS)
    └── style.css                   # Estilos CSS
```

## 🗄️ Banco de Dados

O projeto utiliza **SQLite** com **SQLAlchemy ORM**.

### Modelo de Dados (6 tabelas)

#### 1. **Cliente**
```
id (PK)
nome (string)
email (string)
telefone (string)
endereco (text)
data_cadastro (datetime)
```

#### 2. **Produto**
```
id (PK)
nome (string)
descricao (text)
preco_base (float)
tempo_producao_dias (int)
ativo (boolean)
```

#### 3. **Pedido**
```
id (PK)
numero_pedido (string, unique)
cliente_id (FK → Cliente)
status (enum: Recebido, Confirmado, Em Produção, Pronto, Entregue, Cancelado)
status_pagamento (enum: Pendente, Parcial, Pago, Cancelado)
valor_total (float)
valor_pago (float)
data_pedido (datetime)
data_confirmacao (datetime)
data_producao_inicio (datetime)
data_entrega (datetime)
```

#### 4. **ItemPedido**
```
id (PK)
pedido_id (FK → Pedido)
produto_id (FK → Produto)
quantidade (int)
preco_unitario (float)
subtotal (float)
sabor (string)
recheio (string)
cobertura (string)
decoracao (text)
aditivos (text)
```

#### 5. **Pagamento**
```
id (PK)
pedido_id (FK → Pedido)
valor (float)
metodo_pagamento (string)
data_pagamento (datetime)
referencia (string)
```

#### 6. **HistoricoPedido**
```
id (PK)
pedido_id (FK → Pedido)
status_anterior (string)
status_novo (string)
data_mudanca (datetime)
observacao (text)
```

## 🔌 API REST

O sistema oferece uma **API REST** para integração com outros sistemas.

### Endpoints Principais

#### Obter todos os pedidos
```
GET /api/pedidos
```

Resposta:
```json
{
  "pedidos": [
    {
      "id": 1,
      "numero_pedido": "PED-20240303-001",
      "cliente": "Maria Silva",
      "status": "Entregue",
      "valor_total": 245.00,
      "data_pedido": "2024-03-03"
    }
  ],
  "total": 1
}
```

#### Obter todos os clientes
```
GET /api/clientes
```

Resposta:
```json
{
  "clientes": [
    {
      "id": 1,
      "nome": "Maria Silva",
      "email": "maria@email.com",
      "telefone": "(11) 98765-4321",
      "pedidos": 8
    }
  ],
  "total": 1
}
```

#### Relatório de vendas
```
GET /api/relatorio/vendas
```

Resposta:
```json
{
  "total_vendido": 12450.00,
  "total_recebido": 10200.00,
  "saldo_devedor": 2250.00,
  "quantidade_pedidos": 156,
  "pedidos_por_status": {
    "Entregue": 98,
    "Em Produção": 24,
    "Pronto": 18,
    "Confirmado": 12,
    "Recebido": 4
  }
}
```

## 💻 Tecnologias Utilizadas

| Componente | Tecnologia | Versão |
|-----------|-----------|--------|
| **Backend** | Flask | 3.0.0 |
| **ORM** | SQLAlchemy | 2.0.23 |
| **Banco de Dados** | SQLite | Embarcado |
| **Frontend** | Jinja2 | 3.0+ |
| **HTML** | HTML5 | - |
| **CSS** | CSS3 | - |
| **Versionamento** | Git | - |

## 📝 Dependências

Veja `requirements.txt` para lista completa:

```
Flask==3.0.0
Flask-SQLAlchemy==3.1.1
SQLAlchemy==2.0.23
python-dotenv==1.0.0
Flask-WTF==1.2.1
WTForms==3.1.1
```

## 🧪 Testes

Para testar a aplicação:

1. **Criar alguns clientes** através da interface
2. **Criar alguns pedidos** com diferentes personalizações
3. **Atualizar status** e ver o histórico
4. **Registrar pagamentos** e ver saldo devedor
5. **Ver relatórios** com os dados criados

## 🐛 Troubleshooting

### Erro: `ModuleNotFoundError: No module named 'flask'`
**Solução:** Instale as dependências:
```bash
pip install -r requirements.txt
```

### Erro: `Database is locked`
**Solução:** Feche outras instâncias da aplicação e tente novamente.

### Erro: `Address already in use`
**Solução:** Mude a porta no código ou encerre o processo usando a porta 5000.

## 🚀 Deploy

### Heroku

1. Crie uma conta em [heroku.com](https://www.heroku.com)
2. Instale Heroku CLI
3. Execute:
```bash
heroku login
heroku create seu-app-name
git push heroku main
```

### PythonAnywhere

1. Crie uma conta em [pythonanywhere.com](https://www.pythonanywhere.com)
2. Faça upload dos arquivos
3. Configure a aplicação WSGI
4. Acesse seu domínio

## 📚 Documentação Adicional

- [Guia de Instalação Detalhado](docs/INSTALACAO.md)
- [Guia do Usuário](docs/GUIA_USO.md)
- [Documentação Técnica](docs/TECNICA.md)
- [FAQ](docs/FAQ.md)

## 🤝 Contribuições

Contribuições são bem-vindas! Para contribuir:

1. Fork o projeto
2. Crie uma branch para sua feature (`git checkout -b feature/AmazingFeature`)
3. Commit suas mudanças (`git commit -m 'Add some AmazingFeature'`)
4. Push para a branch (`git push origin feature/AmazingFeature`)
5. Abra um Pull Request

## 🎓 Autores

- **Aluno A** - Backend e Integração
- **Aluno B** - Banco de Dados e Modelos
- **Aluno C** - Frontend e Interface

Desenvolvido como Projeto Integrador - Universidade Virtual do Estado de São Paulo

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT** - veja o arquivo [LICENSE](LICENSE) para detalhes.

## ⭐ Suporte

Se este projeto foi útil para você, considere dar uma estrela! ⭐

## 📞 Contato

Para dúvidas ou sugestões, abra uma [Issue](../../issues) no GitHub.

---

## 🎉 Agradecimentos

- Loja de doces por participar como cliente real
- Mentores e professores pelo suporte
- Comunidade open-source Python

**Desenvolvido com ❤️ para resolver problemas reais**
