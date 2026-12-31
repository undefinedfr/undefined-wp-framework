# Undefined WP Framework — Complete Reference

> Agent-oriented knowledge base for `undefinedfr/undefined-wp-framework` (v2.3.3).
> `README.md` next to this file is the hand-written API doc; **this file is the exhaustive one**:
> it documents actual behaviour read from the source, including gotchas the README omits.
>
> Companion document: `THEME.md` at the theme root, which covers the theme layer built on top.

---

## 1. What this is

A small MVC-ish layer over WordPress + **Timber 2 / Twig**. It is *not* a full framework: it
provides auto-loading conventions, base classes, and a controller/router pair. WordPress stays
in charge of the request lifecycle; the framework hooks into it.

**Hard dependencies** (`composer.json`):

| Package | Constraint | Role |
|---|---|---|
| `timber/timber` | `^2.0` | Twig templating, `Timber\Post`, `Timber\Term`, `ImageHelper` |
| `vinkla/extended-acf` | `^14.2` | Fluent PHP builders for ACF field groups |

ACF (Pro) itself is **not** a Composer dependency — it is expected as a WordPress plugin. Blocks
and field groups degrade silently when it is absent (`class_exists( 'acf_field' )` guards).

**License**: GPL-3.0-or-later. **Author**: Nicolas RIVIERE — undefined.fr.

### Namespace & autoloading

