# Manual de manutenção

## Onde editar

| Conteúdo | Arquivo |
|---|---|
| Navegação e caminhos | `_data/navigation.yml` |
| Textos da interface | `_data/strings.yml` |
| Linhas de pesquisa | `_data/research.yml` |
| Pessoas | `_data/people.yml` |
| Publicações | `_data/publications.yml` |
| Instituições | `_data/institutions.yml` |
| Notícias | `_posts/` |
| Textos das páginas | `pt/` e `en/` |
| Apresentação visual | `assets/css/main.css` |

A edição pode ser feita no próprio GitHub, usando o lápis da página do arquivo e fazendo commit. Recomenda-se trabalhar em uma branch e revisar o pull request. Mantenha os dois idiomas quando editar textos institucionais; títulos de publicações ficam no idioma original.

## Pessoas

Copie uma entrada em `_data/people.yml`, altere nome, função e biografias em português/inglês, afiliação e URL pública. Não adicione informações pessoais sem autorização. A página Pessoas lê a lista automaticamente.

## Publicações

Adicione a referência a `_data/publications.yml` com `title`, `authors`, `venue`, `url`, `featured` (`true` para destaque na homepage) e, se aplicável, `research` (lista de IDs de linhas). A lista é apresentada na ordem do arquivo. Os IDs são metadados preparados para futura associação por linha; nesta versão não há listagem automática por tema.

## Notícias em Markdown

Crie um arquivo como `_posts/2026-12-09-exemplo-pt.md` (ajuste data e slug; o exemplo não é uma notícia real):

```markdown
---
layout: post
lang: pt
section: news
title: "Título da notícia"
summary: "Resumo curto"
permalink: /pt/noticias/exemplo/
pt_url: /pt/noticias/exemplo/
en_url: /en/news/
---

Texto da notícia. Pode conter **negrito**, links e imagens.
```

Para uma versão EN, crie outro arquivo com slug diferente, `lang: en` e permalink inglês. Em ambos os arquivos, informe `pt_url` e `en_url` com os caminhos correspondentes. Para notícia em um único idioma, use o índice de notícias no outro. A homepage exibe até três notícias de seu idioma.

## Páginas de conteúdo

A estrutura inicial usa HTML curto com front matter YAML e includes Liquid, sem duplicar cabeçalhos ou rodapés. Jekyll também aceita páginas Markdown; use o mesmo front matter e `layout: page` para textos simples. `pt_url` e `en_url` controlam o seletor de idiomas. `section` deve corresponder ao ID de navegação. Não altere permalinks sem ajustar links correspondentes.

## Aprovação editorial antes da publicação

Conferir a composição do grupo, vínculos, projetos, bibliografia, contato institucional e textos bilíngues. Confirmar os direitos de uso das marcas e a forma institucional de apresentação. Não usar material ilustrativo como fotografia documental.

## SEO de novas páginas

Preencha `description` com uma descrição própria, específica e fiel ao conteúdo. Mantenha `title`, `lang`, `permalink`, `pt_url` e `en_url` coerentes com a página. Para notícias sem tradução, omita `pt_url` e `en_url` e informe `lang` e `summary`. Os templates geram os metadados automaticamente. O sitemap e llms.txt são gerados durante o build; não edite suas saídas estáticas. Ao cadastrar uma publicação, use seu DOI como URL quando disponível. Revise dados estruturados, sitemap e indexação após mudanças importantes.
