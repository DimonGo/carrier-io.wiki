# Introduction
Static Application Security Testing will scan your application code.

# Quick start
Here is minimal config to scan python application and to get HTML report:
```yaml
config_version: 2

suites: # Test suites
  example:  # Example test suite
    settings:  # Settings
      project_name: CARRIER-TEST  # Project name
      project_description: Carrier Test Application # Project description (or application name)
      environment_name: staging # Environment under testing (branch/module for SAST)
      testing_type: SAST # DAST or SAST
      scan_type: full # full, incremental or other scan description (e.g.: qualys, authorized, etc)
      build_id: '1' # Build number (or some other identifier)
      sast: # Settings common to all SAST scanners
        max_concurrent_scanners: 4  # Maximum number of concurrent SAST scanners
    scanners: # Scanners config
      sast:
        bandit:  # Python SAST scanner
          code: /apps/python  # scan target
    processing: # Processing config
      min_severity_filter: # Filters findings below minimal severity level
        severity: High  # Minimal severity level to report, one of: Critical, High, Medium, Low, Info
    reporters: # Reporters config
      html: # HTML reporter
        file: /tmp/reports/report.html  # HTML report path
```

Example docker invocation:
```bash
docker run -v "/your_local_path_to_config:/config" \
           -v "/your_local_path_to_reports:/tmp/reports/" \
           -v "/your_local_path_to_code:/my_app" \
           getcarrier/sast:2.0 \
           run -c /config/config.yaml \
           -s example \
           -d
```

**parameter "-s"** - specifies suite name from configuration file. <br>
**parameter "-d"** - specifies debug logging level. <br>
**parameter "-c"** -  specifies path to the configuration file (config.yaml). <br>

Please visit our [Cheat-Sheet](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-Cheat-Sheet) to get more information about commands available.

### Quick and easy scan
To run it: start docker container and pass 4 config options and mount reports folder:

`your_local_path_to_config` - path on your local filesystem where configuration files located (for ex. config.yaml).

`your_local_path_to_reports` - path on your local filesystem where you want to store reports from this execution.

`your_local_path_to_code` - path on your local filesystem where is appication source code is located.

`run -c config/config_file_name.yaml` - mounted path inside container where configuration file is stored. 

`-s example` - name of suite in the configuration file.

Report is located in your `your_local_path_to_reports` folder

# Supported languages and scanners
Carrier supports different code scanners - internal (built-in) and external (third-party).

Built-in languages (scanners):
* python - bandit, safety
* ruby - brakeman
* java - spotbugs, dependency_check
* nodejs - nodejsscan, npm audit, retirejs
* golang - gosec

Third-party scanners:
* Positive Technologies Application Inspector - Carrier SAST can parse PT AI report to create Jira tickets

# Configuration
Configuration file contains so-called "suites". Each suite describes separate scan: only one suite is used during scanning, multiple suites can be used to specify different scan types (e.g. scan different code path or scan with different scanner selection).

Suite consists of three major sections:
1. General configuration
2. Scanners configuration
3. Reporting configuration


Configuration sections for different modules (scanners, reporting) can be included only when needed.

Configuration file can include data from environmental variables. Example: $MY_VAR will include text from "MY_VAR" variable.

In most cases scanner for code is selected automatically. Code language must be provided in ```language``` option.

**Note**: `code_path` is path to code **inside** container.

### Available scanners configuration

#### Python language scanners
```yaml
bandit:  # Python SAST scanner
  code: /path/to/code  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```
```yaml
python: # SAST scanner
  code: /path/to/code  # scan target
  composition_analysis: false # enable composition analysis
  requirements: requirements.txt # (composition analysis) path to requirements.txt (string or list of strings)
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```
```yaml
safety: # Python dependency analyzer
  requirements: requirements.txt  # path to requirements.txt (string or list of strings)
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Java language scanners
```yaml
java: # SAST scanner
  code: /path/to/code  # scan target
  composition_analysis: false # enable composition analysis
  scan_path: /path/to/code # (composition analysis) (optional) path to code for analysis
  scan_opts: '' # (composition analysis) (optional) additional options
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```
```yaml
spotbugs: # SpotBugs Java static analysis
  code: /path/to/code  # scan target
  scan_opts: '' # (optional) additional spotbugs options
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Go language scanners
```yaml
golang: # SAST scanner
  code: /path/to/code  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

```yaml
gosec: # Golang Security Checker
  code: /path/to/code  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### JavaScript language scanners
