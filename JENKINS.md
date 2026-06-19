# Core Jenkins Concepts
## Jenkins Controller
Historically called the "master".
```text
+----------------+
| Jenkins        |
| Controller     |
+----------------+
```

### Controller Responsible for:
- Scheduling jobs
- Managing pipelines
- UI
- Credentials
- Plugins

## Jenkins Agent
Workers that execute jobs.
```text
              +-----------+
              | Controller|
              +-----------+
                    |
        +-----------+-----------+
        |                       |
+---------------+      +---------------+
| Linux Agent   |      | Docker Agent  |
+---------------+      +---------------+
```
Why?
Building software consumes CPU/RAM.
Instead of running everything on the controller, Jenkins sends work to agents.

# Jobs
The simplest Jenkins concept.
A Job is: Do something automatically
## Build Job
```bash
npm install
npm test
npm run build
```

## Docker Job
```bash
docker build -t myapp .
docker push registry/myapp
```

# Jenkins Pipeline
Think: Pipeline = Infrastructure as Code = Jenkinsfile

## Declarative Pipeline 
### Key Elements of Declarative Pipeline 
This format relies on strict, readable blocks (agent, stages, steps). You cannot inject raw Groovy code here unless you wrap it inside a special script {} block.

### Declarative Pipeline Use Case
You should choose Declarative for 90% of standard CI/CD workflows. It is the modern default for Jenkins because its rigid structure prevents messy code and makes pipelines easy to read.

- Standard Software Delivery: Building, testing, and deploying common applications (e.g., Java, Node.js, Python, or Go apps).
- Team-Wide Templates: Creating a standard pipeline blueprint that multi-disciplinary engineering teams can easily copy, read, and maintain.
- Visual Editor Compatibility: Projects where teams want to use the Jenkins Blue Ocean UI or visual pipeline tools, which require a declarative structure to render properly.
- Docker-Heavy Workflows: Workflows that utilize distinct containerized environments for different steps, as the built-in agent { docker { ... } } syntax is incredibly clean.
- Low-Maintenance Pipelines: Teams without deep Groovy or programming experience who just want stable, predictable builds.

```groovy
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git 'https://github.com/company/project.git'
            }
        }

        stage('Install') {
            steps {
                sh 'npm install'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }

        stage('Build Docker') {
            steps {
                sh 'docker build -t app:latest .'
            }
        }
    }
    post {
        always {
            echo 'Cleaning up workspace...'
        }
    }
}
```

## Scripted Pipeline Example
### Key Elements of Scripted Approach
This format utilizes standard programmatic structure. It executes sequentially from top to bottom and handles errors using standard Groovy try/catch blocks.

### Scripted Pipeline Use Case
You should choose Scripted only when you need maximum programmatic power and your workflow acts more like a complex software application than a standard build sequence.

- Heavy Dynamic Logic: Pipelines where stages, loops, or execution paths must be generated dynamically at runtime based on external API responses or file contents.
- Advanced Error Handling: Complex release workflows that require deep try-catch-finally logic, custom rollbacks, or heavily branching execution paths.
- Legacy Enterprise Frameworks: Maintaining older Jenkins setups or tightly integrating with legacy internal infrastructure built entirely on custom Groovy libraries.
- Extensive Mathematical or String Manipulation: Scenarios parsing complex payloads or calculating heavy build matrix variations before initiating steps.

```groovy
node {
    try {
        stage('Build') {
            echo 'Building application...'
        }
        stage('Test') {
            echo 'Running unit tests...'
        }
    }
    catch (Exception e) {
        currentBuild.result = 'FAILURE'
        throw e
    }
    finally {
        echo 'Cleaning up workspace...'
    }
}
```
##  Hybrid Script Pipeline 
### Key Elements of This Hybrid Approach
- Declarative Outer Shell: The pipeline retains standard global components like pipeline, agent, environment, and sequential stages. This guarantees syntax checking at startup and makes it compatible with modern Jenkins visualization tools.
- The script {} Boundary: The script block acts as an escape hatch. Inside its curly braces, the strict Declarative rules turn off, and the Jenkins engine interprets the contents as raw, imperative Scripted Pipeline/Groovy code.
- Dynamic Execution: Variable manipulation (.split(',')) and programmatic loops (.each {}) run sequentially within that single stage without forcing you to re-architect the entire file into a Scripted pipeline.

