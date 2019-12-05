# Introduction
Dynamic Application Security Testing will scan your deployed web application (live environment).

# Quick start
Here is minimal config to scan web application with ZAP and to get HTML report:
```yaml

config_version: 2

suites: # Test suites
  example:  # Example test suite name
    settings:  # Settings
      project_name: CARRIER-TEST  # Project name
      project_description: Carrier Test Application # Project description (or application name)
      environment_name: staging # Environment under testing (branch/module for SAST)
      testing_type: DAST # DAST or SAST
      scan_type: full # full, incremental or other scan description (e.g.: qualys, authorized, etc)
      build_id: '1' # Build number (or some other identifier)
      dast: # Settings common to all DAST scanners
        max_concurrent_scanners: 1  # Maximum number of concurrent DAST scanners
    scanners: # Scanners config
      dast:
        zap: # OWASP Zed Attack Proxy (ZAP)
          scan_types: all  # ZAP scan type, supported any combination of: 'all', 'xss', 'sqli'
          target: https://my.app.com:8080/ # scan target
    processing: # Processing config
      min_severity_filter: # Filters findings below minimal severity level
        severity: High  # Minimal severity level to report, one of: Critical, High, Medium, Low, Info
    reporters: # Reporters config
      html: # HTML reporter
        file: /tmp/reports/report.html  # HTML report path
```

Example docker invocation:
```bash
docker run -v "/your_local_path_to_config:/mount/path" \
           -v "/your_local_path_to_reports:/tmp/reports/" \
           getcarrier/dast:2.0 \
           run -c /mount/path/config_file_name.yaml \
           -s example \
           -d
```

**parameter "-s"** - specifies suite name from configuration file.
**parameter "-d"** - specifies debug logging level.
**parameter "-c"** - specifies path to the configuration file (config.yaml).

Please visit our [Cheat-Sheet](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-Cheat-Sheet) to get more information about commands available.

### Quick and easy scan
DAST image contains sample configuration file that can be used to run blind DAST scan against your application and generate html and xml report with some low hanging fruits.

To run it: start docker container and pass 4 config options and mount reports folder:

`your_local_path_to_config` - path on your local filesystem where configuration files located (for ex. config.yaml).

`your_local_path_to_reports` - path on your local filesystem where you want to store reports from this execution.

`run -c /mount/path/config_file_name.yaml` - mounted path inside container where configuration file is stored. 

`-s example` - name of suite in the configuration file.


Report is located in your `your_local_path_to_reports` folder

# Supported scanners
Carrier supports different scanners - internal (built-in) and external (third-party).

Built-in scanners:
* OWASP ZAP
* Nikto
* W3af
* AEM Hacker
* SSLyze
* Nmap
* Masscan

Third-party scanners:
* Qualys WAS

# Configuration
DAST is configured using YAML configuration that can be provided by `generate-config` command output.

For example:

```bash
docker run getcarrier/dast:2.0 generate-config > sample_config.yaml
```

`generate-config` - generates full configuration file.

Configuration file contains so-called "suites". Each suite describes separate scan: only one suite is used during scanning, multiple suites can be used to specify different scan types (e.g. scan different environment or scan with different scanner selection).

Suite consists of three major sections:
1. General suite configuration
2. Scanners configuration
3. Reporting configuration

### Available scanners configuration

