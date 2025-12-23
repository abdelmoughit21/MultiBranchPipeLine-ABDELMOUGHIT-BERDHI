# MultiBranchPipeLine-{{YourFirstNameLastName}}

> **Note:** Replace `{{YourFirstNameLastName}}` with your first and last name in the GitHub repository name.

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

#### On Linux:
```bash
sudo apt-get update
sudo apt-get install docker.io
sudo systemctl start docker
sudo systemctl enable docker
```

#### On Mac:
- Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)

### 2. Build the Maven-Git Docker Image

```bash
# Navigate to the project folder
cd MultiBranchPipeLine-{{YourFirstNameLastName}}

# Build the Docker image
docker build -t my-maven-git:latest -f Dockerfile.maven .
```

This takes 5-10 minutes to download and build.

### 3. Install Jenkins with Docker

```bash
# Run Jenkins with Docker access (port 9090)
docker run -d \
  --name jenkins \
  -p 9090:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts
```

**Windows PowerShell:**
```powershell
docker run -d --name jenkins -p 9090:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts
```

Get the initial admin password:
```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 4. Install Docker CLI in Jenkins Container

```bash
# Access Jenkins container as root
docker exec -u root -it jenkins bash

# Install Docker CLI
apt-get update
apt-get install -y docker.io

# Add jenkins user to docker group
usermod -aG docker jenkins

# Fix socket permissions
chmod 666 /var/run/docker.sock

# Exit container
exit

# Restart Jenkins
docker restart jenkins
```

Verify Docker works:
```bash
docker exec -it jenkins docker ps
```

### 5. Configure Jenkins

1. Open your browser: `http://localhost:9090`
2. Enter the initial admin password
3. Install suggested plugins (wait 5-10 minutes)
4. Create an admin user
5. Click "Start using Jenkins"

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
   https://github.com/YOUR_USERNAME/MultiBranchPipeLine-{{YourFirstNameLastName}}.git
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
git remote add origin https://github.com/YOUR_USERNAME/MultiBranchPipeLine-{{YourFirstNameLastName}}.git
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

## 📸 Pipeline Execution Screenshots

Add your screenshots in the `screenshots/` folder:

### Jenkins MultiBranch Pipeline Dashboard
![MultiBranch Dashboard](screenshots/01-multibranch-dashboard.png)

### Branch Detection and Indexing
![Branch Indexing](screenshots/02-branch-indexing.png)

### All Branches Overview
![All Branches](screenshots/03-all-branches.png)

### Main Branch Pipeline Execution
![Main Branch](screenshots/04-main-branch-execution.png)

### Development Branch Pipeline Execution
![Dev Branch](screenshots/05-dev-branch-execution.png)

### Feature Branch Pipeline Execution
![Feature Branch](screenshots/06-feature-branch-execution.png)

### Stage View for Multiple Branches
![Stage View](screenshots/07-stage-view.png)

### Console Output
![Console Output](screenshots/08-console-output.png)

## 📁 Project Structure

```
MultiBranchPipeLine-{{YourFirstNameLastName}}/
├── README.md                    # This file
├── Jenkinsfile                  # Pipeline script (used by all branches)
├── Dockerfile.maven             # Docker image with Maven + Git
├── RAPPORT.md                   # Project report
├── GUIDE_INSTALLATION.md        # Detailed installation guide
├── .gitignore                   # Git ignore file
└── screenshots/                 # Execution screenshots folder
    ├── 01-multibranch-dashboard.png
    ├── 02-branch-indexing.png
    ├── 03-all-branches.png
    ├── 04-main-branch-execution.png
    ├── 05-dev-branch-execution.png
    ├── 06-feature-branch-execution.png
    ├── 07-stage-view.png
    └── 08-console-output.png
```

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

## 🔧 Troubleshooting

### MultiBranch not detecting branches

**Solution:**
1. Verify GitHub credentials are correct
2. Check repository URL is correct
3. Click "Scan Multibranch Pipeline Now" manually
4. Check Jenkins logs for errors

### Pipeline fails with "docker: command not found"

**Solution:** Install Docker CLI in Jenkins container (see Installation Step 4)

### Error: "Could not resolve host" when cloning repository

**Solution:** 
- Check your internet connection
- Verify GitHub repository URL is correct
- Ensure credentials have correct permissions

### Branch builds not triggering automatically

**Solution:**
1. Enable webhooks in GitHub repository settings
2. Or enable "Periodically if not otherwise run" in Jenkins
3. Check scan interval settings

## 🔍 Repository Information

**Java Maven Repository Used:** `https://github.com/spring-guides/gs-maven.git`  
**Project Directory:** `gs-maven/complete`  
**JAR Output:** `target/gs-maven-0.1.0.jar`

## 📝 Submission Checklist

Before submitting, verify you have:

- [ ] GitHub repository named `MultiBranchPipeLine-{{YourFirstNameLastName}}`
- [ ] Jenkinsfile in root directory
- [ ] Dockerfile.maven for custom image
- [ ] README.md with screenshots
- [ ] RAPPORT.md completed with analysis
- [ ] At least 2-3 branches created (main, development, feature)
- [ ] All screenshots showing multiple branches
- [ ] Repository is public and accessible
- [ ] MultiBranch Pipeline successfully detects all branches

## 👤 Author

**Name:** {{Your Full Name}}  
**Date:** 2024

## 📝 License

This project is completed as part of an academic assignment.

---

## Quick Start Commands

```bash
# Build Maven-Git image
docker build -t my-maven-git:latest -f Dockerfile.maven .

# Run Jenkins
docker run -d --name jenkins -p 9090:8080 -p 50000:50000 -v jenkins_home:/var/jenkins_home -v /var/run/docker.sock:/var/run/docker.sock jenkins/jenkins:lts

# Get Jenkins password
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# Install Docker in Jenkins
docker exec -u root -it jenkins bash
apt-get update && apt-get install -y docker.io
usermod -aG docker jenkins
chmod 666 /var/run/docker.sock
exit
docker restart jenkins

# Create multiple branches
git checkout -b development
git push -u origin development
git checkout -b feature/test
git push -u origin feature/test

# Access Jenkins at: http://localhost:9090
