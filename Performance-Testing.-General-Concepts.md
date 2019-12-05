# Carrier - Performance Testing

Carrier gives an ability to perform load testing: PerfGun (Gatling) and PerfMeter (JMeter).

### PerfGun

PerfGun - Carrier customized Gatling container. Gatling is a load testing tool that creates test scripts in Scala.
Gatling comes with excellent support of the HTTP protocol – which makes it a really good choice for load testing any HTTP server.

Carrier provides you with Grafana dashboard for PerfGun with all the necessary charts and tables.

### PerfMeter

PerfMeter - Carrier customized JMeter container. JMeter is a load testing tool by Apache.
It provides a nice GUI that we use can for configuration. A unique feature called logic controllers gives great flexibility to set up tests in the GUI.

Carrier provides you with Grafana dashboard for PerfMeter with all the necessary charts and tables.


### Implementation

Carrier provides two docker images:

* PerfGun - [getcarrier/perfgun](https://hub.docker.com/r/getcarrier/perfgun) 

* PerfMeter - [getcarrier/perfmeter](https://hub.docker.com/r/getcarrier/perfmeter) 

Each image can be started inside Jenkins CI/CD pipeline.

To store test errors PerfMeter and PerfGun are integrated with the following services: Jira, Reportage Portal, Loki.

It is possible to receive notification of test results in an email or in Slack, MS_Teams and Telegram chats.

Code is available on [GitHub](https://github.com/carrier-io).
