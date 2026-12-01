pipeline {
    agent any

    // ============================================================
    // VARIABLES D'ENVIRONNEMENT JJKKK
    // ============================================================
    environment {
        PIP_CACHE_DIR = "${WORKSPACE}/.cache/pip"
    }

    // ============================================================
    // OPTIONS : conservation des builds et timeout
    // ============================================================
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 15, unit: 'MINUTES')
    }

    // ============================================================
    // STAGES : Build -> Lint -> Test -> Deploy
    // ============================================================
    stages {

        // --------------------------------------------------------
        // STAGE 1 : BUILD
        // --------------------------------------------------------
        stage('Build') {
            steps {
                echo 'Compilation du code Python...'

                sh 'python3 -m compileall app.py'

                echo "Utilisateur Jenkins = ${env.BUILD_USER_ID ?: 'inconnu'}"
                echo "Branche = ${env.BRANCH_NAME}"
                echo "Commit = ${env.GIT_COMMIT?.take(8)}"

                echo 'Build terminé.'
            }
        }

        // --------------------------------------------------------
        // STAGE 2 : LINT
        // --------------------------------------------------------
        stage('Lint') {
            steps {
                echo 'Vérification du style avec flake8...'

                // 1. Créer l'environnement virtuel
                sh 'python3 -m venv .venv'

                // 2. Installer flake8
                sh '.venv/bin/pip install flake8'

                // 3. Vérifier le style du code Python
                sh '.venv/bin/flake8 app.py test_app.py --max-line-length=100'
            }
        }

        // --------------------------------------------------------
        // STAGE 3 : TEST
        // --------------------------------------------------------
        stage('Test') {
            steps {
                // 1. Créer l'environnement virtuel
                sh 'python3 -m venv .venv'

                // 2. Installer les dépendances
                sh '.venv/bin/pip install -r requirements.txt --cache-dir $PIP_CACHE_DIR'

                // 3. Exécuter les tests avec pytest
                echo 'Exécution des tests avec pytest...'

                sh '.venv/bin/pytest test_app.py -v --junitxml=report.xml --cov=app --cov-report=term'
            }

            post {
                always {
                    junit 'report.xml'

                    archiveArtifacts artifacts: 'report.xml, .coverage', fingerprint: true
                }
            }
        }

        // --------------------------------------------------------
        // STAGE 4 : DEPLOY
        // --------------------------------------------------------
        stage('Deploy') {
	  //  when {                 
	//	branch 'main'            
	  //  }

	    when {               
		anyOf {                   
			branch 'main'                   
			changeRequest()               
		}           
	    } 
            steps {
                // Validation manuelle avant le déploiement..........
                input message: 'Déployer en production ?', ok: 'Déployer'

                echo "Déploiement depuis la branche ${env.BRANCH_NAME}..."

                echo 'Déploiement simulé terminé.'
            }
        }
    }

    // ============================================================
    // POST : ACTIONS FINALES
    // ============================================================
    post {
        success {
            echo 'Pipeline terminée avec succès !'
        }

        failure {
            echo 'La pipeline a échoué.'
        }

        always {
            cleanWs()
        }
    }
}
