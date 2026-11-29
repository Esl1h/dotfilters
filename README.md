# dotfilters

Meus filtros, scriptlets e restyle pessoais para Brave e uBlock Origin. São preferências minhas, não uma lista de referência: esconder navegação, rodapés, sidebars e comentários, reestilizar a Wikipedia e o Wikiwand, redirecionar sites para frontends alternativos e filtrar sites de fora do Brasil. A lista pública para sites brasileiros é o [FiltroBR](https://github.com/Esl1h/FiltroBR).

Não envie nada daqui para catálogos de listas. As regras podem quebrar sites e o anti-paywall é para uso pessoal.

## Arquivos

- `filters/personal.txt`: restyle (`:style()`), navegação, rodapés, sidebars, comentários e regras do LinkedIn.
- `filters/outside-brazil.txt`: anúncios e incômodos de sites fora do mercado brasileiro (Ultimate Guitar, Songsterr, TheOldReader, Wikiwand, banners da Wikipedia).
- `filters/paywall-outside-brazil.txt`: anti-paywall de sites estrangeiros.
- `filters/user-scriptlets.txt`: linhas `+js(user-*)`. Só funcionam se o scriptlet de mesmo nome estiver instalado no navegador.
- `scriptlets/`: os scriptlets `user-*.js`, entre eles os redirects (Wikipedia para Wikiwand, Instagram, IMDb, Quora, YouTube, Reddit e TikTok) e o `user-antipaywall.js`.

## Como usar

Brave: em `brave://settings/shields/filters`, adicione cada lista como "Custom filter list":

```
https://cdn.jsdelivr.net/gh/Esl1h/dotfilters@main/filters/personal.txt
https://cdn.jsdelivr.net/gh/Esl1h/dotfilters@main/filters/outside-brazil.txt
https://cdn.jsdelivr.net/gh/Esl1h/dotfilters@main/filters/paywall-outside-brazil.txt
https://cdn.jsdelivr.net/gh/Esl1h/dotfilters@main/filters/user-scriptlets.txt
```

Scriptlets: assinar a lista não instala o scriptlet, porque scriptlets customizados do Brave são locais ao navegador. Na mesma página, ative o modo desenvolvedor e crie um scriptlet customizado com o mesmo nome e o conteúdo de cada arquivo de `scriptlets/`.

O `user-antipaywall.js` daqui é a cópia do original e ainda tem os ramos dos sites brasileiros, mas esses sites já têm regras com scriptlets padrão em `filtrobr-paywall.txt`, que não dependem dele. As linhas `+js(user-antipaywall.js)` de `filters/user-scriptlets.txt` são dos sites de fora do Brasil e do dgabc.com.br, que fica como regra pessoal.

Instâncias públicas dos frontends alternativos mudam com frequência. Se um redirect parar de funcionar, procure uma instância viva no projeto correspondente.

## Origem

Extraído do `filters.txt` e dos `user-*.js` do repositório que hoje se chama FiltroBR (antes `Brave-Filters-and-Scriptlets`), no commit `8b06792`.

## Licença

Regras em CC0 1.0 ([`LICENSE`](LICENSE)); scriptlets em MIT ([`LICENSE-MIT`](LICENSE-MIT)).
