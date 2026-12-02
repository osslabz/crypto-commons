# Crypto Commons

[![License](https://img.shields.io/github/license/osslabz/crypto-commons)](LICENSE)
[![Build](https://img.shields.io/github/actions/workflow/status/osslabz/crypto-commons/build-on-push.yml?branch=dev&label=build&logo=git)](https://github.com/osslabz/crypto-commons/actions/workflows/build-on-push.yml)
[![Release](https://img.shields.io/github/actions/workflow/status/osslabz/crypto-commons/release.yml?branch=dev&label=release&logo=semanticrelease)](https://github.com/osslabz/crypto-commons/actions/workflows/release.yml)
[![Reproducible Builds](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/jvm-repo-rebuild/reproducible-central/master/content/net/osslabz/crypto-commons/badge.json)](https://github.com/jvm-repo-rebuild/reproducible-central/blob/master/content/net/osslabz/crypto-commons/README.md)
[![Maven Central](https://img.shields.io/maven-central/v/net.osslabz/crypto-commons?label=Maven%20Central)](https://central.sonatype.com/artifact/net.osslabz/crypto-commons)

Common domain classes for crypto trading libraries: currency pairs, orders, OHLC data and exchange identifiers.

It is meant to be pulled in transitively by exchange clients.

## Installation

Requires Java 17 or later.

```xml
<dependency>
    <groupId>net.osslabz</groupId>
    <artifactId>crypto-commons</artifactId>
    <version>1.1.0</version>
</dependency>
```

### Snapshots

Every push to `dev` publishes the next version as a `-SNAPSHOT` to Central's snapshot repository. Maven doesn't
search that repository by default, so a build that wants a snapshot declares it:

```xml
<repositories>
    <repository>
        <id>central-snapshots</id>
        <url>https://central.sonatype.com/repository/maven-snapshots/</url>
        <releases>
            <enabled>false</enabled>
        </releases>
        <snapshots>
            <enabled>true</enabled>
        </snapshots>
    </repository>
</repositories>
```

## License

Apache License 2.0, see [LICENSE](LICENSE).
