# spring-boot-devops

API REST Spring Boot (Java 17, Maven, MySQL) avec un pipeline Jenkins de livraison continue (CD).

## Pipeline Jenkins

```
Git → Jenkins → Build & Test Maven → Docker Build → Docker Push
    → Déploiement MySQL → Déploiement backend-app → Vérification avec logs
```

| Étape | Commande principale |
|---|---|
| Build & Test Maven | `mvn clean package` |
| Docker Build | `docker build -t backend-app:latest .` |
| Docker Push | `docker login localhost:5000` · `docker tag` · `docker push localhost:5000/backend-app:latest` |
| Déploiement MySQL | `docker run -d --name mysql --network devops-net ... mysql:8.0` |
| Déploiement backend-app | `docker rm -f backend-app` · `docker pull` · `docker run -d --name backend-app ...` |
| Vérification | `docker ps` · `docker logs backend-app` |

## Prérequis

- Registre Docker privé sur `localhost:5000` (image `registry:2` avec authentification)
- Credentials Jenkins : `github-credentials` et `registry-credentials`
- Outils Jenkins : `JAVA_HOME` (JDK 17+) et `M2_HOME` (Maven)

## Accès

- API : `http://192.168.33.10:8090/entreprise/all`
