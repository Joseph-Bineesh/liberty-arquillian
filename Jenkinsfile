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
                        // Platform checks
                        def runPlatform = (env.PLATFORM == 'linux' || (env.PLATFORM == 'windows' && params.RUN_WINDOWS))
                        if (!runPlatform) {
                            return false
                        }
                        // Exclusion checks matching .github/workflows/maven.yml
                        if (env.JAVA_VERSION == '25' && env.RUNTIME == 'wlp-ee9') {
                            return false
                        }
                        if (env.JAVA_VERSION == '21' && env.RUNTIME == 'wlp-ee9') {
                            return false
                        }
                        if (env.JAVA_VERSION == '11' && env.RUNTIME == 'wlp-ee11') {
                            return false
                        }
                        return true
                    }
                }
                agent {
                    label "${env.PLATFORM == 'windows' ? 'windows' : ''}"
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
                                def cell = "${env.PLATFORM} / Java ${env.JAVA_VERSION} / ${env.RUNTIME}"
                                def jdkTool = env.PLATFORM == 'linux' ? "jdk${env.JAVA_VERSION}" : "windows-jdk${env.JAVA_VERSION}"
                                def jdkRoot = tool name: jdkTool, type: 'jdk'
                                def jdkHome = sh(
                                    label: "[${cell}] Locate JDK home",
                                    script: "find ${jdkRoot} -maxdepth 2 -name 'java' -path '*/bin/java' | head -1 | sed 's|/bin/java||'",
                                    returnStdout: true
                                ).trim()
                                if (!jdkHome) {
                                    jdkHome = jdkRoot
                                }
                                withEnv([
                                    "JAVA_HOME=${jdkHome}",
                                    "PATH+JDK=${jdkHome}/bin"
                                ]) {
                                    sh(
                                        label: "[${cell}] java -version",
                                        script: 'java -version'
                                    )
                                    if (env.PLATFORM == 'linux') {
                                        sh(
                                            label: "[${cell}] Build with Maven",
                                            script: "mvn -V clean verify -ntp \"-Dliberty.runtime=${env.RUNTIME}\" \"-DruntimeVersion=26.0.0.6\""
                                        )
                                    } else {
                                        bat(
                                            label: "[${cell}] Build with Maven",
                                            script: "mvn -V clean verify -ntp \"-Dliberty.runtime=${env.RUNTIME}\" \"-DruntimeVersion=26.0.0.6\""
                                        )
                                    }
                                }
                            }
                        }
                    }
                }
                post {
                    always {
                        script {
                            if (env.PLATFORM == 'linux') {
                                sh "find . -name 'TEST-*.xml' -path '*/surefire-reports/*' | while read f; do mv \"\$f\" \"\${f%.xml}-linux-java${env.JAVA_VERSION}-runtime${env.RUNTIME}.xml\"; done || true"
                                junit(
                                    allowEmptyResults: true,
                                    testResults: "**/surefire-reports/TEST-*-linux-java${env.JAVA_VERSION}-runtime${env.RUNTIME}.xml",
                                    checksName: "Linux / Java ${env.JAVA_VERSION} / ${env.RUNTIME}"
                                )
                            } else {
                                bat "for /r . %f in (TEST-*.xml) do ren \"%f\" \"%~nf-windows-java${env.JAVA_VERSION}-runtime${env.RUNTIME}.xml\""
                                junit(
                                    allowEmptyResults: true,
                                    testResults: "**/surefire-reports/TEST-*-windows-java${env.JAVA_VERSION}-runtime${env.RUNTIME}.xml",
                                    checksName: "Windows / Java ${env.JAVA_VERSION} / ${env.RUNTIME}"
                                )
                            }
                        }
                    }
                }
            }
        }
    }
}
