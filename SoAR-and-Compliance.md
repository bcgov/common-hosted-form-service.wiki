[Home](.) > [About CHEFS](About-CHEFS) > **SoAR and Compliance**
***

# SoAR and Compliance Procedures

The Security Threat and Risk Assessment's (STRA) Statement of Acceptable Risks (SoAR) describes how the security of CHEFS is to be maintained. The following procedures are used to stay in compliance with the SoAR.

## Assessment: Vulnerability Management

The section "Assessment", subsection "Vulnerability Management" states:

> GitHub’s Dependabot is enabled for enforced for security alerts. Dependency package security audits are done periodically for the main CHEFS image which is updated regularly.

CHEFS is on a two week sprint schedule, and this review happens before every sprint planning meeting. In the `common-hosted-form-service` GitHub repository check the `Security` > `Dependabot` alerts. Create a JIRA item in the Backlog for new alerts using the template:

- Type: _Task_
- Title: _Dependabot Vulnerability Alert for **<PACKAGE_NAME>**_
- Description:<br>_The GitHub Dependabot process has created an alert for the **<PACKAGE_NAME>** dependency. To satisfy the requirements outlined in the Security Threat and Risk Assessment's (STRA) Statement of Acceptable Risks (SoAR), this vulnerability must be handled by updating the package version (or mitigated in some other way, if updating the package is not possible).<br>
  ht<workaround>tps://gi</workaround>thub.com/bcgov/common-hosted-form-service/security/dependabot/**<DEPENDABOT_ID>**_
- Epic Link: _CHEFS DevOps_

Update the log at the end of this page to show that this step has been completed.

During sprint planning arrange for the new JIRA items to be included in the sprint.

## Log

<!-- NOTE: The log is in reverse order by date (newest at top) -->
|Date|Vulnerability Management|
|---|---|
|2023-10-12|<!-- &check; -->|
