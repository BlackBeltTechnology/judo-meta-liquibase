# AGENTS.md — `model/src/workflow`

MWE2 workflow that regenerates the Liquibase EMF model code from `liquibase.genmodel`.

| File | Purpose |
| --- | --- |
| `generateModel.mwe2` | Workflow `LiquibaseModelBuilder`. `DirectoryCleaner` deletes `${rootPath}/${javaGenPath}` (`src-gen`) before the `EcoreGenerator`, helper, builder and runtime-model generators run. `generateUuid = false`. |
