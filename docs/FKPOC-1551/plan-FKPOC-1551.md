# Plan — FKPOC-1551: Persist and wire handlaggningInstanceBaseUrl

## Objective

Add `handlaggningInstanceBaseUrl` to `RegelCommonData` so that OUL-based regel frameworks
(manuell, komplettering, kommunicering) can retrieve the per-request base URL when handling
REST calls that arrive after the initial Kafka message has been processed.

Upgrading to `rimfrost-framework-regel` 1.7.1 is part of this ticket: it transitively pulls in
`rimfrost-framework-handlaggning-adapter` 2.0.0 which requires the base URL to be passed on
every `readHandlaggning` and `updateHandlaggning` call. The persisted URL (steps 1–4) is what
makes those call sites possible.

## Architectural layer notes

Steps 1–4 are in the persistence layer (`storage/entity`, `storage/internal`).
Steps 5–6 touch the logic layer (`logic/OulUppgiftService`) and `pom.xml`.

## Steps

- [x] **1. Update krav.md**

  - Extended `FROUL-FR-03.4` to include `handlaggningInstanceBaseUrl` in the list of persisted fields

- [x] **2. Add `handlaggningInstanceBaseUrl` to `RegelCommonData` and `RegelCommonDataEntity`**

  - Add `String handlaggningInstanceBaseUrl()` (non-nullable) to `RegelCommonData` interface
  - Add `@Column(name = "handlaggning_instance_base_url", nullable = false) String handlaggningInstanceBaseUrl` to `RegelCommonDataEntity`
  - Add mapping in `RegelCommonDataMapper.toEntity` and `toDomain`

- [x] **3. Update test migration and db-schema docs**

  - Add `handlaggning_instance_base_url VARCHAR(2048) NOT NULL` column to `regel_oul_test_common_data` in `V001__framework_tables.sql`
  - Add the column (NOT NULL) to `{prefix}_common_data` in `docs/db-schema.md`

- [x] **4. Update tests**

  - `StorageTestData.createRegelCommonData`: set `handlaggningInstanceBaseUrl("https://handlaggning-" + seed + ".example.com")`
  - `RegelCommonDataPersistenceTest.update_overwrites_every_property`: verify `handlaggningInstanceBaseUrl` changes between seed 1 and 2
  - No null-mapping test needed — field is non-nullable
  - Add `@DisplayName` referencing `FROUL-FR-03.4` to relevant test methods

- [x] **5. Upgrade `rimfrost-framework-regel` to 1.7.1**

  - Update both occurrences in `pom.xml` (compile + `tests` classifier)
  - This transitively upgrades `rimfrost-framework-handlaggning-adapter` 1.2.4 → 2.0.0

- [x] **6. Adapt `OulUppgiftService` to `HandlaggningAdapter` 2.0.0 API**

  - `readHandlaggning(UUID)` → `readHandlaggning(String baseUrl, UUID)`
  - `updateHandlaggning(HandlaggningUpdate)` → `updateHandlaggning(String baseUrl, HandlaggningUpdate)`
  - On the `createOulUppgift` path: base URL comes from `spec.handlaggningInstanceBaseUrl()`
  - On other paths (e.g. `updateUppgift`, status callbacks): base URL is retrieved from stored `RegelCommonData`
  - Run `mvn test` and confirm all tests pass