#### Aem-Hacker
```yaml
aemhacker:  # AEM Hacker scanner
  target: http://app:4502  # scan target
  scanner_host: 127.0.0.1 # (optional) IP of scanner instance (for SSRF detection)
  scanner_port: '4444' # (optional) published scanner port to use during SSRF detection
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Masscan
```yaml
masscan: # masscan TCP port scanner
  target: http://app:4502  # scan target
  include_ports: 0-65535 # (optional) Ports to scan
  exclude_ports: 1,4-40,4444 # (optional) Ports to exclude
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Nikto
```yaml
nikto: # Nikto web server scanner
  target: http://app:4502  # scan target
  nikto_parameters: '' # (optional) Additional scanner parameters
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### nmap
```yaml
nmap: # Nmap Security Scanner
  target: http://app:4502  # scan target
  include_ports: 0-65535 # (optional) Ports to scan
  exclude_ports: 1,4-40,4444 # (optional) Ports to exclude
  nmap_parameters: -v -sVA # (optional) Additional scanner parameters
  nse_scripts: ssl-date,http-mobileversion-checker # (optional) NSE scripts to use
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### Qualys
```yaml
qualys: # Qualys (R) Web Application Scanning
  qualys_api_server: https://qualysapi.qualys.eu  # Qualys API server URL
  qualys_login: some-user # Qualys user login
  qualys_password: S0m3P@ssw0rd # Qualys user password
  qualys_option_profile_id: 12345 # Qualys option profile ID
  qualys_report_template_id: 12345 # Qualys report template ID
  qualys_scanner_type: EXTERNAL # Qualys scanner type: EXTERNAL or INTERNAL
  qualys_scanner_pool: # (INTERNAL only) Qualys scanner pool: list of scanner appliances to choose from
  - MY_SCANNER_Name1
  - MY_SCANNER_Name2
  - MY_OTHERSCANNER_Name
  random_name: false # Use random project name
  target: http://app:8080 # scan target
  exclude: # (optional) URLs regex to exclude from scan
  - http://app:8080/logout.*
  auth_login: user # (optional) User login for authenticated scan
  auth_password: P@ssw0rd # (optional) User password for authenticated scan
  auth_script: # (optional) Selenium-like script for authenticated scan
  - {command: open, target: '%Target%/login', value: ''}
  - {command: waitForElementPresent, target: id=login_login, value: ''}
  - {command: waitForElementPresent, target: id=login_password, value: ''}
  - {command: waitForElementPresent, target: id=login_0, value: ''}
  - {command: type, target: id=login_login, value: '%Username%'}
  - {command: type, target: id=login_password, value: '%Password%'}
  - {command: clickAndWait, target: id=login_0, value: ''}
  logged_in_indicator: Logout # (optional) Response regex that is always present for authenticated user
  sleep_interval: 10 # (optional) Seconds to sleep after creating new resource
  status_check_interval: 60 # (optional) Seconds to wait between scan/report status checks
  retries: 10 # (optional) API request retry count
  retry_delay: 30 # (optional) API request retry delay
  timeout: 120 # (optional) API request timeout
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### SSLyze
```yaml
sslyze: # SSLyze SSL/TLS server scanner
  target: http://app:4502  # scan target
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### w3af
```yaml
w3af: # w3af Web Application Security Scanner
  target: http://app:4502  # scan target
  config_file: /path/to/custom.w3af # (optional) Path to custom w3af config file
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```

#### OWASP Zap
```yaml
zap: # OWASP Zed Attack Proxy (ZAP)
  scan_types: all  # ZAP scan type, supported any combination of: 'all', 'xss', 'sqli'
  target: http://app:8080 # scan target
  context_file: /path/to/zap_context # (optional) Path to ZAP context file
  include: # (optional) URLs regex to additionally include in scan
  - http://app:8080/path.*
  exclude: # (optional) URLs regex to exclude from scan
  - http://app:8080/logout.*
  exclude_from_context: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from context
  exclude_from_spider: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from spider
  exclude_from_ascan: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from active scan
  exclude_from_proxy: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from proxy
  logged_in_indicator: Logout # (optional) Response regex that is always present for authenticated user
  logged_out_indicator: Register a new account # (optional) Response regex that is present for unauthenticated user
  auth_login: user # (optional) User login for authenticated scan
  auth_password: P@ssw0rd # (optional) User password for authenticated scan
  auth_script: # (optional) Selenium-like script for authenticated scan
  - {command: open, target: '%Target%/login', value: ''}
  - {command: waitForElementPresent, target: id=login_login, value: ''}
  - {command: waitForElementPresent, target: id=login_password, value: ''}
  - {command: waitForElementPresent, target: id=login_0, value: ''}
  - {command: type, target: id=login_login, value: '%Username%'}
  - {command: type, target: id=login_password, value: '%Password%'}
  - {command: clickAndWait, target: id=login_0, value: ''}
  bind_all_interfaces: true # (optional) Bind ZAP to all interfaces or only to localhost
  daemon_debug: false # (optional) Send ZAP daemon output to stdout
  java_options: -Xmx499m # (optional) Java options for ZAP daemon
  split_by_endpoint: false # (optional) Create separate findings for every endpoint
  save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)
```


Configuration sections for different modules (scanners, reporting) can be included only when needed.

Configuration file can include data from environmental variables. Example: $MY_VAR will include text from "MY_VAR" variable.

### Example