### Hybrid Script use Case
You should use a Hybrid approach (a Declarative pipeline containing a script {} block) when you want a clean structure but need a small dose of programming logic for a specific step.
- Conditional Loop Execution: Running a loop (like a for or while loop) to iterate over an array of servers or microservices within a single declarative stage.
- Dynamic Variable Assignment: Needing to inject standard Groovy code to parse an environment variable or run an external script snippet to decide a build value.
- Quick Workarounds: Implementing complex logic inside a specific stage without rewriting your entire, beautifully organized Declarative pipeline into a Scripted one.

```groovy
pipeline {
    agent any
    
    environment {
        // A comma-separated list of target environments to deploy to
        TARGET_ENVIRONMENTS = "staging,preprod,production"
    }
    
    stages {
        stage('Build & Artifact Preparation') {
            steps {
                echo "Building application artifacts..."
            }
        }

        stage('Looping Deployment') {
            steps {
                echo "Starting deployment sequence..."
                
                // The hybrid script block opens here to allow programmatic Groovy logic
                script {
                    // 1. Split the string variable into a Groovy list/array
                    def environments = env.TARGET_ENVIRONMENTS.split(',')
                    
                    // 2. Execute a standard Groovy 'each' loop to iterate through the list
                    environments.each { environmentName ->
                        
                        // 3. Add individual logic or conditions inside the loop
                        if (environmentName == 'production') {
                            echo "⚠️ Requiring extra verification before hitting: ${environmentName.toUpperCase()}"
                        }
                        
                        echo "🚀 Deploying artifacts to environment: [ ${environmentName} ]"
                        
                        // You can run standard Jenkins steps inside the loop
                        sh "echo 'Simulating deployment deployment script for ${environmentName}'"
                    }
                }
            }
        }

        stage('Post-Deployment Verification') {
            steps {
                echo "Running smoke tests across all nodes..."
            }
        }
    }
}
```
#### Example: deploy to multiple environments concurrently within a hybrid pipeline
```groovy
pipeline {
    agent any
    
    environment {
        // A comma-separated list of environments to target simultaneously
        TARGET_ENVIRONMENTS = "staging,preprod,production"
    }
    
    stages {
        stage('Build & Artifact Preparation') {
            steps {
                echo "Building application artifacts..."
            }
        }

        stage('Parallel Deployments') {
            steps {
                echo "Initializing concurrent deployment branches..."
                
                script {
                    def environments = env.TARGET_ENVIRONMENTS.split(',')
                    
                    // 1. Initialize an empty map to store your parallel execution branches
                    def deploymentBranches = [:]
                    
                    // 2. Loop through the environments to construct the map
                    environments.each { environmentName ->
                        
                        // Assign a unique key in the map for each environment branch
                        deploymentBranches[environmentName] = {
                            
                            // Every block inside this map will execute in its own parallel thread
                            stage("Deploy to ${environmentName}") {
                                echo "🚀 Starting parallel branch for: ${environmentName}"
                                
                                if (environmentName == 'production') {
                                    echo "⚠️ Note: Production deployment is running concurrently!"
                                }
                                
                                // Simulating the deployment task
                                sh "echo 'Running concurrent deployment script for ${environmentName}'"
                                sleep 5 // Simulates a time-consuming deploy step
                                
                                echo "✅ Completed branch: ${environmentName}"
                            }
                        }
                    }
                    
                    // 3. Trigger the parallel execution of all constructed branches simultaneously
                    parallel deploymentBranches
                }
            }
        }

        stage('Post-Deployment Verification') {
            steps {
                echo "Running global smoke tests..."
            }
        }
    }
}

```

# Passing Credentials

## Scenario 1: Using Credentials INSIDE a Docker Agent Container
If your entire stage is running inside an isolated Docker container, you can pass credentials seamlessly using the native Declarative environment block. Jenkins automatically injects the secrets into the container's environment variables.
```groovy
pipeline {
    agent none // Do not bind a global agent yet
    
    stages {
        stage('Database Operations') {
            // Jenkins pulls this image and runs the steps inside it
            agent {
                docker { 
                    image 'postgres:15-alpine' 
                }
            }
            
            // Native Declarative syntax to bind credentials as environment variables
            environment {
                DB_CREDS = credentials('my-postgres-credentials-id')
            }
            
            steps {
                // When using a 'Username with password' credential, Jenkins automatically creates:
                // ${VARIABLE_NAME_USR} and ${VARIABLE_NAME_PSW}
                sh "echo 'Connecting as user: \$DB_CREDS_USR'"
                
                // Use single quotes for the main shell string to prevent Groovy from leaking secrets in log lines
                sh 'psql -h ://example.com -U $DB_CREDS_USR -p $DB_CREDS_PSW -d inventory -c "SELECT 1;"'
            }
        }
    }
}

```

