# Changelog

## 0.4.0

- **Breaking: requires Python 3.14.** `photo_review.review_id` now defaults to
  `uuid.uuid7()`, which the standard library has only from 3.14 on. Released as
  0.4.0 rather than 0.3.4: every consumer pins `<0.4`, so one still on 3.13
  stays on 0.3.3 instead of resolving a release it cannot install. Moving to
  0.4 means raising both its Python floor and that pin.
- An enum or domain is created in the schema it was declared in again.
  SQLAlchemy 2.1's `Table.to_metadata` applies the table's schema to the copied
  type, so `merged_metadata` rendered `CREATE TYPE alpha.provider` for an enum
  declared in `typelib` on a table in `alpha`, and `public.provider` for an
  unqualified one. `check` copies once more and compared the same moved type,
  so the two agreed and nothing reported it. Both copies now restore the
  declared schema (`keep_declared_type_schemas`).
- A domain's constraints reach the database. SQLAlchemy fixed `DOMAIN.copy()`
  (sqlalchemy/sqlalchemy#13644), and the two tests that pinned the loss now
  assert the constraints instead, as they said to. `sqlalchemy` excludes the
  releases that still drop them: measured, 2.0.55 and 2.1.4 are the first that
  keep them.
- `photo_review.review_id` is a UUIDv7 rather than a UUIDv4. UUIDv7 leads with a
  millisecond timestamp, so consecutive entries sit next to each other in the
  primary-key index. The key is generated client-side; there is no server-side
  default, so the schema — and the rendered DDL — do not change.

## 0.3.3

- A foreign key written without a schema now resolves inside its own table's
  schema when definitions are merged. A package that sets `MetaData(schema=...)`
  may write `ForeignKey("tenant.id")` without repeating the schema on every one
  of them — SQLAlchemy applies the metadata's schema within that MetaData. The
  merged MetaData holds several packages and can carry no schema of its own, so
  the copy looked the target up in the default schema and raised
  `NoReferencedTableError`. `merged_metadata` now passes `referred_schema_fn`;
  a qualified target is untouched, so a cross-package key still points where it
  says.

  `edutap.pass_builder` was the first package with intra-package keys written
  that way, and every `edutap-dbdef` command failed on it — `create`, `diff`,
  `check` and `migrate` alike. The message named the symptom rather than the
  cause: "could not find table 'tenant'" for a table declared three lines above.

## 0.3.2

- `ClusterSettings` declares `secrets_dir="/run/secrets"`, so the password arrives
  as a mounted Docker secret rather than an environment variable — the file name
  carries the prefix, `EDUTAP_DB_password`. It was every consumer's job before, and
  that is exactly how it went wrong: the VZD spooler declared it, the pass-state
  consumer and the pass backend did not, and both crash-looped on a deploy with
  `password: Field required` while the file sat mounted next to them (2026-08-27).
  Every service reaching this database takes its password this way, so the default
  belongs here — the same reasoning that moved the prefix. A missing directory
  stays harmless: pydantic-settings warns and falls back to the environment.

## 0.3.1

- Allow `edutap.data_models` 0.3.

## 0.3.0

- `ClusterSettings` reads `EDUTAP_DB_` by default. It read nothing before — each
  consumer declared its own prefix, and a shared class carrying one consumer's name
  forced every further one into a subclass whose entire content was a different
  name.

## 0.2.2 (unreleased)

- `public.pass_state` gains `issuing_service` and `schac_home_organization`, so a
  report can break issued passes down by the service that issued them and by the
  institution they were issued on behalf of. Both `varchar(64)` and nullable: rows
  already exist, and null says "not recorded for this row" rather than asserting
  something nobody checked. Written once, and only by an `edutap-action` of
  `create` -- every other action has a different producer, and a scheduled update
  has no authenticated person. The reasoning is in
  [the design record](docs/superpowers/specs/2026-08-23-issuer-columns-design.md);
  the issuing *authority* deliberately gets no column, because exactly one is
  active per deployment.

## 0.2.1

- `public.photo` gains the state `draft`: a version uploaded but not yet
  confirmed by its owner. No reviewer sees it and no row in
  `public.photo_review` mentions it. The column stays `varchar`, which is what
  its own description promised — a new state must not force a migration.
- New partial unique index `uq_photo_one_draft_per_person`, holding "at most one
  candidate per person" the same way `uq_photo_one_active_per_person` holds "at
  most one active version". The writing service clears a previous candidate
  before inserting the next, but a person with two tabs open is a race, and an
  application-level check loses it by construction.
- New nullable column `public.photo.draft_details`. The validation report is
  produced when a file is uploaded and belongs in the review entry, which is
  written when its owner confirms — two different requests, so it has to wait
  somewhere that is not process memory. It moves into the entry on confirmation
  and is cleared, because one report in two places is how the two come apart.
- `public.photo.rights_declared_at` becomes nullable. The rights declaration is
  made when the person confirms the candidate they were shown, not when the
  bytes arrive, so a candidate they discard never carried one. Previously the
  column was `NOT NULL` with a default, which would have dated a declaration
  nobody had made yet.

## 0.1.0 (unreleased)

- Initial release: `create`, `diff`, `check` and `apply` over the
  `edutap.db_definitions` entry-point group.
- Schema-aware definitions: every table must declare its schema, `create`
  emits the `CREATE SCHEMA` statements a document needs, and `check`/`diff`
  compare against every schema the selection owns instead of only the
  connection's default one.
- `check` now also reports a schema the selection needs that the database
  lacks entirely, and exits non-zero for it.
- `check` and `diff` pin the connection's `search_path` to its default schema
  while reflecting. A DDL role whose `search_path` carries its own service
  schema (`pass_builder, public`) previously reported a permanent, spurious
  `remove_fk`/`add_fk`/`modify_type` for a schema that was in sync.
- `foreign_tables` now reports schema-qualified names and is scoped to the
  selected packages' schemas.
- New contract violation `unqualified_type` for an enum or domain that would
  be created outside its table's schema.
- `validate()` now also requires an explicit `Sequence` to declare its
  schema, and `create`/`check`/`diff` create the schema a qualified sequence
  needs. An unqualified sequence previously applied into `public` while its
  table sat elsewhere, after which `check` aborted with `UndefinedTable`
  rather than reporting a deviation.
- Documented a data-integrity hazard: a PostgreSQL `DOMAIN` is created
  without its `DEFAULT`, `NOT NULL` and `CHECK`, because SQLAlchemy 2.0's
  `DOMAIN.copy()` drops them and Alembic does not compare them. Pinned by
  tests so a future SQLAlchemy fix is noticed.
- New optional `SchemaDefinition.version_table_schema` field, required only
  when a package holds tables in more than one schema and sets
  `version_table`.
- Two tables join the contract schema: `public.photo`, one immutable row per
  uploaded version of a person's photograph, and `public.photo_review`, the
  append-only trail of every transition. `edutap.image_service` is their only
  writer; several packages read them, which is what puts them in `public`.
  "At most one active version per person" is held by a partial unique index
  rather than by the writing service, because two reviewers approving in the
  same second is what a worked queue produces.
