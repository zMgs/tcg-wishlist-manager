# TCG Wishlist Manager — Portfolio Demo

**Desenvolvido integralmente com ChatGPT, sob direção e validação humana.**

[English](#english) · [Arquitetura](ARCHITECTURE.md) · [Processo com IA](AI_DEVELOPMENT.md) · [Segurança](SECURITY.md)

## Português

O TCG Wishlist Manager nasceu para organizar listas de desejos e estoque de cartas Pokémon TCG. Este repositório contém uma demonstração pública independente, com dados fictícios, sem acesso ao ambiente privado.

O objetivo profissional é demonstrar o uso de IA generativa para transformar requisitos em software funcional. O ChatGPT gerou o código e conduziu a implementação técnica; minha atuação foi definir requisitos, formular instruções, avaliar resultados, testar, solicitar correções e validar entregas. Não apresento este trabalho como programação manual.

### Funcionalidades

- Quatro perfis fictícios com temas personalizados: Flora, Brisa, Âmbar e Jade.
- Consulta de todas as wishlists e edição simulada da própria lista.
- Cadastro, edição, exclusão, prioridades e preços de cartas.
- Estoque compartilhado com busca e controle de quantidades pelo perfil Flora.
- Ingresso meramente ilustrativo, sem QR Code ou validade.
- Persistência local e restauração dos dados de exemplo.

### Executar localmente

Extraia ou clone este repositório. Na pasta que contém `index.html`, execute:

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Abra http://localhost:8000. Escolha um perfil; nenhuma senha é necessária. Para restaurar os exemplos, volte à seleção de perfis e clique em Restaurar dados de exemplo.

### Tecnologias e limites

HTML, CSS, JavaScript, localStorage e hospedagem estática na Vercel. A demo não possui backend, autenticação real, integração Notion ou sincronização entre dispositivos. O projeto privado utiliza uma arquitetura distinta, não distribuída aqui. Não insira dados pessoais.

Projeto de portfólio não oficial, sem afiliação com Pokémon. Os nomes e elementos visuais de terceiros pertencem aos respectivos titulares. Nenhuma licença de terceiros é concedida por este repositório.

## English

**Entirely developed with ChatGPT, under human direction and validation.**

TCG Wishlist Manager was conceived to organize Pokémon TCG wishlists and inventory. This repository contains an independent public demo with fictional data and no access to the private application.

The professional goal is to demonstrate generative AI skills. ChatGPT generated the code and implemented the technical solution. My role was to define requirements, formulate prompts, critically evaluate outputs, test features, request corrections and approve deliveries. This is not presented as manually written software.

Features include four themed fictional profiles, wishlist management, simulated editing permissions, searchable shared inventory, a fictional ticket, browser-local persistence and a sample-data reset.

Run the Python command above from the directory containing `index.html`, then visit http://localhost:8000. No password is required.

Built with HTML, CSS, JavaScript and localStorage; hosted as a static Vercel site. No real authentication, backend, Notion integration or cross-device synchronization is included. Do not enter personal data. Unofficial portfolio project; not affiliated with Pokémon.
