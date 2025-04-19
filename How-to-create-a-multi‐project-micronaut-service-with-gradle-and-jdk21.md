# Taming Dependencies: A Guide to Building a Custom Micronaut BOM with Gradle Kotlin DSL and Conditional CI/CD

Managing dependencies and ensuring build consistency across multiple projects can be a significant challenge, especially as systems grow in complexity. In a microservices architecture, or even a well-structured monolith decomposed into modules, keeping library versions aligned is crucial for stability and maintainability. This tutorial details how to establish a robust multi-project build structure using Gradle with the Kotlin DSL, targeting JDK 21. It focuses on creating a central Bill of Materials (BOM) specific to a collection of projects, including both Micronaut and non-Micronaut modules, and leveraging modern Gradle features like version catalogs. Furthermore, it explores strategies for optimizing CI/CD pipelines to build and deploy only those services that have actually changed.

This guide covers the setup for a typical collection of project types:

* **BOM:** A dedicated project to manage and enforce dependency versions.
* **protobuf models:** A library containing Protocol Buffer definitions and related utilities (non-Micronaut).
* **pipeline service core:** A core library for pipeline processing logic (potentially Micronaut-based).
* **pipeline service test utils:** Utilities to aid testing of pipeline services.
* **pipeline instances:** Micronaut microservice implementations utilizing the pipeline core.
* **util:** General utility classes (non-Micronaut).

The goal is to achieve centralized dependency management via a single `libs.versions.toml` file and a custom BOM, streamline the build process with Gradle Kotlin DSL, and implement intelligent CI/CD that avoids unnecessary rebuilds and deployments.

## Part 1: Laying the Foundation - Gradle Multi-Project Setup with Kotlin DSL & JDK 21

The first step is setting up a Gradle multi-project build using the Kotlin DSL (`.gradle.kts`) and configuring it for JDK 21.

### Project Structure

A typical multi-project structure might look like this:

```
your-monorepo/
├── bom/
│   └── build.gradle.kts
├── protobuf-models/
│   ├── src/main/proto/
│   └── build.gradle.kts
├── pipeline-service-core/
│   ├── src/main/kotlin/
│   └── build.gradle.kts
├── pipeline-service-test-utils/
│   ├── src/main/kotlin/
│   └── build.gradle.kts
├── pipeline-instance-A/
│   ├── src/main/kotlin/
│   └── build.gradle.kts
├── util/
│   ├── src/main/kotlin/
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml
├── settings.gradle.kts
├── build.gradle.kts (Root project - often minimal)
└── gradlew
└── gradlew.bat
└── gradle/wrapper/
    └── gradle-wrapper.properties
    └── gradle-wrapper.jar
```

### `settings.gradle.kts`

This file defines the projects included in the build. It resides in the root directory.

```kotlin
// settings.gradle.kts
pluginManagement {
    repositories {
        gradlePluginPortal()
        mavenCentral()
    }
    // Apply Micronaut Platform Catalog plugin here for centralized Micronaut dependency management
    plugins {
        id("io.micronaut.platform.catalog") version "4.5.3" // Use latest compatible version [1]
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral() // Repositories for dependencies
    }
    // Enable the version catalog feature
    versionCatalogs {
        // Gradle automatically looks for libs.versions.toml in gradle/ [2]
        // The Micronaut catalog plugin provides 'mn' catalog [3]
    }
}

rootProject.name = "my-pipeline-system"

// Include all the subprojects
include(
    "bom",
    "protobuf-models",
    "pipeline-service-core",
    "pipeline-service-test-utils",
    "pipeline-instance-A",
    "util"
)
// Add more pipeline instances or other modules as needed
// include("pipeline-instance-B")

```

Key points:

* **`pluginManagement`:** Declares where Gradle should find plugins, including the essential `gradlePluginPortal()`.[4] It's also the recommended place to apply settings plugins like `io.micronaut.platform.catalog`.[1, 5] Applying the Micronaut catalog plugin here makes Micronaut's curated dependencies available via the `mn` accessor throughout the build.[3]
* **`dependencyResolutionManagement`:** Configures repositories for project dependencies and enables the version catalog feature.[2]
* **`rootProject.name`:** Assigns a logical name to the build.[4]
* **`include(...)`:** Lists the subdirectories that contain Gradle projects to be included in the build.[4]

### Root `build.gradle.kts`

The root `build.gradle.kts` is often minimal, primarily used for applying plugins or configurations common to *all* subprojects (though convention plugins in `buildSrc` or included builds are often preferred for more complex logic sharing).[4, 6] For this setup, it might only define basic plugins or configurations.

```kotlin
// build.gradle.kts (Root project)
plugins {
    // Apply base plugin for common tasks like 'clean'
    base
    // Apply Kotlin plugin to the root if needed, often applied in subprojects instead
    // kotlin("jvm") version "1.9.25" apply false // 'apply false' makes it available but doesn't apply it here [6]
}

// Common configurations can be placed here, but often better handled
// via convention plugins or within specific subprojects.
```

### JDK 21 Configuration

Gradle needs to be configured to use JDK 21 for compilation and testing. Gradle versions 8.4 and later support *building* with JDK 21 using toolchains, while Gradle 8.5 and later support *running* Gradle itself on JDK 21.[7, 8, 9, 10] It's recommended to use the latest Gradle version (check compatibility matrix [9]) and configure toolchains in relevant subprojects or via convention plugins.

In a subproject's `build.gradle.kts` (or a convention plugin):

