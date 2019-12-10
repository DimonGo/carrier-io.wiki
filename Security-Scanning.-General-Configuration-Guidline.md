# Global security testing configuration

#### All similar settings can be defined once under the *global* dictionary.

In the example below we defined all similar settings applicable to suites under one *global*.
The *my_staging_web_app_masscan*, *my_staging_web_app_masscan_2*, *my_staging_web_app_port_4444* and *my_staging_web_app_port_8080* suites take the rest of the configuration (email, html-reports and scan ports) from *global*.

#### Example
```yaml
config_version: 2

global:  # Common settings for all suites

  settings:  # General config
    project_name: CARRIER-TEST  # Project name
    project_description: Carrier Test Application # Project description (or application name)
    environment_name: staging # Environment under testing (branch/module for SAST)
    testing_type: DAST # DAST or SAST
    dast: # Settings common to all DAST scanners
      max_concurrent_scanners: 1  # Maximum number of concurrent DAST scanners

    scanners: # Scanners config
      dast:
        # Same scan target declared once:
        aemhacker:  # AEM Hacker scanner
          target: http://staging-app.com  # scan target

        # Same port options declared once:
        masscan: # masscan TCP port scanner
          include_ports: 0-65535 # (optional) Ports to scan
          exclude_ports: 1,4-40,4444 # (optional) Ports to exclude

    # Report only high vulnerabilities from suites declared:
    processing: # Processing config
      min_severity_filter: # Filters findings below minimal severity level
        severity: High  # Minimal severity level to report, one of: Critical, High, Medium, Low, Info

    # Send emails to different addresses with the same email settings:
    # If not declared in suite - uses this settings as a default.
    reporters:
      email:  # EMail reporter
        server: smtp.office365.com  # SMTP server host
        port: '587' # (optional) SMTP server port
        login: some_username@example.com # SMTP server login
        password: SomeSecurePassword # SMTP server password
        subject: 'My awesome project staging DAST aemhacker scanning #1 results' # (optional) Custom email subject
        body: 'The following application was scanned: My awesome project (staging)' # (optional) Custom email body first line
        attachments:  /path/to/report.html, # (optional) Additional custom attachments. Also supports YAML list syntax
        mail_to: me@example.com # List of email addresses
      html: # HTML reporter
        file: /path/to/report.html  # HTML report path


suites: # Test suites

  my_staging_web_app_port_4444:  # Example test suite
    settings:  # Settings
      scanners: # Scanners config
        dast:
          # target environment url defined in global:
          aemhacker:  # AEM Hacker scanner
            scanner_port: '4445' # (optional) published scanner port to use during SSRF detection

    # HTML report and other email settings defined under global:
    reporters:
      email:  # EMail reporter
        subject: 'My awesome project staging DAST aemhacker scanning results' # (optional) Custom email subject
        body: 'The following application was scanned: My awesome project (staging) on port 4444' # (optional) Custom email body first line
        mail_to: me@example.com, developer_1@example.com, developer_2@example.com # List of email addresses


  my_staging_web_app_port_8080:  # Example test suite
    settings:  # Settings
      scanners: # Scanners config
        dast:
          # target environment url defined in global:
          aemhacker:  # AEM Hacker scanner
            scanner_port: '8080' # (optional) published scanner port to use during SSRF detection

    # HTML report and other email settings defined under global:
    reporters:
      email:  # EMail reporter
        subject: 'My awesome project staging DAST aemhacker scanning results' # (optional) Custom email subject
        body: 'The following application was scanned: My awesome project (staging) on port 8080' # (optional) Custom email body first line
        mail_to: me@example.com, another_developer_1@example.com, another_developer_2@example.com # List of email addresses

  my_staging_web_app_masscan:
    settings:  # Settings
      scanners: # Scanners config
        dast:
          masscan: # masscan TCP port scanner
            target: http://sweet-app:3333  # scan target

  my_staging_web_app_masscan_2:
    settings:  # Settings
      scanners: # Scanners config
        dast:
          masscan: # masscan TCP port scanner
            target: http://nice-app:4432  # scan target
```

### Run security testing

You can run carrier by the command below. </br>
**Note** Only one suite can be appliyed for each run.

```bash
$ docker run -v "/your_local_path_to_config/:/config" \
             -v "/your_local_path_to/reports:/tmp/reports/" \
             getcarrier/dast:2.0 \
             run -c /root/config.yaml \
             -d \
             -s suite_name
```
