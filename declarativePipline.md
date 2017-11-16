def myVersion = "mySuperVer-${BUILD_NUMBER}"

pipeline {
	agent { label 'docker' }
	
	stages {
		stage('Hello World') {
			steps {
				echo "Hello World"
				sh 'echo "HW"'
				echo "v1: $BUILD_NUMBER"
				echo "v2: ${BUILD_NUMBER}"
				echo ''' stage
					stage2
				'''
			}
		}
		stage('checkout & build & pack'){
		    steps {
		        git 'https://github.com/petrenkoas83/math0609.git'
		        sh 'javac Math.java'
		        sh "tar -czf Math.tgz Math.class"
		    }
		}
		stage('BAT'){
		    steps {
				script{
					try{
						sh  ''' if [ "$(java Math 1 + 2)" = "Result: 3" ]
						then
							echo "BAT DONE"
						else
							echo "BAT FAIL"
							exit 1
						fi '''
						} catch(err) {
							echo err.message
							
						}
				}
				
			}
				post {
					always {
						echo "POST BAT - always"
					}
					success {
						echo "POST BAT - success"
					}
					failure {
						echo "POST BAT - failure"
					}
					unstable {
						echo "POST BAT - unstable"
					}
				}				
		}
		stage('Nexus'){
			steps{
				myNexusUploader(myVersion)
			}
		}
		
	}
}

def myNexusUploader(someVer) {
	nexusArtifactUploader artifacts: [
		[artifactId: 'FP-Math', 
		classifier: '', 
		file: 'Math.tgz', 
		type: 'tar.gz']], 
		credentialsId: '238335e5-2919-48c8-80e0-546d902bde9b', 
		groupId: 'AS-BC', 
		nexusUrl: 'nexus:8081', 
		nexusVersion: 'nexus3', 
		protocol: 'http', 
		repository: 'maven-releases', 
		version: "${someVer}"
}
		
		