```yaml
nodejs: # SAST scanner
  code: /path/to/code  # scan target
  composition_analysis: false # enable composition analysis
  devdep: false # (composition analysis) (optional) add dependencies from devDependencies
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

```yaml
npm: # npm audit
  code: /path/to/code  # scan target
  add_devdep: false # (optional) add dependencies from devDependencies
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

```yaml
retirejs: # JavaScript libraries scanner
  code: /path/to/code  # scan target
  add_devdep: false # (optional) add dependencies from devDependencies
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Ruby language scanners
```yaml
ruby: # SAST scanner
  code: /path/to/code  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

```yaml
brakeman: # Ruby on Rails static analysis security vulnerability scanner
  code: /path/to/code  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Other scanners
```yaml
gitleaks: # gitleaks scanning
  code: /path/to/code  # scan target
  squash_commits: false # (optional) Make one commit with current code only
  show_offender_line: true # (optional) Show lines with findings
  commit_line_limit: 15 # (optional) Limit number of commit lines in one finding. Default: 15
  redact_offenders: false # (optional) Hide secrets in lines with findings
  hide_commit_author: false # (optional) Hide information about commits and authors
  use_custom_rules: false # (optional) Use custom detection rules
  custom_rules_path: /path/to/rules # (optional) Path to custom rules
  additional_text: '' # (optional) Additional text to add to description
  save_intermediates_to: /data/intermediates/sast # (optional) Save scan intermediates (raw results, logs, ...)
```

```yaml
ptai: # PT AI scanner report parser
  code: /path/to/code  # PT AI report HTML file or folder with PT AI HTML reports
  filtered_statuses: discarded, suspected # (optional) finding statuses to filter-out
  mail_report: true # (optional) attach report to email (if email reporter is enabled)
  rename_mail_attachment: true # (optional) rename email attachment
  rename_pattern: '{project_name}_{testing_type}_{scan_type}_{build_id}.html' # (optional) pattern to rename email attachment to
```

### Example

Here is an example full config:
```yaml
config_version: 2

