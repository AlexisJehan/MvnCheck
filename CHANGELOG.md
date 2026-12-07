# Changelog

## 2.5.0 (unreleased)

### Notes
- Update the `maven-core` dependency to `3.10.2`
- Update the `maven-resolver-supplier-mvn3` dependency to `2.0.26`
- Update the `gradle-tooling-api` dependency to `9.9.3`
- Update the `jansi` dependency to `4.7.1`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.25.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.6.1`
- Update the `jacoco-maven-plugin` plugin to `0.8.16`
- Update `pmd-core` and `pmd-java` dependencies to `7.30.0`

## [2.4.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.4.1) (2026-10-08)

### Bug fixes
- [[#14](https://github.com/AlexisJehan/MvnCheck/issues/14)] Fix _Maven_ remote repositories resolution used while
  building the `pom.xml` model (thanks to [Polve](https://github.com/Polve))

## [2.4.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.4.0) (2026-10-07)

### Improvements
- Add the `-S` short name to the `--ignore-snapshots` option (the `-i` short name is still available but deprecated)
- Add the `-I` short name to the `--ignore-inherited` option

### Notes
- Migrate the `maven-resolver-supplier` dependency to `maven-resolver-supplier-mvn3`
- Migrate the `log4j-slf4j-impl` dependency to `log4j-slf4j2-impl`
- Update the `maven-core` dependency to `3.10.0`
- Update the `maven-resolver-supplier-mvn3` dependency to `2.0.24`
- Update the `gradle-tooling-api` dependency to `9.8.0`
- Update the `jansi` dependency to `4.4.7`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j2-impl` dependencies to `2.26.1`
- Update the `junit-jupiter` dependency to `6.1.3`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.24.0`
- Update the `maven-compiler-plugin` plugin to `3.16.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.6.0`
- Update the `maven-jar-plugin` plugin to `3.5.1`
- Update the `license-maven-plugin` plugin to `5.1.2`
- Update `pmd-core` and `pmd-java` dependencies to `7.28.0`

## [2.3.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.3.1) (2026-06-19)

### Bug fixes
- Revert hiding the final field mutated reflectively warning caused by the `github-api` dependency because the
  `--enable-final-field-mutation` parameter is not available from JRE 17 to JRE 25

## [2.3.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.3.0) (2026-06-19)

### Improvements
- [[#11](https://github.com/AlexisJehan/MvnCheck/issues/11)]
  Add [XDG-compliant](https://specifications.freedesktop.org/basedir) directories as additional locations for global
  ignore files (thanks to [mingelz](https://github.com/mingelz))
- Hide the final field mutated reflectively warning caused by the `github-api` dependency

### Notes
- Update the `maven-core` dependency to `3.9.16`
- Update the `gradle-tooling-api` dependency to `9.6.0`
- Update the `jansi` dependency to `4.2.1`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.26.0`
- Update the `junit-jupiter` dependency to `6.1.0`
- Update the `maven-dependency-plugin` plugin to `3.11.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.6`
- Update the `jacoco-maven-plugin` plugin to `0.8.15`
- Update `pmd-core` and `pmd-java` dependencies to `7.25.0`

## [2.2.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.2.1) (2026-03-13)

### Notes
- Update the `maven-core` dependency to `3.9.14`
- Update the `maven-resolver-supplier` dependency to `1.9.27`
- Update the `gradle-tooling-api` dependency to `9.4.0`
- Update the `jansi` dependency to `4.0.4`
- Update the `junit-jupiter` dependency to `6.0.3`
- Update the `assertj-core` dependency to `3.27.7`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.23.0`
- Update the `maven-dependency-plugin` plugin to `3.10.0`
- Update the `maven-compiler-plugin` plugin to `3.15.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.5`
- Update `pmd-core` and `pmd-java` dependencies to `7.22.0`

## [2.2.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.2.0) (2025-12-20)

### Improvements
- [[#9](https://github.com/AlexisJehan/MvnCheck/issues/9)] Hide the restricted method warning caused by the `jansi`
  dependency (thanks to [Polve](https://github.com/Polve))

### Notes
- Update the `maven-core` dependency to `3.9.12`
- Update the `maven-resolver-supplier` dependency to `1.9.25`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.25.3`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.21.0`

## [2.1.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.1.0) (2025-12-05)

### Bug fixes
- [[#7](https://github.com/AlexisJehan/MvnCheck/issues/7)] Fix artifact updates not displayed while having a filter
  matching on both `groupId` and `artifactId` but not on `updateVersion` (thanks
  to [mingelz](https://github.com/mingelz))

### Notes
- Update the `gradle-tooling-api` dependency to `9.2.1`
- Update the `commons-cli` dependency to `1.11.0`
- Update the `junit-jupiter` dependency to `6.0.1`
- Update the `maven-jar-plugin` plugin to `3.5.0`
- Update the `maven-source-plugin` plugin to `3.4.0`
- Update the `maven-assembly-plugin` plugin to `3.8.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.19.0`

## [2.0.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v2.0.0) (2025-10-18)

### Breaking backward compatibility
- Migrate to _JDK 17_
- Remove deprecated code

### Notes
- Update the `gradle-tooling-api` dependency to `9.1.0`
- Update the `github-api` dependency to `1.330`
- Update the `commons-cli` dependency to `1.10.0`
- Update the `jansi` dependency to `3.30.6`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.25.2`
- Update the `junit-jupiter` dependency to `6.0.0`
- Update the `assertj-core` dependency to `3.27.6`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.20.0`
- Update the `maven-dependency-plugin` plugin to `3.9.0`
- Update the `maven-compiler-plugin` plugin to `3.14.1`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.4`
- Update the `jacoco-maven-plugin` plugin to `0.8.14`
- Update the `maven-javadoc-plugin` plugin to `3.12.0`
- Update the `maven-pmd-plugin` plugin to `3.28.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.17.0`