Root namespace is `Undefined\Core\`, PSR-4 mapped to `src/`. Two autoloaders coexist:

1. **Composer** (`vendor/autoload.php`) — PSR-4 `Undefined\Core\` → `src/`, plus a `files`
   entry that always loads `src/Functions.php`.
2. **`autoload.php`** at the package root — a hand-rolled `spl_autoload_register` that resolves
   `Undefined\Core\*` to `src/*.php` and *skips* anything under `Plugins\`.

`composer.json` excludes `src/Plugins/`, `src/Block/`, `src/PostType/`, `src/Taxonomy/` from the
classmap. In practice the theme requires **both** autoloaders:

```php
require_once __DIR__ . '/vendor/autoload.php';
require_once __DIR__ . '/vendor/undefinedfr/undefined-wp-framework/autoload.php';
```

> In the boilerplate theme only `vendor/autoload.php` is required from `functions.php`; the
> Composer PSR-4 map covers everything actually used, so the second line is optional there.

---

## 2. Source map

```
src/
├── Functions.php              # global abstract class Functions (NO namespace)
├── helpers.php                # app() global helper
├── App.php                    # abstract singleton base
├── Actions.php                # action-hook registrar
├── Filters.php                # filter-hook registrar
├── Ajax.php                   # admin-ajax dispatcher
├── Commands.php               # WP-CLI command loader
├── Blocks.php                 # block discovery (2 strategies)
├── CustomPostTypes.php        # CPT discovery + register
├── CustomTaxonomies.php       # taxonomy discovery + register
├── Templating.php             # template_redirect, body_class, Twig namespaces
├── Router.php                 # rewrite rules + controller dispatch
├── Request.php                # Symfony-like Request (createFromGlobals)
├── Assets/Assets.php          # wp_enqueue_* + hash.json cache busting
├── Block/Block.php            # ACF block base class (Timber render)
├── Controllers/AbstractController.php   # base controller + template cascade
├── Helpers/HookHelper.php     # add_action/add_filter from array maps
├── Helpers/UserHelper.php     # thin WP_User wrapper
├── Images/Image.php           # add_image_size + centered upscale crop
├── Loaders/Loader.php         # directory → class instance loader
├── Mails/Mail.php             # fluent wp_mail + Twig templates
├── PostType/PostType.php      # CPT base (extends Timber\Post)
├── Request/{ParameterBag,HeaderBag,ServerBag}.php
├── Security/Security.php      # disables /wp/v2/users REST routes
└── Taxonomy/Taxonomy.php      # taxonomy base (extends Timber\Term)
```

**Nothing here self-boots.** The framework exposes classes; the theme instantiates them (see
`THEME.md` §Boot sequence). There is no service container — wiring is manual in `App::__construct()`.

---

## 3. The Loader — the convention that drives everything

`Undefined\Core\Loaders\Loader` turns a directory of PHP files into instantiated objects, under
the assumption that **file name == class name** and that the class lives in `\App\{Type}\`.

```php
$loader = new Loader();
$loader->setType( 'PostType' )                                  // namespace segment
       ->setAll( get_template_directory() . '/app/PostType/' )  // scan dir
       ->loadAll();                                             // require + instantiate
```

### Mechanics (`_getClasses()` / `load()`)

- `scandir()` the path, skipping `['.', '..', 'Loader.php']` by default.
- Each remaining file `Foo.php` is keyed as `\App\{Type}\Foo` → absolute path.
- `setAll()` only **registers** the map. `loadAll()` then `require_once`s each file and does
  `new $classname()`, re-keying the entry under the **short** class name (`Foo`).
- `get( 'Foo' )`, `getAll()`, `set()`, `remove()` round out the API.

### Consequences you must respect

| Rule | Why |
|---|---|
| One class per file, file named exactly after the class | `_getClasses()` derives the FQCN from the filename |
| Class must sit in `\App\{Type}\` namespace | hard-coded `'\App\\' . $this->_type . '\\'` prefix |
| Class must be instantiable with **zero constructor args** | `new $classname()` |
| `setAll()` without `loadAll()` leaves *paths*, not objects | `CustomPostTypes` / `CustomTaxonomies` do exactly this on purpose — they only need the FQCN to call static `register()` on `init` |
| An empty `.php` file (e.g. `app/PostType/Sample.php` containing only `<?php`) is harmless | the `class_exists()` guards skip it |

There is a kebab-case fallback in the **theme's** autoloader (`app/autoload.php`), not in the
Loader — see `THEME.md`.

---

## 4. Hooks: `Actions`, `Filters`, `HookHelper`

`HookHelper` registers WordPress hooks from a declarative array. Both `Actions` and `Filters`
extend it and call `setActionsList()` / `setFiltersList()` in their constructor against `$_hooks`.

### Declaration format

```php
protected $_hooks = [
    // short form: method => hook name (priority 10, 1 arg)
    'setupTheme'  => 'after_setup_theme',

    // long form
    'loadScripts' => [
        'hook'            => 'wp_enqueue_scripts',
        'priority'        => 20,   // default 10
        'accepted_args'   => 1,    // default 1
        'remove_on_admin' => true, // skip registration when is_admin()
    ],
];
```

### The `theme_` prefix — non-negotiable

The callback registered is **`theme_{key}`**, never `{key}`:

```php
'setupTheme' => 'after_setup_theme'   →   public function theme_setupTheme() {}
```

Forgetting the prefix produces a silent no-op (WordPress calls a non-existent method only when
the hook fires, so it may surface as a fatal later). This applies to `Actions`, `Filters`, and any
class extending `HookHelper` directly (the theme does this for `Assets\BlockAssets` and
`Plugins\Gutenberg`).

Callbacks are registered by reference (`[ &$class, ... ]`), so mutating `$this` state before the
hook fires is visible to the callback.

---

## 5. Custom Post Types

`Undefined\Core\PostType\PostType` **extends `Timber\Post`**. That single fact explains the design:
a CPT class is simultaneously the registration descriptor *and* the Timber model returned for
posts of that type.

### Contract

```php
namespace App\PostType;

use Undefined\Core\PostType\PostType;

class Testimony extends PostType {
    public static function getPostType(): string { return 'testimony'; }

    protected static function getPostTypeConfig(): array {
        return [
            'pluriel'      => 'Témoignages',
            'singulier'    => 'Témoignage',
            'feminin'      => 0,
            'supports'     => [ 'title', 'editor', 'thumbnail' ],
            'taxonomies'   => [],
            'menu_icon'    => 'dashicons-format-quote',
            'rewrite'      => self::getPostType(),
        ];
    }

    // optional
    public static function onSavePost( $post_id ): void { /* ... */ }
}
```

`register()` throws if `getPostType()` is empty or still `'post'`.

### Config keys (all optional, merged with `wp_parse_args`)

| Key | Default | Notes |
|---|---|---|
| `singulier` | `ucfirst($postType)` | French singular label |
| `pluriel` | `singulier` + `s` (unless already ends in `s`) | French plural label |
| `feminin` | `false` | Drives French gendered labels (`une`, `nouvelle`, `aucune`…) |
| `public` | `true` | |
| `publicly_queryable` | `true` | |
| `show_ui` | `true` | |
| `show_in_rest` | `true` | Required for Gutenberg |
| `show_in_menu` | `true` | |
| `query_var` | `true` | |
| `hierarchical` | `false` | Derived from `! empty()` |
| `has_archive` | `true` (or `rewrite['slug']` when `rewrite` is an array) | |
| `menu_position` | `5` | |
| `menu_icon` | `null` | Dashicon or SVG |
| `capability_type` | `'post'` | |
| `supports` | `title, editor, excerpt, trackbacks, custom-fields, comments, revisions, thumbnail, author, page-attributes` | Very broad — override it |
| `taxonomies` | `['post_tag', 'category']` | Override with `[]` to detach |
| `rewrite` | `$postType` | String → `['slug' => …]`, or pass a full array |

Labels are generated in **French** and passed through `__()` with no text domain, so they are not
practically translatable — this is a French-first framework.

### What `CustomPostTypes` wires up

For each discovered class, on `init` priority `0`:

1. `register()` → `register_post_type()`.
2. `timber/post/classmap` filter → maps the post type slug to the class, so
   `Timber::get_post()` returns **your** class. This is why CPT classes can carry domain methods
   usable straight from Twig.
3. If `onSavePost()` exists, binds it to `acf/save_post` when ACF is active, otherwise plain
   `save_post`.
   - Priority: `apply_filters( 'undfnd_cpt_save_post_priority', 10, $post_type )`
   - Args: `apply_filters( 'undfnd_cpt_save_post_accepted_args', $acf ? 1 : 3, $post_type )`
   - The callback guards on `get_post_type( $post_id )` matching, so it is safe to be loose.

> `acf/save_post` fires **after** ACF has written its meta — that is what makes patterns like
> "derive the post title from an ACF field" work (see `Testimony::onSavePost`).

---

## 6. Taxonomies

`Undefined\Core\Taxonomy\Taxonomy` **extends `Timber\Term`**, mirroring the CPT design.

```php
namespace App\Taxonomy;

use Undefined\Core\Taxonomy\Taxonomy;

class SolutionCategory extends Taxonomy {
    public static function getTaxonomy(): string { return 'solution_category'; }

    protected static function getTaxonomyConfig(): array {
        return [
            'name'       => 'Catégorie',
            'pluriel'    => 'Catégories',
            'feminin'    => true,
            'post_types' => [ 'solution' ],
        ];
    }

