# MultiBranchPipeLine-ABDELMOUGHIT-BERDHI

## 📋 Project Description

This project demonstrates the use of **Jenkins MultiBranch Pipeline** with Docker to automate the build and testing of a Java Maven application across multiple Git branches. Unlike a standard pipeline, MultiBranch Pipeline automatically discovers, manages, and executes jobs for each branch in your repository.

## 🔄 What is MultiBranch Pipeline?

A **MultiBranch Pipeline** is a Jenkins feature that:
- Automatically detects all branches in your Git repository
- Creates a separate pipeline job for each branch
- Automatically triggers builds when branches are created, updated, or deleted
- Uses the same Jenkinsfile for all branches (stored in the repository)
- Ideal for Git workflow with feature branches, development, and production branches

## 🛠️ Prerequisites

Before starting, make sure you have installed:

- **Docker** (version 20.10 or higher)
- **Git**
- **Jenkins** (via Docker)
- **GitHub Account** with a Personal Access Token

## 📦 Installation

### 1. Install Docker

#### On Windows:
- Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
- Install and restart your computer
  
### 6. Add GitHub Credentials

1. Go to **Manage Jenkins** > **Manage Credentials**
2. Click **(global)** domain
3. Click **Add Credentials**
4. Fill in:
   - **Kind**: Username with password
   - **Username**: Your GitHub username
   - **Password**: Your GitHub Personal Access Token
   - **ID**: `github-creds` (important!)
   - **Description**: GitHub Credentials
5. Click **Create**

**To get a Personal Access Token:**
- Go to GitHub Settings > Developer settings > Personal access tokens > Tokens (classic)
- Generate new token with "repo" scope
- Copy and use as password

## 🚀 Creating MultiBranch Pipeline in Jenkins

### Step 1: Create MultiBranch Pipeline Job

1. In Jenkins dashboard, click **"New Item"**
2. Enter name: `MultiBranchJavaPipeline`
3. Select **"Multibranch Pipeline"** (not regular Pipeline!)
4. Click **OK**

### Step 2: Configure Branch Sources

1. In the configuration page, scroll to **Branch Sources** section
2. Click **"Add source"** > **"Git"**
3. In **Project Repository** field, enter your GitHub repository URL:
   ```
   https://github.com/abdelmoughit21/MultiBranchPipeLine-ABDELMOUGHIT-BERDHI.git
   ```
4. In **Credentials**, select the `github-creds` you created earlier
5. In **Behaviors** section, click **"Add"** > **"Discover branches"**
   - Strategy: **"All branches"**

### Step 3: Build Configuration

1. Scroll to **Build Configuration** section
2. Mode: **"by Jenkinsfile"**
3. Script Path: `Jenkinsfile` (default, already in your repository)

### Step 4: Scan Multibranch Pipeline Triggers

1. Scroll to **Scan Multibranch Pipeline Triggers**
2. Check **"Periodically if not otherwise run"**
3. Interval: **1 minute** (for testing, change to longer for production)

### Step 5: Save and Scan

1. Click **"Save"**
2. Jenkins will automatically scan your repository for branches
3. It will create a pipeline job for each branch it finds

## 🌿 Creating Multiple Branches

To demonstrate MultiBranch Pipeline, create different branches:

```bash
# Make sure you're in your project directory
cd MultiBranchPipeLine-{{YourFirstNameLastName}}

# Initialize git if not already done
git init
git add .
git commit -m "Initial commit with Jenkinsfile"

# Create and push main branch
git branch -M main
git remote add origin https://github.com/abdelmoughit21/MultiBranchPipeLine-ABDELMOUGHIT-BERDHI.git
git push -u origin main

# Create development branch
git checkout -b development
git push -u origin development

# Create feature branch
git checkout -b feature/new-feature
git push -u origin feature/new-feature

# Go back to main
git checkout main
```

After pushing branches, go to Jenkins and click **"Scan Multibranch Pipeline Now"**. Jenkins will discover all branches and create pipeline jobs for each.

## 🔄 Pipeline Stages

The Jenkinsfile defines 3 stages that run for each branch:

### Stage 1: Checkout
- Cleans the workspace
- Clones the Java Maven repository
- Uses GitHub credentials

### Stage 2: Build
- Navigates to the project directory
- Runs `mvn clean test package`
- Compiles and tests the application
- Creates JAR file

### Stage 3: Run
- Executes the compiled JAR file
- Displays application output

### Stage 4: Branch Info (Bonus)
- Displays which branch is being built
- Shows environment information

## 🎯 MultiBranch Pipeline Benefits

1. **Automatic Branch Discovery**: No need to manually create jobs for new branches
2. **Branch-Specific Builds**: Each branch builds independently
3. **Pull Request Integration**: Can be configured to build pull requests
4. **Automatic Cleanup**: Removes jobs for deleted branches
5. **Consistent Configuration**: Same Jenkinsfile for all branches
