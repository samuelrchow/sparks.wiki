上传Jar包到Nexus仓库。
```
pipeline {
    agent any
    tools {
        maven 'M3' 
    }
    environment {
        //pom = readMavenPom file: 'pom.xml'
        pipe = "pipeline"
    }
    stages {
        stage('Example') {
            steps {
                sh 'mvn --version'
            }
        }
        stage('Build') {
            steps {
                git 'https://github.com/spring-projects/spring-petclinic.git'
                sh 'mvn -Dmaven.test.skip=true clean package'
            }
        }
        stage('Deploy') {
            environment {
                pom = readMavenPom file: 'pom.xml'
            }   
            steps {
                script {
                    pom = readMavenPom file: 'pom.xml'
              echo pom.groupId
              echo pom.version
    
              nexusArtifactUploader(
                    nexusVersion: 'nexus3',
                    protocol: 'http',
                    nexusUrl: '150.109.79.126:8080/',
                    groupId: pom.groupId,
                    version: pom.version,
                    repository: 'maven-snapshots',
                    credentialsId: 'nexus-pipeline',
                    artifacts: [
                        [artifactId: pom.artifactId,
                        file: "target/${pom.artifactId}-${pom.version}.jar",
                        type: 'jar']
                    ]
              )
                }
            }
       }
    }
    post {
        always {
            echo 'Always run to this'
        }
    }
}
```