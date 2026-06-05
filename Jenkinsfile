pipeline {
    agent any

    environment {
        DOTNET_VERSION = '6.0'
    }

    stages {

        stage('Clonar repositorio') {
            steps {
                git 'https://github.com/romellriveramontero-pixel/proyecto-dotnet.git'
            }
        }

        stage('Restaurar dependencias') {
            steps {
                sh 'dotnet restore'
            }
        }

        stage('Compilar proyecto') {
            steps {
                sh 'dotnet build --configuration Release'
            }
        }

        stage('Ejecutar pruebas') {
            steps {
                sh 'dotnet test'
            }
        }

        stage('Publicar aplicacion') {
            steps {
                sh 'dotnet publish -c Release -o output'
            }
        }
    }
}