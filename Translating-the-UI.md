# Translating the UI (i18n)

The theme's own hardcoded English strings ("Projects", "View Project", "No starred repositories found", the default error-page copy, the search placeholder...) live in two data files, both fully overridable by a consuming site.

## `_data/i4y-strings.yml`

Copy the theme's version and translate it in your own site's `_data/i4y-strings.yml` - a site's data file of a given name takes precedence over the theme's.

```yaml
projects:
  title: "Projetos"
  description: "Aqui você encontra uma coleção dos meus projetos, experimentos e aprendizados."
  unable_to_load_title: "Não foi possível carregar os repositórios"
  unable_to_load_description: "Houve um problema ao buscar os dados dos repositórios. Tente novamente mais tarde."
  no_starred_title: "Nenhum repositório com estrela encontrado"
  no_starred_description: "Repositórios com pelo menos uma estrela aparecerão aqui."
  uncategorized: "Sem categoria"
  stars: "Estrelas"
  watchers: "Observadores"
  forks: "Forks"
  issues: "Issues"
  no_description: "Sem descrição disponível"
  view_repository: "Ver repositório"
  local_projects: "Projetos locais"
  view_project: "Ver projeto"

empty:
  title: "Nenhum resultado encontrado"
  subtitle: "Tente ajustar sua busca ou filtro para encontrar o que procura."
  button_text: "Buscar novamente"

error:
  default_header: "Ops… Você encontrou uma página de erro"
  home_button: "Voltar para o início"

search:
  placeholder: "Buscar..."
```

**Override the whole file, not just the keys you care about** - Jekyll data-file precedence replaces the theme's file entirely rather than deep-merging key by key, so a partial override loses the keys you didn't repeat (they'll just fall back to the include's own hardcoded English default, not silently break, but you'll get a mix of translated and English strings if you're not careful).

## `_data/i4y-errors.json`

Per-error-code copy for `layout: error` pages, keyed by the string value you put in a page's `page-error` front matter:

```json
{
  "400": { "title": 400, "description": "Desculpe, mas sua requisição contém erro de sintaxe e não pôde ser processada" },
  "401": { "title": 401, "description": "Desculpe, mas você não está autorizado a acessar esta página" },
  "403": { "title": 403, "description": "Desculpe, mas você não tem permissão para acessar esta página" },
  "404": { "illustration": "not-found.svg", "title": 404, "description": "Desculpe, mas a página que você procura não foi encontrada" },
  "500": { "title": 500, "description": "Desculpe, mas nosso servidor encontrou um erro interno" },
  "503": { "title": 503, "description": "Desculpe, mas nosso serviço está indisponível no momento" },
  "maintenance": { "illustration": "computer-fix.svg", "header": "Em manutenção temporária", "description": "Desculpe o transtorno, estamos realizando uma manutenção no momento. Voltaremos em breve!" }
}
```

`illustration` values reference the theme's own bundled SVGs in `_data/i4y-illustrations.json` (`not-found.svg`, `computer-fix.svg`, ...) - keep the same filenames unless you're also overriding that file.

## What's *not* covered by this mechanism

Anything hardcoded directly into an include's markup rather than read from `_data/i4y-strings.yml` isn't translatable this way - for example, the "Repository Stats" icons (Stars/Watchers/Forks/Issues) render as icons with a `title`/`aria-label` tooltip pulled from `i4y-strings.yml`, but static labels you write yourself in your own pages (page titles, button text you hardcode in your own `pages/*.html`) are just your own content - write them in whatever language your site is in.