    public static function onSaveTerm( $term_id, $tt_id, $update, $args ): void { /* ... */ }
}
```

`register()` throws if the taxonomy is empty, `'category'`, or `'post_tag'`.

| Key | Default |
|---|---|
| `name` | `ucfirst($taxonomy)` (singular) |
| `pluriel` | `name` + `s` |
| `feminin` | `false` |
| `hierarchical` | `true` |
| `show_ui` / `show_in_rest` / `query_var` / `show_admin_column` | `true` |
| `post_types` | `['post', 'page']` |
| `rewrite` | `['slug' => $taxonomy]` |

`CustomTaxonomies` registers on `init` priority `0` and binds `onSaveTerm()` to
`saved_{taxonomy}` (priority 10, 4 args) when present.

> **Asymmetry with CPTs**: taxonomies are **not** added to `timber/term/classmap`. A
> `Timber::get_term()` returns a plain `Timber\Term`, not your subclass. Don't put domain logic
> on taxonomy classes expecting it to be reachable from Twig.

---

## 7. Gutenberg blocks

### Two discovery strategies, both active

`Undefined\Core\Blocks` runs both in its constructor:

| Strategy | Path | Filter | Mechanism |
|---|---|---|---|
| **Legacy, class-based** | `app/Block/` (uppercase, singular) | `undfnd_acf_blocks_path` | `Loader` with type `Block` → `\App\Block\{ClassName}` |
| **Timber-style, folder-based** (preferred) | `app/blocks/` (lowercase, plural) | `undfnd_gutenberg_blocks_path` | `loadTimberBlocks()` — see below |

`loadTimberBlocks()` globs directories, requires `{dir}/{dirname}.php`, converts the kebab-case
folder name to PascalCase, then tries these namespaces (filterable via `undfnd_block_namespaces`):

```
App\Blocks\{PascalName}\{PascalName}   ← the convention
App\Block\{PascalName}
{PascalName}                            ← global namespace
```

> **PHP class names are case-insensitive**, which is why `app/blocks/faq/faq.php` can declare
> `class FAQ` inside `namespace App\Blocks\Faq` and still be found as `App\Blocks\Faq\Faq`.
> Don't rely on this deliberately, but know it when reading existing blocks.

`Blocks::getBlocks()` returns the legacy `Loader`; `Blocks::getAll()` returns a flat array of
**both** sets of instances. The theme uses `getAll()` to build the `allowed_block_types_all`
allow-list — a block missing from `getAll()` is invisible in the editor even if registered.

### Recommended block folder

```
app/blocks/hero/
├── block.json      # WP metadata (apiVersion 3, name "acf/hero", style "file:./hero.css")
├── hero.php        # class Hero extends Undefined\Core\Block\Block
├── hero.twig       # template
├── hero.scss       # source styles
├── hero.css        # COMPILED, sits next to the source (block.json loads it) — never edit
├── hero.src.js     # optional source JS
├── hero.min.js     # optional compiled JS
├── hero.jpg        # optional editor preview image (empty-state placeholder)
└── icon.svg        # optional inline SVG icon
```

### `Block` lifecycle

Constructor, in order:

1. `detectBlockDir()` — sets `$blockDir` if `app/blocks/{$this->name}` exists.
2. `loadBlockJson()` — merges `block.json`. **PHP properties already set win** for `title` and
   `description`; `category`, `keywords`, `supports` are taken from JSON when non-empty;
   `acf.mode` overrides `$mode`.
3. `$this->title = __( $this->title, 'blok_lang' )` — note the hard-coded text domain.
4. `loadIcon()` — first existing path wins, from `undfnd_block_icon_paths`:
   `{blockDir}/icon.svg`, then
   `public/assets/images/icons/gutenberg-icons/{name}.svg`.
   The file **contents** become `$icon` (inline SVG), so a Dashicon string is only used as fallback.
5. `setTemplatePath()` — `{name}/{name}.twig` if it exists in `$blockDir`, else
   `apply_filters( 'undfnd_gutenberg_bloc_template', 'components/{name}.twig', $name )`.
6. If ACF is present: `_setGroupField()`, then `acf/init` → `registerGroupField()`.
7. `acf/init` → `registerBlock()` → `acf_register_block_type()`.

### Overridable members

| Member | Purpose |
|---|---|
| `$name` | Block slug. **Required** — drives `acf/{name}`, folder lookup, template, icon |
| `$title`, `$description`, `$category` (`'custom'`), `$icon` (`'slides'`), `$mode` (`'preview'`), `$keywords`, `$supports` | Registration metadata |
| `$groupField` | ACF field-group array (`['fields' => [...]]`) |
| `_setGroupField()` | Build `$groupField`. **Always call `parent::_setGroupField()` last** — it fills in a default `title` (`'[Bloc] ' . $title`) and `location` (`Location::where('block', 'acf/' . $name)`) |
| `getExampleData(): array` | Data injected into `example.attributes.data` for the editor preview |
| `getContext( array $block, bool $is_preview, int $post_id ): array` | Extra Twig context (merged *over* nothing — see render order below) |
| `_prepareBlock( $block, $post_id )` | Legacy alias for `prepareBlock()`. **This is the hook blocks actually use** to resolve Relationship IDs into Timber posts, fall back to the featured image, etc. Call `parent::_prepareBlock()` first |

### `prepareBlock()` — ACF value normalisation

Rewrites `$block['data']` so Twig sees clean field names:

- Keys starting with `_` (ACF metadata like `_title => field_abc`) are dropped.
- For each key, `get_field_object( $key )` is consulted:
  - type `clone` → its value array is **merged up** into `data` (flattening clone groups);
  - otherwise → `data[ $acfObj['name'] ] = $acfObj['value']` (formatted value, not raw meta).
- If `get_field_object()` returns nothing, the raw value is kept as-is.
- Result passes through `undfnd_block_prepared`.

> This is why block templates read `block.data.title` and not `block.data.field_abc123`, and why
> Relationship fields configured with `->format('id')` arrive as plain ID arrays ready for
> `Timber::get_posts()`.

### Render

```php
render( $block, $content, $is_preview, $post_id )
  → $block = _prepareBlock( $block, $post_id )
  → $context = getContext( $block, $is_preview, $post_id )
  → renderTemplate( $block, $context, $is_preview )
