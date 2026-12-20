# Importing a WordPress export

`cmd/import-wordpress` loads a WordPress/WooCommerce shop into omni-core. It consumes **NDJSON**, not
a SQL dump, because `wp_postmeta` is EAV with PHP-serialized values: decoding that in Go would need a
PHP unserialize and a second opinion about what a product is.

## Producing the corpus

On the WordPress host:

```bash
wp eval-file export.php > corpus.ndjson
```

The exporter must scrub `wp_options`: no gateway keys, no SMTP passwords, no salts. The importer
refuses a corpus containing `AUTH_KEY`, `SECURE_AUTH_KEY`, `LOGGED_IN_KEY`, `NONCE_KEY`, or any
option named `*_secret`, `*_password`, `*_api_key`, `*_private_key`, **before** opening the database.

## Record types

| `type` | fields that matter |
|---|---|
| `term` | `id`, `taxonomy` (`product_cat` → catalogue tree, anything else → content terms), `slug`, `name`, `parent` |
| `product` | `id`, `sku`, `name`, `slug`, `price`, `sale_price`, `currency`, `status`, `stock_status`, `stock_quantity`, `category_terms[]`, `images[]`, `specs{}`, `seo_title`, `seo_description` |
| `media` | `id`, `url`, `alt`, `width`, `height`, `bytes`, `sha256`, `mime` |
| `page` | `id`, `slug`, `title`, `body_html`, `body_blocks{}`, `status`, `published_at` |
| `post` | as `page`, plus `excerpt`, `term_ids[]`, `cover_media_id` |

Field order is irrelevant; the reader only requires one object per line and a `type`.

## Running

```bash
# plan only - the default. Reads, validates, writes nothing.
import-wordpress --input corpus.ndjson --tenant-id <uuid> --database-url "$DATABASE_URL"

# apply
import-wordpress --input corpus.ndjson --tenant-id <uuid> --apply --database-url "$DATABASE_URL"
```

Flags: `--input` (`-` for stdin), `--tenant-id` (required, no default), `--apply`, `--database-url`
(defaults to `$DATABASE_URL`), `--report-dir` (default `./import-report`), `--progress-file`,
`--entities` (`catalog`, `content`).

## Exit codes

| code | meaning |
|---|---|
| 0 | finished, nothing skipped |
| 1 | failed: database, IO, or a refused corpus (secrets) |
| 2 | usage error |
| 3 | finished, but rows were skipped - read `<report-dir>/skipped.ndjson` |

## Output

- `<report-dir>/summary.json` — per entity: source / created / updated / skipped / duration. Written on
  every run, including dry runs, so the plan can be diffed against the run that follows it.
- `<report-dir>/skipped.ndjson` — one line per refused row with the reason. Created empty on a clean
  run, because "the file is absent" and "the run never got that far" must not look the same.
- `<report-dir>/progress.json` — last applied source id per entity; a re-run resumes instead of
  repeating. Only written with `--apply`: resuming from a plan that never executed would skip rows.

## Idempotency

| entity | key |
|---|---|
| product | `(tenant_id, source='wordpress', external_id=<wp id>)` |
| product category | `(tenant_id, parent_id, slug)` |
| content post / page / term / media | `(tenant_id, wp_id)` |
| product gallery | replaced wholesale, so positions never double |
| post terms | replaced wholesale, so removed tags do not linger |

A second run against unchanged input reports `created=0` for every entity and leaves row counts
identical. That is tested (`TestApplyIsIdempotent`), not assumed.

## Known limits

- Images are referenced by URL; bytes are not downloaded. A separate job owns media migration.
- The commerce path (customers, orders, order items) is out of scope until the order fields issue lands
  and a dump exists; the corpus format reserves room for it but no importer reads it.
- Comments, revisions, redirects and shortcodes are not imported.
