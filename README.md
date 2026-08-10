# Vila

> Plataforma colaborativa de e-commerce desenvolvida para conectar pequenos e médios comerciantes em um único ambiente digital.

## Sobre o projeto

O **Vila** é uma plataforma de **e-commerce colaborativa** desenvolvida como parte do **PAC Extensionista** do curso de Engenharia de Software do Centro Universitário Católica de Santa Catarina.

O projeto surgiu da necessidade de facilitar a entrada de pequenos empreendedores no mercado digital, oferecendo uma plataforma compartilhada onde diversos lojistas podem cadastrar seus produtos e comercializá-los sem a necessidade de manter uma loja virtual própria.

A proposta busca reduzir custos de implantação, facilitar a gestão das lojas e oferecer aos consumidores uma experiência de compra centralizada, moderna e segura.

---

## Objetivos

### Objetivo Geral

Desenvolver uma plataforma de marketplace colaborativa que permita integrar múltiplos lojistas em um único ambiente digital, utilizando tecnologias modernas, boas práticas de arquitetura de software, segurança da informação e proteção de dados.

### Objetivos Específicos

* Desenvolver uma plataforma para gerenciamento de múltiplos lojistas.
* Permitir o cadastro e gerenciamento de produtos.
* Gerenciar pedidos realizados pelos clientes.
* Implementar autenticação e controle de acesso.
* Garantir a segurança das informações armazenadas.
* Aplicar boas práticas de desenvolvimento e testes.
* Construir uma aplicação escalável e de fácil manutenção.

---

## Principais funcionalidades

### Clientes

* Cadastro e autenticação
* Navegação por lojas
* Busca de produtos
* Visualização de detalhes dos produtos
* Carrinho de compras
* Realização de pedidos
* Acompanhamento dos pedidos

### Lojistas

* Cadastro de loja
* Gerenciamento de produtos
* Controle de estoque
* Gerenciamento de pedidos
* Atualização das informações da loja

### Administrador

* Gerenciamento de usuários
* Gerenciamento de lojas
* Controle da plataforma
* Auditoria de operações

---

## Arquitetura

O sistema foi projetado seguindo o modelo de **Marketplace Multi-Tenant**, permitindo que diversos lojistas compartilhem a mesma infraestrutura, mantendo o isolamento dos dados entre cada loja.

Esse modelo proporciona:

* escalabilidade;
* facilidade de administração;
* redução de custos;
* maior facilidade para expansão da plataforma.

---

## Tecnologias

### Front-end

* React

### Back-end

* Node.js
* JavaScript
* TypeScript

### Banco de dados

* Supabase

### Ferramentas

* Git
* GitHub
* GitHub Actions
* Docker
* Jira
* Postman
* Visual Studio Code

---

## Segurança

Durante o desenvolvimento serão adotadas diversas práticas de segurança, incluindo:

* Autenticação via JWT;
* Controle de acesso baseado em papéis (RBAC);
* Isolamento de dados por **tenant_id**;
* HTTPS obrigatório;
* Validação de entradas;
* Registro de eventos críticos;
* Backup periódico;
* Monitoramento de vulnerabilidades;
* Conformidade com a LGPD;
* Adoção das recomendações do OWASP Top 10;
* Diretrizes da ISO/IEC 27001.

---

## Estrutura do projeto

```text
vila/
│
├── src/
│   └── components/
│   └── pages/
│   └── assets/
│   └── services/
├── Documentos/
├── .github/workflows/
├── README.md
├── .gitignore
└── LICENSE
```

*A estrutura poderá sofrer alterações durante o desenvolvimento.*

---

## Como executar o projeto

### Pré-requisitos

* Node.js
* npm ou yarn
* Docker (opcional)
* Git

### Clonando o repositório

```bash
git clone https://github.com/SEU-USUARIO/vila.git

cd vila
```

### Front-end

```bash
cd frontend

npm install

npm run dev
```

### Back-end

```bash
cd backend

npm install

npm run dev
```

---

## Testes

Durante o desenvolvimento serão realizados testes para validar:

* autenticação;
* gerenciamento de usuários;
* gerenciamento de produtos;
* processamento de pedidos;
* upload de imagens;
* permissões de acesso;
* isolamento dos dados entre lojistas;
* segurança da aplicação.

---

## Equipe

* Gabriel Vitório Gonçalves
* Lucas Leal de Oliveira
* Yuri David Arins Cidral

Curso de Engenharia de Software

Centro Universitário Católica de Santa Catarina

---

## Documentação

A documentação do projeto inclui:

* Levantamento de requisitos
* Diagramas C4
* Protótipos das telas
* Arquitetura da aplicação
* Mapa de riscos
* Estratégias de segurança
* Planejamento do desenvolvimento

---

## Status do projeto

Em desenvolvimento

Atualmente o projeto encontra-se na fase de implementação da plataforma, tendo sido concluídas as etapas de levantamento de requisitos, definição da arquitetura, seleção das tecnologias, elaboração da documentação e planejamento das estratégias de segurança.

---

## Licença

Este projeto possui fins acadêmicos e foi desenvolvido como atividade extensionista do curso de Engenharia de Software do Centro Universitário Católica de Santa Catarina.