```

`renderTemplate()`:

- Computes `$hasData` by recursively filtering empties out of `$block['data']`, **ignoring the
  `hn` key** (a heading-level select is never meaningful content on its own).
- If `! $hasData && is_admin()` → renders the placeholder
  `apply_filters( 'undfnd_block_preview_template', 'layout/gutenberg-preview.twig', $block, $this )`
  with `{ image: $this->name }`, and returns. This is the "empty block shows a screenshot in the
  editor" behaviour.
- Otherwise `Timber::render( $this->templatePath, array_merge( ['block' => …, 'is_preview' => …], $context ) )`.

> **Context precedence**: `block` and `is_preview` are the base array and `$context` is merged
> **over** them, so `getContext()` returning a `block` key would clobber the block itself. Use
> distinct keys.

### Registration args

```php
[
  'name', 'title', 'description', 'category', 'icon', 'mode',
  'keywords'        => array_merge( [ $this->name ], $this->keywords ),
  'render_callback' => [ $this, 'render' ],
  'enqueue_style'   => $assets['style'],
  'enqueue_script'  => $assets['script'],
  'supports'        => array_merge( [ 'align' => false, 'anchor' => true, 'jsx' => true ], $this->supports ),
  'example'         => [ 'attributes' => [ 'mode' => 'preview', 'data' => $this->getExampleData() ] ],
]
```
filtered through `undfnd_block_args`, then `acf_register_block_type()`.

`getAssets()` (filter `undfnd_block_assets`) resolves, for Timber-style blocks:
`{blockDir}/{name}.css`, and `{name}.min.js` preferred over `{name}.js`, converted from path to
URI. Legacy blocks look in `public/blocks/{name}.css|.js`.

> In practice the theme sets `"style": "file:./hero.css"` in `block.json` **and** has a
> `BlockAssets` layer that conditionally enqueues per-block CSS only on pages where the block is
> present. See `THEME.md`.

---

## 8. Controllers & Router

### Request flow

```
URL
 └─ Router::customRewriteRule()  (init)        → add_rewrite_rule per declared rule
 └─ Router::registerQueryVars()  (query_vars)  → undfd_template, undfd_section
 └─ Router::instanceController() (template_include, prio 99)
      ├─ is_admin()            → bail, return $template
      ├─ no undfd_template     → bail, return $template
      ├─ Controllers/{Name}Controller.php exists
      │     → require + $undfdApp->setController( new $name( $undfd_section ) )
      │     → return NULL (template_include returns null ⇒ WP loads nothing; the
      │        controller already echoed via Timber::render in its constructor)
      └─ else                  → return $template
 └─ Templating::templateRedirect() (template_redirect)
      → include template-{tpl}.php if present, then exit
