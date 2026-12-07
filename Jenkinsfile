pipeline {
    agent any

    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }

    environment {
        REGISTRY = 'localhost:5000'      // registre Docker privé
        IMAGE    = 'backend-app'
        TAG      = 'latest'
        NETWORK  = 'devops-net'          // réseau partagé par mysql et backend-app
    }

    stages {

        stage('Checkout Git') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-credentials',
                    url: 'https://github.com/yassinemezdari/spring-boot-devops.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE:$TAG .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'registry-credentials',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                        docker tag $IMAGE:$TAG $REGISTRY/$IMAGE:$TAG
                        docker push $REGISTRY/$IMAGE:$TAG
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network inspect $NETWORK >/dev/null 2>&1 || docker network create $NETWORK

                    if [ -n "$(docker ps -q -f name=^mysql$)" ]; then
                        echo "Le conteneur mysql tourne déjà"
                    elif [ -n "$(docker ps -aq -f name=^mysql$)" ]; then
                        docker start mysql
                    else
                        docker run -d --name mysql \
                            --network $NETWORK \
                            -e MYSQL_ROOT_PASSWORD=root \
                            -e MYSQL_DATABASE=gestion_db \
                            -v mysql-backend-data:/var/lib/mysql \
                            mysql:8.0
                    fi
                    docker network connect $NETWORK mysql 2>/dev/null || true

                    echo "Attente du démarrage de MySQL..."
                    for i in $(seq 1 30); do
                        docker exec mysql mysqladmin ping -h localhost -proot --silent && break
                        sleep 5
                    done
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker rm -f backend-app 2>/dev/null || true
                    docker pull $REGISTRY/$IMAGE:$TAG
                    docker run -d --name backend-app \
                        --network $NETWORK \
                        -p 8090:8080 \
                        --restart on-failure \
                        -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/gestion_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
                        -e SPRING_DATASOURCE_USERNAME=root \
                        -e SPRING_DATASOURCE_PASSWORD=root \
                        $REGISTRY/$IMAGE:$TAG
                '''
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    echo "Attente du démarrage du backend..."
                    for i in $(seq 1 60); do
                        docker logs backend-app 2>&1 | grep -q "Started BackendApplication" && break
                        sleep 5
                    done

                    docker ps
                    docker logs backend-app --tail 30

                    docker logs backend-app 2>&1 | grep -q "Started BackendApplication"
                '''
            }
        }
    }

    post {
        always {
            sh 'docker logout $REGISTRY || true'
        }
    }
}
