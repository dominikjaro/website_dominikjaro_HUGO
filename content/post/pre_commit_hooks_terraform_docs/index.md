---
title: "🐳 Running Terraform Pre-Commit Hooks Without Installing Tools Locally 🛠️"
date: 2026-12-06
description: "How to run terraform-docs automatically for your whole team using Docker and one simple setup command."
categories: ["DevOps", "Terraform"]
tags: ["Terraform", "Pre-Commit", "Docker", "GCP"]
image: "pre-commit-hook.png"
---

## ✨ Introduction:

When many people work on the same Terraform repository, keeping `README.md` files up to date is hard 📋. People forget to update the docs, or they have different tool versions installed on their laptops 📉.

Recently, I wanted to set up `terraform-docs` so it runs automatically every time someone makes a commit. However, I hit a common problem: **asking every developer to install Python, `pre-commit`, and other CLI tools on their own laptop causes setup errors and version mismatches 🕸️.**

Using **one Docker image and a small Git hook script** solves this cleanly ✨—everyone gets the exact same setup with just one command.

## 🛠️ Why Installing Tools Locally Causes Problems

Normally, to use `pre-commit`, every developer has to install it on their computer with Homebrew or `pip` and set it up manually.

This creates a few issues for a team:

- 🧩 **Different tool versions:** One person has a newer version of `terraform-docs` than another, which creates messy changes in `README.md` files.

- 🚧 **Slow onboarding:** New team members have to install several extra tools on their laptop before they can make their first commit.

- 🔄 **Harder to add new tools later:** If we want to add a secret scanner or linter in the future, everyone has to update their local setup again.

### 🤖 Putting Everything Inside One Docker Image

Instead of installing tools on every laptop, we put both `pre-commit` and `terraform-docs` inside one small Docker image and saved it in **Google Artifact Registry**.

We connect this image to our repository using three simple files:

1️⃣ **A Dockerfile:** Builds a small Linux image with `terraform-docs`, `git`, and `pre-commit` inside it.

2️⃣ **A helper script (`run-terraform-docs.sh`):** Finds which folders have changed `.tf` files, updates their `README.md`, and stages the changes.

3️⃣ **A `.githooks/pre-commit` script:** A small script saved in the repo. When you run `git commit`, this script starts the Docker container and checks your changed files.

4️⃣ **A `Makefile` command:** Gives developers one command (`make setup-pre-commit`) to connect Git to `.githooks` and download the Docker image.

Here is the `Dockerfile` that builds our tools image:

```dockerfile
# Stage 1: Build terraform-docs
FROM golang:alpine AS build
RUN apk add --no-cache git
RUN go install [github.com/terraform-docs/terraform-docs@v0.25.1](https://github.com/terraform-docs/terraform-docs@v0.25.1)

# Stage 2: Create the final small image
FROM alpine:latest
COPY --from=build /go/bin/terraform-docs /usr/local/bin/terraform-docs

RUN apk add --no-cache git bash openssh python3 py3-pip && \
    pip3 install --no-cache-dir --break-system-packages pre-commit
```

Next, our `scripts/run-terraform-docs.sh` script updates only the folders where .tf files changed and runs git add so the updated `README.md` is included in the commit:

```bash
#!/bin/bash

# Loop through the unique directories of the changed files passed by pre-commit
for dir in $(for f in "$@"; do dirname "$f"; done | sort -u); do
    echo "Generating docs for $dir"
    terraform-docs markdown table --output-file README.md --output-mode inject "$dir"
    git add "$dir/README.md"
done
```

Our `.pre-commit-config.yaml` file tells `pre-commit` to run `terraform-docs` directly inside the container using `language: system`:

```yaml
repos:
  - repo: local
    hooks:
      - id: terraform-docs
        name: Generate Terraform Docs
        language: system
        entry: bash scripts/run-terraform-docs.sh
        files: \.tf$
```

Then, the `.githooks/pre-commit` script runs when you commit. It mounts your current folder into the Docker container so `terraform-docs` can update your `README.md` files:

```bash
#!/bin/bash
set -e

docker run --rm \
  -v "$(pwd):/src" \
  -w /src \
  -v "${HOME}/.cache/pre-commit:/root/.cache/pre-commit" \
  <your_artifact_registry_name>/pre-commit-tools:1.1.0 \
  pre-commit run
```

Finally, the `Makefile` makes setup easy. A new developer only needs to run make setup-pre-commit once:

```make
#######################
# Run pre-commit-tools 
#######################
IMAGE := <your_artifact_registry_name>/pre-commit-tools:1.1.0

setup-pre-commit:
	gcloud auth configure-docker <your_artifact_registry_name>.pkg.dev --quiet
	git config core.hooksPath .githooks
	docker pull $(IMAGE)

pre-commit:
	docker run --rm \
		-v $(PWD):/src \
		-w /src \
		-v $(HOME)/.cache/pre-commit:/root/.cache/pre-commit \
		$(IMAGE) \
		pre-commit run --all-files
```

## 🚀 Adding More Tools Later Is Easy

Because `.githooks/pre-commit` just runs whatever is inside `.pre-commit-config.yaml`, adding new checks later is very simple 🎯.

When we want to add a tool like Gitleaks to check for leaked secrets, we only need to add it to our Docker image and update `.pre-commit-config.yaml`. Developers do not need to install anything new on their laptops.

**The result:** one-command setup for new team members 👨‍💻, the exact same Terraform docs for everyone, and no local tool headaches 📚.