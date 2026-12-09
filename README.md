# Futuros Turing / Turing Futures

Website bilíngue do grupo de pesquisa sediado no LNCC e em seu Instituto de IA. Jekyll + GitHub Pages, sem banco de dados e sem JavaScript obrigatório.

## Editar

Consulte [MANUTENCAO.md](MANUTENCAO.md). As páginas estão em `pt/` e `en/`; os dados compartilhados ficam em `_data/`. As marcas originais estão em `assets/logos/`; as versões `-web.png` apenas recortam margens transparentes e reduzem dimensões. O CSS usa IBM Plex Sans via Google Fonts com Arial como alternativa offline. Caso deseje eliminar essa dependência, obtenha IBM Plex Sans da distribuição oficial sob OFL, hospede os WOFF2 no repositório com a licença e substitua o `@import` por `@font-face`.

## Testar localmente

Com Ruby e Bundler instalados:

```sh
bundle install
bundle exec jekyll serve
```

Acesse http://localhost:4000/pt/ e http://localhost:4000/en/. Para gerar a versão estática: `bundle exec jekyll build`. O conteúdo publicado fica em `_site/` (ignorado pelo Git).

## Publicar no GitHub Pages

1. Na organização GitHub já criada, `turingfutures`, crie o repositório público `turingfutures.github.io`.
2. Antes do primeiro deploy de teste, remova temporariamente `CNAME` e ajuste `url` para a URL provisória (`https://turingfutures.github.io`); se usar repositório de projeto, ajuste `baseurl: /nome-do-repositorio`. Faça commit dos arquivos na branch `main`.
3. Em Settings > Pages, escolha **Deploy from a branch**, `main`, `/ (root)`. Verifique o resultado da publicação e navegue em ambos os idiomas. GitHub Pages gera Jekyll automaticamente.
4. Verifique a propriedade do domínio nas configurações de Pages da conta/organização antes de associá-lo, seguindo o registro TXT indicado pelo GitHub. Não crie registros curinga.
5. Em Settings > Pages do repositório, defina Custom domain como `www.turingfutures.org`. Restaure `url: https://www.turingfutures.org`, `baseurl: ""`, e sincronize o arquivo `CNAME` com a branch (o GitHub pode criá-lo automaticamente).
6. No Namecheap, em Advanced DNS (se os nameservers forem os do Namecheap), configure o host `www` como CNAME para `turingfutures.github.io`, sem protocolo, caminho ou nome do repositório. Se quiser também usar o domínio sem `www`, configure `@` com os quatro registros A do GitHub: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`. Remova somente registros conflitantes desses hosts; preserve MX, TXT e outros serviços. Se o DNS estiver hospedado em outro provedor, use esse provedor.
7. Aguarde a verificação DNS do GitHub e habilite Enforce HTTPS quando disponível. Confirme acesso via www, redirecionamento do domínio raiz e ambas as versões linguísticas.

Referências oficiais: [GitHub Pages e Jekyll](https://docs.github.com/en/pages/setting-up-a-github-pages-site-with-jekyll/about-github-pages-and-jekyll), [domínio personalizado](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site).

## Estado da versão inicial

A arquitetura e os textos de apresentação são uma proposta editorial. Os três nomes de linhas, fundador e publicações selecionadas foram recuperados de https://bgoncalves.github.io/; os trabalhos não são apresentados como resultados exclusivos do grupo. O espelho DGP não pôde ser consultado. Completar e aprovar equipe, projetos, notícias, educação e contatos antes de anunciar publicamente o site. A estrutura é bilíngue; as marcas originais em português são preservadas em ambas as versões.

O build oficial de Jekyll ainda precisa ser executado em ambiente com as gems disponíveis. A prévia estática separada permite avaliar a composição, mas não substitui esse teste.

## SEO e descoberta por agentes (v0.2)

- `_includes/seo.html` gera títulos, descrições, canonical, hreflang, Open Graph e Twitter Cards. Cada página bilíngue tem `description` no front matter; para notícias, `summary` ou `excerpt` é usado como alternativa. Informe `pt_url` e `en_url` apenas quando existirem traduções equivalentes; mantenha os links recíprocos.
- `_includes/structured-data.html` gera JSON-LD para Organization, WebSite e WebPage; a página de publicações expõe ItemList com títulos e DOI quando disponíveis. Os registros identificam uma seleção bibliográfica, não produção exclusiva do grupo.
- `sitemap.xml` lista as páginas bilíngues e notícias; `robots.txt` permite rastreamento, inclusive OAI-SearchBot. Não há bloqueio específico de bots de treinamento; decidir essa política separadamente se necessário (https://developers.openai.com/api/docs/bots).
- `llms.txt` é um índice textual complementar gerado dos dados existentes, não requisito de SEO nem garantia de uso por agentes. O Google informa que não o utiliza na busca (https://developers.google.com/search/docs/fundamentals/ai-optimization-guide).
- Após publicar no domínio definitivo, verifique a propriedade em Google Search Console e Bing Webmaster Tools e envie `https://www.turingfutures.org/sitemap.xml`. Teste canonical, hreflang e JSON-LD na versão publicada. A indexação não é imediata nem garantida.
- Adicione o link do website à página pessoal do fundador, ao Diretório de Grupos de Pesquisa do CNPq e às páginas institucionais do LNCC/IIA quando possível. Essas referências externas ajudam a estabelecer a identidade institucional do site.
- As artes originais com retrato continuam armazenadas no repositório, mas não são exibidas no website. Os novos banners geométricos e a imagem de compartilhamento sem retrato ficam em `assets/logos/ft-banner.svg`, `ft-circuit.svg`, `ft-social.png`.
