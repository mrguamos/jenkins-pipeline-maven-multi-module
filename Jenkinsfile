def buildAll = false
def affectedModules = [] as Set
def goal = "package"

def run(String cmd) {
    isUnix() ? sh(cmd) : bat(cmd)
}

def runStdout(String cmd) {
    // '@' stops bat from echoing the command into stdout
    isUnix() ? sh(script: cmd, returnStdout: true) : bat(script: "@${cmd}", returnStdout: true)
}

pipeline {
    agent any

    options {
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 60, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '30'))
    }

    tools {
        maven 'MAVEN_3'
        jdk 'OPENJDK_11'
    }

    stages {
        stage("Analyze Changes") {
            steps {
                script {
                    List<String> changes = []

                    if (env.CHANGE_ID) {
                        echo "Pull Request Trigger"
                        goal = "compile"
                        run("git fetch --no-tags origin +refs/heads/${env.CHANGE_TARGET}:refs/remotes/origin/${env.CHANGE_TARGET}")
                        // three-dot diff: only changes introduced by the PR, not commits on the target branch
                        changes = runStdout("git --no-pager diff --name-only origin/${env.CHANGE_TARGET}...HEAD")
                            .readLines()*.trim().findAll()
                    } else if (currentBuild.getBuildCauses('hudson.model.Cause$UserIdCause')) {
                        echo "Manual Trigger"
                        buildAll = true
                    } else {
                        echo "Push Trigger"
                        currentBuild.changeSets.each { cs ->
                            cs.items.each { entry ->
                                entry.affectedFiles.each { file ->
                                    changes << file.path
                                }
                            }
                        }
                        if (!changes) {
                            echo "No changesets (likely first build), building everything"
                            buildAll = true
                        }
                    }

                    for (path in changes) {
                        def top = path.tokenize("/")[0]
                        if (path == "pom.xml" || path == "Jenkinsfile" || top == "common") {
                            buildAll = true
                            break
                        }
                        if (path.contains("/") && fileExists("${top}/pom.xml")) {
                            affectedModules << top
                        }
                    }

                    if (buildAll) {
                        affectedModules.clear()
                        echo "Building all modules"
                    } else if (affectedModules) {
                        echo "Building affected modules: ${affectedModules.join(', ')}"
                    } else {
                        echo "No buildable module changes, skipping build"
                    }
                }
            }
        }

        stage("Build") {
            when {
                expression { buildAll || affectedModules }
            }
            steps {
                script {
                    def moduleArgs = buildAll ? "" : "-pl ${affectedModules.join(',')} -am"
                    run("mvn clean ${goal} ${moduleArgs} -B -DskipTests -Pbuild -T 1C")
                }
            }
        }
    }
}
