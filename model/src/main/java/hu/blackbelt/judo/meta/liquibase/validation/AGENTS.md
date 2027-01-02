# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/liquibase/validation`

Validation entry points for the Liquibase model: `LiquibaseValidator` runs the Java validation executor, the other classes support it. Rule classes live in `rules/`.

| File | Purpose |
| --- | --- |
| `LiquibaseModelProvider.java` | `ModelProvider` returning all elements of type `T` from every resource of a `ResourceSet`, walking full contents. |
| `LiquibaseValidationConstants.java` | Constraint and critique names as strings: `CONSTRAINT_CREATE_TABLE_HAS_TABLE_NAME`, `CONSTRAINT_CHANGE_SET_HAS_ID`, `CONSTRAINT_CHANGE_SET_HAS_AUTHOR`, `CONSTRAINT_COLUMN_HAS_NAME`, `CRITIQUE_CREATE_TABLE_SHOULD_HAVE_SCHEMA`, `GUARD_HAS_CONTAINER`. Private constructor, no instances. |
| `LiquibaseValidationException.java` | Checked exception with four sets: `getUnexpectedErrors`, `getMissingErrors`, `getUnexpectedWarnings`, `getMissingWarnings`, plus `getAllResults`. The message is built by `buildMessage`. |
| `LiquibaseValidator.java` | `validateLiquibase` runs `ValidationExecutor` over all model elements and compares failed ERROR results with the expected names (WARNING ones only if `expectedWarnings` is non-null). Both `registry.register` calls are commented out, so no rule runs. Throws `LiquibaseValidationException` on a mismatch. |