```

Controller class name derivation: `undfd_template` → kebab/snake to PascalCase →
`+ 'Controller'`. So `my-account` → `MyAccountController`.

> **Two parallel entry points.** Besides the Router, the theme's **root PHP templates** boot
> controllers directly — `page.php`, `single.php`, `archive.php`, `404.php`, `search.php`,
> `home.php`, `front-page.php` each do:
> ```php
> global $undfdApp;
> require_once __PROJECTDIR__ . 'Controllers/PageController.php';
> $undfdApp->setController( new PageController() );
> ```
> That is how standard WordPress routes reach controllers. The `Router` exists for **custom
> URLs** that have no WordPress post behind them (`/account/orders`, etc.).

### Declaring routes

```php
class Router extends \Undefined\Core\Router {
    public function __construct() {
        parent::__construct();
        $this->addRule( 'account' );                              // ^account/?$
        $this->addRule( 'account', 'orders' );                    // ^account/orders/?$
        $this->addRule( 'account', 'order', [ 'order_id' => '([0-9]+)' ] );
    }
}
```

`addRule()` builds `regex` + `redirect` (`index.php?undfd_template=…&undfd_section=…`), with
`$matches[n]` for each param, and **duplicates every rule per language** for WPML
(`ICL_LANGUAGE_CODE`) or Polylang (`pll_languages_list`), prefixing the regex with the language
slug and appending `&lang=`. Rules live in `$_rules`, keyed
`{slug}[-{section}][-{paramKeys}][-{lang}]`.

Rewrite rules are added with `add_rewrite_rule( …, 'top' )` on `init` — **flush permalinks after
adding a rule**.

`Router::add_query_arg()` is a protected re-implementation of WordPress's that skips
`urlencode()`, so `$matches[1]` survives intact.

### `AbstractController`

Constructor (`$section = null`):

1. Seeds `$_SESSION['app']['notices']` if missing.
2. `_setName()` — strips the `Controller` suffix, lowercases: `SingleController` → `single`.
3. `_setSection( $section )`.
4. `_setAction()` — the **last** `/`-segment of the section with `-` removed, or `'index'`.
   `account/my-orders` → action `myorders`.
5. `$this->_queriedObject = get_queried_object()`.
6. Dispatch: if `$_POST` is non-empty and `{action}PostAction()` exists, calls that; otherwise
   `{action}Action()`. **The action runs inside the constructor** — `new FooController()` *is* the
   request handling.
7. Registers `setCustomWpTitle` on `apply_filters( 'undfnd_controller_wp_title_action', 'wp_title' )`
   (the theme redirects this to `wpseo_title` when Yoast is active) and `unsetNotices` on `shutdown`.

Public API:

| Method | Behaviour |
|---|---|
| `render( $data = [] )` | Builds context: `Timber::context()`, `menu` = `Timber::get_menu()`, `options` = `_getOptions( apply_filters('timber_default_options', $this->_options) )`; then `_setContext($data)` → `_render()` |
| `isCurrentRoute( $route )` | Compares against `"{name}/{section}"` |
| `getName()`, `getSection()`, `getAction()` | |
| `getNotices()` / `unsetNotices()` | Session flash messages |
| `getUrl( $url )` | Absolute-izes a path via `get_site_url()` unless already `http(s):` |
| `setCustomWpTitle()` | Returns `$this->_title` |

Protected API:

| Method | Behaviour |
|---|---|
| `_setData( array $data, bool $merge = true )` | Accumulates into `$this->data` (merge by default) |
| `_setTitle( $title )` | `__()`-wrapped page title |
| `_redirect( $url )` | `wp_redirect( getUrl($url) ); exit;` |
| `_addNotice( $type = 'success', $message, $dismissible = false, $auto_dismissible = false )` | Pushes onto `$_SESSION['app']['notices']` |

`_setContext()` sets `context['id'] = "{name}/{action}"`, then adds `post` / `posts` / `page` from
`Timber::get_posts()` depending on `is_single()` / `is_archive()` / `is_page()`, then merges
`apply_filters( 'timber_global_context_data', $this->data )`, then merges the `$data` argument.

> **Merge order gotcha**: `$this->context = array_merge( $data, $this->context )` — the Timber
> context wins over the `$data` passed to `render()`. To override a context key, set it through
> `_setData()` (which goes through `timber_global_context_data`) rather than `render( [...] )`.

### Template cascade (`_render()`)

Base name = controller name, `+ '-' . $action` when action ≠ `index`, `+ '-' . $section` when the
section is meaningful and differs from the action. Candidates are pushed in this order and handed
to `Timber::render( $templates, $context )` (first existing wins):

| Context | Candidates (in order) |
|---|---|
| single + CPT | `{base}-{ID}.twig`, `{base}-{post_type}.twig` |
| search | `search-paged.twig` (if paged), `search.twig` |
| archive (not tax/cat/author) | `archive-{pt}-paged.twig`, `archive-paged.twig` (if paged), `{base}-{pt}.twig`, `archive-{pt}.twig`, `archive.twig` |
| category | `category-{tax}-{slug}-paged.twig`, `category-{slug}-paged.twig`, `category-paged.twig` (if paged), `category-{tax}-{slug}.twig`, `{base}-{slug}.twig`, `category-{tax}.twig`, `category.twig` |
| any taxonomy | `taxonomy-paged.twig`, `taxonomy-{slug}-paged.twig`, `taxonomy-{tax}-{slug}-paged.twig` (if paged), `taxonomy-{tax}-{slug}.twig`, `{base}-{slug}.twig`, `taxonomy-{tax}.twig`, `taxonomy.twig` |
| page with page-template | `{base}-{template}.twig`, `{template}.twig` |
| author | `author-…-paged.twig` (if paged), `author-{login}.twig`, `author-{ID}.twig`, `author.twig` |
| always last | `{base}.twig` |
| password-protected post | every candidate above is rewritten `.twig` → `-password.twig` |

It also sets `context['post_type']` / `context['taxonomy']` where relevant.

### `_getOptions()` — read before you trust it

Loads `wp_options` rows matching the requested keys **or** `options_{lang}%{key}` (the ACF options
-page convention), strips the `options_` prefix, and exposes them as `context.options`.

Known issues, documented rather than fixed:

- The transient guard is `get_transient( 'value' )` — a literal, so it effectively never hits;
  the result is written to `{lang}options_cache` which is never read back. **The query runs on
  every render.**
- `LIKE` patterns are interpolated via `$wpdb->prepare( "OR option_name LIKE '%s'", … )` — the
  `%` characters are inside the pattern string, not escaped placeholders.
- WPML branch calls `is_plugin_active()` without guaranteeing `wp-admin/includes/plugin.php` is
  loaded.

Prefer the theme's `get_option( 'field' )` Twig function (ACF-backed) for new work; keep
`context.options` for keys already declared in `Filters::$_options`.

### Sessions

`AbstractController` reads and writes `$_SESSION` directly and **never calls `session_start()`**.
Neither does the framework nor the boilerplate theme. Unless PHP's `session.auto_start` is on or a
plugin starts the session, `_addNotice()` / `getNotices()` silently do nothing. If you need flash
notices, start the session yourself (e.g. an `Actions` entry on `init`).

---

## 9. Request

A trimmed Symfony-style `Request`. Instantiated once by the theme as
`Request::createFromGlobals()` and reachable as `$undfdApp->getRequest()` (also injected into the
Twig context as `request` by the theme's `timber_global_context_data`).

```php
$request->query      // $_GET      (ParameterBag)
$request->request    // $_POST     (ParameterBag)
$request->attributes // route attrs(ParameterBag)
$request->cookies    // $_COOKIE   (ParameterBag)
$request->files      // $_FILES    (ParameterBag)
$request->server     // $_SERVER   (ServerBag)
$request->headers    // derived    (HeaderBag)
$request->session    // $_SESSION  (ParameterBag)

