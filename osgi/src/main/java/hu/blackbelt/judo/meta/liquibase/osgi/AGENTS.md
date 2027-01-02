# AGENTS.md — `osgi/src/main/java/hu/blackbelt/judo/meta/liquibase/osgi`

OSGi declarative service that loads Liquibase models from bundles and publishes them as services.

| File | Purpose |
| --- | --- |
| `LiquibaseModelBundleTracker.java` | OSGi component reading the `Liquibase-Models` bundle header and registering each `LiquibaseModel` service. Duplicate names are logged as error and skipped. `liquibaseModels` is a plain `HashMap`, while `liquibaseModelRegistrations` is a `ConcurrentHashMap`. |
