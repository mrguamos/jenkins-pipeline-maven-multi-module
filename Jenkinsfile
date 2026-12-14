def buildAll = false
def pullRequest = false
def affectedModules = [] as Set

def run(String cmd) {
    isUnix() ? sh(cmd) : bat(cmd)
}

def runStdout(String cmd) {
    // '@' stops bat from echoing the command into stdout
    isUnix() ? sh(script: cmd, returnStdout: true) : bat(script: "@${cmd}", returnStdout: true)
}

def runStatus(String cmd) {
    isUnix() ? sh(script: cmd, returnStatus: true) : bat(script: cmd, returnStatus: true)
}

def changedFiles(String range) {
    // --no-renames lists a moved file under both its old and its new path
    runStdout("git --no-pager diff --name-only --no-renames ${range}").readLines()*.trim().findAll()
}

def moduleOf(String path) {
    def parts = path.tokenize("/")
    for (int i = parts.size() - 1; i > 0; i--) {
        def dir = parts[0..<i].join("/")
        if (fileExists("${dir}/pom.xml")) {
            return dir
        }
    }
    return null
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
                        pullRequest = true
                        run("git fetch --no-tags origin +refs/heads/${env.CHANGE_TARGET}:refs/remotes/origin/${env.CHANGE_TARGET}")
                        // three-dot diff: only changes introduced by the PR, not commits on the target branch
                        changes = changedFiles("origin/${env.CHANGE_TARGET}...HEAD")
                    } else if (currentBuild.getBuildCauses('hudson.model.Cause$UserIdCause')) {
                        echo "Manual Trigger"
                        buildAll = true
                    } else {
                        echo "Push Trigger"
                        def lastGood = env.GIT_PREVIOUS_SUCCESSFUL_COMMIT
                        if (lastGood && runStatus("git merge-base --is-ancestor ${lastGood} HEAD") == 0) {
                            // since the last green build, so a module broken by an earlier push is built again
                            changes = changedFiles("${lastGood} HEAD")
                        } else {
                            echo "No last successful commit in this history, building everything"
                            buildAll = true
                        }
                    }

                    for (path in changes) {
                        if (path == "pom.xml" || path == "Jenkinsfile") {
                            buildAll = true
                            break
                        }
                        def module = moduleOf(path)
                        if (module) {
                            affectedModules << module
                        }
                    }

                    if (buildAll) {
                        affectedModules.clear()
                        echo "Building all modules"
                    } else if (affectedModules) {
                        echo "Changed modules: ${affectedModules.join(', ')}"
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
                    def goal = pullRequest ? "test" : "package -DskipTests"
                    def moduleArgs = ""
                    if (!buildAll) {
                        // Maven 3 with -am and -amd together leaves out the other dependencies of the dependents,
                        // so list the dependents first, then build that list with -am
                        def listFile = "${pwd(tmp: true)}/dependents.txt"
                        run("mvn help:active-profiles -pl ${affectedModules.join(',')} -amd -B -q -Pbuild \"-Doutput=${listFile}\"")
                        def projects = readFile(listFile).readLines()
                            .findAll { it.startsWith("Active Profiles for Project '") }
                            .collect { it.split("'")[1].tokenize(":")[0..1].join(":") }
                        echo "Building with dependents: ${projects.join(', ')}"
                        moduleArgs = "-pl ${projects.join(',')} -am"
                    }
                    run("mvn clean ${goal} ${moduleArgs} -B -Pbuild -T 1C")
                }
            }
        }
    }
}