$request->get( 'key', $default );   // attributes → query → request → session
$request->getContent( $asResource = false );
$request->getQueryString();
$request->getRequestFormat( 'html' ) / setRequestFormat();
$request->getETags();
$request->duplicate(...); $request->overrideGlobals();
```

### `ParameterBag` — sanitising accessors

Beyond `all()`, `keys()`, `get()`, `set()`, `has()`, `remove()`, `replace()`, `add()`, `filter()`,
`count()`, `getIterator()`:

| Method | Sanitiser |
|---|---|
| `getInt`, `getBoolean` | cast / `FILTER_VALIDATE_BOOLEAN` |
| `getAlpha`, `getAlnum`, `getDigits` | regex strip |
| `getText` | `sanitize_text_field` |
| `getTextarea` | `sanitize_textarea_field` |
| `getEmail` | `sanitize_email` |
| `getUrl` | `esc_url_raw` |
| `getFilename` | `sanitize_file_name` |
| `getKey` | `sanitize_key` |
| `getSlug` | `sanitize_title` |

Use these for form handling in `*PostAction()` methods instead of touching `$_POST`.

---

## 10. Ajax

```php
namespace App;

use Undefined\Core\Ajax as CoreAjax;

class Ajax extends CoreAjax {
    protected $_ajaxFunctions = [ 'submit_contact_form' ];

    public function submit_contact_form() {
        check_ajax_referer( 'undefined_ajax_nonce', 'nonce' );
        // ...
        wp_send_json_success( [ 'message' => 'OK' ] );
    }
}
```

The base constructor bails unless **all** of these hold: `DOING_AJAX` is true,
`$GLOBALS['pagenow'] === 'admin-ajax.php'`, and `is_ajax` is present in `$_GET` or `$_POST`.
Then, if `$_REQUEST['action']` is in `$_ajaxFunctions`, it registers `wp_ajax_{fn}` **and**
`wp_ajax_nopriv_{fn}` for every entry; otherwise it answers
`wp_send_json_error( 'So about cheating?' )`.

So client calls must include the `is_ajax` flag:

```js
fetch( args.ajax_url + '?is_ajax=1', {
  method: 'POST',
  headers: { 'Content-Type': 'application/x-www-form-urlencoded' },
  body: new URLSearchParams({
    action: 'submit_contact_form',
    nonce:  args.ajax_nonce,      // from wp_localize_script, see §11
  }),
} );
```

`_uploadFiles()` is a helper that pushes every `$_FILES` entry through
`\Functions::upload_file()` and answers `wp_send_json_success( $files )`.

Every handler is public to logged-out users (`nopriv`). **Always** `check_ajax_referer()` and
check capabilities yourself.

> The boilerplate theme **overrides the constructor entirely** (dropping the `is_ajax` requirement
> and the error branch) and uses `$_projectAjaxFunctions`. Read the theme's `app/Ajax.php` before
> assuming base behaviour.

---

## 11. Assets

`Undefined\Core\Assets\Assets` enqueues from two declarative arrays and resolves filenames
through a hash manifest.

```php
protected $_scripts = [
    'scripts' => [
        'handle'   => 'theme',
        'filename' => 'theme.js',   // key looked up in hash.json
        'deps'     => [],
        'version'  => '1.0.0',
        'infooter' => false,
        'args'     => [ /* wp_localize_script data */ ],
    ],
];
protected $_styles = [
    'theme' => [ 'handle' => 'theme', 'filename' => 'theme.css', 'deps' => [], 'version' => '1.0.0' ],
];
```

Base path is `get_stylesheet_directory_uri() . '/public/assets/'`. Hooks both `appScriptsInit`
and `appStylesInit` onto `wp_enqueue_scripts`.

- **Scripts** are skipped entirely when `is_admin()`, and `jquery` is force-enqueued first.
- `$_scripts['scripts']['args']` is pre-populated by the base constructor with
  `site_url`, `ajax_url`, `template_url`, `ip`, `admin_user`, `ajax_nonce`
  (`wp_create_nonce('undefined_ajax_nonce')`), then localised under the object name
  `apply_filters( 'undfnd_assets_{handle}_object_name', 'args' )` → `window.args` by default.
- **Styles** are enqueued in admin too.

### `hash.json` cache busting

`_getPathAssetHash( $asset )` reads `apply_filters( 'undfnd_hash_assets_path', get_stylesheet_directory() . '/public/assets/hash.json' )`
and maps `filename` → hashed path. Missing key ⇒ falls back to `{extension}/{filename}`
(`theme.css` → `css/theme.css`). The manifest is produced by `webpack-assets-manifest`.

---

## 12. Mail

Fluent `wp_mail` wrapper that renders Twig templates.

```php
use Undefined\Core\Mails\Mail;

Mail::init()
    ->to( 'client@example.com' )          // string|array
    ->cc( '…' )->bcc( '…' )
    ->from( 'Site <noreply@example.com>' )
    ->subject( 'Commande #{{ order_id }}' )   // mustache-interpolated, NOT Twig
    ->template( 'emails/order.twig', [ 'order_id' => 123, '_html_content' => '<b>raw</b>' ] )
    ->attach( '/abs/path/invoice.pdf' )
    ->sendAsHTML( true )
    ->send();
