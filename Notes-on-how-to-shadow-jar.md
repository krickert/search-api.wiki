Perfect, thanks! I’ll now create a complete `build.gradle.kts` example using the `com.gradleup.shadow` plugin that:

- Bundles all SolrJ (9.8.1) and Jetty 10 dependencies.
- Shades them under `com.krickert.*` to prevent conflicts with Jetty 12 used in Micronaut 4.8.0.
- Produces a standalone shaded JAR for import into your Micronaut project.

I’ll include relocations for all relevant Jetty and Solr packages, and I’ll ensure the configuration excludes unwanted transitive dependencies like loggers or annotations (as SolrJ already does in its POM).

I’ll get back to you shortly with the complete Kotlin DSL setup.

# Shading Apache SolrJ 9.8.1 with Gradle Shadow Plugin

To bundle Apache SolrJ 9.8.1 and its dependencies into a single *shaded* JAR, we can use the Gradle Shadow plugin. We will use the modern GradleUp Shadow plugin (`com.gradleup.shadow`) – the updated ID for John Engelman's Shadow plugin ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)). This allows us to relocate packages and avoid classpath conflicts in the Micronaut 4.8.0 application (which includes Jetty 12). Below are the steps and a complete `build.gradle.kts` configuration.

## Using the Gradle Shadow Plugin (GradleUp Version)

First, apply the Gradle Shadow plugin using the Gradle Kotlin DSL. We use the `com.gradleup.shadow` plugin ID (version 8.3.6, current as of 2025) as recommended ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)). Make sure the Java plugin is also applied (to compile code and produce JARs). For example:

```kotlin
plugins {
    `java`                               // Java plugin for building jars
    id("com.gradleup.shadow") version "8.3.6"   // GradleUp Shadow plugin for shading
}
```

This plugin creates a `shadowJar` task that will build an *uber-JAR* containing all dependencies, with options to relocate packages.

## Declaring SolrJ and Required Dependencies

Add Apache SolrJ 9.8.1 as a dependency. SolrJ brings in several transitive libraries that need to be included (and later shaded) in the JAR:

- **Jetty 10 HTTP client libraries** – e.g. `jetty-client`, `jetty-http`, `jetty-io`, `jetty-util`, HTTP/2 client transport, ALPN client, etc., version 10.0.x ([[Maven Repository: org.apache.solr » solr-solrj » 9.8.1](https://mvnrepository.com/artifact/org.apache.solr/solr-solrj/9.8.1#:~:text=Apache%202,22%20%2089)](https://mvnrepository.com/artifact/org.apache.solr/solr-solrj/9.8.1#:~:text=Apache%202,22%20%2089)). (SolrJ 9.8.1 uses Jetty 10 for its `Http2SolrClient`.)
- **Apache HTTPClient 4.x** – e.g. `httpclient` 4.5 and `httpcore` 4.4, plus `httpmime` for certain request types.
- **Jackson Databind 2.18** – plus Jackson annotations (for JSON parsing in SolrJ).
- **SolrJ modules** – e.g. `solr-solrj-streaming` and `solr-solrj-zookeeper` (part of SolrJ’s client functionality).
- **SLF4J API** – for logging (SolrJ uses SLF4J for logging).

We will declare the SolrJ dependency in Gradle. **Important:** We will exclude certain transitive dependencies that SolrJ intentionally omits in its POM (to avoid pulling in unwanted libraries). According to SolrJ’s POM, it excludes logging frameworks and some annotation/tool libraries ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons)). We should do the same to keep our shaded JAR lean and avoid conflicts. In particular, we exclude:

- **Logging frameworks:** Log4j (classic), Logback, and the SLF4J-Log4j12 adapter (we only need SLF4J API, and the Micronaut app will provide an SLF4J binding) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Eslf4j)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Eslf4j)).
- **Commons Logging:** Not needed since SolrJ uses SLF4J ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons)).
- **JCP/JSR Annotations:** JSR-305 (FindBugs) and related annotations, as well as any JCIP annotations, which are used only for static analysis or documenting concurrency and not needed at runtime ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)).
- **Misc. tool annotations:** e.g. Apache Yetus “audience-annotations” and Maven’s “animal-sniffer-annotations”, which are only used to mark APIs and have no runtime role.