## [1.7.5](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.5) (2025-07-18)

### Notes
- Update the `maven-core` dependency to `3.9.11`
- Update the `maven-resolver-supplier` dependency to `1.9.24`
- Update the `gradle-tooling-api` dependency to `8.14.3`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.25.1`
- Update the `junit-jupiter` dependency to `5.13.3`
- Update the `maven-pmd-plugin` plugin to `3.27.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.15.0`
- Update the `maven-gpg-plugin` plugin to `3.2.8`

## [1.7.4](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.4) (2025-06-06)

### Notes
- Update the `maven-core` dependency to `3.9.10`
- Update the `maven-resolver-supplier` dependency to `1.9.23`
- Update the `gradle-tooling-api` dependency to `8.14.2`
- Update the `jansi` dependency to `3.30.4`
- Update the `junit-jupiter` dependency to `5.13.0`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.18.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.14.0`

## [1.7.3](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.3) (2025-05-05)

### Notes
- Migrate the `jansi` dependency from `org.fusesource.jansi` to `org.jline`
- Update the `gradle-tooling-api` dependency to `8.14`
- Update the `junit-jupiter` dependency to `5.12.2`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.17.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.3`
- Update the `jacoco-maven-plugin` plugin to `0.8.13`
- Update the `license-maven-plugin` plugin to `5.0.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.13.0`

## [1.7.2](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.2) (2025-03-18)

### Notes
- Update the `gradle-tooling-api` dependency to `8.13`
- Update the `github-api` dependency to `1.327`
- Update the `bridge-method-annotation` dependency to `1.30`
- Update the `junit-jupiter` dependency to `5.12.1`
- Update the `assertj-core` dependency to `3.27.3`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.16.1`
- Update the `maven-compiler-plugin` plugin to `3.14.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.11.0`

## [1.7.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.1) (2024-12-23)

### Notes
- Add the `maven-dependency-plugin` plugin
- Update the `gradle-tooling-api` dependency to `8.12`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.24.3`
- Update the `junit-jupiter` dependency to `5.11.4`
- Update the `assertj-core` dependency to `3.27.0`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.14.2`
- Update the `maven-pmd-plugin` plugin to `3.26.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.8.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.2`
- Update the `maven-javadoc-plugin` plugin to `3.11.2`
- Update the `maven-gpg-plugin` plugin to `3.2.7`

## [1.7.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.7.0) (2024-09-27)