### How to Create a Credential ID (Step-by-Step)
To create a Credential ID that your pipeline can read, follow these steps in your Jenkins browser dashboard:
1. Navigate to the Store: Log into Jenkins, click Manage Jenkins in the sidebar, and select Credentials (under the Security section).
2. Select Domain: Look for the table labeled Stores scoped to Jenkins, click on (global), and then click Add Credentials on the top-left menu.
3. Choose the Kind: Select Username with password from the dropdown list.
4. Input Raw Secrets: Fill in your actual sensitive data:
- Username: usernname_xyz
- Password: password123
5. Define the Credential ID: In the ID field, type a unique, clean alias—for example, my-database-login. If you leave this field blank, Jenkins will generate a long, ugly random string as the ID.Save: 
6. Click Create or OK.
```text
┌────────────────────────────────────────────────────────┐
│                  Add New Credentials                   │
├────────────────────────────────────────────────────────┤
│ Kind:     [ Username with password ]                   │
│ Scope:    [ Global (unrestricted)  ]                   │
│                                                        │
│ Username: [ usernname_xyz          ]                   │
│ Password: [ •••••••••••••          ]                   │
│                                                        │
│ ID:       [ my-database-login      ]  <─── THIS STRING │
│                                            IS WHAT YOU │
│ Description: [ Prod DB Access ]            USE IN CODE │
└────────────────────────────────────────────────────────┘
```

## Scenario 2: Using withCredentials to log into Docker Hub / Registry
If you are running on a standard host agent and need to authenticate against a registry to build or push an image, you can use the traditional withCredentials block inside your steps.

```groovy
pipeline {
    agent { label 'linux && docker' } // Ensures the host machine has Docker installed
    
    stages {
        stage('Build & Push Container') {
            steps {
                echo "Building Docker image..."
                sh "docker build -t mycompany/my-app:latest ."
                
                // withCredentials block acts as an inline wrapper around your steps
                withCredentials([usernamePassword(
                    credentialsId: 'docker-hub-credentials-id', 
                    usernameVariable: 'DOCKER_USER', 
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    
                    echo "Logging into Docker Hub..."
                    // Pipe the password via standard input to prevent it from showing up in shell process trees
                    sh 'echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin'
                    
                    echo "Pushing image..."
                    sh "docker push mycompany/my-app:latest"
                    
                    echo "Cleaning up session..."
                    sh "docker logout"
                }
            }
        }
    }
}

```