suites: # Test suites
  example:  # Example test suite
    settings:  # Settings
      project_name: CARRIER-TEST  # Project name
      project_description: Carrier Test Application # Project description (or application name)
      environment_name: staging # Environment under testing (branch/module for SAST)
      testing_type: SAST # DAST or SAST
      scan_type: full # full, incremental or other scan description (e.g.: qualys, authorized, etc)
      build_id: '1' # Build number (or some other identifier)
      sast: # Settings common to all SAST scanners
        max_concurrent_scanners: 4  # Maximum number of concurrent SAST scanners
      processing: {} # Settings common to all processors
      reporters: {} # Settings common to all reporters

    # Avaliable scanners:
    scanners: # Scanners config
      sast:

        bandit:  # Python SAST scanner
          code: /path/to/code  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        brakeman: # Ruby on Rails static analysis security vulnerability scanner
          code: /path/to/code  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        dependencycheck: # Dependency-Check software composition analysis
          comp_path: /path/to/code  # scan target
          comp_opts: '' # (optional) additional options
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        gitleaks: # gitleaks scanning
          code: /path/to/code  # scan target
          squash_commits: false # (optional) Make one commit with current code only
          show_offender_line: true # (optional) Show lines with findings
          commit_line_limit: 15 # (optional) Limit number of commit lines in one finding. Default: 15
          redact_offenders: false # (optional) Hide secrets in lines with findings
          hide_commit_author: false # (optional) Hide information about commits and authors
          use_custom_rules: false # (optional) Use custom detection rules
          custom_rules_path: /path/to/rules # (optional) Path to custom rules
          additional_text: '' # (optional) Additional text to add to description
          save_intermediates_to: /data/intermediates/sast # (optional) Save scan intermediates (raw results, logs, ...)

        golang: # SAST scanner
          code: /path/to/code  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        gosec: # Golang Security Checker
          code: /path/to/code  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        java: # SAST scanner
          code: /path/to/code  # scan target
          composition_analysis: false # enable composition analysis
          scan_path: /path/to/code # (composition analysis) (optional) path to code for analysis
          scan_opts: '' # (composition analysis) (optional) additional options
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        nodejs: # SAST scanner
          code: /path/to/code  # scan target
          composition_analysis: false # enable composition analysis
          devdep: false # (composition analysis) (optional) add dependencies from devDependencies
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        npm: # npm audit
          code: /path/to/code  # scan target
          add_devdep: false # (optional) add dependencies from devDependencies
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        ptai: # PT AI scanner report parser
          code: /path/to/code  # PT AI report HTML file or folder with PT AI HTML reports
          filtered_statuses: discarded, suspected # (optional) finding statuses to filter-out
          mail_report: true # (optional) attach report to email (if email reporter is enabled)
          rename_mail_attachment: true # (optional) rename email attachment
          rename_pattern: '{project_name}_{testing_type}_{scan_type}_{build_id}.html' # (optional) pattern to rename email attachment to

        python: # SAST scanner
          code: /path/to/code  # scan target
          composition_analysis: false # enable composition analysis
          requirements: requirements.txt # (composition analysis) path to requirements.txt (string or list of strings)
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        retirejs: # JavaScript libraries scanner
          code: /path/to/code  # scan target
          add_devdep: false # (optional) add dependencies from devDependencies
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        ruby: # SAST scanner
          code: /path/to/code  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        safety: # Python dependency analyzer
          requirements: requirements.txt  # path to requirements.txt (string or list of strings)
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        spotbugs: # SpotBugs Java static analysis
          code: /path/to/code  # scan target
          scan_opts: '' # (optional) additional spotbugs options
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
  
    processing: # Processing config
      false_positive:  # False-positive processor
        file: /path/to/false_positive.config  # File with issue hashes
      issue_hash: {} # Injects issue hashes into findings
      min_severity_filter: # Filters findings below minimal severity level
        severity: High  # Minimal severity level to report, one of: Critical, High, Medium, Low, Info
      title_rewriter: {} # Rewrites finding titles (if marked by other modules)

    reporters: # Reporters config

      email:  # EMail reporter
        server: smtp.office365.com  # SMTP server host
        port: '587' # (optional) SMTP server port
        login: some_username@example.com # SMTP server login
        password: SomeSecurePassword # SMTP server password
        mail_to: me@example.com, not_me@example.com # List of email addresses
        subject: 'My awesome project staging DAST zap scanning #1 results' # (optional) Custom email subject
        body: 'The following application was scanned: My awesome project (staging)' # (optional) Custom email body first line
        additional_text: '' # (optional) Custom email body additional text
        attachments: /path/to/file.1, /path/to/file.2 # (optional) Additional custom attachments. Also supports YAML list syntax
        text_only: false # (optional) Text-only emai (do not include information about results/errors)

      html: # HTML reporter
        file: /path/to/report.html  # HTML report path
        format_file_name: true # (optional) Allow to use {variables} inside file path
        group_by_endpoint: false # (optional) Create finding groups for every endpoint

      influx: # Influx reporter
        host: influx.example.com  # Influx server host
        port: '8086' # (optional) Influx server port
        path: influxdb # (optional) Path to Influx (if InfluxDB is behind Traefik)
        db: prodsec # (optional) Database name
        login: some_username # (optional) Influx server login
        password: SomeSecurePassword # (optional) Influx server password
        ssl: false # (optional) Use SSL connection
        verify_ssl: false # (optional) Verify SSL certificate

      jira: # Jira reporter
        url: https://jira.example.com  # Jira URL
        username: some_username # Jira login
        password: SomeSecurePassword # Jira password
        project: SOME-PROJECT # Jira project
        fields: # Fields for created tickets
          Issue Type: Bug  # (field) Ticket type
          Assignee: Ticket_Assignee # (field) Assignee
          Epic Link: SOMEPROJECT-1234 # (field) Epic
          Security Level: SOME_LEVEL # (field) Security level
          Components/s: # (field) Component/s
          - name: Component Name
        custom_mapping: # Custom priority mapping
          Critical: Very High
          Major: High
          Medium: Medium
          Minor: Low
          Trivial: Low

      junit: # JUnit XML reporter
        file: /path/to/report.xml  # XML report path
        format_file_name: true # (optional) Allow to use {variables} inside file path

      loki: # Grafana Loki reporter
        url: http://loki.example.com:3100/api/prom/push  # Loki instance URL
        username: some_user # (optional) Loki username
        password: some_password # (optional) Loki password
        async: true # (optional) Use async logging

      redis: # Redis reporter
        connection_string: redis://redis.example.com:6379/0  # Redis connection string

      reportportal: # ReportPortal reporter
        rp_host: https://rp.com  # url to ReportPortal.io deployment
        rp_token: XXXXXXXXXXXXX # ReportPortal authentication token
        rp_project_name: XXXXXX # Name of a Project in ReportPortal to send results to
        rp_launch_name: XXXXXXX # Name of a Launch in ReportPortal to send results to

      time_meta: {} # Time metadata reporter
