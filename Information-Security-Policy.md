# Personnel

a) Hiring policies and practices and employment application
* [COMPARITY Employment Agreement](https://drive.google.com/open?id=0B17yfpntezl2VXRrYjlOTEhJSFU)

b) User Account administration policy and procedures for all supported platforms where Scoped Systems and Data are processed and network/LAN access.
Multi-factor Authentication is required to access third party services utilized by COMPARITY

* [Github Member Privileges](https://github.com/organizations/Comparity/settings/member_privileges)
* COMPARITY Website - Users login with email address and password
     * Insurance Agent
     * Lender
     * Internal
* Heroku - Restricted to CTO Access + Github deployment integration

c) Supporting documentation to indicate completion of User Entitlement reviews
* Not Applicable

d) Employee Non-disclosure agreement document
* [COMPARITY Confidentiality Letter to Prospective Hires](https://drive.google.com/open?id=0B17yfpntezl2N1I5WTdOZzF4ZDQ)

e) Information Security Incident Report Policy and Procedures

f) Visitor Policy and Procedures
* Not Applicable

g) Security Log Review Policies and Procedures
1. Security Alerts are set for systems that support them
  
     a. MLab
  
     b. Heroku
  
     c. Github
  
     d. COMPARITY Navigator _via_ Papertrail Filters
  
     e. COMPARITY Web _via_ Papertrail Filters
2. Review logs weekly, regardless of the presence of alerts

h) Third party risk management policies and procedures
* Covered by General Liability and Errors & Omissions insurance policies

# PII Protection Policy
The following our policy for handling personally identifiable information (PII) including the process of expunging PII from our records after they are used

## What data fields are considered PII?

    * Name
    * Social Security Number (SSN)
    * Date of Birth (DoB)
    * Driver's License Number (DLN)

## What is done to protect PII?
### Encryption

Encrypt PII at rest and in transit using 256 bit encryption at rest and standard HTTPS (Secure Sockets Layer, a.k.a. SSL) in transit. Data are encrypted while they are in our database, when they are passed over the network, and encrypted data must be unlocked by a logged-in user.

### Expungement

Expunge all PII from our records after use. Internal algorithms regularly expunge PII based on certain Case properties. In addition, a scheduled routine processes all Cases for PII expungement.

# Copy of Internal or External Information Security Audit Report

# Information Technology and Security Organization Charts
* Not Applicable

# Physical Security Policy and Procedures
* Not Applicable

# Third-party Security Reviews, Assessments, and Tests

# Legal clauses and confidentiality templates for third parties
* [COMPARITY Mutual NDA](https://drive.google.com/open?id=1rXgRyf0Jn_fT9Ht6BlCMCQ7HHT5DnjlI)

# Topics covered in the security training program
1. Encryption
2. Personal Identity Information (PII)
3. System Access

# Security Incident Handling and Reporting process
* Report all security incidents you detect directly to a Managing Partner
     * Managing Partners are obliged to report incidents to one another
* Employees and third parties can report security incidents to [COMPARITY Tech Team](mailto:tech-team@comparityins.com?subject=ATTN:COMPARITY%20Security%20Incident)

# Configuration Diagrams for Internal and External Networks
[COMPARITY Services High Level Architecture](https://docs.google.com/drawings/d/1xkOoHi7oBAU9d3XVxbFc9DqkWZlTXpT8ncySkN1JGTA/edit) (private link)

# System and Network Configuration Standards

# System Backup Policy and Procedures
## Data
     Schedule 	Next run 	Strategy

     Every day 	Tue 2019-07-09 11:00:00 UTC 	mongodump

# Offsite Storage Policy and Procedures
Data are stored as follows:
* MLab: MongoDB of COMPARITY Cases

* AWS: [S3 bucket of Case Files](https://s3.console.aws.amazon.com/s3/buckets/productioncasefiles/?region=eu-west-3&tab=permissions) (private link)

See Also: PII Policy, above.

# Vulnerability and Threat Management Scan Policy and Procedures
* Source code is scanned using Snyk

# Application Security Policy

# Change Control Policy and Procedures
AWS provides continuous monitoring of configuration changes
Heroku provides continuous monitoring of configuration changes

# Problem Management Policy and Procedures

# Certification of Proprietary Encryption Algorithms
* Not Applicable; COMPARITY uses non-proprietary encryption (Salsa20 & AES)

# Internal Vulnerability Assessments of Systems, Applications, and Networks

# Software Development and Lifecycle (SDLC) Process Document
* [Atlassian Agile Coach Kanban Methodology](https://www.atlassian.com/agile/kanban)

# Business Continuity Plan (BCP) and / or Disaster Recovery Plan
COMPARITY uses proven, state-of-the art services such as AWS and Heroku to provide software that is available 24-7-365. Our expectation is that a server is never offline. We use service alerts and monitors to report and respond to failures.

COMPARITY utilizes other 3rd party services to gather and process information about an insurance application that may be independently affected:
* LexisNexis Vehicle report [decisioning.lexisnexis.com](decisioning.lexisnexis.com)
* LendingQB loan API
* Zillow

## Fault Tolerance
### AWS
Amazon Web Services (AWS) is used and provides a robust fault tolerance and availability platform.
We are in AZ us-east
### Heroku
Heroku operates our server application infrastructure and provides a robust fault tolerance and availability platform. 

## Most Recent BCP/DR Test Dates and Results

## Most Recent SSAE16 Audit Report

# Privacy policies (internal, external, web)
https://www.comparityins.com/privacy