# Cloud-neutral 
## Example Drupal Monolith
```groovy
pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
    }

    parameters {
        choice(name: 'CLOUD', choices: ['aws', 'gcp'], description: 'Target cloud')
        choice(name: 'ENVIRONMENT', choices: ['dev', 'staging', 'prod'], description: 'Deploy environment')
        booleanParam(name: 'DEPLOY', defaultValue: false, description: 'Deploy after build?')
    }

    environment {
        APP_NAME = 'drupal-monolith'
        IMAGE_TAG = "${BUILD_NUMBER}-${GIT_COMMIT.take(7)}"

        AWS_REGION = 'us-east-1'
        AWS_ECR_REPO = '123456789012.dkr.ecr.us-east-1.amazonaws.com/drupal-monolith'

        GCP_PROJECT = 'my-gcp-project'
        GCP_REGION = 'us-central1'
        GCP_ARTIFACT_REPO = 'us-central1-docker.pkg.dev/my-gcp-project/apps/drupal-monolith'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install PHP Dependencies') {
            agent {
                docker {
                    image 'composer:2'
                    args '-u root'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    composer install \
                      --no-interaction \
                      --prefer-dist \
                      --optimize-autoloader
                '''
            }
        }

        stage('Drupal Static Checks') {
            agent {
                docker {
                    image 'php:8.3-cli'
                    args '-u root'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    php -v

                    if [ -f vendor/bin/phpcs ]; then
                      vendor/bin/phpcs web/modules/custom web/themes/custom
                    fi

                    if [ -f vendor/bin/phpstan ]; then
                      vendor/bin/phpstan analyse web/modules/custom web/themes/custom
                    fi
                '''
            }
        }

        stage('Drupal Unit Tests') {
            agent {
                docker {
                    image 'php:8.3-cli'
                    args '-u root'
                    reuseNode true
                }
            }
            steps {
                sh '''
                    if [ -f vendor/bin/phpunit ]; then
                      vendor/bin/phpunit
                    else
                      echo "No PHPUnit found, skipping."
                    fi
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    def imageName = params.CLOUD == 'aws'
                        ? "${AWS_ECR_REPO}:${IMAGE_TAG}"
                        : "${GCP_ARTIFACT_REPO}:${IMAGE_TAG}"

                    sh """
                        docker build \
                          --build-arg APP_ENV=${params.ENVIRONMENT} \
                          -t ${imageName} \
                          .
                    """

                    env.FINAL_IMAGE = imageName
                }
            }
        }

        stage('Push Docker Image') {
            steps {
                script {
                    if (params.CLOUD == 'aws') {
                        withCredentials([
                            [$class: 'AmazonWebServicesCredentialsBinding', credentialsId: 'aws-jenkins-creds']
                        ]) {
                            sh """
                                aws ecr get-login-password --region ${AWS_REGION} \
                                  | docker login --username AWS --password-stdin ${AWS_ECR_REPO.split('/')[0]}

                                docker push ${FINAL_IMAGE}
                            """
                        }
                    }

                    if (params.CLOUD == 'gcp') {
                        withCredentials([
                            file(credentialsId: 'gcp-service-account-json', variable: 'GOOGLE_APPLICATION_CREDENTIALS')
                        ]) {
                            sh """
                                gcloud auth activate-service-account --key-file=${GOOGLE_APPLICATION_CREDENTIALS}
                                gcloud auth configure-docker ${GCP_REGION}-docker.pkg.dev --quiet

                                docker push ${FINAL_IMAGE}
                            """
                        }
                    }
                }
            }
        }

        stage('Deploy') {
            when {
                expression { return params.DEPLOY }
            }
            steps {
                script {
                    if (params.CLOUD == 'aws') {
                        sh """
                            aws eks update-kubeconfig \
                              --region ${AWS_REGION} \
                              --name ${params.ENVIRONMENT}-cluster

                            kubectl set image deployment/${APP_NAME} \
                              drupal=${FINAL_IMAGE} \
                              -n ${params.ENVIRONMENT}

                            kubectl rollout status deployment/${APP_NAME} \
                              -n ${params.ENVIRONMENT}
                        """
                    }

                    if (params.CLOUD == 'gcp') {
                        sh """
                            gcloud container clusters get-credentials \
                              ${params.ENVIRONMENT}-cluster \
                              --region ${GCP_REGION} \
                              --project ${GCP_PROJECT}

                            kubectl set image deployment/${APP_NAME} \
                              drupal=${FINAL_IMAGE} \
                              -n ${params.ENVIRONMENT}

                            kubectl rollout status deployment/${APP_NAME} \
                              -n ${params.ENVIRONMENT}
                        """
                    }
                }
            }
        }

        stage('Drupal Post Deploy') {
            when {
                expression { return params.DEPLOY }
            }
            steps {
                sh """
                    kubectl exec deployment/${APP_NAME} -n ${params.ENVIRONMENT} -- \
                      vendor/bin/drush updatedb -y

                    kubectl exec deployment/${APP_NAME} -n ${params.ENVIRONMENT} -- \
                      vendor/bin/drush config:import -y

                    kubectl exec deployment/${APP_NAME} -n ${params.ENVIRONMENT} -- \
                      vendor/bin/drush cache:rebuild
                """
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully: ${FINAL_IMAGE}"
        }

        failure {
            echo "Pipeline failed."
        }

        always {
            cleanWs()
        }
    }
}
```

# CLOUD SETUP
## AWS
```text
GitHub
   |
   v
Jenkins (EC2) 
   |
   v
Build Agent
   |
   v
ECR
   |
   v
EKS

```

### AWS Architecture 1: Jenkins on EC2 (Traditional)
- Jenkins Controller runs on an EC2 instance.
- Kubernetes Plugin is installed in Jenkins.
- Jenkins talks to EKS.
- EKS runs the temporary build agents.
```text
EC2
└── Jenkins Controller
        │
        ▼
     EKS Cluster
        │
        ├── Build Pod #1
        ├── Build Pod #2
        └── Build Pod #3
```
### Architecture 2: Jenkins Inside EKS (Cloud-Native)
Pods are individual EC2 in a cluster
```text
EKS Cluster
├── Jenkins Controller Pod
│
├── Jenkins Agent Pod #1
├── Jenkins Agent Pod #2
└── Jenkins Agent Pod #3
```
- Jenkins itself runs as a Kubernetes pod.
- Kubernetes Plugin creates more pods in the same cluster.
- No dedicated EC2 Jenkins server to manage.

### Architecture 3: Jenkins Inside EKS with fargate
```text
EKS
 ├── Jenkins Controller Pod
 └── Agent Pods

(No visible EC2 management)
```
## GCP
```text
GitHub
   |
   v
Jenkins (GCE or GKE)
   |
   v
Build Agent
   |
   v
Artifact Registry
   |
   v
GKE
```