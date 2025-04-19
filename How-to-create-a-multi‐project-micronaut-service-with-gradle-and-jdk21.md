# Taming Dependencies: A Guide to Building a Custom Micronaut BOM with Gradle Kotlin DSL and Conditional CI/CD

Managing dependencies and ensuring build consistency across multiple projects can be a significant challenge, especially as systems grow in complexity. In a microservices architecture, or even a well-structured monolith decomposed into modules, keeping library versions aligned is crucial for stability and maintainability. This tutorial details how to establish a robust multi-project build structure using **Gradle with the Kotlin DSL** (even if your projects use **Java**), targeting **JDK 21**. It focuses on creating a central Bill of Materials (BOM) specific to a collection of projects, including both Micronaut and non-Micronaut modules, and leveraging modern Gradle features like version catalogs. Furthermore, it explores strategies for optimizing CI/CD pipelines to build and deploy only those services that have actually changed.

This guide covers the setup for a typical collection of project types:

* **BOM:** A dedicated project to manage and enforce dependency versions.
* **protobuf models:** A library containing Protocol Buffer definitions and related utilities (non-Micronaut).
* **pipeline service core:** A core library for pipeline processing logic (potentially Micronaut-based).
* **pipeline service test utils:** Utilities to aid testing of pipeline services.
* **pipeline instances:** Micronaut microservice implementations utilizing the pipeline core.
* **util:** General utility classes (non-Micronaut).

The goal is to achieve centralized dependency management via a single `libs.versions.toml` file and a custom BOM, streamline the build process with Gradle Kotlin DSL, and implement intelligent CI/CD that avoids unnecessary rebuilds and deployments.

## Part 1: Laying the Foundation - Gradle Multi-Project Setup with Kotlin DSL & JDK 21

The first step is setting up a Gradle multi-project build using the Kotlin DSL (`.gradle.kts`) and configuring it for JDK 21. **Remember, using Kotlin DSL for your build scripts doesn't prevent you from writing your application code in Java.**

### Project Structure

A typical multi-project structure might look like this:

```
your-monorepo/
├── bom/
│   └── build.gradle.kts
├── protobuf-models/
│   ├── src/main/proto/  # Protobuf source files
│   ├── src/main/java/   # Java helper utilities
│   └── build.gradle.kts
├── pipeline-service-core/
│   ├── src/main/java/   # Core logic in Java
│   └── build.gradle.kts
├── pipeline-service-test-utils/
│   ├── src/main/java/   # Test utilities in Java
│   └── build.gradle.kts
├── pipeline-instance-A/
│   ├── src/main/java/   # Microservice code in Java
│   └── build.gradle.kts
├── util/
│   ├── src/main/java/   # Utility code in Java
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml # Central version catalog
├── settings.gradle.kts      # Defines included projects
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
    // This plugin makes Micronaut's managed dependencies available via the 'mn' accessor
    plugins {
        id("io.micronaut.platform.catalog") version "4.8.1" // Use latest compatible version [1]
    }
}

dependencyResolutionManagement {
    repositories {
        mavenCentral() // Repositories for project dependencies
    }
    // Enable the version catalog feature
    versionCatalogs {
        // Gradle automatically looks for libs.versions.toml in gradle/ [2]
        // The Micronaut catalog plugin provides the 'mn' catalog [3]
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

* **`pluginManagement`:** Declares where Gradle should find plugins.[4] Applying the `io.micronaut.platform.catalog` plugin here is crucial. It imports Micronaut's official version catalog, making curated Micronaut dependencies (like `micronaut-inject`, `micronaut-runtime`, etc.) and their recommended versions available via the `mn` accessor (e.g., `mn.micronaut.inject`) throughout your build scripts.[1, 3, 5] This avoids needing to declare every Micronaut module in your `libs.versions.toml`.
* **`dependencyResolutionManagement`:** Configures repositories for project dependencies and enables the version catalog feature (`libs.versions.toml`).[2]
* **`rootProject.name`:** Assigns a logical name to the build.[4]
* **`include(...)`:** Lists the subdirectories that contain Gradle projects to be included in the build.[4]

### Root `build.gradle.kts`

The root `build.gradle.kts` is often minimal, primarily used for applying plugins or configurations common to *all* subprojects (though convention plugins are often preferred for complex logic sharing).[4, 6]

```kotlin
// build.gradle.kts (Root project)
plugins {
    // Apply base plugin for common tasks like 'clean'
    base
    // Apply Java plugin to the root if needed, often applied in subprojects instead
    // id("java") apply false // 'apply false' makes it available but doesn't apply it here
}