Excluding these ensures they won’t be bundled into the shaded JAR (SolrJ itself excludes them in its POM ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=))). The Micronaut app likely already provides a logging implementation and JDK annotations, so these would be redundant.

## Relocating Conflicting Packages (Jetty and SolrJ)

The critical part of shading is **relocating** packages that would conflict with the main application. In our case, the Micronaut app uses **Jetty 12**, while SolrJ depends on **Jetty 10**. Both share the base package `org.eclipse.jetty.*`, but they are different, incompatible versions. Without relocation, having Jetty 10 and Jetty 12 classes on the same classpath can lead to **NoClassDefFoundError** or method incompatibility at runtime (because the classes collide or override each other). We will use Shadow’s `relocate` to move all Jetty-related packages into a new namespace under `com.krickert`. 

Specifically, we relocate:

- **Jetty packages:** `org.eclipse.jetty.**` → `com.krickert.org.eclipse.jetty.**` (this covers `jetty-client`, `jetty-util`, `jetty-io`, `jetty-http`, `jetty-alpn-*.`, and any other Jetty 10 classes). After relocation, SolrJ’s Jetty 10 classes won’t clash with Jetty 12 on the classpath.
- **SolrJ packages:** `org.apache.solr.**` → `com.krickert.org.apache.solr.**`. This moves all SolrJ classes (and Solr client utility classes) to a separate namespace as well. This ensures that if the application or other libraries use any Apache Solr classes, they won’t conflict with our shaded SolrJ. It essentially makes our SolrJ client an isolated library. (For example, `org.apache.solr.client.solrj.SolrClient` will become `com.krickert.org.apache.solr.client.solrj.SolrClient` inside the shaded JAR.)

