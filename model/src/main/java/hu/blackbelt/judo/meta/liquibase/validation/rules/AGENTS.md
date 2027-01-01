# AGENTS.md — `model/src/main/java/hu/blackbelt/judo/meta/liquibase/validation/rules`

Rule classes for the Liquibase validation registry. Only `ChangeSetValidations` exists, and it is not registered.

| File | Purpose |
| --- | --- |
| `ChangeSetValidations.java` | `@ValidationContext(ChangeSet.class)` holder of `CONSTRAINT_CHANGE_SET_HAS_ID` and `CONSTRAINT_CHANGE_SET_HAS_AUTHOR`. Has no rule methods. The register call for it in LiquibaseValidator is commented out. |