// Common configurations can be placed here, but often better handled
// via convention plugins or within specific subprojects.
```

### JDK 21 Configuration

Gradle needs to be configured to use JDK 21 for compilation and testing. Gradle versions 8.4+ support *building* with JDK 21 using toolchains, while Gradle 8.5+ support *running* Gradle itself on JDK 21.[7, 8, 9, 10] Use the latest compatible Gradle version (check `gradle-wrapper.properties` [8, 10]) and configure toolchains.

In a subproject's `build.gradle.kts` (or preferably a convention plugin applied to relevant subprojects):

```kotlin
// In a subproject's build.gradle.kts or a convention plugin
plugins {
    // Apply the appropriate plugin for the project's language
    `java-library` // For Java libraries
    // or
    // id("java") // For Java applications
    // or
    // alias(libs.plugins.kotlin.jvm) // For Kotlin projects
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21)) // Configure toolchain for JDK 21 [10, 11, 12]
    }
}

// Ensure Java compile tasks use the toolchain settings
tasks.withType<JavaCompile>().configureEach {
    options.release.set(21)
}

// If using Kotlin, ensure Kotlin tasks also align
// tasks.withType<org.jetbrains.kotlin.gradle.tasks.KotlinCompile>().configureEach {
//     compilerOptions {
//         // jvmTarget can often be inferred from the toolchain [11]
//         // Explicitly set if needed: jvmTarget.set(org.jetbrains.kotlin.gradle.dsl.JvmTarget.JVM_21)
//         freeCompilerArgs.add("-Xjsr305=strict")
//     }
// }
```

### Centralized Dependency Management: `gradle/libs.versions.toml`

This file centralizes versions and non-Micronaut dependency coordinates.[2, 13, 14, 15] Micronaut dependencies are primarily managed via the `mn` catalog.

```toml
# gradle/libs.versions.toml

[versions]
# Micronaut Platform - Drives Micronaut plugin versions and the 'mn' catalog version
micronautPlatform = "4.8.1" # Released Apr 15, 2025 [1, 3]

# Build Plugins
kotlin = "1.9.25" # Check Micronaut release notes for recommended Kotlin version [9, 16]
gradleProtobufPlugin = "0.9.5" # Released Mar 31, 2025
gradleReleasePlugin = "3.1.0" # Released Dec 23, 2024

# Core Dependencies (Check gRPC/Protobuf compatibility)
protobuf = "4.30.2" # Released Mar 26, 2025 (Protobuf Java Runtime)
grpc = "1.72.0" # Released Apr 15, 2025 (gRPC Java)

# Testing
junit = "5.12.2" # Released Apr 11, 2025

# Utilities & Logging
slf4j = "2.0.13" # Released Apr 1, 2025
jackson = "2.18.3" # Released Mar 1, 2025 (Non-Micronaut Jackson)
guava = "33.4.8-jre" # Released Apr 14, 2025

[libraries]
# Kotlin (Only needed if using Kotlin in some modules)
# kotlin-stdlib = { module = "org.jetbrains.kotlin:kotlin-stdlib-jdk8", version.ref = "kotlin" }
# kotlin-reflect = { module = "org.jetbrains.kotlin:kotlin-reflect", version.ref = "kotlin" }

# Protobuf / gRPC (Versions managed by [versions] block)
protobuf-java = { module = "com.google.protobuf:protobuf-java", version.ref = "protobuf" }
# protobuf-kotlin = { module = "com.google.protobuf:protobuf-kotlin", version.ref = "protobuf" } # If using Kotlin protos
grpc-stub = { module = "io.grpc:grpc-stub", version.ref = "grpc" }
grpc-protobuf = { module = "io.grpc:grpc-protobuf", version.ref = "grpc" }
# grpc-protocGen = { module = "io.grpc:protoc-gen-grpc-java", version.ref = "grpc" } # The protoc plugin artifact