```

# Running

To run Carrier SAST you need to start docker container.

Carrier SAST docker image: **[getcarrier/sast](https://hub.docker.com/r/getcarrier/sast)**

### Docker tags and versioning
* getcarrier/sast:**1.0** - Carrier SAST release version 1.0
* getcarrier/sast:**2.0** - Carrier SAST release version 2.0
* getcarrier/sast:**stable** - latest released version
* getcarrier/sast:**latest** - bleeding edge, not recommended for production

### Running docker container manually

Example docker invocation:
```bash
docker run -v "/your_local_path_to_config:/config" \
           -v "/your_local_path_to_reports:/tmp/reports/" \
           -v "/your_local_path_to_code:/my_app" \
           getcarrier/sast:2.0 \
           run -c /config/config.yaml \
           -s example \
           -d
```

### Jira configuration
There are some fields in a ticket that has default value:
- issuetype: Bug
- summary: `!default_summary`
- description: `!default_description`
- priority: `!default_priority`

Default values are taken from scanner report/output.

It is possible to remove default field from ticket by using `!remove` option:
```  
jira:
  description: !remove
```
It is possible to use default values to fill other ticket fields:
```  
jira:
  labels: !default_priority
  description: Some aditional text. !default_description. !default_summary
```
Also custom fields can be added to a ticket:
```  
jira:
  Story Points: some value
```
Custom field `name` can be used as well as field `id`.

#### Jira test
Use next command to create test ticket.
```
jira_check -s {test_name}
```
One test jira ticker will be created using config settings.
To delete test ticket use (use user and password to provide account that can delete tickets):
```
jira_check -s {test_name} -d TICKET_KEY -u user -p password
```

### Creating jira tickets from PT AI html report

Please mount folder, that contains PT AI html report, to /tmp/reports docker volume.

#### scan-config.yaml example
```yaml
ptai: # Name of the scan
  jira:
    url: https://jira.com     # Url to Jira
    username: some.dude       # User to create tickets
    password: password        # password to user in Jira
    project: XYZC             # Jira project ID
    fields:
      assignee: some.dude     # Jira id of default assignee
      issue_type: Bug         # Jira issue type (Default: Bug)
      epic_link: XYZC-123     # Jira epic key (or id) 
  ptai:
    # name of html report that to create jira tickets from
    report_name: NAME_OF_REPORT