Here is an example full config:
```yaml
config_version: 2

# Suite configuration:
suites: # Test suites
  example:  # Example test suite name
    settings:  # Settings
      project_name: CARRIER-TEST  # Project name
      project_description: Carrier Test Application # Project description (or application name)
      environment_name: staging # Environment under testing (branch/module for SAST)
      testing_type: DAST # DAST or SAST
      scan_type: full # full, incremental or other scan description (e.g.: qualys, authorized, etc)
      build_id: '1' # Build number (or some other identifier)
      dast: # Settings common to all DAST scanners
        max_concurrent_scanners: 1  # Maximum number of concurrent DAST scanners
      processing: {} # Settings common to all processors
      reporters: {} # Settings common to all reporters

    # Scanners:
    scanners: # Scanners config
      dast:

        aemhacker:  # AEM Hacker scanner
          target: http://app:4502  # scan target
          scanner_host: 127.0.0.1 # (optional) IP of scanner instance (for SSRF detection)
          scanner_port: '4444' # (optional) published scanner port to use during SSRF detection
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        masscan: # masscan TCP port scanner
          target: http://app:4502  # scan target
          include_ports: 0-65535 # (optional) Ports to scan
          exclude_ports: 1,4-40,4444 # (optional) Ports to exclude
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        nikto: # Nikto web server scanner
          target: http://app:4502  # scan target
          nikto_parameters: '' # (optional) Additional scanner parameters
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        nmap: # Nmap Security Scanner
          target: http://app:4502  # scan target
          include_ports: 0-65535 # (optional) Ports to scan
          exclude_ports: 1,4-40,4444 # (optional) Ports to exclude
          nmap_parameters: -v -sVA # (optional) Additional scanner parameters
          nse_scripts: ssl-date,http-mobileversion-checker # (optional) NSE scripts to use
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        qualys: # Qualys (R) Web Application Scanning
          qualys_api_server: https://qualysapi.qualys.eu  # Qualys API server URL
          qualys_login: some-user # Qualys user login
          qualys_password: S0m3P@ssw0rd # Qualys user password
          qualys_option_profile_id: 12345 # Qualys option profile ID
          qualys_report_template_id: 12345 # Qualys report template ID
          qualys_scanner_type: EXTERNAL # Qualys scanner type: EXTERNAL or INTERNAL
          qualys_scanner_pool: # (INTERNAL only) Qualys scanner pool: list of scanner appliances to choose from
          - MY_SCANNER_Name1
          - MY_SCANNER_Name2
          - MY_OTHERSCANNER_Name
          random_name: false # Use random project name
          target: http://app:8080 # scan target
          exclude: # (optional) URLs regex to exclude from scan
          - http://app:8080/logout.*
          auth_login: user # (optional) User login for authenticated scan
          auth_password: P@ssw0rd # (optional) User password for authenticated scan
          auth_script: # (optional) Selenium-like script for authenticated scan
          - {command: open, target: '%Target%/login', value: ''}
          - {command: waitForElementPresent, target: id=login_login, value: ''}
          - {command: waitForElementPresent, target: id=login_password, value: ''}
          - {command: waitForElementPresent, target: id=login_0, value: ''}
          - {command: type, target: id=login_login, value: '%Username%'}
          - {command: type, target: id=login_password, value: '%Password%'}
          - {command: clickAndWait, target: id=login_0, value: ''}
          logged_in_indicator: Logout # (optional) Response regex that is always present for authenticated user
          sleep_interval: 10 # (optional) Seconds to sleep after creating new resource
          status_check_interval: 60 # (optional) Seconds to wait between scan/report status checks
          retries: 10 # (optional) API request retry count
          retry_delay: 30 # (optional) API request retry delay
          timeout: 120 # (optional) API request timeout
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        sslyze: # SSLyze SSL/TLS server scanner
          target: http://app:4502  # scan target
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        w3af: # w3af Web Application Security Scanner
          target: http://app:4502  # scan target
          config_file: /path/to/custom.w3af # (optional) Path to custom w3af config file
          save_intermediates_to: /data/intermediates/dast # (optional) Save scan intermediates (raw results, logs, ...)

        zap: # OWASP Zed Attack Proxy (ZAP)
          scan_types: all  # ZAP scan type, supported any combination of: 'all', 'xss', 'sqli'
          target: http://app:8080 # scan target
          context_file: /path/to/zap_context # (optional) Path to ZAP context file
          include: # (optional) URLs regex to additionally include in scan
          - http://app:8080/path.*
          exclude: # (optional) URLs regex to exclude from scan
          - http://app:8080/logout.*
          exclude_from_context: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from context
          exclude_from_spider: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from spider
          exclude_from_ascan: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from active scan
          exclude_from_proxy: true # (optional) True/False to add data from exclude option.Or URLs regex list to exclude from proxy
          logged_in_indicator: Logout # (optional) Response regex that is always present for authenticated user
          logged_out_indicator: Register a new account # (optional) Response regex that is present for unauthenticated user
          auth_login: user # (optional) User login for authenticated scan
          auth_password: P@ssw0rd # (optional) User password for authenticated scan
          auth_script: # (optional) Selenium-like script for authenticated scan
          - {command: open, target: '%Target%/login', value: ''}
          - {command: waitForElementPresent, target: id=login_login, value: ''}
          - {command: waitForElementPresent, target: id=login_password, value: ''}
          - {command: waitForElementPresent, target: id=login_0, value: ''}
          - {command: type, target: id=login_login, value: '%Username%'}
          - {command: type, target: id=login_password, value: '%Password%'}
          - {command: clickAndWait, target: id=login_0, value: ''}
          bind_all_interfaces: true # (optional) Bind ZAP to all interfaces or only to localhost
          daemon_debug: false # (optional) Send ZAP daemon output to stdout
          java_options: -Xmx499m # (optional) Java options for ZAP daemon
          split_by_endpoint: false # (optional) Create separate findings for every endpoint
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

To run Carrier DAST you need to start docker container.

Carrier DAST docker image: **[getcarrier/dast](https://hub.docker.com/r/getcarrier/dast)**

### Docker tags and versioning
* getcarrier/dast:**1.0** - Carrier DAST release version 1.0
* getcarrier/dast:**2.0** - Carrier DAST release version 2.0
* getcarrier/dast:**stable** - latest released version
* getcarrier/dast:**latest** - bleeding edge, not recommended for production

### Running docker container manually

Example docker invocation:
```bash
docker run -v "/your_local_path_to_config:/mount/path" \
           -v "/your_local_path_to_reports:/tmp/reports/
           getcarrier/dast:2.0 \
           run -c /mount/path/config_file_name.yaml -d -s example
