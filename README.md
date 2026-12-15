# Kit de Serviço

PWA para gerenciar serviços, orçamentos, checklist de execução, kits,
itens, compras e valores — com login por e-mail/senha e dados salvos
no Firebase (projeto exclusivo deste app), sincronizando entre aparelhos.

## Como usar

Abra o endereço do GitHub Pages deste repositório no celular e use
"Adicionar à tela inicial" / "Instalar app" no navegador.
Na primeira vez, toque em **Criar conta** com seu e-mail e uma senha;
depois é só entrar com o mesmo login em qualquer aparelho.

Para trazer dados de uma versão antiga, exporte o backup em JSON nela
e use **Importar backup** nos Ajustes deste app.

## Arquivos

- `index.html` — o app completo (HTML, CSS e JS em um arquivo só)
- `manifest.webmanifest` — dados de instalação do PWA
- `sw.js` — service worker (funciona offline depois do primeiro acesso)
- `icons/` — ícones do app
- `firestore.rules` — regras do banco: cada usuário só acessa os próprios dados
