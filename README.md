# Ecom_tenis

> Sistema web full-stack para gerenciamento de **e-commerce e estoque de tênis**, com autenticação de usuários, controle de produtos e movimentações, relatórios por *views* e documentação **UML**.

## Sobre o Projeto

O **Ecom_tenis** é uma aplicação completa dividida entre **backend** (API REST em Node.js com autenticação via middleware) e **frontend** (HTML5, CSS3 e JavaScript). O sistema permite o gerenciamento completo de usuários e produtos, o registro de entradas e saídas de estoque, além de consultas consolidadas por categoria e histórico de saídas.

## Funcionalidades Principais

- **Autenticação e Login**: Controle de acesso com rota e *controller* de autenticação (`auth.controller.js`), *middleware* de proteção (`auth.middleware.js`) e tela de login dedicada (`login.html`).
- **Gestão de Usuários**: Cadastro, listagem, consulta, atualização e exclusão (CRUD completo).
- **Gestão de Produtos**: Cadastro, listagem, consulta, atualização e exclusão (CRUD completo).
- **Movimentações de Estoque**: Registro e listagem de movimentações, filtragem por categoria e histórico de saídas.
- **Relatórios Analíticos**: Consultas baseadas em *views* do banco de dados (`VwHistoricoSaidas` e `VwTotalCategoria`).
- **Documentação UML**: Diagrama de classes (Astah e imagem) e modelo lógico do banco de dados.

## Estrutura do Projeto

```text
Ecom_tenis-main/
├── backend/
│   ├── controller/
│   │   ├── auth.controller.js
│   │   ├── movimento.controller.js
│   │   ├── produto.controller.js
│   │   ├── relatVW.controller.js
│   │   └── usuario.controller.js
│   ├── db/
│   │   └── conn.js
│   ├── middleware/
│   │   └── auth.middleware.js
│   ├── models/
│   │   ├── Movimento.js
│   │   ├── Produto.js
│   │   ├── Usuario.js
│   │   ├── VwHistoricoSaidas.js
│   │   ├── VwTotalCategoria.js
│   │   └── rel.js
│   ├── .gitignore
│   ├── index.js
│   ├── package.json
│   ├── package-lock.json
│   ├── sync.js
│   └── teste.http
├── diagramas_UML/
│   ├── diagrama_classe.asta
│   ├── diagrama_classe.png
│   └── modelo_logico.png
└── frontend/
    ├── css/
    │   ├── style.css
    │   └── style_cad.css
    ├── html/
    │   ├── login.html
    │   ├── mov_categoria_listar.html
    │   ├── mov_historico_saida.html
    │   ├── movimento_cadastrar.html
    │   ├── movimento_listar.html
    │   ├── produto_apagar.html
    │   ├── produto_atualizar.html
    │   ├── produto_cadastrar.html
    │   ├── produto_consultar.html
    │   ├── produto_listar.html
    │   ├── usuario_apagar.html
    │   ├── usuario_atualizar.html
    │   ├── usuario_cadastrar.html
    │   ├── usuario_consultar.html
    │   └── usuario_listar.html
    ├── js/
    │   └── (scripts correspondentes a cada página e autenticação)
    └── index.html