```

- `send()` throws if there is no recipient or no template.
- Globals always available in the template: `blogname`, `home_url`, `stylesheet_uri`,
  `blogdescription`.
- **Escaping rule**: `render()` runs `esc_html()` over every variable **whose key does not
  contain `_html_`**. To pass markup through, name the key accordingly (e.g. `_html_content`).
  Note the check is `strpos( $key, '_html_' ) === false`, so `_html_content` works but
  `html_content` does not.
- `subject()` is interpolated by `parseAsMustache()` (regex `{{ var }}` replacement, scalars
  only) — it is not a Twig render.
- `sendAsHTML` defaults to **true** and sets `wp_mail_content_type` via the `HTMLFilter` callback.
- Headers are assembled by hand in `buildHeaders()` (`Bcc:`, `Cc:`, `From:`), each line with a
  trailing space before `\r\n`.

---

## 13. WP-CLI commands

`Undefined\Core\Commands` returns immediately unless `WP_CLI` is defined, then loads
`app/Command/` through the `Loader` (type `Command`) and registers each instance:

```php
\WP_CLI::add_command( $class->name, 'App\Command\\' . $className );
```

So a command class needs a public `$name` and methods become sub-commands. Doc-blocks follow the
standard WP-CLI synopsis format.

```php
namespace App\Command;