```

You can pass any environment varibles into container by `-e` argument.

For example:
```console
$ docker run -e SOME_ENV_VAR="%SOME_ENV_VAR%" getcarrier/dast:2.0 \
             -c config.yaml \
             -s example
```

### Authenticated scanning
ZAP and Qualys WAS support authenticated scanning.

To run authenticated DAST scan you need to provide selenium-like auth script with steps required to perform successful login into your application.

```YAML
  zap:                # Auth script and options are added after
    scan_types: all   # generic scanner configuration (zap or qualys)
    auth_login: 'jim@metacorp.com'  # Login
    auth_password: 'alohaowasp'     # Password
    auth_script:  # Selenium-like script. Commands supported: open, waitForElementPresent, type, click, clickAndWait
    - {command: open, target: 'https://target.example.com:443/', value: ''}
    - {command: waitForElementPresent, target: id=email, value: ''}
    - {command: waitForElementPresent, target: id=password, value: ''}
    - {command: waitForElementPresent, target: name=commit, value: ''}
    - {command: type, target: id=email, value: '%Username%'}
    - {command: type, target: id=password, value: '%Password%'}
    - {command: clickAndWait, target: 'name=commit', value: ''}
    logged_in_indicator: 'Hello, user'  # Indicates that session valid.
                                        # NOTE: not supported in Qualys WAS
    logged_out_indicator: 'Fill out the form below to login'  # Indicates that session is no longer valid.
                                                              # NOTE: not supported in Qualys WAS
    include:  # URLs to include in addition to target_host. NOTE: not supported in Qualys WAS
    - 'some_additional_url'
    exclude:  # URLs to exclude from scanning (example: logout link, password change form)
    - '.*logout'
    - '.*users.*account_settings'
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

### Jenkins pipeline

Carrier DAST can be started inside Jenkins CI/CD pipeline.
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
    Pipeline triggers.
  */
  triggers {
    // For single suite
    cron("@weekly")
    // For multiple suites
    // parameterizedCron("""
    //   01 H * * H % SUITE=zap
    //   02 H * * H % SUITE=zap_authorized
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

    stage("Run Carrier container") {
      steps {
        withCredentials(bindings: CREDENTIALS_BINDINGS) {
          script {
            carrier.inside("--entrypoint=") {
              sh "dusty git-clone -r '${env.GIT_CONFIG_URL}' -b '${env.GIT_CONFIG_BRANCH}' -l 1 -t . ${env.DEBUG_ENABLE}"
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
