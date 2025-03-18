```bash

#!/bin/bash
# This script clones production and test repositories and generates a composite build
# configuration using Gradle's Kotlin DSL.
#
# Production repos will be included directly with includeBuild.
# Test repos are included with a dependencySubstitution block so that a dependency declared as
# "com.example.test:<repoName>" will be resolved to the local composite build.
#
# Adjust the repository URLs and assumed group coordinate for test repos as needed.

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