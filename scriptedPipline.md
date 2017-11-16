node('docker') {
	stage('Hello') {
		echo "Hello World"
		sh 'echo "HW"'
		echo "v1: $BUILD_NUMBER"
		echo "v2: ${BUILD_NUMBER}"
		echo ''' stage
				stage2
		'''
		def someVar = "myVersion-${BUILD_NUMBER}"
		echo someVar
	}
	
	stage('Checkout') {
		git 'https://github.com/petrenkoas83/math0609.git'
	}
	
	stage('Trololo'){
	    
	}
	
	stage('Build') {
	    sh 'javac Math.java'
	}
	stage('BAT') {
	   try { 
	   sh  ''' if [ "$(java Math 1 + 2)" = "Result: 3" ]
then
	echo "BAT DONE"
else
	echo "BAT FAIL"
  	exit 1
fi '''
	} catch (err) {
	    echo err.message
	    currentBuild.result =  'UNSTABLED'
	    
	}
	}
	
	stage ('Nexus upload') {
	   sh "tar -czf Math.tgz Math.class"
	   nexusArtifactUploader artifacts: [[artifactId: 'FP-Math', classifier: '', file: 'Math.tgz', type: 'tar.gz']], credentialsId: '238335e5-2919-48c8-80e0-546d902bde9b', groupId: 'AS-BC', nexusUrl: 'nexus:8081', nexusVersion: 'nexus3', protocol: 'http', repository: 'maven-releases', version: '$BUILD_NUMBER'
	}
	
	stage ('PSI & PROD') {
	    if (currentBuild.result == 'UNSTABLE') {
	        //error "This build is UNSTABLE!"
	    }
	    input 'Are your sure?'
	}
	
}