```kotlin
// In a subproject's build.gradle.kts or a convention plugin
plugins {
    kotlin("jvm") // Or other Kotlin plugins
    // Apply java plugin if using Java sources or for toolchain configuration
    java
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21)) // Configure toolchain for JDK 21 [10, 11, 12]
    }
}

// Ensure Kotlin tasks use the toolchain implicitly or set explicitly if needed
tasks.withType<org.jetbrains.kotlin.gradle.tasks.KotlinCompile>().configureEach {
    compilerOptions {
        // jvmTarget can often be inferred from the toolchain [11]
        // Explicitly set if needed: jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21)
        freeCompilerArgs.add("-Xjsr305=strict")
    }
}

// Ensure Java compile tasks also align if mixing Java/Kotlin
tasks.withType<JavaCompile>().configureEach {
    options.release.set(21)
}
```

Ensure the `gradle-wrapper.properties` file points to a compatible Gradle version (e.g., 8.5+ for running on JDK 21).[8, 10]

### Centralized Dependency Management: `gradle/libs.versions.toml`

The cornerstone of consistent dependency management is the version catalog file, conventionally `gradle/libs.versions.toml`.[2, 13] This TOML file centralizes version numbers and dependency coordinates, making build scripts cleaner and updates easier.[14, 15]

```toml
# gradle/libs.versions.toml

[versions]
# Micronaut - Managed via micronautVersion property or mn catalog override [1, 5]
# Example: Use mn catalog, but override core if needed via mn-override.versions.toml or DSL
# micronaut = "4.7.6" # Or set in gradle.properties
micronautPlatform = "4.5.3" # Version for Micronaut Gradle plugins & Platform BOM/Catalog [1, 3]
kotlin = "1.9.25" # Ensure compatibility with Micronaut & Gradle [9, 16]
gradleProtobufPlugin = "0.9.4" # Check for latest compatible version
protobuf = "3.25.3" # Protobuf Java runtime version
grpc = "1.65.0" # Example: If using gRPC with Protobuf
junit = "5.10.3"
slf4j = "2.0.13"
jackson = "2.17.1" # Example: Non-Micronaut Jackson version
guava = "33.2.1-jre"

[libraries]
# Kotlin
kotlin-stdlib = { module = "org.jetbrains.kotlin:kotlin-stdlib-jdk8", version.ref = "kotlin" }
kotlin-reflect = { module = "org.jetbrains.kotlin:kotlin-reflect", version.ref = "kotlin" }

# Micronaut - Dependencies often referenced via 'mn' catalog from the plugin [3, 17]
# Example direct references (alternative or for non-platform modules):
# micronaut-inject = { module = "io.micronaut:micronaut-inject", version.ref = "micronaut" }
# micronaut-runtime = { module = "io.micronaut:micronaut-runtime", version.ref = "micronaut" }
# micronaut-jackson-databind = { module = "io.micronaut:micronaut-jackson-databind", version.ref = "micronaut" } # If needed [18]

# Protobuf / gRPC
protobuf-java = { module = "com.google.protobuf:protobuf-java", version.ref = "protobuf" }
protobuf-kotlin = { module = "com.google.protobuf:protobuf-kotlin", version.ref = "protobuf" } # If using Kotlin protos
grpc-stub = { module = "io.grpc:grpc-stub", version.ref = "grpc" }
grpc-protobuf = { module = "io.grpc:grpc-protobuf", version.ref = "grpc" }

# Testing
junit-jupiter-api = { module = "org.junit.jupiter:junit-jupiter-api", version.ref = "junit" }
junit-jupiter-engine = { module = "org.junit.jupiter:junit-jupiter-engine", version.ref = "junit" }
# micronaut-test-junit5 = { module = "io.micronaut.test:micronaut-test-junit5", version.ref = "micronaut" } # Via mn catalog usually

# Utilities
slf4j-api = { module = "org.slf4j:slf4j-api", version.ref = "slf4j" }
slf4j-simple = { module = "org.slf4j:slf4j-simple", version.ref = "slf4j" } # Example implementation
jackson-databind = { module = "com.fasterxml.jackson.core:jackson-databind", version.ref = "jackson" }
guava = { module = "com.google.guava:guava", version.ref = "guava" }

# Example of defining the Micronaut Platform BOM explicitly if not using the plugin's auto-import
# micronaut-platform = { module = "io.micronaut.platform:micronaut-platform", version.ref = "micronautPlatform" } # [3, 18]

[bundles]
testing-jvm = ["junit-jupiter-api", "junit-jupiter-engine"]
# Example: micronaut-testing = ["mn.micronaut.test.junit5"] # Using mn catalog reference

[plugins]
kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }
kotlin-kapt = { id = "org.jetbrains.kotlin.kapt", version.ref = "kotlin" }
micronaut-application = { id = "io.micronaut.application", version.ref = "micronautPlatform" }
micronaut-library = { id = "io.micronaut.library", version.ref = "micronautPlatform" }
protobuf = { id = "com.google.protobuf", version.ref = "gradleProtobufPlugin" }
# java-platform defined in bom/build.gradle.kts directly
```

Key sections [2, 13]:

* **`[versions]`:** Defines reusable version strings.
* **`[libraries]`:** Maps aliases (e.g., `kotlin-stdlib`) to Maven coordinates (`group:name:version`). Uses `version.ref` to link to the `[versions]` section. Micronaut dependencies are often accessed via the `mn` catalog provided by the `io.micronaut.platform.catalog` plugin, but can be defined here explicitly if needed.[17]
* **`[bundles]`:** Groups related libraries under a single alias (e.g., `testing-jvm`).[15]
* **`[plugins]`:** Declares plugin IDs and versions, allowing them to be referenced using `alias(libs.plugins....)` in build scripts.[2, 14]

## Part 2: The Heart of Consistency - Creating the Custom BOM

A Bill of Materials (BOM) is a special Maven POM file (or equivalent Gradle module metadata) that lists recommended versions for a set of related dependencies.[19, 20] It allows consuming projects to declare dependencies without specifying versions, inheriting them from the BOM. Micronaut provides its own platform BOM [3, 18], but creating a *custom* BOM allows tailoring the dependency set and versions specifically for *your* collection of projects, including both Micronaut and third-party libraries.