# Testing
junit-jupiter-api = { module = "org.junit.jupiter:junit-jupiter-api", version.ref = "junit" }
junit-jupiter-engine = { module = "org.junit.jupiter:junit-jupiter-engine", version.ref = "junit" }

# Utilities
slf4j-api = { module = "org.slf4j:slf4j-api", version.ref = "slf4j" }
slf4j-simple = { module = "org.slf4j:slf4j-simple", version.ref = "slf4j" } # Example implementation
jackson-databind = { module = "com.fasterxml.jackson.core:jackson-databind", version.ref = "jackson" } # Non-Micronaut Jackson
guava = { module = "com.google.guava:guava", version.ref = "guava" }

# Micronaut Platform BOM (Reference for the 'mn' catalog, usually not needed explicitly here)
# micronaut-platform = { module = "io.micronaut.platform:micronaut-platform", version.ref = "micronautPlatform" } # [3, 18]

[bundles]
testing-jvm = ["junit-jupiter-api", "junit-jupiter-engine"]

[plugins]
# Kotlin Plugins (Only needed if using Kotlin)
# kotlin-jvm = { id = "org.jetbrains.kotlin.jvm", version.ref = "kotlin" }
# kotlin-kapt = { id = "org.jetbrains.kotlin.kapt", version.ref = "kotlin" }

# Micronaut Plugins (Version driven by micronautPlatform)
micronaut-application = { id = "io.micronaut.application", version.ref = "micronautPlatform" }
micronaut-library = { id = "io.micronaut.library", version.ref = "micronautPlatform" }

# Other Plugins
protobuf = { id = "com.google.protobuf", version.ref = "gradleProtobufPlugin" }
release = { id = "net.researchgate.release", version.ref = "gradleReleasePlugin" }
# java-platform defined in bom/build.gradle.kts directly
```

Key sections [2, 13]:

* **`[versions]`:** Defines reusable version strings. Updated to latest stable versions found (April 2025). *Always verify compatibility.*
* **`[libraries]`:** Maps aliases to Maven coordinates. Micronaut dependencies are generally *not* needed here because the `mn` catalog provides them.
* **`[bundles]`:** Groups related libraries.[15]
* **`[plugins]`:** Declares plugin IDs and versions.[2, 14]

## Part 2: The Heart of Consistency - Creating the Custom BOM

The custom BOM uses the `java-platform` plugin to define recommended versions for *your specific collection* of projects, building upon Micronaut's own platform BOM.[19, 21, 22, 23]

### `bom/build.gradle.kts`

```kotlin
// bom/build.gradle.kts
import net.researchgate.release.ReleaseExtension // Optional: For release plugin

plugins {
    `java-platform` // Core plugin for creating the BOM [21, 22]
    `maven-publish` // Needed to publish the BOM
    // alias(libs.plugins.release) // Optional: If versioning/releasing the BOM itself [24]
}

group = "com.yourcompany.pipeline" // Set your group ID
// Version can be set here, via root gradle.properties, or via release plugin
version = "1.0.0-SNAPSHOT"

javaPlatform {
    // allowDependencies() // Enable if direct dependencies needed (rare for BOM) [21, 23]
}

dependencies {
    // The 'constraints' block defines recommended versions.
    // Dependencies listed here don't force inclusion in subprojects,
    // but if a subproject includes them, the version specified here will be recommended.
    constraints {
        // --- Micronaut Dependencies ---
        // Import the Micronaut Platform BOM using the 'mn' catalog accessor.
        // 'api' scope ensures these constraints apply transitively to consumers of this BOM.
        api(platform(mn.micronaut.platform)) // [3, 18, 25]

        // --- Non-Micronaut Project Dependencies (using aliases from libs.versions.toml) ---
        api(libs.protobuf.java)
        // api(libs.protobuf.kotlin) // If used
        api(libs.grpc.stub)       // If used
        api(libs.grpc.protobuf)   // If used
        api(libs.guava)
        api(libs.jackson.databind) // Non-Micronaut Jackson

        // --- Testing Dependencies ---
        api(libs.bundles.testing.jvm) // Constrain JUnit versions via bundle

        // --- Other Third-Party Dependencies ---
        api(libs.slf4j.api)

        // --- Constraints for your own modules (if published separately) ---
        // Use the 'project' function within constraints if you want the BOM
        // to recommend versions for your *internal* modules based on their
        // current version in the build. This is less common if using unified versioning.
        // Example for independent versioning (assuming subprojects define their own versions):
        // api(project(":protobuf-models"))
        // api(project(":util"))
        // Example for unified versioning (constraining to the BOM's version):
        // api("com.yourcompany.pipeline:protobuf-models:${project.version}")
        // api("com.yourcompany.pipeline:util:${project.version}")
    }
}

