# Arquitetura / Architecture

## Português

A demonstração é uma aplicação estática de página única. A Vercel entrega arquivos estáticos; o navegador executa toda a lógica.

```mermaid
flowchart LR
  V[Hospedagem estática] --> B[Navegador]
  B --> H[index.html]
  B --> C[style.css]
  B --> J[app.js]
  J <--> L[localStorage]
  J --> S[Dados fictícios iniciais]
```

- `index.html`: estrutura, navegação, diálogo de edição e CSP.
- `style.css`: layout e quatro temas.
- `app.js`: estado, renderização, operações de wishlist e estoque, busca e persistência.
- `assets/cards.svg`: ícone local.

A seleção de perfil é mantida em memória; os dados editados são armazenados na chave `tcg-wishlist-demo-v1`. A wishlist usa o tema do perfil consultado; início e estoque usam o perfil selecionado. As permissões são verificações de interface e lógica cliente, não uma fronteira de segurança.

O sistema privado não faz parte deste fluxo. Sua arquitetura de servidor e integrações não é distribuída neste repositório.

## English

The demo is a static single-page application. Vercel serves HTML, CSS, JavaScript and a local icon. JavaScript renders views, manages fictional profiles and inventory, and persists edits in browser localStorage. Profile selection is held in memory. Wishlist themes follow the viewed profile; home and inventory follow the selected profile. Editing rules are client-side simulations, not security boundaries. The private system and its server integrations are not distributed here.
