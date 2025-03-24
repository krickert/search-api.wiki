```bash

#!/bin/bash
# This script clones production and test repositories and generates a composite build
# configuration using Gradle's Kotlin DSL.
#
# Production repos will be included directly with includeBuild.
# Test repos are included with a dependencySubstitution block so that a dependency declared as
# "com.example.test:<repoName>" will be resolved to the local composite build.
#
# Adjust the repository URLs and assumed group coordinate for test repos 
# --- Define repository arrays ---
production_repos=(
    "git@gitlab.com:yourusername/project1.git"
    "git@gitlab.com:yourusername/project2.git"
    "git@gitlab.com:yourusername/project3.git"
)

test_repos=(
    "git@gitlab.com:yourusername/test_project1.git"
    "git@gitlab.com:yourusername/test_project2.git"
    "git@gitlab.com:yourusername/test_project3.git"
)

# --- Define base directories ---
prod_dir="./projects"
test_dir="./test_projects"

mkdir -p "$prod_dir"
mkdir -p "$test_dir"

# --- Clone Production Repositories ---
for repo in "${production_repos[@]}"; do
    repo_name=$(basename "$repo" .git)
    target_dir="$prod_dir/$repo_name"
    if [ ! -d "$target_dir" ]; then
        echo "Cloning production repo $repo into $target_dir..."
        git clone "$repo" "$target_dir"
    else
        echo "Production repo '$repo_name' already exists at $target_dir. Skipping clone."
    fi
done

# --- Clone Test Repositories ---
for repo in "${test_repos[@]}"; do
    repo_name=$(basename "$repo" .git)
    target_dir="$test_dir/$repo_name"
    if [ ! -d "$target_dir" ]; then
        echo "Cloning test repo $repo into $target_dir..."
        git clone "$repo" "$target_dir"
    else
        echo "Test repo '$repo_name' already exists at $target_dir. Skipping clone."
    fi
done

# --- Generate settings.gradle.kts ---
settings_file="settings.gradle.kts"
echo "// Auto-generated composite build settings" > "$settings_file"

# Add production repositories.
echo "" >> "$settings_file"
echo "val productionRepos = listOf(" >> "$settings_file"
for repo in "${production_repos[@]}"; do
    repo_name=$(basename "$repo" .git)
    echo "    \"$prod_dir/$repo_name\"," >> "$settings_file"
done
echo ")" >> "$settings_file"
echo "productionRepos.forEach { includeBuild(it) }" >> "$settings_file"
echo "" >> "$settings_file"

# Add test repositories with dependency substitution.
# Assuming the test repos publish with group "com.example.test" and artifact name matching the repo name.
for repo in "${test_repos[@]}"; do
    repo_name=$(basename "$repo" .git)
    test_path="$test_dir/$repo_name"
    echo "includeBuild(\"$test_path\") {" >> "$settings_file"
    echo "    dependencySubstitution {" >> "$settings_file"
    echo "        substitute(module(\"com.example.test:$repo_name\")).with(project(\":\"))" >> "$settings_file"
    echo "    }" >> "$settings_file"
    echo "}" >> "$settings_file"
    echo "" >> "$settings_file"
done

echo "Composite build setup complete. Generated $settings_file."
```

Below is one way to set up your project so that the composite build and all its subprojects (both production and test) are checked into GitLab. In this approach you use Git submodules to “attach” each independent repository to your root repository. New developers then simply run one command to clone the entire tree (including submodules), and the Gradle composite build (configured via your Kotlin DSL settings file) pulls everything together.

---

## 1. Repository Structure

Organize your root repository like this:

```
root-project/
├── .gitmodules
├── settings.gradle.kts
├── build.gradle.kts       // (if you need a root build file)
├── projects/              // Production repositories
│   ├── project1/          // a submodule
│   ├── project2/          // a submodule
│   └── project3/          // a submodule
└── test_projects/         // Test repositories
    ├── test_project1/     // a submodule
    ├── test_project2/     // a submodule
    └── test_project3/     // a submodule
```

---

## 2. Setting Up Git Submodules

In the root of your repository, create a `.gitmodules` file that looks like this:

```ini
[submodule "projects/project1"]
    path = projects/project1
    url = git@gitlab.com:yourusername/project1.git

[submodule "projects/project2"]
    path = projects/project2
    url = git@gitlab.com:yourusername/project2.git

[submodule "projects/project3"]
    path = projects/project3
    url = git@gitlab.com:yourusername/project3.git

[submodule "test_projects/test_project1"]
    path = test_projects/test_project1
    url = git@gitlab.com:yourusername/test_project1.git

[submodule "test_projects/test_project2"]
    path = test_projects/test_project2
    url = git@gitlab.com:yourusername/test_project2.git

[submodule "test_projects/test_project3"]
    path = test_projects/test_project3
    url = git@gitlab.com:yourusername/test_project3.git
```