// Configure Publishing (to Maven Local or a remote repository)
publishing {
    publications {
        create<MavenPublication>("mavenJavaPlatform") {
            from(components["javaPlatform"]) // Publish the platform component [23]

            pom {
                name.set("My Pipeline System BOM")
                description.set("Bill of Materials for My Pipeline System components")
                // Add license, developer info, etc.
            }
        }
    }
    repositories {
        mavenLocal()
        // maven { url = uri("...") credentials { ... } } // Remote repo config
    }
}

// Optional: Release plugin configuration
// configure<ReleaseExtension> { /* ... */ }
```

Key aspects:

* **`java-platform` & `maven-publish` plugins:** Essential for creating and publishing the BOM.[21, 23]
* **`constraints` block:** Defines recommended versions.[21, 22]
    * `api(platform(mn.micronaut.platform))`: Imports Micronaut's managed versions via the `mn` catalog.[3, 18, 25] Using `api` here makes Micronaut's constraints apply transitively to projects consuming *your* BOM.
    * `api(libs...)`: Constrains versions of non-Micronaut libraries using aliases from `libs.versions.toml`.[21]
    * `api(project(":some-module"))`: Can be used to include version recommendations for your internal modules within the BOM, although managing this depends heavily on your chosen versioning strategy (unified vs. independent).

## Part 3: Wiring it Up - Configuring Subprojects

Subprojects now import the custom BOM and declare dependencies using catalog aliases or the `mn` accessor.

### Common Configuration Principles

1.  **Apply Plugins:** Use `plugins {}` with standard IDs (`java-library`, `java`) or aliases (`libs.plugins...`, `mn.plugins...`).[14, 26]
2.  **Import Custom BOM:** Add `implementation(platform(project(":bom")))` (and `testImplementation`).[19, 22, 27] The `platform()` function tells Gradle this is a BOM. The `project(":bom")` function declares a dependency on the `bom` subproject within this build.
3.  **Declare Dependencies:** Use `implementation`, `api`, `testImplementation`, etc., with aliases (`libs.guava`, `mn.micronaut.runtime`) or `project("...")` dependencies, *without* versions.[2, 15, 22]

### Example: `protobuf-models/build.gradle.kts` (Using Java)

```kotlin
// protobuf-models/build.gradle.kts
import com.google.protobuf.gradle.*

plugins {
    `java-library` // Using Java for helper code [Changed]
    alias(libs.plugins.protobuf) // Apply protobuf plugin [29]
}

group = "com.yourcompany.pipeline"
version = project.version // Inherit version from root or manage independently

repositories {
    mavenCentral()
}

java {
    toolchain {
        languageVersion.set(JavaLanguageVersion.of(21))
    }
}

dependencies {
    // Import the custom BOM to manage dependency versions
    implementation(platform(project(":bom"))) // platform() + project() syntax
    testImplementation(platform(project(":bom")))

    // Protobuf runtime dependencies (versions managed by BOM)
    implementation(libs.protobuf.java)
    // implementation(libs.grpc.stub) // If using gRPC services

    // Other dependencies needed by helper utilities
    implementation(libs.guava) // Example utility library

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm) // Uses bundle from libs.versions.toml
}