The `java-platform` Gradle plugin is used to create this custom BOM.[19, 21, 22, 23]

### `bom/build.gradle.kts`

This file configures the dedicated `bom` subproject.

```kotlin
// bom/build.gradle.kts
import net.researchgate.release.ReleaseExtension // If using release plugin

plugins {
    `java-platform` // Core plugin for creating the BOM [21, 22]
    `maven-publish` // Needed to publish the BOM
    // id("net.researchgate.release") version "3.1.0" // Optional: If versioning/releasing the BOM itself [24]
}

group = "com.yourcompany.pipeline" // Set your group ID
// Version can be set here, via root gradle.properties, or via release plugin
version = "1.0.0-SNAPSHOT"

javaPlatform {
    // By default, platforms only allow constraints.
    // If you needed to enforce a dependency (rare for a BOM), enable this:
    // allowDependencies() [21, 23]
}

dependencies {
    constraints {
        // --- Micronaut Dependencies ---
        // Import the Micronaut Platform BOM to inherit its recommendations [3, 18]
        // This ensures your custom BOM aligns with Micronaut's tested versions.
        api(platform(mn.micronaut.platform)) // Reference via 'mn' catalog provided by settings plugin

        // Explicitly constrain specific Micronaut modules if needed (versions usually come from mn.micronaut.platform)
        // api(mn.micronaut.inject)
        // api(mn.micronaut.runtime)
        // api(mn.micronaut.jackson.databind) // If Micronaut Jackson is used [18]
        // api(mn.micronaut.data.jdbc) // Example: If using Micronaut Data JDBC

        // --- Non-Micronaut Project Dependencies ---
        // Define constraints for your own shared libraries using catalog aliases
        api(libs.protobuf.java)
        api(libs.protobuf.kotlin) // If used
        api(libs.grpc.stub) // If used
        api(libs.guava)
        api(libs.jackson.databind) // Non-Micronaut Jackson

        // --- Testing Dependencies ---
        api(libs.bundles.testing.jvm) // Constrain JUnit versions via bundle
        // api(mn.micronaut.test.junit5) // Micronaut test dependencies (usually via mn.micronaut.platform)

        // --- Other Third-Party Dependencies ---
        api(libs.slf4j.api)

        // --- Constraints for your own modules (published separately) ---
        // If subprojects like protobuf-models or util are published artifacts,
        // constrain their versions here as well. The version can come from libs.versions.toml
        // or be managed differently (e.g., independent versioning).
        // Example assuming they share the root project version:
        // api("com.yourcompany.pipeline:protobuf-models:${project.version}")
        // api("com.yourcompany.pipeline:util:${project.version}")
    }
}

// Configure Publishing (to Maven Local or a remote repository)
publishing {
    publications {
        create<MavenPublication>("mavenJavaPlatform") {
            from(components["javaPlatform"]) // Publish the platform component

            // Customize POM metadata if needed
            pom {
                name.set("My Pipeline System BOM")
                description.set("Bill of Materials for My Pipeline System components")
                // Add license, developer info, etc.
            }
        }
    }
    repositories {
        // Example: Publish to Maven Local for testing
        mavenLocal()
        // Example: Publish to a remote repository (configure URL and credentials)
        // maven {
        //     url = uri("[https://your.artifactory.url/repo](https://your.artifactory.url/repo)")
        //     credentials {
        //         username = System.getenv("ARTIFACTORY_USER")
        //         password = System.getenv("ARTIFACTORY_PASSWORD")
        //     }
        // }
    }
}

// Optional: Release plugin configuration if managing BOM version separately
// configure<ReleaseExtension> {
//     // Configuration similar to [59]
// }

```

Key aspects:

* **`java-platform` plugin:** Designates this project as a platform.[21]
* **`maven-publish` plugin:** Enables publishing the generated BOM to a Maven repository.[23]
* **`constraints` block:** This is where the magic happens. It defines the recommended versions.[21, 22]
    * `api(platform(mn.micronaut.platform))`: Crucially, this imports Micronaut's own platform BOM. Your custom BOM *builds upon* Micronaut's recommendations, ensuring compatibility.[3, 18, 25] The `mn.micronaut.platform` comes from the catalog plugin applied in `settings.gradle.kts`.
    * `api(...)`: Declares constraints for other dependencies (your own libraries, third-party tools) using aliases from `libs.versions.toml`.[21] The `api` scope makes these constraints visible during compilation and runtime.[21]
    * Using `platform(...)` imports versions from another BOM, while direct `api(...)` calls constrain specific artifact versions.
* **`publishing` block:** Configures how and where to publish the BOM artifact.[23] It publishes the `javaPlatform` component created by the plugin.

This `bom` project now acts as the single source of truth for dependency versions across your entire multi-project build.

## Part 3: Wiring it Up - Configuring Subprojects

With the version catalog and the custom BOM in place, configuring the individual subprojects becomes much cleaner.

### Common Configuration Principles

1.  **Apply Necessary Plugins:** Use the `plugins {}` block with aliases from `libs.versions.toml`.[14, 26]
2.  **Import the Custom BOM:** Use `implementation(platform(project(":bom")))` to import the locally defined BOM.[19, 22, 27] This ensures the project adheres to the versions defined in the `bom` project. For test dependencies, use `testImplementation(platform(project(":bom")))`.
3.  **Declare Dependencies:** Add specific dependencies needed by the project using aliases from `libs.versions.toml` or the `mn` catalog, *without* specifying versions.[2, 15, 22]

### Example: `protobuf-models/build.gradle.kts`

This project contains Protobuf definitions and is not Micronaut-based.

