## Development
### Releasing to Maven central
#### One-time Setup
* Install Maven 3
* Install gpg to sign the artifacts

```bash
brew install gpg
```
* Get a copy of the the gpg key pair archive from Matt Cholick, Kyle Morse, or Charles Ferentchak
* Place the contents of the key pair archive in ~/.gnupg
* Add login information to Sonatype's repository to your ~/.m2/settings.xml (again getting the credentials from Matt, Kyle, or Charles)

```xml
<settings>
    <servers>
        <server>
            <id>sonatype-nexus-snapshots</id>
            <username>user</username>
            <password>password</password>
        </server>
        <server>
            <id>sonatype-nexus-staging</id>
            <username>user</username>
            <password>password</password>
        </server>
    </servers>
</settings>
```
#### Releasing to Sonatype OSS (central)
This is a stripped down version of a much, much longer guide https://docs.sonatype.org/display/Repository/Sonatype+OSS+Maven+Repository+Usage+Guide

* Prepare the release (create tag & update pom)

```bash
mvn release:clean
mvn release:prepare
```
* Release!

```bash
mvn release:perform
```

Finally, draft a Github release from the tag created by Maven.
