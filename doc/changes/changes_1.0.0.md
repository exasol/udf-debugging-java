# Udf Debugging Java 1.0.0, released 2026-12-22

Code name: Dependency security findings

## Summary

This release records three reported vulnerabilities in transitive dependencies.

## Breaking Changes

* This project requires Java 17 for building and running
* This project no longer supports Exasol version 8.29.x

## Security

* #94: Fixed CVE-2026-116486 (class loader type confusion) in `org.objenesis:objenesis:jar:3.3:test` (CWE-386, 2.0); fixed in 3.6.
* #96: Fixed CVE-2026-119078 (misleading Blake3 key derivation documentation) in `commons-codec:commons-codec:jar:1.19.0:compile` (CWE-1068, CWE-684, 6.9). Documentation was corrected in 1.23.0; affected application code also requires review.
* #98: Fixed CVE-2026-137408 (CPU exhaustion during number deserialization) in `org.eclipse.yasson:yasson:jar:3.0.5:runtime` (CWE-400, 8.7); fixed in 3.0.7.

## Dependency Updates

### Compile Dependency Updates

* Updated `com.exasol:bucketfs-java:5.0.1` to `6.0.0`
* Added `commons-codec:commons-codec:1.23.0`
* Updated `org.jacoco:org.jacoco.core:0.8.15` to `0.8.16`

### Test Dependency Updates

* Updated `com.exasol:exasol-testcontainers:8.0.2` to `10.0.0`
* Updated `com.exasol:test-db-builder-java:4.0.3` to `5.0.0`
* Updated `org.jacoco:org.jacoco.agent:0.8.15` to `0.8.16`
* Updated `org.junit.jupiter:junit-jupiter-params:5.14.4` to `6.1.3`
* Updated `org.mockito:mockito-junit-jupiter:5.24.0` to `5.25.0`

### Plugin Dependency Updates

* Added `com.diffplug.spotless:spotless-maven-plugin:3.12.0`
* Updated `com.exasol:error-code-crawler-maven-plugin:2.1.2` to `2.1.3`
* Updated `com.exasol:project-keeper-maven-plugin:5.7.7` to `5.9.0`
* Updated `io.github.git-commit-id:git-commit-id-maven-plugin:10.0.1` to `10.0.2`
* Updated `org.apache.maven.plugins:maven-enforcer-plugin:3.6.3` to `3.7.0`
* Updated `org.apache.maven.plugins:maven-failsafe-plugin:3.6.0` to `3.6.1`
* Updated `org.apache.maven.plugins:maven-surefire-plugin:3.6.0` to `3.6.1`
* Updated `org.codehaus.mojo:build-helper-maven-plugin:3.6.2` to `3.9.0`
* Updated `org.codehaus.mojo:flatten-maven-plugin:1.8.0` to `1.10.1`
* Updated `org.codehaus.mojo:versions-maven-plugin:2.23.0` to `2.26.0`
* Updated `org.jacoco:jacoco-maven-plugin:0.8.15` to `0.8.16`
* Updated `org.sonarsource.scanner.maven:sonar-maven-plugin:5.8.0.7211` to `5.9.0.7382`