```kotlin
// protobuf-models/build.gradle.kts
import com.google.protobuf.gradle.* // Required for protobuf plugin configuration [28]

plugins {
    `java-library` // It's a library project
    alias(libs.plugins.kotlin.jvm) // Assuming helper utilities are in Kotlin
    alias(libs.plugins.protobuf) // Apply protobuf plugin [29]
}

group = "com.yourcompany.pipeline"
version = project.version // Inherit version from root or manage independently

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21)) // Use consistent JDK
    }
}

dependencies {
    // Import the custom BOM to manage dependency versions
    implementation(platform(project(":bom")))
    testImplementation(platform(project(":bom")))

    // Protobuf runtime dependencies (versions managed by BOM)
    implementation(libs.protobuf.java)
    implementation(libs.protobuf.kotlin) // If using Kotlin extensions or generated Kotlin protos [30]
    // implementation(libs.grpc.stub) // If using gRPC services

    // Other dependencies needed by helper utilities
    implementation(libs.kotlin.stdlib)
    implementation(libs.guava) // Example utility library

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
}

// Configure Protobuf generation [29, 30, 31]
protobuf {
    protoc {
        // Use the protoc executable from the artifact defined in the BOM (via constraints)
        // Or specify directly if not in BOM:
        artifact = "com.google.protobuf:protoc:${libs.versions.protobuf.get()}"
    }
    generateProtoTasks {
        all().forEach { task ->
            // Configure Java generation (default)
            task.builtins {
                create("java") {
                    // option("lite") // Use lite runtime if needed, e.g., for Android [31]
                }
            }
            // Configure Kotlin generation if needed [30]
            // task.builtins {
            //     create("kotlin") { }
            // }
            // Configure gRPC generation if needed [31, 32]
            // task.plugins {
            //     create("grpc") {
            //         artifact = "io.grpc:protoc-gen-grpc-java:${libs.versions.grpc.get()}"
            //     }
            // }
            // task.builtins {
            //     create("grpc") { // If using built-in grpc generator
            //         option("lite")
            //     }
            // }

            // Ensure generated sources are added to the correct source set
            task.outputs.upToDateWhen { false } // Often needed to ensure regeneration
        }
    }
}

// Ensure generated sources are recognized by IDEs and compilation [33]
// The protobuf plugin often handles this, but manual configuration might be needed:
// sourceSets.main {
//     java {
//         srcDirs(layout.buildDirectory.dir("generated/source/proto/main/java"))
//         srcDirs(layout.buildDirectory.dir("generated/source/proto/main/kotlin")) // If generating Kotlin
//         srcDirs(layout.buildDirectory.dir("generated/source/proto/main/grpc")) // If generating gRPC
//     }
// }

```

### Example: `pipeline-service-core/build.gradle.kts`

This is a library, potentially using Micronaut for dependency injection or configuration.

```kotlin
// pipeline-service-core/build.gradle.kts
plugins {
    `java-library` // It's a library
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.kotlin.kapt) // Needed for Micronaut annotation processing with Kotlin [1, 5]
    alias(libs.plugins.micronaut.library) // Use Micronaut library plugin [1, 5]
}

group = "com.yourcompany.pipeline"
version = project.version

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

// Micronaut configuration (optional overrides) [1]
micronaut {
    // version.set(libs.versions.micronaut) // Usually inherited from BOM/platform
    processing {
        incremental(true)
        annotations("com.yourcompany.pipeline.*")
    }
    // Override specific Micronaut module versions if absolutely necessary
    // coreVersion.set("4.x.y")
}

dependencies {
    // Import the custom BOM
    implementation(platform(project(":bom")))
    kapt(platform(project(":bom"))) // For annotation processors
    testImplementation(platform(project(":bom")))
    kaptTest(platform(project(":bom")))

    // Micronaut dependencies (versions managed by BOM via mn.micronaut.platform)
    kapt(mn.micronaut.inject.java) // Annotation processor
    implementation(mn.micronaut.inject)
    implementation(mn.micronaut.runtime)
    // Add other Micronaut modules as needed, e.g.:
    // implementation(mn.micronaut.jackson.databind)

    // Project dependencies
    api(project(":protobuf-models")) // Expose protobuf models via API
    api(project(":util")) // Expose utilities via API

    // Other direct dependencies
    implementation(libs.kotlin.stdlib)
    implementation(libs.kotlin.reflect)
    implementation(libs.slf4j.api)

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
    testImplementation(mn.micronaut.test.junit5) // Micronaut testing support
    kaptTest(mn.micronaut.inject.java) // Processor for tests
}

// Kotlin compiler options (may inherit from root/convention plugin)
tasks.withType<org.jetbrains.kotlin.gradle.tasks.KotlinCompile>().configureEach {
    compilerOptions {
        // jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21) // Usually inferred
    }
}
```

### Example: `pipeline-instance-A/build.gradle.kts`

This is a runnable Micronaut microservice.

