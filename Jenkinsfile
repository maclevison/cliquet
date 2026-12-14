// Jenkinsfile genérico da fábrica (igual em todos os projetos).
// Os comandos vêm de .factory/checks.yaml no próprio repositório, protegido por CODEOWNERS.
// Corre só no agente isolado (label 'heavy'); sem credenciais: nenhum withCredentials é usado.
def cfg
def failed = []
def skipped = []

def publish(String name, String conclusion, String title, String summary, String text = '') {
  publishChecks name: name, title: title, summary: summary, text: text, conclusion: conclusion
}

pipeline {
  agent { label 'heavy' }
  options {
    timeout(time: 90, unit: 'MINUTES')
    timestamps()
    disableConcurrentBuilds(abortPrevious: true)
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }
  stages {
    stage('Carregar .factory/checks.yaml') {
      steps {
        script {
          if (!fileExists('.factory/checks.yaml')) { error('.factory/checks.yaml em falta: nenhum check declarado não equivale a sucesso') }
          cfg = readYaml(file: '.factory/checks.yaml')
          if (!(cfg?.checks instanceof List) || cfg.checks.isEmpty()) { error('checks.yaml sem checks') }
        }
      }
    }
    stage('Checks') {
      steps {
        script {
          def proj = env.JOB_NAME.tokenize('/')[0]
          def cache = "/srv/ci-agent/cache/${proj}"
          def envs = ["CI=true", "NPM_CONFIG_CACHE=${cache}/npm", "PLAYWRIGHT_BROWSERS_PATH=${cache}/ms-playwright",
                      "COREPACK_HOME=${cache}/corepack", "NPM_CONFIG_AUDIT=false", "NPM_CONFIG_FUND=false"]
          // checks.yaml opcional: `node: "22"` usa /opt/node-22 (instalado pela fábrica); `env:` só valores não secretos.
          if (cfg.node) { envs << "PATH+NODE=/opt/node-${cfg.node}/bin" }
          (cfg.env ?: [:]).each { k, v -> envs << "${k}=${v}" }
          withEnv(envs) {
            boolean stop = false
            for (c in cfg.checks) {
              def name = c.name as String
              def dir = (c.dir ?: '.') as String
              if (stop) { skipped << name; publish("check/${name}", 'SKIPPED', 'Não executado', "Ignorado: check anterior com `fail_fast` falhou."); continue }
              stage(name) {
                int rc
                timeout(time: (c.timeout ?: 1800) as int, unit: 'SECONDS') {
                  rc = sh(returnStatus: true, label: name, script: "set -eu\ncd '${dir}'\n${c.run}")
                }
                if (c.type == 'cliquet') {
                  def rel = c.output ?: 'cliquet.json'
                  def out = (dir == '.') ? rel : "${dir}/${rel}"
                  def summary = "Cliquet: ficheiro ${out} não produzido (rc=${rc})."
                  def text = ''
                  if (fileExists(out)) {
                    archiveArtifacts artifacts: out, allowEmptyArchive: false
                    def j = readJSON(file: out)
                    def rows = j.gates.collect { g -> "| ${g.name} | ${g.status} | ${(g.message ?: '').replace('|', '/')} |" }.join('\n')
                    summary = "Resultado **${j.result}** — passed ${j.summary.passed}, failed ${j.summary.failed}, skipped ${j.summary.skipped}, errored ${j.summary.errored}.\n\n" +
                              "Gates `skip` não foram verificados (ferramenta não configurada); os checks essenciais correm à parte.\n\n| gate | estado | mensagem |\n|---|---|---|\n${rows}"
                    def raw = groovy.json.JsonOutput.toJson(j)
                    text = "JSON para agentes (schema ${j.schema}):\n```json\n${raw.length() > 60000 ? raw.substring(0, 60000) : raw}\n```"
                  }
                  publish('cliquet', rc == 0 ? 'SUCCESS' : 'FAILURE', rc == 0 ? 'Cliquet sem regressões' : 'Cliquet detetou regressões', summary, text)
                } else {
                  publish("check/${name}", rc == 0 ? 'SUCCESS' : 'FAILURE', rc == 0 ? 'OK' : "Falhou (exit ${rc})", "`${c.run}` em `${dir}` → exit ${rc}")
                }
                if (rc != 0) {
                  failed << name
                  if (c.fail_fast) { stop = true }
                  unstable("check ${name} falhou (exit ${rc})")
                }
              }
            }
          }
        }
      }
    }
  }
  post {
    always {
      script {
        if (failed) { currentBuild.result = 'FAILURE'; echo "Checks falhados: ${failed}" }
        if (skipped) { echo "Checks não executados: ${skipped}" }
      }
      archiveArtifacts artifacts: '**/playwright-report/**,**/test-results/**', allowEmptyArchive: true
      cleanWs(deleteDirs: true, disableDeferredWipeout: true)
    }
  }
}