protobuf {
    protoc {
        artifact = "com.google.protobuf:protoc:${libs.versions.protobuf.get()}"
    }
    generateProtoTasks {
        all().forEach { task ->
            task.builtins {
                create("java") { /* options */ }
            }
            // Configure gRPC Java generation if needed [31, 32]
            // task.plugins {
            //     create("grpc") {
            //         artifact = libs.grpc.protocGen.get().toString() // Use alias if defined
            //     }
            // }
            task.outputs.upToDateWhen { false }
        }
    }
}

// Ensure generated Java sources are included in compilation
sourceSets.main {
    java {
        srcDirs(layout.buildDirectory.dir("generated/source/proto/main/java"))
        // srcDirs(layout.buildDirectory.dir("generated/source/proto/main/grpc")) // If generating gRPC
    }
}
```

### Example: `pipeline-service-core/build.gradle.kts` (Using Java)

```kotlin
// pipeline-service-core/build.gradle.kts
plugins {
    `java-library` // Using Java for core logic [Changed]
    // Micronaut requires annotation processing even for Java.
    // The Micronaut plugin often applies the necessary configuration.
    // If using Kotlin *anywhere* or specific Kotlin processors, you might need:
    // alias(libs.plugins.kotlin.kapt)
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

micronaut {
    processing {
        incremental(true)
        annotations("com.yourcompany.pipeline.*")
    }
}

dependencies {
    // Import the custom BOM
    implementation(platform(project(":bom")))
    // If annotation processors needed:
    annotationProcessor(platform(project(":bom"))) // Use 'annotationProcessor' for Java [Changed]
    testImplementation(platform(project(":bom")))
    testAnnotationProcessor(platform(project(":bom"))) // For test scope [Changed]

    // Micronaut dependencies (using 'mn' catalog accessor)
    annotationProcessor(mn.micronaut.inject.java) // Annotation processor
    implementation(mn.micronaut.inject)
    implementation(mn.micronaut.runtime)
    // implementation(mn.micronaut.jackson.databind) // Add other modules as needed

    // Project dependencies:
    // Use 'api' if you want projects depending on 'core' to also get 'protobuf-models'
    api(project(":protobuf-models"))
    // Use 'api' if you want projects depending on 'core' to also get 'util'
    api(project(":util"))

    // Other direct dependencies
    implementation(libs.slf4j.api)

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
    testImplementation(mn.micronaut.test.junit5) // Micronaut testing support
    testAnnotationProcessor(mn.micronaut.inject.java) // Processor for tests
}
```

### Example: `pipeline-instance-A/build.gradle.kts` (Using Java)

```kotlin
// pipeline-instance-A/build.gradle.kts
plugins {
    id("java") // Use 'java' plugin for applications [Changed]
    // alias(libs.plugins.kotlin.kapt) // If needed
    alias(libs.plugins.micronaut.application) // Use Micronaut application plugin [1, 5, 34]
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

micronaut {
    runtime("netty")
    testRuntime("junit5")
    processing {
        incremental(true)
        annotations("com.yourcompany.pipeline.*")
    }
    mainClass("com.yourcompany.pipeline.instanceA.Application") // Ensure this matches your Java main class
}

dependencies {
    // Import the custom BOM
    implementation(platform(project(":bom")))
    annotationProcessor(platform(project(":bom"))) // For Java annotation processing [Changed]
    testImplementation(platform(project(":bom")))
    testAnnotationProcessor(platform(project(":bom")))

    // Micronaut dependencies (using 'mn' accessor)
    annotationProcessor(mn.micronaut.inject.java)
    implementation(mn.micronaut.inject)
    implementation(mn.micronaut.runtime)
    implementation(mn.micronaut.http.server.netty)
    implementation(mn.micronaut.http.client)
    implementation(mn.micronaut.jackson.databind)

    // Project dependencies:
    // Use 'implementation' because this is an application, not exposing these further typically.
    implementation(project(":pipeline-service-core"))
    // implementation(project(":protobuf-models")) // Usually comes via core
    // implementation(project(":util")) // Usually comes via core

    // Other dependencies
    runtimeOnly(libs.slf4j.simple) // Logging implementation for runtime

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
    testImplementation(mn.micronaut.test.junit5)
    testImplementation(project(":pipeline-service-test-utils"))
    testAnnotationProcessor(mn.micronaut.inject.java)
}

application {
    mainClass.set("com.yourcompany.pipeline.instanceA.Application") // Configure main class [4]
}

// Optional GraalVM / Docker config remains the same conceptually
```

### Example: `util/build.gradle.kts` (Using Java)

```kotlin
// util/build.gradle.kts
plugins {
    `java-library` // Standard Java library plugin [Changed]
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
    // Use 'api' to expose Guava to consumers of this 'util' library
    api(libs.guava)

    // Testing dependencies
    testImplementation(libs.bundles.testing.jvm)
}
```

## Part 4: Building Smarter, Not Harder - Conditional CI/CD

*(This section remains largely the same conceptually as the previous version, focusing on detecting changes and building/deploying affected projects and their dependents. Key methods include Gradle Build Cache, Git Diff scripting, tools like Nx, or specific Gradle plugins.)*

### Detecting Changed Projects

* **Gradle Build Cache:** Essential for skipping `UP-TO-DATE` tasks, speeding up builds.[35, 36, 37, 38, 39]
* **Custom Git Diff Scripting:** Flexible but requires careful implementation of change detection and dependency analysis.[41, 42, 45, 46]
* **Third-Party Tools (e.g., Nx):** Offer robust `affected` logic, reducing custom scripting.[48, 49, 50, 51]
* **Gradle Plugins (e.g., AffectedModuleDetector, ChangedProjectsTaskPlugin):** Provide Git integration within Gradle.[41, 54]

### Conceptual CI/CD Pipeline Logic

*(The conceptual GitHub Actions and GitLab CI examples remain valid. The key is to integrate one of the change detection mechanisms to determine which projects/tasks to run.)*

**Key Logic:**

1.  **Identify Changes:** Use `git diff` or a tool to find changed files/modules.
2.  **Determine Affected Scope:** Calculate the set of changed projects PLUS any projects that depend on them.
3.  **Execute Conditionally:** Run build, test, publish, and deploy tasks only on the affected scope. Use `./gradlew :projectA:task :projectB:task ...` or leverage tools/plugins that handle this targeting. The `./gradlew :changedProject:buildDependents` task can be useful here.[45]

## Part 5: Managing Evolution - Monorepo Versioning Strategies

*(This section also remains largely the same conceptually, discussing Unified vs. Independent versioning and the role of release plugins. The `gradle-release` plugin configuration example is updated with the latest plugin alias.)*

### Versioning Strategies

* **Unified Versioning:** Simple, traceable, but potentially inefficient publishing.[52, 58]
* **Independent Versioning:** Efficient publishing, meaningful versions, but complex dependency management and requires tooling.[46, 58]

### Tooling Assist: Release Plugins

Plugins like `researchgate/gradle-release` help automate version bumps, tagging, and commits.[59]

**Conceptual `gradle-release` Configuration (Kotlin DSL):**

```kotlin
// In root build.gradle.kts or bom/build.gradle.kts (depending on versioning scope)
import net.researchgate.release.ReleaseExtension
import net.researchgate.release.GitAdapter

plugins {
    alias(libs.plugins.release) // Use alias from libs.versions.toml [Updated]
}

// Configure the plugin [59]
configure<ReleaseExtension> {
    failOnCommitNeeded.set(true)
    failOnSnapshotDependencies.set(true)
    failOnUnversionedFiles.set(true)

    git { // Configure Git settings
        requireBranch.set("main")
        pushToRemote.set("origin")
    }

    buildTasks.set(listOf("build", "publishToMavenRepository")) // Add your publish task
    versionPropertyFile.set("gradle.properties") // Assumes unified version
}
```

### Choosing Your Strategy

The choice depends on team size, project coupling, and tooling investment. Start simple (unified) if unsure, and evolve if needed.

## Conclusion: Building for the Future

*(The conclusion remains relevant, emphasizing the benefits of centralized dependencies via BOMs/catalogs, type-safe build scripts, and intelligent CI/CD.)*

This updated guide clarifies the use of Gradle Kotlin DSL for Java projects, demonstrates the preferred use of the `mn` catalog for Micronaut dependencies, explains `api`/`project` usage, and incorporates the latest library versions. This structure provides a robust foundation for managing complex multi-project builds effectively.