```

### Jenkins pipeline

Carrier SAST can be started inside Jenkins CI/CD pipeline.
Here is an example pipeline that will get configuration from GIT repository, scan the application and achive report.

It is assumed that:
* GIT repository contains config.yaml (as well as Jenkinsfile)
* Jenkins credentials contain entries for GIT.

```groovy
pipeline {
  /*
    Pipeline parameters
  */
  parameters {
    string(name: "CONFIG", defaultValue: "config.yaml", description: "Path to scan configuration file")
    string(name: "SUITE", defaultValue: "example", description: "Name of test suite in config")
    booleanParam(name: "DEBUG", defaultValue: false, description: "Enable debug output")
  }

  /*
    Pipeline triggers. Please run at least weekly
  */
  triggers {
    // For single suite
    cron("@weekly")
    // For multiple suites
    // parameterizedCron("""
    //  01 H * * H % SUITE=example
    //  02 H * * H % SUITE=another_example
    // """)
  }

  /*
    Agent to run pipeline on
  */
  agent {
    label "docker-node"
  }

  /*
    Pipeline options
  */
  options {
    buildDiscarder(logRotator(numToKeepStr: "20")) // Keep only latest builds to save disk space
    skipDefaultCheckout(true) // We checkout configuration manually to ensure consistency
    disableConcurrentBuilds() // We do not need to run testing concurrently
    disableResume() // We do not need resume
  }

  /*
    Pipeline stages
  */
  stages {
    stage("Init") {
      steps {
        cleanWs() // Cleanup workspace
        // Settings
        script {
          // Credentials
          env.GIT_USER_ID = "your_git_user_id" // Jenkins credential ID for user with git repository access

          env.GIT_CONFIG_URL = "https://github.com/user/carrier/configuration.git" // GIT repository with configuration
          env.GIT_CONFIG_BRANCH = "master" // Branch in repository

            // Code location
          env.GIT_CODE_URL = "https://github.com/user/carrier/app-source-code.git"
          env.GIT_CODE_BRANCH = "master"
          // Carrier settings
          env.CARRIER_DOCKER_IMAGE = "getcarrier/dast:2.0" // Carrier docker image
        }
        // Collect credentials
        script {
          CREDENTIALS_BINDINGS = [
            usernamePassword(credentialsId: env.GIT_USER_ID, usernameVariable: "GIT_LOGIN", passwordVariable: "GIT_PASSWORD"),
          ]
        }
        // Set build description
        script {
          currentBuild.description = "Suite: ${params.SUITE}"
        }
        // Enable debug if needed
        script {
          env.DEBUG_ENABLE = ""
          if (params.DEBUG) {
            env.DEBUG_ENABLE = "-d"
          }
        }
        // Pull latest carrier image
        script {
          carrier = docker.image(env.CARRIER_DOCKER_IMAGE)
          carrier.pull()
        }
      }
    }

    stage("Get configuration and code or artifacts") {
      steps {
        // Get configuration
        dir("config") {
          withCredentials(bindings: CREDENTIALS_BINDINGS) {
            script {
              carrier.inside("--entrypoint=") {
                sh "dusty git-clone -r '${env.GIT_CONFIG_URL}' -b '${env.GIT_CONFIG_BRANCH}' -l 1 -t . ${env.DEBUG_ENABLE}"
              }
              // Clone the repository
              dir("code") {
                carrier.inside("--entrypoint=") {
                  sh "dusty git-clone -r '${env.GIT_CONFIG_URL}' -b '${env.GIT_CONFIG_BRANCH}' -l 1 -t . ${env.DEBUG_ENABLE}"
                }
              }
            }
          }
        }
      }
    }

    stage("Run SAST and Carrier") {
      steps {
        withCredentials(bindings: CREDENTIALS_BINDINGS) {
          script {
            code.runActions()
            carrier.inside("--entrypoint=") {
              sh "dusty run -c '${params.CONFIG}' -s '${params.SUITE}' ${env.DEBUG_ENABLE}"
            }
          }
        }
      }
    }

    stage("Save results") {
      steps {
        archiveArtifacts artifacts: "*_report.*"
        junit "*_report.xml"
      }
    }
  } // stages

  post {
    // Cleanup workspace if build is not failed
    success {
      cleanWs()
    }
    unstable {
      cleanWs()
    }
    always {
      // Prune unused docker images to save disk space
      script {
        if (isUnix()) {
          sh "docker image prune -f"
        } else {
          bat "docker image prune -f"
        }
      }
    }
  } // post
} // pipeline
```
