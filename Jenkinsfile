pipeline {
    agent none
    parameters {
        booleanParam(
            name: 'RUN_WINDOWS',
            defaultValue: false,
            description: 'Run Windows build and tests'
        )
    }
    options {
        timeout(time: 120, unit: 'MINUTES')
        disableConcurrentBuilds()
    }
    stages {
        stage('PR Verification') {
            matrix {
                axes {
                    axis {
                        name 'JAVA_VERSION'
                        values '11', '25'
                    }
                    axis {
                        name 'RUNTIME'
                        values 'ol', 'wlp-ee9', 'wlp-ee10', 'wlp-ee11'
                    }
                    axis {
                        name 'PLATFORM'
                        values 'linux', 'windows'
                    }
                }
                when {
                    beforeAgent true
                    expression {
                        return shouldRun(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME, params.RUN_WINDOWS)
                    }
                }
                agent {
                    label "${env.PLATFORM == 'windows' ? 'windows' : ''}"
                }
                environment {
                    LT_ARTIFACTORY_USERNAME = credentials('wasdev.artifactory.username')
                    LT_ARTIFACTORY_PASSWORD = credentials('wasdev.artifactory.password')
                }
                stages {
                    stage('Checkout liberty-arquillian') {
                        steps {
                            checkout scm
                        }
                    }
                    stage('Build and Test') {
                        steps {
                            script {
                                performBuild(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                            }
                        }
                    }
                }
                post {
                    always {
                        script {
                            performPost(env.PLATFORM, env.JAVA_VERSION, env.RUNTIME)
                        }
                    }
                }
            }
        }
    }
}

// --- Helper Functions to prevent Jenkins "Method too large" error ---

def shouldRun(platform, javaVersion, runtime, runWindows) {
    // Platform checks
    def runPlatform = (platform == 'linux' || (platform == 'windows' && runWindows))
    if (!runPlatform) {
        return false
    }
    // Exclusion checks matching .github/workflows/maven.yml
    if (javaVersion == '25' && runtime == 'wlp-ee9') {
        return false
    }
    if (javaVersion == '21' && runtime == 'wlp-ee9') {
        return false
    }
    if (javaVersion == '11' && runtime == 'wlp-ee11') {
        return false
    }
    return true
}

def performBuild(platform, javaVersion, runtime) {
    def cell = "${platform} / Java ${javaVersion} / ${runtime}"
    def jdkTool = platform == 'linux' ? "jdk${javaVersion}" : "windows-jdk${javaVersion}"
    def jdkRoot = tool name: jdkTool, type: 'jdk'
    def jdkHome = sh(
        label: "[${cell}] Locate JDK home",
        script: "find ${jdkRoot} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
        returnStdout: true
    ).trim()
    if (!jdkHome) {
        jdkHome = jdkRoot
    }
    
    // Read runtimeVersion from config file
    def ciConfig = readYaml(file: 'jenkins/ci-config.yaml')
    def runtimeVersion = ciConfig.runtimeVersion ?: "26.0.0.6"
    
    withEnv([
        "JAVA_HOME=${jdkHome}",
        "PATH+JDK=${jdkHome}/bin"
    ]) {
        sh(
            label: "[${cell}] java -version",
            script: 'java -version'
        )
        withArtifactory {
            if (platform == 'linux') {
                sh(
                    label: "[${cell}] Build with Maven",
                    script: "mvn -V clean verify -s \"\$LT_ARTIFACTORY_SETTINGS_FILE\" -ntp \"-Dliberty.runtime=${runtime}\" \"-DruntimeVersion=${runtimeVersion}\""
                )
            } else {
                bat(
                    label: "[${cell}] Build with Maven",
                    script: "mvn -V clean verify -s \"%LT_ARTIFACTORY_SETTINGS_FILE%\" -ntp \"-Dliberty.runtime=${runtime}\" \"-DruntimeVersion=${runtimeVersion}\""
                )
            }
        }
    }
}

def performPost(platform, javaVersion, runtime) {
    if (platform == 'linux') {
        sh "find . -name 'TEST-*.xml' -path '*/surefire-reports/*' | while read f; do mv \"\$f\" \"\${f%.xml}-linux-java${javaVersion}-runtime${runtime}.xml\"; done || true"
        junit(
            allowEmptyResults: true,
            testResults: "**/surefire-reports/TEST-*-linux-java${javaVersion}-runtime${runtime}.xml",
            checksName: "Linux / Java ${javaVersion} / ${runtime}"
        )
    } else {
        bat "for /r . %f in (TEST-*.xml) do ren \"%f\" \"%~nf-windows-java${javaVersion}-runtime${runtime}.xml\""
        junit(
            allowEmptyResults: true,
            testResults: "**/surefire-reports/TEST-*-windows-java${javaVersion}-runtime${runtime}.xml",
            checksName: "Windows / Java ${javaVersion} / ${runtime}"
        )
    }
}

// Runs the body with the Liberty Tools Artifactory mirror settings.xml available as
// LT_ARTIFACTORY_SETTINGS_FILE (credentials come from the matrix environment block).
def withArtifactory(Closure body) {
    configFileProvider([
        configFile(fileId: 'liberty.tools.artifactory.settings.xml', variable: 'LT_ARTIFACTORY_SETTINGS_FILE')
    ]) {
        body()
    }
}
