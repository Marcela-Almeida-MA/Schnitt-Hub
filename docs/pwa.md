# PWA — Schnitt Hub

## Status

**Implementação inicial no front-end.** A PWA utiliza a aplicação existente em React + Vite e não altera rotas, autenticação, API ou persistência.

## Recursos adicionados

- `public/manifest.webmanifest`: identidade, escopo, modo standalone e ícones da aplicação.
- `public/sw.js`: cache do shell da aplicação, estratégia network-first para navegação e cache-first para recursos estáticos já solicitados.
- `src/pwa/registerServiceWorker.js`: registra o Service Worker somente em build de produção.
- `public/icons/`: ícones PNG de 192×192 e 512×512 derivados da marca existente.
- Metadados de instalação, idioma `pt-BR` e cor do tema em `index.html`.

## Política de cache e segurança

- Requisições que não sejam GET ou que apontem para outra origem não são interceptadas.
- Caminhos `/api/` não são armazenados pelo Service Worker.
- Respostas de API, autenticação e dados pessoais não fazem parte do cache offline.
- A navegação tenta a rede primeiro e usa a cópia da página inicial como fallback offline.
- Recursos estáticos são armazenados após serem carregados com sucesso.

## Limitações conhecidas

- O fallback offline cobre a página inicial e os recursos estáticos previamente carregados; não garante que todas as rotas ou telas funcionem offline.
- Operações que dependem de API continuam exigindo conexão.
- Não há fila de sincronização, notificações push nem prompt customizado de instalação nesta etapa.
- A instalação e o Service Worker em produção exigem HTTPS, exceto em `localhost`.
- A atualização do Service Worker segue o ciclo padrão do navegador; não há interface própria para avisar sobre uma nova versão.

## Validação

Executar `npm run build` e `npm run lint`. Depois, servir o build por HTTPS (ou localhost), conferir o manifesto e o Service Worker nas ferramentas de desenvolvimento do navegador e testar instalação, recarga online e fallback offline.