By relocating these packages, we **ensure no overlapping classes** between the shaded JAR and the main application. As the Shadow plugin documentation notes, relocating dependencies prevents conflicts with the same classes in the downstream application ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=By%20utilizing%20Shadow%E2%80%99s%20ability%20to,declared%20by%20the%20downstream%20application)](https://gradleup.com/shadow/#:~:text=By%20utilizing%20Shadow%E2%80%99s%20ability%20to,declared%20by%20the%20downstream%20application)). In other words, our Micronaut app can safely have Jetty 12 in the classpath, while our shaded SolrJ (with Jetty 10 inside) uses a different package namespace for Jetty 10 – avoiding any classloading mix-ups. 

*(We typically do not relocate SLF4J; we exclude log implementations instead. The SolrJ code will use SLF4J API, which will delegate to Micronaut’s logging at runtime.)*

## Complete `build.gradle.kts` Configuration

Below is the full Gradle Kotlin DSL build script satisfying the requirements. It applies the Shadow plugin, includes SolrJ with all needed dependencies, excludes the unwanted ones, and configures shading with relocation for Jetty and SolrJ packages:

```kotlin
plugins {
    `java`  // Java plugin for compiling and packaging
    id("com.gradleup.shadow") version "8.3.6"  // GradleUp Shadow plugin for shading (fat JAR)
}

repositories {
    mavenCentral()
}

dependencies {
    // Apache SolrJ 9.8.1, with Solr client and HTTP2 support
    implementation("org.apache.solr:solr-solrj:9.8.1") {
        // Exclude transitive dependencies that SolrJ intentionally omits (logging, annotations, etc.)
        exclude(group = "log4j", module = "log4j")                     // exclude Log4j 1.x
        exclude(group = "commons-logging", module = "commons-logging") // exclude Commons Logging
        exclude(group = "ch.qos.logback", module = "logback-classic")  // exclude Logback
        exclude(group = "ch.qos.logback", module = "logback-core")
        exclude(group = "org.slf4j", module = "slf4j-log4j12")         // exclude SLF4J->Log4j adapter
        exclude(group = "com.google.code.findbugs", module = "jsr305") // exclude JSR305 annotations
        exclude(group = "com.google.code.findbugs", module = "annotations") // exclude FindBugs annotations
        exclude(group = "javax.annotation", module = "javax.annotation-api") // exclude Javax Annotations API
        exclude(group = "org.apache.yetus", module = "audience-annotations") // exclude Yetus annotations
        exclude(group = "org.codehaus.mojo", module = "animal-sniffer-annotations") // exclude Animal Sniffer
    }
}

tasks.shadowJar {
    // (Optional) Set a classifier or output name for the shaded JAR:
    archiveClassifier.set("solrj-shaded")
    // Relocate Jetty 10 packages to avoid conflict with Jetty 12 in Micronaut:
    relocate("org.eclipse.jetty", "com.krickert.org.eclipse.jetty")
    // Relocate SolrJ (and Solr client) packages to isolate them under com.krickert:
    relocate("org.apache.solr", "com.krickert.org.apache.solr")
    // By default, all runtime dependencies (SolrJ + transitive libs) are included in the shadow JAR.
}
```

**Explanation:** The `implementation("org.apache.solr:solr-solrj:9.8.1")` line brings in SolrJ and its dependencies. Inside the dependency block, we use `exclude(...)` for each unwanted transitive dependency (logging frameworks and tool annotations) to prevent them from being packaged. The `tasks.shadowJar { ... }` block then configures the shading. We set a classifier `"solrj-shaded"` for clarity (so the output JAR might be named, e.g., `myproject-solrj-shaded.jar` – you can omit or change the classifier as needed). Then the `relocate` calls move the specified package prefixes into the `com.krickert` namespace. 

After running the Gradle build, the `shadowJar` task will produce a JAR that includes SolrJ 9.8.1 and all its required dependencies (Jetty 10 HTTP2 client libs, Apache HttpClient, Jackson, etc.), with **all Jetty classes relocated** to `com.krickert.org.eclipse.jetty.*` and **all SolrJ classes relocated** to `com.krickert.org.apache.solr.*`. This shaded JAR can be added to the Micronaut 4.8.0 project without causing classpath conflicts with Jetty 12 or duplicating unwanted libraries. The SolrJ client will function normally, using its bundled (relocated) Jetty 10 HTTP client internally, while the rest of the application continues to use Jetty 12 for its purposes – each in its own namespace.

## Verification and Usage

When using the shaded JAR in Micronaut, ensure that Micronaut is **not** also pulling in SolrJ or Jetty 10 separately (to avoid any confusion – likely it isn’t by default). Our configuration already stripped out extra logging frameworks, so SolrJ will log via SLF4J; you just need to have an SLF4J implementation on the classpath (Micronaut includes one by default). With this setup, you have an isolated SolrJ client library that safely coexists with your application’s Jetty 12 server environment.

**References:**

- GradleUp Shadow Plugin – new plugin ID and relocation features ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)](https://gradleup.com/shadow/#:~:text=Previously%20this%20plugin%20was%20developed,908)) ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=Dependency%20bundling%20and%20relocation%20is,the%20library%20or%20application%20code)](https://gradleup.com/shadow/#:~:text=Dependency%20bundling%20and%20relocation%20is,the%20library%20or%20application%20code)) ([[Shadow Gradle Plugin](https://gradleup.com/shadow/#:~:text=By%20utilizing%20Shadow%E2%80%99s%20ability%20to,declared%20by%20the%20downstream%20application)](https://gradleup.com/shadow/#:~:text=By%20utilizing%20Shadow%E2%80%99s%20ability%20to,declared%20by%20the%20downstream%20application))  
- SolrJ 9.8.1 dependencies (Jetty 10 HTTP client, etc.) ([[Maven Repository: org.apache.solr » solr-solrj » 9.8.1](https://mvnrepository.com/artifact/org.apache.solr/solr-solrj/9.8.1#:~:text=Apache%202,22%20%2089)](https://mvnrepository.com/artifact/org.apache.solr/solr-solrj/9.8.1#:~:text=Apache%202,22%20%2089))  
- SolrJ POM excerpt showing excluded dependencies (Log4j, Logback, Commons Logging, JSR305, etc.) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=)) ([[Maven Central: org.apache.solr:solr-solrj:9.1.1](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons)](https://central.sonatype.com/artifact/org.apache.solr/solr-solrj/9.1.1#:~:text=%3Cexclusion%3E%20%3CartifactId%3Ecommons))