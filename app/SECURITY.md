# Segurança e privacidade / Security and privacy

## Português

A demonstração não contém backend original, credenciais, tokens, identificadores de bases privadas ou ingressos reais. A CSP no HTML restringe scripts e estilos à própria origem, bloqueia conexões iniciadas por JavaScript (`connect-src 'none'`), objetos, frames e envio de formulários. Imagens locais e data URLs são permitidas.

As permissões são simuladas no cliente e podem ser alteradas pelas ferramentas do navegador. Não há autenticação real. Os dados ficam em localStorage, sem criptografia; não insira informações pessoais ou confidenciais. A restauração substitui os dados locais pelos exemplos iniciais. Não há sincronização entre dispositivos.

A revisão é limitada ao pacote estático; não constitui auditoria independente, teste de invasão ou garantia de segurança da hospedagem. Não publique arquivos do ambiente privado neste repositório. Não configure credenciais ou variáveis do projeto original na demo.

## English

The demo includes no original backend, credentials, tokens, private database identifiers or real tickets. Its HTML CSP restricts scripts and styles to the same origin and blocks JavaScript network connections, objects, frames and form submissions. Client-side permissions are simulations and can be bypassed with browser tools. LocalStorage is not encrypted. Do not enter sensitive data. Reset restores fictional sample data. There is no cross-device synchronization. This is a limited static-package review, not an independent audit or penetration test. Never upload private application files or configure original credentials in this demo.
