# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/liquibase/runtime`

Runtime helpers that save, query and validate a Liquibase model: an EMF URI handler with XSLT namespace fix, a stream provider, an Epsilon validator and a query API.

| File | Purpose |
| --- | --- |
| `LiquibaseEpsilonValidator.java` | Runs `liquibase.evl` through Epsilon: `validateLiquibase(log, model, scriptRoot, expectedErrors, expectedWarnings, useCache)`. Injects `liquibaseUtils`. `calculateLiquibaseValidationScriptURI` resolves `validations/` inside a jar. The `close()` exception is swallowed by an empty `catch`. |
| `LiquibaseModelStreamProvider.java` | `getStreamFromLiquibaseModel` saves the model to a byte stream through `fixUriOutputStream`. On error it logs and returns `null`, so callers must check for `null`. |
| `LiquibaseNamespaceFixUriHandler.java` | `LiquibaseNamespaceFixUriHandler` wraps an EMF `URIHandler`; output streams pass through `fixUriOutputStream`, which rewrites the XML with XSLT into the `dbchangelog` namespace. The rewrite happens only on `flush()`. |
| `LiquibaseUtils.java` | Query API over a Liquibase `ResourceSet`: `getDatabaseChangeLog`, `getChangeSets`, `getChangeSet`, `getCreateTable`, `getColumn`, `getAddPrimaryKey`, `getAddForeignKeyConstraint`, `getAddNotNullConstraint`; all return `Optional`. `failOnError` is stored but never read. |
