# jenkins-pipeline-maven-multi-module

Cross platform Jenkins multibranch pipeline for multi-module projects. It finds the modules a change touches and builds only those, plus every module that depends on them.

## Pipelines

- `Jenkinsfile`: Maven
- `Jenkinsfile-gradle`: Gradle

Copy the one you need into the root of your repository as `Jenkinsfile`, then set the tool names in the `tools` block (`MAVEN_3`, `OPENJDK_11`) to the ones configured in your Jenkins.

## How it works

1. **Pull request**: three-dot diff against the target branch (`origin/target...HEAD`), so only changes introduced by the PR count. Compiles and runs the tests.
2. **Manual trigger**: builds everything.
3. **Push**: diffs against the commit of the last successful build (`GIT_PREVIOUS_SUCCESSFUL_COMMIT`). A module broken by an earlier push is built again on every push until it passes. Without a last successful build, or after a force push that removed that commit, it builds everything. Tests are skipped, since the PR already ran them.

### From changed files to modules

Each changed file belongs to the nearest parent folder that has a `pom.xml` (Maven) or a `build.gradle` / `build.gradle.kts` (Gradle). Nested modules such as `services/api` work. Files outside any module, such as `docs/` or `README.md`, are ignored, and if nothing else changed the build is skipped. A file moved from one module to another counts for both.

Limit: any folder with a build file counts as a module. A `pom.xml` kept as a test fixture inside a module would be picked up as one and fail the build.

### Dependents

A change in a module also builds the modules that depend on it, so a change in `common` that breaks `orders` fails the build.

- **Maven**: one call lists the dependents of the changed modules (`-pl changed -amd`), then the build runs on that list with `-am`. Two steps are needed because Maven 3 with `-am` and `-amd` together leaves out the other dependencies of the dependents.
- **Gradle**: `:module:buildDependents`.

### Full rebuild triggers

- Maven: root `pom.xml` or `Jenkinsfile`
- Gradle: root build and settings scripts, `gradle.properties`, `gradle/`, `buildSrc/` or `Jenkinsfile`

### Commands

| | Maven | Gradle |
|---|---|---|
| Pull request | `mvn clean test` | `gradlew clean :module:buildDependents` |
| Push | `mvn clean package -DskipTests` | `gradlew clean :module:buildDependents -x check` |

The Maven commands pass `-Pbuild`. Remove it if your project has no `build` profile.

## License

[MIT](LICENSE)
