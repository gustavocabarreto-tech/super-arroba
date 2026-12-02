# SUPER@

Aplicativo de controle de gado de corte (cria, recria e engorda; animal por brinco), feito para uso no celular, no curral, e no computador, com os mesmos dados.

- **Uma página só:** todo o app está em `index.html` (JavaScript puro, sem etapa de build).
- **Dados:** guardados no aparelho (IndexedDB) e sincronizados com a conta do produtor (Supabase). O app funciona sem sinal e envia o que falta quando a internet volta.
- **Segurança:** a chave que aparece no código é a chave pública (`sb_publishable_…`) do Supabase; o acesso aos dados é protegido por regras de segurança no banco (RLS) e por login.

## Endereço do app

https://gustavocabarreto-tech.github.io/super-arroba/

O site é publicado pelo GitHub Pages a partir da branch `main` (pasta raiz). Para atualizar o app, basta substituir o `index.html`; o endereço continua o mesmo.

## Créditos

Ícones: [Phosphor Icons](https://phosphoricons.com) (licença MIT). Letras da marca: Barlow Condensed (licença OFL).
