
# Commands
```bash
#Running the docker
docker-compose up -d
#removing Doker container
docker-compose down -v

#log into lab_drupal
docker exec -it lab_drupal bash
# getting jenkins default password
docker exec lab_jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# logging inside mariadb
docker exec -it lab_db mariadb -u drupal -p

```

# Create nginx/default.conf

```nginx
server {
    listen 80;

    location / {
        proxy_pass http://drupal:80;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

# Open
```text
Jenkins: http://localhost:8080
Drupal:  http://localhost:8081
```

# Install Drupal
Make sure before running docker-compose up that you create the variables

Database type: MySQL/MariaDB
Database name: drupal
Database username: drupal
Database password: drupal
Database host: db

Go to http://localhost:8081

# Create a simple Jenkins job
In Jenkins:
New Item
→ drupal-simple-job
→ Pipeline
→ OK
In the Pipeline script box, paste:
```groovy
pipeline {
    agent any

    stages {
        stage('Check Jenkins') {
            steps {
                sh 'echo "Jenkins is running the pipeline"'
            }
        }

        stage('Deploy Small Change') {
            steps {
                sh '''
                    echo "Deployed by Jenkins at $(date)" > /shared/drupal_data/jenkins-test.txt
                '''
            }
        }

        stage('Verify') {
            steps {
                sh '''
                    cat /shared/drupal_data/jenkins-test.txt
                '''
            }
        }
    }
}
```
Click Save
→ Build Now

# Verify Jenkins changed Drupal’s shared files
http://localhost:8081/sites/default/files/jenkins-test.txt

# Drupal settings.php or settings.local.php
```php 
$databases['default']['default'] = [
    'driver' => 'my_driver',
     'namespace' => 'Drupal\my_module\Driver\Database\my_driver',
      'autoload' => 'modules/my_module/src/Driver/Database/my_driver/',
      'database' => 'database_name',
      'username' => 'drupal',
      'password' => 'drupal',
      'host' => 'db',
      'prefix' => ''
    ];
```
