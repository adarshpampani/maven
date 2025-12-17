node('built-in')
{
    stage('ContinousDownload')
    {
        git 'https://github.com/IntelliqDevops/maven.git'
    }
    stage('ContinousBuild')
    {
        sh 'mvn package'
    }
    stage('ContinousDeploymnet')
    {
        deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'e6d88712-7ded-4060-a106-4c0374a5008b', path: '', url: 'http://172.31.13.245:8080')], contextPath: 'testapp', war: '**/*.war'
    }
    stage('ContinousTesting')
    {
        git 'https://github.com/IntelliqDevops/FunctionalTesting.git'
        sh 'java -jar /home/ubuntu/.jenkins/workspace/scriptedpipeline/testing.jar'
    }
    stage('Delivery')
    {
        deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: '29cf9623-51a9-42c6-9d9e-307106cdb86b', path: '', url: 'http://172.31.2.85:8080')], contextPath: 'prodapp', war: '**/*.war'
    }
}
