# AGENTS.md — `osgi-itest/src/test/java/hu/blackbelt/judo/meta/liquibase/osgi/itest`

Pax Exam OSGi integration tests for the Liquibase model bundle: Karaf setup helpers and the model load test.

| File | Purpose |
| --- | --- |
| `KarafFeatureProvider.java` | Karaf and Pax Exam helper: `karafConfig`, `getKarafPort`, `getFreePort`, `getOsgiService`, `waitWebPage`, `assertBundleStarted`. Defines `ZETA_*` Maven constants. `getFreePort` drops the `IOException` cause. |
| `LiquibaseModelLoadITest.java` | Pax Exam test for the `northwind-liquibase` model. The bundle holds only an empty changelog from `newdatabaseChangeLogBuilder`. `testModelValidation` runs `validateLiquibase` on it. |
