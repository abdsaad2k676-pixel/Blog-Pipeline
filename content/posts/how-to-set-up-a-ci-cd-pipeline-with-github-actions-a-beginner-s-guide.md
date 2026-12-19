---
title: 'How to Set Up a CI/CD Pipeline with GitHub Actions: A Beginner''s Guide'
date: 2026-12-16
description: Learn how to build a practical, automated CI/CD pipeline for your software projects using GitHub Actions with this clear, step-by-step beginner guide.
tags:
- cicd
- githubactions
- devops
- automation
draft: true
ai_generated: true
image: /images/posts/how-to-set-up-a-ci-cd-pipeline-with-github-actions-a-beginner-s-guide.jpg
cover:
  image: /images/posts/how-to-set-up-a-ci-cd-pipeline-with-github-actions-a-beginner-s-guide.jpg
  alt: 'How to Set Up a CI/CD Pipeline with GitHub Actions: A Beginner''s Guide'
  relative: false
---

Continuous Integration and Continuous Delivery, commonly known as CI/CD, form the backbone of modern software development. If you are tired of manually running tests, building artifacts, and deploying code every time you make a change, setting up an automated pipeline is the logical next step. GitHub Actions provides a robust and accessible way to automate these tasks directly inside your source code repository without needing external build servers.

In this guide, we will walk through the core concepts of GitHub Actions and set up a practical, working CI/CD pipeline from scratch.

## Understanding the Core Concepts

Before writing any configuration files, it helps to understand how GitHub Actions organizes automation. Everything centers around a few key terms:

* **Workflow**: An automated procedure that you add to your repository. A repository can have multiple workflows, each performing a different set of tasks.
* **Event**: A specific activity that triggers a workflow. Common events include pushing code to a branch, opening a pull request, or creating a release.
* **Job**: A set of steps that execute on the same runner. By default, jobs run in parallel unless you specify dependencies between them.
* **Step**: An individual task that can run commands or use pre-built actions. Steps run sequentially within a job.
* **Runner**: A server that has the GitHub Actions runner application installed and runs your workflows.

## Preparing Your Project

To follow along, you will need a project hosted on GitHub. For this example, we will assume a standard Node.js application, but the same principles apply to Python, Go, Java, and other languages.

Your repository needs a specific directory structure to store workflow configurations. GitHub Actions looks for YAML files inside a hidden folder named `.github/workflows`. 

Create this directory in the root of your project:

```bash
mkdir -p .github/workflows
```

## Creating Your First Workflow File

Inside the `.github/workflows` directory, create a new file named `ci.yml`. This file will define our Continuous Integration pipeline, which triggers whenever code is pushed to the main branch.

Open `ci.yml` in your text editor and add the following basic configuration:

```yaml
name: Node.js CI

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v4

    - name: Set up Node.js
      uses: actions/setup-node@v4
      with:
        node-version: '20.x'
        cache: 'npm'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test
```

### Breaking Down the Configuration

Let us review what each section of this YAML file actually does:

1. **`name`**: This defines the name of the workflow as it appears in the Actions tab of your GitHub repository.
2. **`on`**: This specifies the triggers. Our workflow runs on any push or pull request targeting the `main` branch.
3. **`jobs`**: We define a single job named `build`.
4. **`runs-on`**: This tells GitHub to spin up a fresh Ubuntu Linux virtual machine to execute the job.
5. **`steps`**: A sequential list of actions to perform. We check out our code, install a specific version of Node.js, restore the npm cache, install dependencies using `npm ci` for reliable builds, and finally execute our test suite.

## Adding Continuous Delivery

Continuous Integration ensures your code compiles and passes tests. Continuous Delivery takes it a step further by deploying the application when tests pass. 

Let us expand our workflow or create a separate deployment job that runs only after the build and test job succeeds. For safety, we will restrict deployment to pushes on the main branch.

Here is an updated `ci-cd.yml` file that includes a deployment step simulation:

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [ "main" ]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20.x'

      - name: Install dependencies
        run: npm ci

      - name: Run tests
        run: npm test

  deploy:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Deploy to production server
        run: |
          echo "Running deployment scripts..."
          # Add your actual deployment commands, SSH keys, or cloud CLI steps here
          echo "Deployment complete!"
```

Notice the `needs: test` line in the deploy job. This tells GitHub not to start the deployment job until the `test` job has completed successfully. If any test fails, deployment is automatically prevented.

## Managing Secrets Securely

Real-world deployments require sensitive information such as API keys, database credentials, or SSH private keys. You should never hardcode these secrets into your workflow files.

GitHub provides a feature called **Repository Secrets** to handle sensitive data securely:

1. Go to your GitHub repository and click on **Settings**.
2. In the left sidebar, expand **Secrets and variables** and click **Actions**.
3. Click **New repository secret**.
4. Enter a name (for example, `PRODUCTION_API_KEY`) and paste your secret value.
5. Click **Add secret**.

You can then reference this secret inside your workflow YAML file using the `secrets` context:

```yaml
    steps:
      - name: Deploy application
        env:
          API_KEY: ${{ secrets.PRODUCTION_API_KEY }}
        run: |
          node deploy.js
```

## Testing and Monitoring Your Pipeline

Once you commit and push your YAML file to the `.github/workflows` directory on your main branch, GitHub automatically detects the file and queues a workflow run.

To view the progress:

1. Navigate to your repository on GitHub.
2. Click on the **Actions** tab at the top.
3. Click on your active workflow run on the left sidebar to see real-time logs for every single step.

If a step fails, the logs will show the exact command output and error message, making debugging straightforward.

## Conclusion

Setting up a CI/CD pipeline with GitHub Actions removes manual friction from your development process and helps catch bugs before they reach production. By starting with a simple test workflow and incrementally adding build and deployment jobs, you can automate your release cycle with confidence. Keep your workflow files clean, utilize repository secrets for sensitive data, and let automation handle the repetitive tasks.
