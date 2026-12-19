<div align="center">

# TCG Wishlist Manager | AI Portfolio Case

### Da ideia à realidade com inteligência artificial

**Uma aplicação web cujo código foi integralmente gerado pelo ChatGPT, sob direção, testes e validação humana.**

[![ChatGPT](https://img.shields.io/badge/DESENVOLVIDO_COM-CHATGPT-412991?style=for-the-badge&logo=openai&logoColor=white)](#-desenvolvimento-com-ia)

[**Experimentar demo**](https://tcg-wishlist-manager-vercel.vercel.app/index.html) · [Português](#-sobre-o-projeto) · [English](#-english-version) · [Documentação](#-documentação)

<img src="docs/images/home.webp" alt="Página inicial da demonstração TCG Wishlist Manager" width="920" />

*Ambiente demonstrativo independente · Dados fictícios · Sem necessidade de cadastro*

</div>

---

## 📌 Sobre o projeto

O **TCG Wishlist Manager**, projeto pessoal e independente, nasceu de uma necessidade real: organizar listas de desejos, coleções e estoque de cartas de Pokémon TCG para um grupo de colecionadores.

Mais do que construir uma aplicação, o objetivo foi explorar como a inteligência artificial generativa pode transformar requisitos reais em soluções funcionais, mesmo sem escrever manualmente o código.

> [!IMPORTANT]
> **Todo o código deste projeto foi gerado pelo ChatGPT, da OpenAI.** Minha contribuição foi definir requisitos, elaborar instruções, avaliar soluções, testar funcionalidades, identificar problemas e validar as entregas. Este portfólio demonstra competências em IA, não autoria manual do código.

## 🤖 Desenvolvimento com IA

| Minha atuação — direção humana | ChatGPT — execução técnica |
| :--- | :--- |
| Definição do problema e dos requisitos | Geração de HTML, CSS e JavaScript |
| Elaboração e refinamento de prompts | Implementação da lógica e das integrações |
| Avaliação crítica das entregas | Propostas de arquitetura e correções |
| Testes funcionais e feedback | Geração de testes automatizados |
| Aprovação das versões e publicação | Documentação e apoio técnico à publicação |

```mermaid
flowchart TD
    A[Definir requisitos] --> B[Direcionar o ChatGPT]
    B --> C[IA gera a implementação]
    C --> D[Testes e avaliação humana]
    D --> E{Entrega aprovada?}
    E -->|Não| F[Feedback e refinamento]
    F --> B
    E -->|Sim| G[Publicação]
```

## ✨ Funcionalidades da demonstração

<img src="docs/images/acesso.webp" width="920" alt="Seleção de perfis fictícios" />

- Quatro perfis fictícios com identidades visuais próprias.
- Wishlists organizadas por prioridade e preço desejado.
- Inclusão, edição e exclusão de cartas.
- Estoque compartilhado com busca, quantidades e valores calculados.
- Simulação de permissões de edição e consulta.
- Ingresso ilustrativo, sem validade ou QR Code real.
- Persistência local e restauração dos dados de exemplo.
- Interface adaptada a desktop e celular.

### Quatro perfis, quatro identidades

| Flora · Turtwig | Brisa · Whimsicott |
| :---: | :---: |
| <img src="docs/images/flora.webp" width="440" alt="Wishlist Flora" /> | <img src="docs/images/brisa.webp" width="440" alt="Wishlist Brisa" /> |
| **Âmbar · Eevee** | **Jade · Rayquaza** |
| <img src="docs/images/ambar.webp" width="440" alt="Wishlist Âmbar" /> | <img src="docs/images/jade.webp" width="440" alt="Wishlist Jade" /> |

### Gestão de estoque

<img src="docs/images/estoque.webp" width="920" alt="Estoque demonstrativo com quantidades e preços" />

| Inclusão de carta | Edição de carta |
| :---: | :---: |
| <img src="docs/images/adicionar.webp" width="440" alt="Formulário de inclusão" /> | <img src="docs/images/editar.webp" width="440" alt="Formulário de edição" /> |

### Experiência mobile

<div align="center">
<img src="docs/images/mobile-acesso.webp" width="23%" alt="Seleção de perfil no celular" />
<img src="docs/images/mobile-wishlist.webp" width="23%" alt="Wishlist no celular" />
<img src="docs/images/mobile-home.webp" width="23%" alt="Página inicial no celular" />
<img src="docs/images/mobile-estoque.webp" width="23%" alt="Estoque no celular" />
</div>

## 🛠️ Tecnologias utilizadas pela IA

### Demonstração pública

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)

| Tecnologia | Finalidade |
| :--- | :--- |
| HTML5 | Estrutura das páginas e formulários |
| CSS3 | Layout, temas e responsividade |
| JavaScript (Vanilla) | Estado, renderização e regras de interação |
| Web Storage / localStorage | Persistência dos dados fictícios no navegador |
| Vercel | Hospedagem estática no plano gratuito |
| GitHub | Versionamento e documentação pública |

### Sistema original (privado)

Além das tecnologias de interface, o sistema original utiliza Node.js, funções serverless, REST APIs, Notion API, Vercel Blob, sessões assinadas e criptografia AES-256-GCM para ingressos individuais. Essas integrações **não fazem parte da demonstração pública**.

## 🏗️ Arquitetura

```mermaid
flowchart TD
    V[Vercel - hospedagem estática] --> B[Navegador]
    B --> H[HTML e CSS]
    B --> J[JavaScript]
    J --> P[Perfis e regras simuladas]
    J <--> L[localStorage]
    J --> D[Dados fictícios]
```

| | Projeto original | Demo pública |
| :--- | :--- | :--- |
| Dados | Privados, integrados ao Notion | Fictícios, locais |
| Acesso | Autenticação e sessões | Seleção de perfil sem senha |
| Permissões | Validação no servidor | Simulação no cliente |
| Ingressos | Individuais, com armazenamento criptografado | Ilustrativos |
| Sincronização | Entre dispositivos | Apenas no navegador |

> [!NOTE]
> A demo não se conecta ao sistema original. Suas permissões são ilustrativas e não constituem uma barreira de segurança real. Não insira dados pessoais ou confidenciais.

## 🧩 Desafios e aprendizados

| Desafio | Solução implementada com IA |
| :--- | :--- |
| Controle de acesso no sistema original | Separação de perfis e validações no servidor |
| Limite de funções do plano gratuito | Consolidação de operações em endpoints compartilhados |
| Privacidade do portfólio | Criação de uma demo independente com dados fictícios |
| Baixo contraste dos botões | Revisão das regras CSS após feedback visual |
| Erro 404 após integração com GitHub | Ajuste do diretório de publicação e redeploy |

## 📊 Resultados e validação

| 4 perfis | 360 testes | Plano gratuito |
| :---: | :---: | :---: |
| Identidades personalizadas | Aprovados no registro final do sistema original, em ambiente simulado | Hospedagem na Vercel |

Os 360 testes são referentes ao sistema original, não à demo nem a uma auditoria independente. A versão pública atual foi aprovada pelo responsável em 12 verificações funcionais manuais, incluindo contraste, navegação, temas, wishlist, estoque, persistência e uso mobile.

## 🚀 Como experimentar

Abra a [demonstração publicada](https://tcg-wishlist-manager-vercel.vercel.app/index.html) ou execute localmente e escolha um perfil. Flora representa o administrador; os demais podem editar sua própria wishlist. Use a opção de restaurar dados para voltar ao estado inicial.

Para executar localmente, com Python 3 instalado:

```bash
cd app
python -m http.server 8000
```

Abra `http://localhost:8000` no navegador. Não é necessário configurar tokens ou serviços externos.

## 📚 Documentação

| Documento | Conteúdo |
| :--- | :--- |
| [AI_DEVELOPMENT.md](app/AI_DEVELOPMENT.md) | Metodologia de desenvolvimento com IA |
| [ARCHITECTURE.md](app/ARCHITECTURE.md) | Arquitetura da demonstração |
| [SECURITY.md](app/SECURITY.md) | Privacidade, isolamento e limitações |

## 🎯 Competências desenvolvidas

Inteligência artificial generativa · Prompt engineering · Levantamento de requisitos · Pensamento crítico · Testes funcionais · Resolução de problemas · Gestão de projetos · Adaptabilidade tecnológica.

---

## 🌎 English version

**TCG Wishlist Manager is a practical case study in generative AI applied to web development.** It originated from a real need to manage Pokémon TCG wishlists and shared inventory.

All source code was generated by ChatGPT (OpenAI). My role focused on requirements, prompting, critical evaluation, functional testing, feedback and release validation — not manual programming.

The public demo uses HTML, CSS, vanilla JavaScript and browser localStorage, hosted on Vercel. It features four fictional profiles, themed wishlists, inventory management, simulated editing permissions and a responsive interface. The private original additionally uses Node.js, serverless functions, REST APIs, Notion API and Vercel Blob. The public demo is isolated from those services and uses fictional data only.

The original project's final test report records 360 passing automated tests in a simulated environment. This is not a test count for the demo or an independent security audit.

**Live demo:** [Open application](https://tcg-wishlist-manager-vercel.vercel.app/index.html) · 12 manual checks approved by the project owner.

**Explore:** [AI methodology](app/AI_DEVELOPMENT.md) · [Architecture](app/ARCHITECTURE.md) · [Security](app/SECURITY.md)

---

<div align="center">

### Adaptar-se é evoluir. | Adaptation is growth.

**Direção humana. Execução com IA. Aprendizado contínuo.**

Projeto independente de portfólio, sem afiliação oficial à Pokémon. Nomes e marcas pertencem aos respectivos titulares.

</div>
