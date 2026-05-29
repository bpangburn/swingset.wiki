# Building and Deploying SwingSet

This page describes how to build, test, scan, and release SwingSet.

SwingSet is built as a multi-module Maven project. Normal builds, scans, and releases should be run from the parent project folder.

## Project Layout

```text
swingset/
├── pom.xml
├── swingset/
│   └── pom.xml
└── swingset-demo/
    └── pom.xml
```

Published to Maven Central:

* `com.nqadmin.swingset:swingset-parent`
* `com.nqadmin.swingset:swingset`

Not published to Maven Central:

* `com.nqadmin.swingset.demo:swingset-demo`

The demo jar is built separately and uploaded manually to GitHub Releases.

---

## Java and Maven Requirements

SwingSet 4.0.13 targets Java 8 compatibility.

The parent POM uses:

```xml
<maven.compiler.release>8</maven.compiler.release>
```

A newer JDK may be used to build the project, but the generated library artifact remains Java 8-compatible.

Recommended/required build tools:

* Java 8 or later
* Maven 3.9.16 or later

Check local versions:

```bash
java -version
javac -version
mvn -version
```

If multiple JDKs are installed on Linux, `update-java-alternatives` can be used to keep `java` and `javac` aligned.

Example:

```bash
sudo update-java-alternatives -l
sudo update-java-alternatives -s java-1.17.0-openjdk-amd64
```

Make sure `JAVA_HOME` points to the desired JDK:

```bash
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
echo $JAVA_HOME
```

---

## Build from Source

Run normal builds from the parent project folder:

```bash
cd git/swingset
mvn clean verify
```

This builds all modules and runs tests.

Do not normally build or release from inside a submodule.

---

## Build the Demo Fat Jar

To build only the demo module and any modules it depends on:

```bash
cd git/swingset
mvn -pl swingset-demo -am clean package
```

The demo fat jar is created under:

```text
swingset-demo/target/
```

This jar is intended to be uploaded manually to GitHub Releases.

---

## Check Plugin and Dependency Updates

From the parent project folder:

```bash
mvn versions:display-property-updates
mvn versions:display-plugin-updates
mvn versions:display-dependency-updates
```

To ignore common pre-release versions when checking properties:

```bash
mvn versions:display-property-updates -Dmaven.version.ignore='.*-alpha.*,.*-beta.*,.*-rc.*,.*-RC.*,.*-M[0-9]+.*'
```

Log4j API and Core should normally remain on the same version using the shared `version.log4j` property.

---

## Run Vulnerability Scan

OWASP Dependency-Check is configured in the parent POM but disabled by default.

Run it with:

```bash
mvn -Psecurity-scan clean verify
```

Reports are generated under the target directories.

---

## Release Prerequisites

Before release:

* Update version numbers and remove `-SNAPSHOT` from the parent POM version.
* Confirm child modules inherit the intended version.
* Update changelog files.
* Confirm the correct branch is checked out.
* Fetch/pull the latest branch changes.
* Confirm GPG signing works.
* Confirm Sonatype Central credentials are configured.

The `settings.xml` file should include the Central Portal server id expected by the POM:

```xml
<server>
  <id>central</id>
  <username>YOUR_SONATYPE_USERNAME</username>
  <password>YOUR_SONATYPE_TOKEN</password>
</server>
```

Do not commit `settings.xml`, private keys, passphrases, or token values.

---

## Release to Maven Central

Releases are published through the Sonatype Central Portal using the `central-publishing-maven-plugin`.

Run from the parent project folder:

```bash
cd git/swingset
mvn -Prelease clean deploy
```

This will:

* Build all modules
* Attach source jars
* Attach javadoc jars
* GPG-sign artifacts
* Publish `swingset-parent`
* Publish `swingset`
* Skip `swingset-demo`

The demo module is intentionally excluded from Maven Central deployment.

For the first Central Portal deployment after migration, consider temporarily setting `autoPublish` to `false` in the parent POM:

```xml
<autoPublish>false</autoPublish>
```

Then run:

```bash
mvn -Prelease clean deploy
```

Verify in the Central Portal that the deployment bundle contains:

* `com.nqadmin.swingset:swingset-parent`
* `com.nqadmin.swingset:swingset`
* not `com.nqadmin.swingset.demo:swingset-demo`

After confirming the bundle contents, either manually publish from the Central Portal or change `autoPublish` back to `true`:

```xml
<autoPublish>true</autoPublish>
```

---

## Tag Version on GitHub

Create a Git tag such as:

```text
swingset-x.y.z
```

Suggested tag message:

```text
SwingSet x.y.z as released yyyy-mm-dd
```

Push the tag to GitHub.

---

## Add Release on GitHub

Create a GitHub Release using the release tag.

Attach the demo fat jar from:

```text
swingset-demo/target/swingset-demo-x.y.z-jar-with-dependencies.jar
```

The library jar, source jar, and javadoc jar are published to Maven Central by the release profile.

---

## Post-Release Cleanup

After making a release:

* Create the next `-SNAPSHOT` branch if desired.
* Increment the parent POM version and append `-SNAPSHOT`.
* Confirm child modules inherit the new version.
* Add a new TBD section to the changelog.
* Delete old snapshot branches if no longer needed.