```kotlin
// pipeline-instance-A/build.gradle.kts
plugins {
    alias(libs.plugins.kotlin.jvm)
    alias(libs.plugins.kotlin.kapt)
    alias(libs.plugins.micronaut.application) // Use Micronaut application plugin [1, 5, 34]
    // id("com.google.cloud.tools.jib") // Example: If using Jib for containerization
}

group = "com.yourcompany.pipeline"
version = project.version

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

// Micronaut configuration [1]
micronaut {
    runtime("netty") // Specify runtime (netty, tomcat, jetty)
    testRuntime("junit5")
    processing {
        incremental(true)
        annotations("com.yourcompany.pipeline.*")
    }
    // Configure main class if not default
    mainClass("com.yourcompany.pipeline.instanceA.Application")
}

dependencies {
    // Import the custom BOM
    implementation(platform(project(":bom")))
    kapt(platform(project(":bom")))
    testImplementation(platform(project(":bom")))
    kaptTest(platform(project(":bom")))

    // Micronaut dependencies
    kapt(mn.micronaut.inject.java)
    implementation(mn.micronaut.inject)
    implementation(mn.micronaut.runtime)
    implementation(mn.micronaut.http.server.netty) // Netty server dependency
    implementation(mn.micronaut.http.client) // If making HTTP calls
    implementation(mn.micronaut.jackson.databind) // Or other JSON binder [18]

    // Project dependencies
    implementation(project(":pipeline-service-core"))
    implementation(project(":protobuf-models")) // Direct dependency if needed, often via core
    implementation(project(":util"))

    // Other dependencies
    implementation(libs.kotlin.stdlib)
    implementation(libs.kotlin.reflect)
    runtimeOnly(libs.slf4j.simple) // Example logging implementation for runtime

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
    testImplementation(mn.micronaut.test.junit5)
    testImplementation(project(":pipeline-service-test-utils")) // Include test utilities
    kaptTest(mn.micronaut.inject.java)
}

application {
    mainClass.set("com.yourcompany.pipeline.instanceA.Application") // Configure main class for Application plugin [4]
}

// Optional: GraalVM Native Image configuration (enabled by micronaut.application plugin) [5, 34]
// tasks.named("nativeCompile") {... }

// Optional: Docker configuration (enabled by micronaut.application plugin) [1]
// tasks.named("dockerBuild") {... }
// tasks.named("dockerBuildNative") {... }
```

### Example: `util/build.gradle.kts`

A simple utility library, not Micronaut-based.

```kotlin
// util/build.gradle.kts
plugins {
    `java-library`
    alias(libs.plugins.kotlin.jvm)
}

group = "com.yourcompany.pipeline"
version = project.version

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

dependencies {
    // Import the custom BOM
    implementation(platform(project(":bom")))
    testImplementation(platform(project(":bom")))

    // Direct dependencies (versions managed by BOM)
    implementation(libs.kotlin.stdlib)
    api(libs.guava) // Example: Expose Guava via API

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
}
```

By consistently applying the BOM and using version catalog aliases, each subproject benefits from centralized version management, reducing configuration duplication and potential version conflicts.[19]

## Part 4: Building Smarter, Not Harder - Conditional CI/CD

A key goal in a multi-project repository (monorepo) is to avoid rebuilding and redeploying components that haven't changed. This requires detecting which projects are affected by a given set of code changes and triggering CI/CD jobs conditionally.

### Detecting Changed Projects

Several strategies can be employed to identify changed projects:

1.  **Gradle Build Cache:**
    * **How it works:** Gradle automatically tracks task inputs (source files, dependencies, properties) and outputs.[35, 36] If neither inputs nor outputs have changed since the last execution, the task is marked `UP-TO-DATE` and skipped.[35, 37] Enabling the build cache (`org.gradle.caching=true` in `gradle.properties` or `--build-cache` CLI flag) allows Gradle to reuse task outputs from previous builds, potentially even from different machines if a remote cache is configured.[38, 39]
    * **Pros:** Built into Gradle, relatively easy to enable for local and remote caching. Significantly speeds up builds by avoiding redundant work.
    * **Cons:** Primarily avoids task *execution*, not necessarily deployment. A deployment task might still run even if the application code is `UP-TO-DATE` unless the deployment task itself has inputs that reflect the application's state. It doesn't inherently provide a list of *which projects* had tasks executed vs. skipped, making it harder to drive conditional deployment logic directly without additional tooling.[38] It relies on accurate input/output declarations for custom tasks.[35, 37, 40]
    * **Use Case:** Essential for speeding up the build and test phases within CI. Less direct for controlling deployment steps.

2.  **Custom Git Diff Scripting:**
    * **How it works:** Use `git diff` (e.g., `git diff --name-only <base-commit> HEAD`) within a CI script to get a list of changed files.[41, 42] Write custom logic (e.g., a shell script or Gradle task) to map these files back to their corresponding Gradle projects. This script then needs to determine which *other* projects depend on the changed ones (downstream dependencies). Gradle tasks like `dependencies` or `projects` can provide project structure information, but calculating the full downstream impact requires graph traversal logic.[43, 44] The `buildDependents` task can build a project *and* those that depend on it, which can be useful if triggered selectively.[45]
    * **Pros:** Highly customizable, doesn't require external tools beyond Git and scripting. Full control over the logic.
    * **Cons:** Requires writing and maintaining potentially complex scripting logic for file-to-project mapping and dependency graph traversal. Can be fragile if project structure changes. Determining downstream dependencies accurately can be non-trivial.[46, 47]
    * **Example (`find-affected-projects.sh` - Conceptual):**
        ```bash
        #!/bin/bash
        # Conceptual script - requires implementation
        CHANGED_FILES="$1"
        AFFECTED_PROJECTS=""
        DEPLOYABLE_SERVICES=""
        BUILD_TASKS=""

        # 1. Map changed files to Gradle project paths (e.g., check file paths against project dirs)
        #... logic to populate initial AFFECTED_PROJECTS...

        # 2. Use Gradle or custom logic to find projects depending on the initial set
        # Example:./gradlew :changedProject:dependencies might help, but needs parsing
        # Example:./gradlew projects to list all, then build graph manually
        #... logic to add dependent projects to AFFECTED_PROJECTS...

        # 3. Generate Gradle task list (e.g., :projA:build :projB:build)
        for proj in $AFFECTED_PROJECTS; do
          BUILD_TASKS="$BUILD_TASKS :$proj:build"
          # Identify deployable services (e.g., pipeline-instance-*)
          if [[ "$proj" == pipeline-instance-* ]]; then
            DEPLOYABLE_SERVICES="$DEPLOYABLE_SERVICES $proj"
          fi
        done

        echo "::set-output name=build_tasks::$BUILD_TASKS"
        echo "::set-output name=deployable_services::$DEPLOYABLE_SERVICES"
        ```

