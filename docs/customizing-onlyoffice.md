# Complete Guide to Customizing and Deploying ONLYOFFICE

This guide explains step-by-step how to modify the source code of ONLYOFFICE modules (like the SDK or Document Server), build a custom Docker image containing your changes, and configure your live website to use your custom image instead of the official one. 

This guide is written for beginners, so we will go through everything step-by-step.

---

## ⚠️ Important: Understanding the License (MUST READ)

ONLYOFFICE (specifically the Document Server and many of its modules) is an open-source project licensed under the **AGPLv3 (Affero General Public License version 3)**.

### What does AGPLv3 mean for you?
The AGPLv3 is a "copyleft" license designed specifically for software run on a network (like a server). Here is what you need to know in simple terms:

1. **You can modify the code freely:** You are allowed to download, change, and use the code for your own purposes.
2. **The "Network Interaction" Rule:** If you modify the ONLYOFFICE code and users interact with this modified version over the internet (e.g., they use your website's document editor), **you MUST make the source code of your modified ONLYOFFICE available to those users**.
3. **Does this affect my main website's code?** Usually, **no**. If your main website (e.g., a React app or Node.js backend) just *talks* to ONLYOFFICE via APIs (running in a separate Docker container), your main website's code does not automatically become AGPL. Only the modified ONLYOFFICE part must remain AGPL.
4. **How to comply:** If you change ONLYOFFICE code and deploy it, you should host your modified ONLYOFFICE code on a public repository (like GitHub) and provide a link to it (e.g., in the "About" section or a tiny link in the editor).

*Disclaimer: This is general advice, not legal counsel. If your company has strict compliance rules, consult with a legal professional.*

---

## Step 1: Prerequisites (What you need installed)

Before you begin, ensure you have the following installed on your computer:
*   **Git:** To download and manage the source code.
*   **Docker Desktop:** To build and test Docker images locally.
*   **A Code Editor:** Like VS Code.
*   **Node.js / Python / C++ tools:** Depending on which specific ONLYOFFICE module you are changing, you might need specific programming languages installed to test it locally.

---

## Step 2: Getting the Code

Instead of just downloading the code, you should create a "Fork". A fork is your own personal copy of the project hosted on GitHub.

1. Go to the ONLYOFFICE GitHub page (e.g., `https://github.com/ONLYOFFICE/DocumentServer`).
2. Click the **"Fork"** button in the top right corner. This copies the code to your GitHub account.
3. Open your computer's terminal (Command Prompt, PowerShell, or Mac Terminal).
4. "Clone" (download) your fork to your computer:
   ```bash
   git clone https://github.com/YOUR_USERNAME/DocumentServer.git
   cd DocumentServer
   ```

---

## Step 3: Making Your Code Changes

1.  **Create a Branch:** Always make changes in a new branch, not the main one.
    ```bash
    git checkout -b my-custom-changes
    ```
2.  **Edit the Code:** Open the folder in VS Code and make the necessary changes to the SDK or other modules.
3.  **Save and Commit:** Once you are happy with your changes, save them in Git.
    ```bash
    git add .
    git commit -m "Added my custom feature to the SDK"
    ```
4.  **Push to GitHub:** Upload your changes back to your forked repository online.
    ```bash
    git push origin my-custom-changes
    ```

---

## Step 4: Building Your Custom Docker Image

ONLYOFFICE already provides Dockerfiles (the blueprint for creating a Docker image). Now we need to build an image that includes *your* modified code.

1.  In your terminal, make sure you are in the root folder of the ONLYOFFICE code where the `Dockerfile` is located.
2.  Run the Docker build command. We will give it a name (a "tag") so you can identify it. 
    *Replace `your-dockerhub-username` with your actual username on Docker Hub (or whichever registry you use).*
    ```bash
    docker build -t your-dockerhub-username/onlyoffice-custom:v1.0 .
    ```
    *Note: This process might take a long time as it downloads dependencies and compiles the whole server.*

---

## Step 5: Hosting (Pushing) Your Custom Image

For your live website to download your new image, it needs to be hosted on a "Container Registry" (like an app store for Docker images). **Docker Hub** is the most common free one.

1.  Create an account on [hub.docker.com](https://hub.docker.com/).
2.  Log in to Docker Hub from your terminal:
    ```bash
    docker login
    ```
3.  Push (upload) your custom image to Docker Hub:
    ```bash
    docker push your-dockerhub-username/onlyoffice-custom:v1.0
    ```
    *Now your custom image lives on the internet, ready to be downloaded by your live server!*

---

## Step 6: Updating Your Live Website

Right now, your live server is probably using a `docker-compose.yml` file to run ONLYOFFICE. It looks something like this:

```yaml
version: '3'
services:
  onlyoffice:
    image: onlyoffice/documentserver:latest  # <--- This is the official image
    ports:
      - "80:80"
      - "443:443"
    # ... other settings
```

**To use your custom code, you just change the `image` line:**

1. Log into your live server (via SSH).
2. Open your `docker-compose.yml` file.
3. Change the `image` name to the one you just pushed to Docker Hub:

```yaml
version: '3'
services:
  onlyoffice:
    image: your-dockerhub-username/onlyoffice-custom:v1.0  # <--- Changed to YOUR image!
    ports:
      - "80:80"
      - "443:443"
    # ... other settings
```

4. Tell Docker to pull the new image and restart the server:
   ```bash
   docker-compose pull
   docker-compose up -d
   ```

Your live website is now running your customized version of ONLYOFFICE!

---

## Summary of the Workflow for Future Changes

Whenever you need to make more changes in the future, just repeat this loop:

1. Edit code locally.
2. Commit and Push to GitHub.
3. Run `docker build -t yourname/onlyoffice-custom:v2.0 .`
4. Run `docker push yourname/onlyoffice-custom:v2.0`
5. Change the version number in your live server's `docker-compose.yml` to `v2.0`.
6. Run `docker-compose up -d` on the live server.
