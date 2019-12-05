# Carrier - Security Scanning

Carrier gives an ability to perform security scanning: DAST and SAST.

## DAST

DAST is a Dynamic Application Security Testing. This type of security scanning analyses your application while it is running.

Scanner will crawl (spider) your web application and will try to find different types of vulnerabilities (such as XSS, SQL Injection etc).

DAST is only applicable to web applications.

## SAST

SAST is a Static Application Security Testing. This type of security scanning analyses your application code.

Scanner will inspect your application source code and will try to find vulnerabilities in it.

## Implementation

Carrier provides two docker images:
* DAST: [getcarrier/dast](https://hub.docker.com/r/getcarrier/dast)
* SAST: [getcarrier/sast](https://hub.docker.com/r/getcarrier/sast)

Each image contains a collection of open source tools (scanners) as well as an utility called "dusty".
Dusty runs the scanners according to configuration, aggregates and reports findings.

Code is available on [GitHub](https://github.com/carrier-io).