3.  **Third-Party Tools (e.g., Nx):**
    * **How it works:** Tools like Nx specialize in monorepo management. They build a dependency graph of the projects in the repository and provide commands like `nx affected --target=<task>`.[48, 49] Nx uses Git history to determine changed files, maps them to projects in its graph, identifies dependent projects, and runs the specified target (e.g., `build`, `test`, `deploy`) only on that affected subset.[50] Nx has plugins for various ecosystems, including Gradle (`@nx/gradle`), which can infer projects and tasks.[50, 51]
    * **Pros:** Provides robust, built-in "affected" logic. Often integrates well with CI and offers features like distributed task execution and caching.[48, 52] Reduces the need for custom scripting.
    * **Cons:** Introduces an additional tool dependency and learning curve. Configuration is required (`nx.json`). May have limitations or require workarounds depending on the specific build tool integration (though `@nx/gradle` aims to bridge this).[50, 53]
    * **Use Case:** A powerful option for large or complex monorepos where managing affected logic manually becomes burdensome.

4.  **Gradle Plugins (e.g., AffectedModuleDetector, ChangedProjectsTaskPlugin):**
    * **How it works:** Specific Gradle plugins exist to tackle this problem. They typically integrate with Git, identify changed files/modules, and provide tasks or mechanisms to run other tasks only on the affected modules and potentially their dependents.[41, 54] For example, `ChangedProjectsTaskPlugin` runs a specified task based on git diff results [41], while `AffectedModuleDetector` provides tasks like `runAffectedUnitTests`.[54]
    * **Pros:** Integrates directly into the Gradle build. Can simplify the logic compared to pure scripting.
    * **Cons:** Relies on third-party plugins, which need to be maintained and compatible. May have specific configuration requirements or limitations.

For most teams starting out, combining the **Gradle Build Cache** (for task skipping) with **Custom Git Diff Scripting** (for conditional deployment logic) offers a good balance. As complexity grows, exploring **Nx** or dedicated **Gradle plugins** becomes more appealing.

### Conceptual CI/CD Pipeline Logic

Regardless of the detection method, the CI/CD pipeline (e.g., GitHub Actions, GitLab CI) needs to incorporate this logic.

**Conceptual GitHub Actions Workflow:**

```yaml
#.github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]

env:
  # Determine base SHA for comparison (e.g., last successful main commit or PR base)
  BASE_SHA: ${{ github.event_name == 'pull_request' && github.event.pull_request.base.sha |
| github.event.before }}

jobs:
  build_and_test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 0 # Needed for git diff to work correctly

      - name: Set up JDK 21
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: '21'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v3
        with:
          # Enable Gradle Build Cache for GitHub Actions
          cache-read-only: ${{ github.ref!= 'refs/heads/main' }} # Only write cache on main branch merges

      - name: Get changed files
        id: changed_files
        run: |
          echo "FILES=$(git diff --name-only ${{ env.BASE_SHA }} ${{ github.sha }} | xargs)"
          echo "changed_files=${FILES}" >> $GITHUB_OUTPUT

      - name: Determine affected Gradle projects # Using a custom script
        id: affected_projects
        run: |
          # This script needs to implement the logic described earlier
          # It should output the list of tasks to run and services to deploy
         ./scripts/find-affected-projects.sh "${{ steps.changed_files.outputs.changed_files }}"
        # Example outputs expected from script:
        # ::set-output name=build_tasks::":pipeline-service-core:build :pipeline-instance-A:build"
        # ::set-output name=deployable_services::"pipeline-instance-A"
        # ::set-output name=run_all::"false" # Flag if all projects should run (e.g., BOM change)

      - name: Build & Test Affected Projects
        if: steps.affected_projects.outputs.build_tasks!= '' |
| steps.affected_projects.outputs.run_all == 'true'
        run: |
          if [[ "${{ steps.affected_projects.outputs.run_all }}" == "true" ]]; then
            echo "Building all projects..."
           ./gradlew build --build-cache
          else
            echo "Building affected projects: ${{ steps.affected_projects.outputs.build_tasks }}"
           ./gradlew ${{ steps.affected_projects.outputs.build_tasks }} --build-cache
          fi

      # Add steps for publishing artifacts (e.g., JARs, BOM) if needed, potentially conditional

  deploy:
    needs: build_and_test
    if: github.ref == 'refs/heads/main' && (steps.affected_projects.outputs.deployable_services!= '' |
| steps.affected_projects.outputs.run_all == 'true') # Only deploy on main merge if services changed
    runs-on: ubuntu-latest
    steps:
      # Checkout, Setup JDK, Setup Gradle...

      # Download artifacts if necessary (e.g., from build job or cache)

      - name: Deploy Affected Services # Using a custom script
        run: |
          # This script needs logic to deploy the specific services
          # identified in the 'affected_projects' step.
          if [[ "${{ needs.build_and_test.outputs.run_all }}" == "true" ]]; then
            echo "Deploying all services..."
            #./scripts/deploy-all-services.sh
          else
             echo "Deploying services: ${{ needs.build_and_test.outputs.deployable_services }}"
             #./scripts/deploy-affected-services.sh "${{ needs.build_and_test.outputs.deployable_services }}"
          fi
        env:
          # Pass necessary secrets/credentials
          DEPLOY_KEY: ${{ secrets.DEPLOY_KEY }}

```

**Conceptual GitLab CI Workflow:**

GitLab CI offers the `rules:changes` keyword which can simplify triggering jobs based on file changes, potentially reducing the need for complex diff scripting within the job itself, especially when combined with parent pipeline includes.[55, 56]

