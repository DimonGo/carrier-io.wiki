# Supported reporting facilities

Carrier Security Scanning support a number of different ways to report issues (findings) from DAST/SAST.

* HTML file - Carrier can create HTML report
```yaml
      html: # HTML reporter
        file: /path/to/report.html  # HTML report path
        format_file_name: true # (optional) Allow to use {variables} inside file path
        group_by_endpoint: false # (optional) Create finding groups for every endpoint
```
* XML (JUnit) file - Carrier can create XML JUnit-like report
```yaml
      junit: # JUnit XML reporter
        file: /path/to/report.xml  # XML report path
        format_file_name: true # (optional) Allow to use {variables} inside file path
```
* ReportPortal - Carrier can report to [ReportPortal.io](https://reportportal.io) instance
```yaml
  reportportal:               # ReportPortal.io specific section
    rp_host: https://rp.com   # url to ReportPortal.io deployment 
    rp_token: XXXXXXXXXXXXX   # ReportPortal authentication token
    rp_project_name: XXXXXX   # Name of a Project in ReportPortal to send results to
    rp_launch_name: XXXXXXX   # Name of a Launch in ReportPortal to send results to
```
* Jira - Carrier can create Jira tickets
```yaml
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
```
* Emails - Carrier can send emails with HTML report and links to created Jira tickets
```yaml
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
```

Additionally, statistics and debug logs can be stored.

* InfluxDB - Carrier can send statistics to InfluxDB instance
```yaml
      influx: # Influx reporter
        host: influx.example.com  # Influx server host
        port: '8086' # (optional) Influx server port
        path: influxdb # (optional) Path to Influx (if InfluxDB is behind Traefik)
        db: prodsec # (optional) Database name
        login: some_username # (optional) Influx server login
        password: SomeSecurePassword # (optional) Influx server password
        ssl: false # (optional) Use SSL connection
        verify_ssl: false # (optional) Verify SSL certificate
```
* Loki - Carrier can send runtime logs to Loki instance
```yaml
      loki: # Grafana Loki reporter
        url: http://loki.example.com:3100/api/prom/push  # Loki instance URL
        username: some_user # (optional) Loki username
        password: some_password # (optional) Loki password
        async: true # (optional) Use async logging
```

* Redis - Carrier can send some statistics to Redis
```yaml
      redis: # Redis reporter
        connection_string: redis://redis.example.com:6379/0  # Redis connection string
```

Please see example YAML configuration sections in [DAST](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-DAST)/[SAST](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-SAST)/[General-Configuration](https://github.com/carrier-io/carrier-io/wiki/Security-Scanning.-General-Configuration-Guidline) pages.