### New features
- [[#2](https://github.com/AlexisJehan/MvnCheck/pull/2)] Add the `--filter` option to filter build file artifacts with a
  `groupId[:artifactId[:updateVersion]]` expression (thanks to [TobseF](https://github.com/TobseF))
- [[#5](https://github.com/AlexisJehan/MvnCheck/issues/5)] Generate an executable JAR as an extra release file (thanks
  to [TobseF](https://github.com/TobseF))
- Add the `--include-output`/`-o` option to include build files from output directories (`target` for _Maven_ and
  `build` for _Gradle_, note that this was the default behavior in previous releases)

### Bug fixes
- [[#3](https://github.com/AlexisJehan/MvnCheck/issues/3)] Fix parsing errors related to the BOM character of the UTF-8
  with BOM encoding (thanks to [TobseF](https://github.com/TobseF))

### Improvements
- Improve the _Maven Artifact Resolver_ usage by migrating from `Eclipse Sisu` to `Supplier`
- Improve artifact filtering, wildcard characters are now supported in the group identifier and the artifact identifier
  as well as in the update version
- Build files from output directories (`target` for _Maven_ and `build` for _Gradle_) are now excluded by default

### Notes
- Add the `maven-resolver-supplier` dependency
- Update the `maven-core` dependency to `3.9.9`
- Update the `gradle-tooling-api` dependency to `8.10.2`
- Update the `github-api` dependency to `1.326`
- Update the `commons-cli` dependency to `1.9.0`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.24.0`
- Update the `junit-jupiter` dependency to `5.11.1`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.13.0`
- Update the `license-maven-plugin` plugin to `4.6`
- Update the `maven-pmd-plugin` plugin to `3.25.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.5.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.5.0`
- Update the `maven-javadoc-plugin` plugin to `3.10.0`
- Update the `maven-gpg-plugin` plugin to `3.2.6`
- Remove `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies

## [1.6.2](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.6.2) (2024-07-16)

### Notes
- Update the `maven-core` dependency to `3.9.8`
- Update the `gradle-tooling-api` dependency to `8.9`
- Update the `github-api` dependency to `1.323`
- Update the `spotbugs-annotations` dependency to `4.8.6`
- Update the `junit-jupiter` dependency to `5.10.3`
- Update the `assertj-core` dependency to `3.26.3`
- Update the `maven-pmd-plugin` plugin to `3.24.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.3.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.3.1`
- Update the `maven-jar-plugin` plugin to `3.4.2`

## [1.6.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.6.1) (2024-06-03)

### Notes
- Update the `maven-core` dependency to `3.9.7`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.20`
- Update the `gradle-tooling-api` dependency to `8.8`
- Update the `commons-cli` dependency to `1.8.0`
- Update the `assertj-core` dependency to `3.26.0`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.12.0`
- Update the `license-maven-plugin` plugin to `4.5`
- Update the `maven-pmd-plugin` plugin to `3.22.0`
- Update `pmd-core` and `pmd-java` dependencies to `7.2.0`
- Update the `jacoco-maven-plugin` plugin to `0.8.12`
- Update the `maven-jar-plugin` plugin to `3.4.1`
- Update the `maven-source-plugin` plugin to `3.3.1`
- Update the `maven-javadoc-plugin` plugin to `3.7.0`
- Update the `maven-gpg-plugin` plugin to `3.2.4`

## [1.6.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.6.0) (2024-04-02)

### Bug fixes
- Fix missing artifacts from a _Maven_ dependency with the `import` scope

### Notes
- Update the `gradle-tooling-api` dependency to `8.7`
- Update the `github-api` dependency to `1.321`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.23.1`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.11.0`
- Update the `maven-compiler-plugin` plugin to `3.13.0`
- Update the `maven-assembly-plugin` plugin to `3.7.1`
- Update the `maven-gpg-plugin` plugin to `3.2.2`

## [1.5.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.5.0) (2024-02-09)

### New features
- Display artifacts with an inherited version in parentheses
- Add the `--ignore-inherited` option to ignore build file artifacts with an inherited version

### Notes
- Update the `maven-core` dependency to `3.9.6`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.18`
- Update the `gradle-tooling-api` dependency to `8.6`
- Update the `bridge-method-annotation` dependency to `1.29`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.22.1`
- Update the `junit-jupiter` dependency to `5.10.2`
- Update the `assertj-core` dependency to `3.25.3`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.10.0`
- Update the `maven-compiler-plugin` plugin to `3.12.1`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.2.5`
- Update the `maven-javadoc-plugin` plugin to `3.6.3`

## [1.4.2](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.4.2) (2023-11-30)

### Notes
- Update the `gradle-tooling-api` dependency to `8.5`
- Update the `github-api` dependency to `1.318`
- Update the `commons-cli` dependency to `1.6.0`
- Update the `jansi` dependency to `2.4.1`
- Update `log4j-api`, `log4j-core`, `log4j-jul` and `log4j-slf4j-impl` dependencies to `2.22.0`
- Update the `junit-jupiter` dependency to `5.10.1`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.7.0`
- Update the `maven-pmd-plugin` plugin to `3.21.2`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.2.2`
- Update the `jacoco-maven-plugin` plugin to `0.8.11`
- Update the `maven-javadoc-plugin` plugin to `3.6.2`

## [1.4.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.4.1) (2023-10-10)

### Bug fixes
- Fix redirecting `java.util.logging` logs from the `github-api` dependency to `log4j`

### Notes
- Rename the project to `MvnCheck`
- Add the `log4j-jul` dependency
- Update the `maven-core` dependency to `3.9.5`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.16`
- Update the `gradle-tooling-api` dependency to `8.4`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.6.0`
- Update the `license-maven-plugin` plugin to `4.3`
- Update the `maven-javadoc-plugin` plugin to `3.6.0`
- Update the XML schema of the `bin.xml` file to `2.2.0`

## [1.4.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.4.0) (2023-08-23)

### New features
- Check if an update is available to download on _GitHub_ at the end of the execution

### Notes
- Add the `github-api` dependency
- Add the `bridge-method-annotation` dependency
- Add the `spotbugs-annotations` dependency
- Update the `maven-core` dependency to `3.9.4`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.14`
- Update the `gradle-tooling-api` dependency to `8.3`
- Update the `junit-jupiter` dependency to `5.10.0`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.5.0`

## [1.3.2](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.3.2) (2023-07-14)

### Notes
- Update the `gradle-tooling-api` dependency to `8.2.1`

## [1.3.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.3.1) (2023-06-27)

### Notes
- Update the `maven-core` dependency to `3.9.3`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.13`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.4.0`
- Update the `maven-pmd-plugin` plugin to `3.21.0`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.1.2`
- Update the `maven-source-plugin` plugin to `3.3.0`

## [1.3.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.3.0) (2023-05-15)

### Improvements
- Improve logs

### Notes
- Update the `maven-core` dependency to `3.9.2`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.10`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.1.0`
- Update the `maven-assembly-plugin` plugin to `3.6.0`
- Update the `maven-gpg-plugin` plugin to `3.1.0`

## [1.2.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.2.1) (2023-04-26)

### Notes
- Update the `gradle-tooling-api` dependency to `8.1.1`
- Update the `junit-jupiter` dependency to `5.9.3`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.3.1`
- Update the `jacoco-maven-plugin` plugin to `0.8.10`

## [1.2.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.2.0) (2023-04-13)

### Improvements
- Improve resolving _Maven_ artifact available versions by throwing an exception if no remote repository is available
- Improve resolving _Gradle_ build files by filtering to exclude local repositories

### Notes
- Update the `gradle-tooling-api` dependency to `8.1`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.3.0`
- Update the `license-maven-plugin` plugin to `4.2`
- Update the `jacoco-maven-plugin` plugin to `0.8.9`

## [1.1.3](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.1.3) (2023-03-20)

### Notes
- Update the `maven-core` dependency to `3.9.1`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.7`
- Update `maven-surefire-plugin` and `maven-failsafe-plugin` plugins to `3.0.0`

## [1.1.2](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.1.2) (2023-03-10)

### Notes
- Update the `gradle-tooling-api` dependency to `8.0.2`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.2.0`
- Update `pmd-core` and `pmd-java` dependencies to `6.55.0`
- Update the `maven-compiler-plugin` plugin to `3.11.0`

## [1.1.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.1.1) (2023-02-24)

### Notes
- Update the `gradle-tooling-api` dependency to `8.0.1`
- Update `log4j-api`, `log4j-core` and `log4j-slf4j-impl` dependencies to `2.20.0`
- Update the `maven-javadoc-plugin` plugin to `3.5.0`
- Update the `maven-assembly-plugin` plugin to `3.5.0`

## [1.1.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.1.0) (2023-02-09)

### New features
- Add the `--max-depth`/`-d` option to customize the maximum depth of subdirectories to find build

### Improvements
- Improve resolving the _Maven_ version
- Improve the _Maven Artifact Resolver_ usage by migrating from `ServiceLocator` to `Eclipse Sisu`
- Improve exceptions output
- Improve some log levels

### Notes
- Add the `maven-pmd-plugin` plugin with `pmd-core` and `pmd-java` dependencies
- Migrate the `mockito-inline` dependency to `mockito-core`
- Update the `maven-core` dependency to `3.9.0`
- Update `maven-resolver-connector-basic` and `maven-resolver-transport-http` dependencies to `1.9.4`
- Update the `junit-jupiter` dependency to `5.9.2`
- Update the `assertj-core` dependency to `3.24.2`
- Update `mockito-core` and `mockito-junit-jupiter` dependencies to `5.1.1`
- Remove the `maven-resolver-transport-file` dependency

## [1.0.1](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.0.1) (2023-01-02)

### Bug fixes
- Fix missing artifacts related to _Gradle_ `:dependencies` resolved versions

### Notes
- Update the `maven-core` dependency to `3.8.7`
- Update `mockito-inline` and `mockito-junit-jupiter` dependencies to `4.11.0`

## [1.0.0](https://github.com/AlexisJehan/MvnCheck/releases/tag/v1.0.0) (2022-12-23)
Initial release