```yaml
#.gitlab-ci.yml
stages:
  - build
  - test
  - deploy

variables:
  # Enable Gradle Build Cache (local to runner)
  GRADLE_USER_HOME: $CI_PROJECT_DIR/.gradle
  GRADLE_OPTS: "-Dorg.gradle.daemon=false"

cache:
  key: "$CI_COMMIT_REF_SLUG" # Cache per branch
  paths:
    -.gradle/wrapper
    -.gradle/caches
  policy: pull-push # Push cache only on success

default:
  image: eclipse-temurin:21-jdk # Use a JDK 21 image

# Template for build/test jobs triggered by changes
.build_template: &build_definition
  stage: build
  script:
    -./gradlew build --build-cache # Build cache helps skip unchanged tasks within the project
  artifacts:
    paths:
      - "**/build/libs/*.jar" # Save artifacts for deployment
    expire_in: 1 week

# --- Define jobs per project, using rules:changes ---

build_protobuf_models:
  <<: *build_definition
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
      changes:
        - protobuf-models/**/*
        - bom/**/* # Rebuild if BOM changes
        - gradle/libs.versions.toml
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH # Always build on main

build_util:
  <<: *build_definition
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
      changes:
        - util/**/*
        - bom/**/*
        - gradle/libs.versions.toml
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

build_pipeline_core:
  <<: *build_definition
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
      changes:
        - pipeline-service-core/**/*
        - protobuf-models/**/* # Dependency
        - util/**/* # Dependency
        - bom/**/*
        - gradle/libs.versions.toml
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

build_pipeline_instance_A:
  <<: *build_definition
  rules:
    - if: $CI_PIPELINE_SOURCE == 'merge_request_event'
      changes:
        - pipeline-instance-A/**/*
        - pipeline-service-core/**/* # Dependency
        - protobuf-models/**/* # Transitive Dependency
        - util/**/* # Transitive Dependency
        - bom/**/*
        - gradle/libs.versions.toml
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

# --- Define Deploy Job ---
deploy_pipeline_instance_A:
  stage: deploy
  script:
    - echo "Deploying pipeline-instance-A..."
    # Add deployment commands here, using artifacts from build job
    # Example: java -jar pipeline-instance-A/build/libs/pipeline-instance-A-*.jar
  rules:
    # Only deploy on main branch IF the specific instance or its core dependencies changed
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      changes:
        - pipeline-instance-A/**/*
        - pipeline-service-core/**/*
        - protobuf-models/**/*
        - util/**/*
        - bom/**/*
        - gradle/libs.versions.toml
  needs: ["build_pipeline_instance_A"] # Ensure build job succeeded
```

Key considerations for CI/CD:

* **Triggering:** Pipelines should run on pushes/merges to main and pull requests.
* **Base SHA:** Correctly identifying the base commit for `git diff` is crucial in CI environments.[49]
* **Dependency Graph:** The CI logic must understand project dependencies to build downstream consumers.[42, 46, 54]
* **Caching:** Utilize both Gradle's build cache and CI platform caching (for dependencies, Gradle wrapper) to maximize speed.[38, 39, 56, 57]
* **Deployment:** Deployment steps should only run for merge commits to the main branch and only target the services identified as changed (or dependent on changes).

## Part 5: Managing Evolution - Monorepo Versioning Strategies

A critical decision in a monorepo is how to version the individual projects.[58] This choice significantly impacts the release process and CI/CD strategy.

### The Versioning Dilemma

Should all projects (`bom`, `protobuf-models`, `pipeline-service-core`, `pipeline-instance-A`, `util`, etc.) share one single version number, or should each project maintain its own independent version? [58]

### Unified Versioning

* **How it works:** A single version (e.g., `1.2.3`) is defined, typically in the root `gradle.properties` file. All subprojects inherit this version. When a release occurs, this single version is bumped (e.g., to `1.2.4` or `1.3.0`), and *all* subprojects are published/released with this new version, regardless of whether they contained changes.
* **Pros:**
    * **Simplicity:** Easy to understand and manage the overall version of the system.
    * **Traceability:** Version `X` of the repository definitively contains version `X` of every component.[58]
    * **Atomic Changes:** Aligns well with the monorepo philosophy of atomic commits where everything at a given commit hash is designed to work together.[52]
    * **Internal Dependencies:** Simplifies dependencies *within* the monorepo, as all projects implicitly depend on the same version of each other.
* **Cons:**
    * **Inefficient Publishing:** Leads to publishing potentially many unchanged artifacts during each release, consuming repository space and bandwidth.[46]
    * **Noisy Changelogs:** If changelogs are generated per project, they will show version bumps even without functional changes.
    * **Less Meaningful Versions:** The version number of an individual component might not reflect the extent of changes *within that specific component*.
    * **Poor Fit for Unrelated Projects:** If projects within the monorepo are logically independent, forcing them onto a single version scheme doesn't make sense.[58]
* **CI/CD Implications:** While change detection (Part 4) is still valuable for optimizing the *build and test* phases, the *publish/deploy* phase might still involve all modules. Alternatively, extra logic could be added to check if an artifact with the target version already exists in the repository and skip publishing if it does (and is identical).[46] The release process itself (bumping the version, tagging) is simpler.

### Independent Versioning

* **How it works:** Each subproject (`protobuf-models`, `pipeline-service-core`, `pipeline-instance-A`, `util`) manages its own version independently. This could be stored in each subproject's `build.gradle.kts` or `gradle.properties`, or determined dynamically based on commit history/tags affecting that project. Dependencies between projects must specify the exact version required (e.g., `pipeline-instance-A` depends on `pipeline-service-core:1.4.2`).
* **Pros:**
    * **Efficient Publishing:** Only projects with actual changes (or whose dependencies changed) get a new version and are published/deployed. This aligns perfectly with the conditional CI/CD strategy.
    * **Meaningful Versions:** Each project's version reflects its own evolution. Semantic versioning can be applied more accurately per project.
    * **Clearer Changelogs:** Changelogs per project accurately reflect the changes made in that version.
    * **Flexibility:** Better suited for monorepos containing less tightly coupled or independently deployable projects.[58]
