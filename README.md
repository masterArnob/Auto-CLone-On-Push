# Auto-Clone-On-Push

Automatically clones a GitHub repo whenever new code is pushed.

---

## Jenkinsfile

Add the following `Jenkinsfile` in your project:

```groovy
pipeline {
    agent any

    // THIS LINE MAKES IT AUTO-RUN (every 30 seconds check)
    triggers {
        githubPush()
    }

    environment {
        SSH_CREDENTIALS = 'my-ssh-private-key'
        REPOSITORY_URL = 'git@github.com:masterArnob/test.git'
        BRANCH_NAME = 'main'
        APP_NAME = 'checking'
    }

    stages {
        stage('cloning-repo') {
            steps {
                echo "Start cloning..."

                sshagent(credentials: ["${SSH_CREDENTIALS}"]) {
                    sh 'rm -rf ${APP_NAME}'
                    sh 'git clone --branch ${BRANCH_NAME} --single-branch ${REPOSITORY_URL} ${APP_NAME}'
                }

                echo "Cloning finished..."
            }
        }
    }
}
```

---

## Jenkins Setup

1. Create a Jenkins item → **Pipeline**.
2. In **Triggers**, check **GitHub hook trigger for GITScm polling**.
3. In **Definition**, select **Pipeline script from SCM**.
4. In **SCM**, select **Git**.
5. Add the repository URL and credentials that you saved in **Manage Jenkins → Credentials → Global** (your GitHub SSH private key).
6. Select branch `main`.
7. Source path → `Jenkinsfile`.
8. Save.

---

## Ngrok Setup (for GitHub Webhook)

GitHub webhooks cannot use `localhost`, so we use Ngrok to expose your Jenkins server.

1. Sign up and download Ngrok for Windows.
2. Run the following command to add your authtoken:

```bash
ngrok config add-authtoken 35uxYVAWB7S7m5kroWhxpKPGEna_3C1WXh6imbdyk746KUHfd
```

3. Run Ngrok to expose Jenkins:

```bash
ngrok.exe http 8080
```

4. Copy the link Ngrok gives you and paste it into your browser to access Jenkins.

5. Log in to Jenkins and copy the URL, then append `/github-webhook/`:

```
https://your-ngrok-link.ngrok-free.dev/github-webhook/
```

---

## GitHub Webhook Setup

1. Go to your GitHub repo → **Settings** → **Webhooks** → **Add webhook**.
2. Paste the Ngrok URL in **Payload URL**.
3. Set **Content type** → `application/json`.
4. Click **Add webhook**.

---

## Test

1. Push something new to your GitHub repo.
2. In WSL terminal, go to your project folder using `cd` and run `ls`.
3. Wait for the cloning process to finish, then check the project files.
