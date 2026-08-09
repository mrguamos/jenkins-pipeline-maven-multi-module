# jenkins-pipeline-maven-multi-module

Cross platform Jenkins multibranch pipeline for multi-module projects. Scans for changes and builds affected modules only.

## Pipelines

- `Jenkinsfile`: Maven (`-pl module -am`)
- `Jenkinsfile-gradle`: Gradle (`:module:assemble`, project dependencies build automatically)

## How it works

1. **Pull request**: three-dot diff against the target branch (`origin/target...HEAD`), so only changes introduced by the PR count. Compiles only (`compile` / `classes`).
2. **Manual trigger**: builds everything.
3. **Push**: reads Jenkins changesets. Empty changesets (first build) fall back to building everything.

Changed paths map to top-level module directories. A directory only counts as a module if it contains a `pom.xml` / `build.gradle`, so changes under `docs/` or `.github/` never break the build command.

Full rebuild triggers:

- Maven: root `pom.xml`, `Jenkinsfile`, or anything under `common/`
- Gradle: root build/settings scripts, `gradle.properties`, `gradle/`, `buildSrc/`, `Jenkinsfile`, or anything under `common/`