* **Cons:**
    * **Complexity:** Managing inter-project dependencies and versions becomes significantly more complex. Need to ensure `pipeline-instance-A` depends on a compatible version of `pipeline-service-core`.
    * **Tooling Required:** Requires robust tooling to manage the versioning and release process (e.g., identifying changed projects, calculating the next appropriate version based on change type, updating dependent projects, tagging). Manual management is error-prone.
    * **Potential Internal "Dependency Hell":** Careful management is needed to avoid conflicting version requirements between projects within the monorepo.
    * **Workflow Friction:** A single logical change might require multiple PRs (e.g., release new version of `pipeline-service-core`, then update `pipeline-instance-A` to use it), which can slow down development if not handled well.[46]
* **CI/CD Implications:** Naturally supports the "build/deploy only changed" model. The release process is more complex, requiring steps to:
    1.  Identify changed projects since the last release/tag.
    2.  Determine the correct next version for each changed project (e.g., using conventional commits).
    3.  Update `build.gradle.kts` or `gradle.properties` files with new versions.
    4.  Update downstream dependents within the monorepo to use the new versions.
    5.  Commit version changes.
    6.  Tag the commit appropriately (potentially multiple tags).
    7.  Publish the changed artifacts.

### Tooling Assist: Release Plugins

Automating the release process is highly recommended, especially with independent versioning. Plugins like `researchgate/gradle-release` aim to provide a Maven-like release workflow for Gradle.[59]

They typically handle:

* Checking for uncommitted changes or SNAPSHOT dependencies.
* Prompting for release and next development versions.
* Updating version properties (e.g., in `gradle.properties`).
* Committing version changes.
* Creating SCM tags (e.g., Git tags).
* Running build/publish tasks.
* Committing the next development version (e.g., `1.2.4-SNAPSHOT`).

**Conceptual `gradle-release` Configuration (Kotlin DSL):**

```kotlin
// In root build.gradle.kts or bom/build.gradle.kts (depending on versioning scope)
import net.researchgate.release.ReleaseExtension
import net.researchgate.release.GitAdapter

plugins {
    id("net.researchgate.release") version "3.1.0" // [24]
}

// Configure the plugin [59]
configure<ReleaseExtension> {
    // Fail build if local changes exist, snapshots detected, etc. [59]
    failOnCommitNeeded.set(true)
    failOnSnapshotDependencies.set(true)
    failOnUnversionedFiles.set(true)

    // Git configuration [59]
    git {
        requireBranch.set("main") // Only release from main branch
        pushToRemote.set("origin")
    }

    // Tasks to execute during the release build [59]
    buildTasks.set(listOf("build", "publishToMavenRepository")) // Add your publish task

    // Specify the file containing the version property [59]
    versionPropertyFile.set("gradle.properties") // Assumes unified version in root gradle.properties
}
```

*Note:* While `gradle-release` simplifies the mechanics, configuring it for complex independent versioning across many projects might still require careful setup or custom task extensions. Some users have reported issues using its nested configuration with Kotlin DSL, potentially requiring workarounds.[60]

### Versioning Strategy Comparison

| Feature             | Unified Versioning                                    | Independent Versioning                                      |
| :------------------ | :---------------------------------------------------- | :---------------------------------------------------------- |
| **Description** | Single version for all projects in the repo.          | Each project manages its own version.                       |
| **Pros** | Simple, traceable, atomic, easy internal deps.        | Efficient publish/deploy, meaningful versions, flexible.    |
| **Cons** | Inefficient publish, noisy changelogs, poor fit for unrelated projects. | Complex internal deps, requires tooling, potential friction. |
| **CI/CD Complexity**| Build/Test: Moderate (uses change detection). Publish/Deploy: Simple (all) or Complex (skip unchanged). Release: Simple. | Build/Test/Deploy: Aligns well with change detection. Release: Complex. |
| **Tooling Needs** | Basic CI/CD, optional release plugin.                 | Robust CI/CD, essential release/versioning automation tool. |

### Choosing Your Strategy

* **Small teams / Tightly coupled projects / Frequent releases of the whole system:** Unified versioning might be simpler to start with. The overhead of publishing unchanged artifacts might be acceptable.
* **Large teams / Loosely coupled projects / Independent deployment cadences:** Independent versioning offers more long-term benefits in terms of efficiency and clarity, but requires investment in automation tooling (release plugins, custom scripts, or tools like Lerna/Nx if applicable).

Consider starting with unified versioning and migrating to independent versioning if the pain points of the unified approach become significant.

## Conclusion: Building for the Future

This guide has walked through establishing a modern, maintainable Gradle multi-project build using Kotlin DSL and JDK 21. By leveraging version catalogs (`libs.versions.toml`) and a custom `java-platform` BOM, developers can enforce dependency consistency across diverse project types, including Micronaut applications, Protobuf definitions, and utility libraries.[2, 19] Integrating the Micronaut platform BOM ensures alignment with Micronaut's tested dependencies while allowing project-specific overrides and additions.[3, 18]

Furthermore, implementing conditional CI/CD pipelines, driven by detecting changed projects via Git diffing, specialized tools like Nx, or Gradle plugins, significantly optimizes build and deployment times, providing faster feedback loops and reducing resource consumption.[38, 41, 48, 54] The choice between unified and independent versioning strategies is crucial and depends on project coupling, team size, and tolerance for tooling complexity, with each approach having distinct advantages and disadvantages regarding release management and artifact publishing.[52, 58]

The combination of centralized dependency management, type-safe build scripts via Kotlin DSL, and intelligent CI/CD practices creates a foundation for scalable and efficient development. While the initial setup requires careful configuration, the long-term benefits in terms of consistency, maintainability, and build performance are substantial for any non-trivial multi-project system. Further exploration might involve implementing convention plugins for shared build logic [4, 61], refining CI/CD scripting, or integrating more advanced release automation tools.
