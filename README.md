# Task 3: Basic Vulnerability Scan Report

## Project Overview
This repository documents the execution of a basic vulnerability scan on a local machine as part of the Cyber Security Internship. The goal was to identify potential security risks using industry-standard tools and understand basic vulnerability assessment concepts.

## Tools Used
* **Scanner:** Tenable Nessus Essentials
* **Target:** Localhost (127.0.0.1)
* **Scan Type:** Basic Network Scan

## Scan Summary
* **Scan Date:** November 17, 2025
* **Total Vulnerabilities Found:** 23
* **Most Critical Issue Severity:** Medium

## Detailed Vulnerability Findings

### 1. SMB Signing Not Required
* **Severity:** Medium
* **CVSS v3.0 Score:** 5.3
* **Plugin ID:** 57608
* **Description:**
    The remote SMB server does not require signing. This configuration could allow an unauthenticated, remote attacker to conduct man-in-the-middle (MitM) attacks against the SMB server.

* **Remediation / Fix:**
    To fix this, message signing must be enforced in the host's configuration.
    * **For Windows:** Navigate to the policy setting 'Microsoft network server: Digitally sign communications (always)' and enable it.
    * **For Samba:** Adjust the 'server signing' setting in the configuration file.

## Conclusion
The scan successfully identified a configuration weakness in the SMB protocol. By applying the recommended policy changes, the risk of Man-in-the-Middle attacks can be mitigated.