Commit this file along with your folder structure. (When you add a submodule you can also use the command `git submodule add <url> <path>` to create/update `.gitmodules` automatically.)

---

## 3. The Gradle Composite Build Configuration

In your `settings.gradle.kts` file at the root, configure the composite build. For example:

```kotlin
// settings.gradle.kts
rootProject.name = "MyCompositeBuild"

// Include production repositories as composite builds.
val productionRepos = listOf(
    "projects/project1",
    "projects/project2",
    "projects/project3"
)
productionRepos.forEach { includeBuild(it) }

// Include test repositories as composite builds with dependency substitution.
// Assume that each test project publishes an artifact with group "com.example.test"
// and an artifact name that matches its directory name.
listOf("test_project1", "test_project2", "test_project3").forEach { testRepoName ->
    includeBuild("test_projects/$testRepoName") {
        dependencySubstitution {
            substitute(module("com.example.test:$testRepoName")).with(project(":"))
        }
    }
}
```

This configuration ensures that:
- The production projects are included as composite builds.
- The test projects are also included and any dependency declared as, for example,
  ```kotlin
  testImplementation("com.example.test:test_project1")
  ```
  in your main build will be substituted with the corresponding local composite build.

---

## 4. One-Liner for New Developers

Once your root repository is checked into GitLab (with the submodules already added and committed), new developers can check out the entire project tree with a single command:

```bash
git clone --recursive git@gitlab.com:yourusername/root-project.git
```

This command clones the root repository and automatically fetches all submodules so that the complete composite build is available locally.

---

## 5. Final Notes

- **Submodules vs. Subtrees:**  
  Using Git submodules keeps the projects independent (each project retains its own Git history and repository) while being connected to the composite build. Make sure your team is comfortable with the typical submodule workflow.

- **IDE Integration:**  
  When opening the project in IntelliJ IDEA, select the root project. IntelliJ will detect the Gradle composite build (thanks to the `settings.gradle.kts` file) and import the subprojects accordingly.

This setup allows you to give new developers a single command that retrieves the entire project tree, while maintaining the independence of each repository and allowing you to leverage Gradle’s composite builds with dependency substitution.


### 6. Creating a multi-project build

```kotlin
```kotlin
import org.gradle.api.tasks.Exec
import org.gradle.process.ExecOperations
import org.gradle.api.services.BuildService
import org.gradle.api.services.BuildServiceParameters
import org.gradle.api.services.BuildServiceRegistry
import org.gradle.api.DefaultTask
import org.gradle.api.tasks.TaskAction
import javax.inject.Inject

abstract class ExecService : BuildService<BuildServiceParameters.None>, AutoCloseable {
    @Inject
    abstract fun getExecOperations(): ExecOperations

    override fun close() {}
}

val subprojectDirs = listOf(
    "./projects/project1",
    "./projects/project2",
    "./projects/project3",
    "./projects/project4",
)

val dockerSubprojectDirs = listOf(
    "./projects/project3",
    "./projects/project4",
)

val isWindows = System.getProperty("os.name").lowercase().contains("windows")
val gradleCommand = if (isWindows) "./gradlew.bat" else "./gradlew"

fun runGradleCommand(execOps: ExecOperations, dir: String, vararg commands: String) {
    println("Running commands [${commands.joinToString()}] for $dir")
    execOps.exec {
        workingDir = File(dir)
        commandLine(listOf(gradleCommand) + commands)
    }
}

val execServiceProvider = gradle.sharedServices.registerIfAbsent("execService", ExecService::class.java) {}

abstract class MultiProjectExecTask : DefaultTask() {
    @get:Inject
    abstract val execOperations: ExecOperations

    abstract fun dirs(): List<String>
    abstract fun commandFor(dir: String): List<String>

    @TaskAction
    fun executeAll() {
        dirs().forEach { dir ->
            val commands = commandFor(dir)
            runGradleCommand(execOperations, dir, *commands.toTypedArray())
        }
    }
}

tasks.register("allDocker", MultiProjectExecTask::class.java) {
    group = "dockerBuild"
    description = "Create all the docker images"

    setProperty("dirs", dockerSubprojectDirs)
    setProperty("commandFor") { dir: String -> listOf("clean", "publishToMavenLocal", "-x", "test") }
}

tasks.register("cleanAndTestAll", MultiProjectExecTask::class.java) {
    group = "verification"
    description = "Clean and run tests for all projects"

    setProperty("dirs", subprojectDirs)
    setProperty("commandFor") { dir: String -> listOf("clean", "test") }
}

tasks.register("buildAndPublishAll", MultiProjectExecTask::class.java) {
    group = "build"
    description = "Build all projects without tests and publish to Maven local"

    setProperty("dirs", subprojectDirs)
    setProperty("commandFor") { dir: String -> listOf("clean", "build", "publishToMavenLocal", "-x", "test") }
}
```