class ImportCommand {
    public $name = 'import';
    /**
     * ## OPTIONS
     * [--file=<file>]
     * : CSV file
     */
    public function products( $args, $assoc_args ) { \WP_CLI::success( 'done' ); }
}
```
→ `wp import products --file=data.csv`

> Because the `Loader` instantiates classes, a command extending `WP_CLI_Command` is fine, but it
> must still be constructible with no arguments.

---

## 14. Templating

`Undefined\Core\Templating` (instantiated by the theme) registers three things:

| Hook | Callback | Effect |
|---|---|---|
| `template_redirect` | `templateRedirect` | If `undfd_template` is set, includes `template-{tpl}.php` from the theme root and `exit`s. `{tpl}` = `{template}` + `--{section}` with `/` → `--` |
| `body_class` | `customBodyClasses` | Adds `page-template-{undfd_template}` and `page-sub-template-{section}` |
| `timber/loader/loader` | `registerTwigNamespaces` | Adds `app/blocks` as the Twig namespace `@blocks` |

The theme additionally sets, in `functions.php`:

```php
Timber::$dirname   = [ 'templates', 'views', 'app/blocks' ];
Timber::$autoescape = false;   // ⚠ output is NOT escaped by default
```

`Timber::$autoescape = false` is why templates use `| raw` sparingly and `| strip_tags` /
`| escape` deliberately — treat every interpolation of user content as a potential XSS site.

---

## 15. Images

`Undefined\Core\Images\Image` registers `add_image_size()` for each entry of `$_imageSizes`
(default: `big_thumbnail` 100×100 cropped) and filters `image_resize_dimensions` with
`image_crop_dimensions()`.

That filter replaces WordPress's crop maths so that **upscaling is allowed** and the crop is
always centred: it computes `max( $new_w/$orig_w, $new_h/$orig_h )` as the size ratio and centres
`$s_x` / `$s_y`. Returns `null` when `$crop` is falsy, handing control back to WordPress.

```php
protected $_imageSizes = [
    [ 'name' => 'card', 'width' => 400, 'height' => 230, 'crop' => true ],
];
```

For front-end image output the theme does **not** rely on registered sizes — it resizes on demand
through Timber's `ImageHelper` (`| resize`, `| towebp`) inside `templates/layout/image.twig`.
See `THEME.md` §Images.

---

## 16. Security

`Undefined\Core\Security\Security` filters `rest_endpoints` and, for users lacking `edit_posts`,
removes `/wp/v2/users` and `/wp/v2/users/(?P<id>[\d]+)` to block user enumeration.

The theme extends this substantially (author-query kill switch, generic login errors, xmlrpc off,
`DISALLOW_FILE_EDIT`, generator removal) — see `THEME.md`.

---

## 17. App singleton & `app()`

```php
abstract class App {
    public static function getInstance(): static;   // lazily news static()
    public static function resetInstance(): void;   // for tests
    private function __clone(): void;               // cloning blocked
    public function __wakeup(): void;               // throws
}
```

`src/helpers.php` defines a global `app()` returning `\App\App::getInstance()` — i.e. the helper
is hard-wired to the **theme's** `App` class, not to the framework's abstract one.

> `self::$instance` is declared `private static ?self` on the base class, so it is **shared across
> all subclasses**. With more than one `App` subclass in a project, the first one instantiated wins.
> One `App` per theme.

---

## 18. Global `Functions` class

`src/Functions.php` declares `abstract class Functions` in the **global namespace** (loaded via
Composer's `files`). The theme extends it as `AppFunctions`, and the call convention is
`\AppFunctions::method()`.

| Method | Notes |
|---|---|
| `get_post_level_by_post_id( $postID )` | `count( get_post_ancestors() )` |
| `get_slug_by_post_id( $postID )` | `post_name` |
| `get_gravatar_url( $email, $s, $d, $r )` / `get_gravatar_img(...)` | `$img = true` wraps in `<img>` with `$atts` |
| `truncated( $string, $width, $pad = '...' )` | `wordwrap`-based, byte-oriented (not multibyte-safe) |
| `get_date_ago( $datetime, $full = false )` | "x minutes ago" — English strings, `DateTime` referenced unqualified so it resolves to the global class |
| `upload_file( $name )` | `wp_handle_upload` on `$_FILES[$name]`; on error calls `wp_send_json_error()` (i.e. it terminates) |
| `upload_media( $post_id, $file )` | `wp_insert_attachment` + `wp_generate_attachment_metadata` |

---

## 19. Filter & action reference

### Blocks

| Hook | Args | Purpose |
|---|---|---|
| `undfnd_acf_blocks_path` | `$path` | Legacy `app/Block/` directory |
| `undfnd_gutenberg_blocks_path` | `$path` | Timber-style `app/blocks/` directory |
| `undfnd_block_namespaces` | `$namespaces` | Class-resolution candidates |
| `undfnd_block_icon_paths` | `$paths, $block` | Icon lookup order |
| `undfnd_block_assets` | `$assets, $block` | `['style' => uri|null, 'script' => uri|null]` |
| `undfnd_block_args` | `$args, $block` | Final `acf_register_block_type()` args |
| `undfnd_block_prepared` | `$block, $block_obj` | After `prepareBlock()` normalisation |
| `undfnd_block_field_group` | `$group, $name` | Before `register_extended_field_group()` |
| `undfnd_block_preview_template` | `$tpl, $block, $block_obj` | Empty-block editor placeholder |
| `undfnd_gutenberg_bloc_template` | `$path, $name` | Legacy template path (`components/{name}.twig`) |

### CPT

| Hook | Args |
|---|---|
| `undfnd_cpt_save_post_priority` | `$priority, $post_type` |
| `undfnd_cpt_save_post_accepted_args` | `$args, $post_type` |

### Assets

| Hook | Args |
|---|---|
| `undfnd_hash_assets_path` | `$path` to `hash.json` |
| `undfnd_assets_{handle}_object_name` | `$name` for `wp_localize_script` (default `args`) |

### Templating / controllers

| Hook | Args |
|---|---|
| `timber_default_options` | `$options` — `wp_options` keys exposed as `context.options` |
| `timber_global_context_data` | `$data` — merged into every controller's Twig context |
| `undfnd_controller_wp_title_action` | `$action` — hook used for the custom page title |

### Query vars added

`undfd_template`, `undfd_section` (plus `lang` and any `addRule()` params).

---

## 20. Conventions checklist

When adding code against this framework:

- [ ] One class per file, filename == class name, inside `\App\{Type}\`.
- [ ] Zero-arg constructors for anything the `Loader` picks up.
- [ ] Hook callbacks prefixed `theme_`.
- [ ] `_setGroupField()` ends with `parent::_setGroupField()`.
- [ ] `_prepareBlock()` starts with `parent::_prepareBlock()`.
- [ ] Relationship/Image ACF fields declared `->format('id')`, resolved to Timber objects in
      `_prepareBlock()`.
- [ ] Never name an ACF field `thumbnail` or `preview` — they collide with `Timber\Post` accessors.
- [ ] `show_in_rest => true` on CPTs that need Gutenberg.
- [ ] Flush permalinks after touching `Router` rules or CPT/taxonomy rewrites.
- [ ] Remember `Timber::$autoescape = false` — escape deliberately.
- [ ] Sanitise form input through `ParameterBag` accessors.
- [ ] New block → folder in `app/blocks/{kebab-name}/` with `block.json`, PHP, Twig (+ optional
      SCSS/JS/jpg/icon). Confirm it appears in `Blocks::getAll()` or the editor allow-list will
      hide it.

---

## 21. Known rough edges

Documented so you recognise them rather than "fix" them by accident:

| Where | Issue |
|---|---|
| `AbstractController` | Uses `$_SESSION` with no `session_start()` anywhere ⇒ notices are inert by default |
| `AbstractController::_getOptions()` | Dead transient (`get_transient('value')`), unread cache key, `LIKE` interpolation, un-guarded `is_plugin_active()` |
| `AbstractController::_setContext()` | Timber context wins over `render($data)` |
| `Block::renderTemplate()` | `$context` merged over `block`/`is_preview` |
| `Block` | `__( $this->title, 'blok_lang' )` hard-codes the text domain |
| `PostType` / `Taxonomy` | French labels through `__()` with no text domain ⇒ effectively untranslatable |
| `Taxonomy` | Not registered in `timber/term/classmap` (unlike CPTs) |
| `Loader::_getClasses()` | `if ( empty( $excluded ) )` then merges into `$excluded` — unreachable branch |
| `Ajax` | Reads `$_REQUEST['action']` before checking it exists; all handlers are `nopriv` |
| `Assets` | Reads `$_SERVER['REMOTE_ADDR']` unconditionally (undefined on CLI) |
| `Functions::truncated()` | Not multibyte-safe |
| `Functions::upload_file()` | Terminates the request on error via `wp_send_json_error()` |
| `App::$instance` | `private static` on the base ⇒ shared by all subclasses |
| `Mail::render()` | Escapes unless the key *contains* `_html_` |

---

## 22. Quick start for a new feature

| Goal | Where |
|---|---|
| New Gutenberg block | `app/blocks/{name}/` — `block.json`, `{name}.php` (extends `Block`), `{name}.twig`, optional `{name}.scss` |
| New CPT | `app/PostType/{Name}.php` extending `PostType` |
| New taxonomy | `app/Taxonomy/{Name}.php` extending `Taxonomy` |
| New WP hook | add to `$_projectHooks` in `app/Actions.php` / `app/Filters.php` + `theme_` method |
| New custom URL | `addRule()` in `app/Router.php` + `app/Controllers/{Name}Controller.php` |
| New Twig function/filter | static method on `app/Twig/TwigFunctions.php` / `TwigFilters.php` (auto-registered) |
| New ajax endpoint | `app/Ajax.php` |
| New WP-CLI command | `app/Command/{Name}.php` with a public `$name` |
| Standalone feature ("plugin in the theme") | `app/Plugins/{Name}.php` — loaded eagerly by `app/local.php` |
| Design token (colour, font, size, spacing) | `theme.json` — **not** SCSS. See `THEME.md` |
