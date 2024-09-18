ZeroTrust Implementation at InsureCo

1. Identity and Access Management


a. Customer-Managed Keys (CMKs):
Technical Implementation:
use AWS KMS to make and manage our encryption keys. These CMKs encrypt all sensitive data, like customer info and policy details.

Detailed Process:
- make diff keys for diff data types (personal info, financial stuff)
- rotate keys yearly (automatic)
- control access to keys:
  * IAM policies limit who can use keys
  * need MFA for key management
  * diff teams handle creating, using, and checking keys

Technical Deep Dive:
- made a custom key management service on top of AWS KMS
- handles key lifecycle, extra access controls, simple API for apps to use

Business Impact:
helps meet regulations (GDPR, etc.), can encrypt data for specific customers

Cultural Consideration:
had to train staff on new key management processes, some initial slowdowns but worth it for security

b. Role-Based Access Control (RBAC):
Technical Implementation:
define IAM roles matching job functions, each role has specific permissions

Detailed Process:
- work with each dept to figure out what permissions they need
- link IAM roles to HR system for auto updates
- check roles and permissions every 3 months
- have emergency roles with more permissions for crises

Technical Deep Dive:
- use AWS IAM Access Analyzer to keep checking our IAM policies
- made a tool that works with Access Analyzer, HR system, and ticketing system to spot and fix permission issues

Business Impact:
less risk of insider threats, easier to show compliance

Cultural Consideration:
employees had to get used to having fewer permissions, made a system for requesting temp permissions when needed

c. Attribute-Based Access Control (ABAC):
Technical Implementation:
granular and dynamic permissions. We use AWS IAM tag-based policies to implement ABAC.

Detailed Process:
- define attributes: user stuff (job, dept, training), resource stuff (data type, project), environment stuff (time, location)
- manage tags: auto-update based on HR info, data classification
- make policies using these tags
- allows dynamic access changes without updating policies
- always watching for weird tag changes or access patterns

Technical Deep Dive:
- use AWS Organizations for consistent ABAC across accounts
- ABAC system talks to threat intelligence platform to auto-restrict access for suspicious users/devices

Business Impact:
can adapt quickly to org changes, enforce complex rules easily

Cultural Consideration:
employees need to understand how diff factors affect their access, made a self-service portal to help

2. Authentication and Authorization

a. Single Sign-On (SSO):
Technical Implementation:
use AWS SSO, connect to our Active Directory

Detailed Process:
- link AWS SSO to Active Directory
- set up our apps to use SAML 2.0
- require MFA for everyone (hardware tokens, app, push notifications)
- strict session management (15 min timeout, 8 hour max)
- log and watch all SSO activity

Technical Deep Dive:
- use custom SAML assertions for more detailed app permissions
- made a personalized SSO dashboard for users
- use Lambda for extra checks before giving out auth tokens

Business Impact:
better user experience, stronger security, easier to manage

Cultural Consideration:
big change in how people access apps, did training and gradual rollout

b. Adaptive Multi-Factor Authentication (MFA):
Technical Implementation:
use diff MFA methods based on risk level

Detailed Process:
- basic MFA for normal logins
- extra steps for risky stuff (big policy changes, unusual locations)
- use a risk scoring system considering user behavior, location, device, etc.

Technical Deep Dive:
- integrate MFA with our fraud detection system
- use AWS Lambda to do real-time risk analysis during login

Business Impact:
stronger security without annoying users too much

Cultural Consideration:
had to explain why sometimes people need extra steps to log in, made it as easy as possible

c. Just-In-Time (JIT) Access:
Technical Implementation:
give elevated permissions only when needed, for a limited time

Detailed Process:
- admins request access through a portal
- requests logged and need approval
- access granted for max 2 hours
- auto-revoke when time's up

Technical Deep Dive:
- use AWS Systems Manager Session Manager for JIT access to EC2
- custom workflows in AWS Step Functions to manage requests

Business Impact:
reduces risk of privileged account misuse

Cultural Consideration:
admins had to learn to plan their work around requesting access, took some getting used to

3. Network Security

a. Microsegmentation:
Technical Implementation:
use AWS VPCs and Security Groups to isolate diff parts of the network

Detailed Process:
- each service in its own subnet
- strict rules on traffic between services
- use AWS Network Firewall for extra filtering

Technical Deep Dive:
- use VPC Flow Logs to watch all network traffic
- AWS Transit Gateway to manage connections between VPCs and on-prem

Business Impact:
limits damage if one part gets hacked

Cultural Consideration:
devs had to learn new ways of setting up and connecting services

b. Software-Defined Perimeter (SDP):
Technical Implementation:
use Zscaler Private Access to control access to internal apps

Detailed Process:
- don't expose internal apps directly to internet
- employees access through Zscaler, which checks identity and device health

Technical Deep Dive:
- integrate Zscaler with our identity provider
- continually check device health before allowing connections

Business Impact:
safer remote work, better control over who accesses what

Cultural Consideration:
employees had to learn new way of accessing internal tools, some initial frustration but got used to it

4. Data Protection

a. Encryption:
Technical Implementation:
encrypt all data at rest and in transit

Detailed Process:
- use AWS KMS for key management
- encrypt databases with RDS encryption
- use TLS for all network traffic

Technical Deep Dive:
- implement automatic key rotation
- use envelope encryption for large datasets

Business Impact:
protects against data breaches, helps with compliance

Cultural Consideration:
minimal impact on users, mostly handled behind the scenes

b. Data Loss Prevention (DLP):
Technical Implementation:
use AWS Macie to find and protect sensitive data

Detailed Process:
- Macie scans S3 buckets and RDS instances
- set up alerts for potential data leaks
- implement controls to prevent unauthorized data transfers

Technical Deep Dive:
- custom rules in Macie for insurance-specific sensitive data
- integrate Macie findings with our SIEM

Business Impact:
reduces risk of accidental data exposure

Cultural Consideration:
had to train employees on new data handling procedures

5. Continuous Monitoring and Analytics

a. Security Information and Event Management (SIEM):
Technical Implementation:
use AWS Security Hub as central place for security info

Detailed Process:
- collect logs from all AWS services
- set up custom alert rules
- integrate with our incident response process

Technical Deep Dive:
- use AWS Lambda for custom log processing
- machine learning models for anomaly detection

Business Impact:
faster detection and response to security incidents

Cultural Consideration:
security team had to learn new tools and processes

b. User and Entity Behavior Analytics (UEBA):
Technical Implementation:
use Amazon GuardDuty for anomaly detection

Detailed Process:
- analyze logs from CloudTrail, VPC Flow Logs, DNS
- establish baselines for normal behavior
- alert on deviations from normal

Technical Deep Dive:
- custom ML models for insurance-specific anomalies
- integrate with our fraud detection system

Business Impact:
can catch subtle attacks and insider threats

Cultural Consideration:
had to address privacy concerns about behavior monitoring

6. DevSecOps and Continuous Compliance

a. Infrastructure as Code (IaC):
Technical Implementation:
use AWS CloudFormation for all infrastructure

Detailed Process:
- all infra changes go through code review
- automated testing of infrastructure code
- use AWS Config to check compliance

Technical Deep Dive:
- custom CloudFormation resource types for insurance-specific needs
- implement GitOps workflow with AWS CodePipeline

Business Impact:
faster, more consistent infrastructure changes

Cultural Consideration:
devs and ops had to learn to work together in new ways

b. Continuous Integration/Continuous Deployment (CI/CD):
Technical Implementation:
use AWS CodePipeline for CI/CD

Detailed Process:
- auto build and test on code commit
- security scanning in pipeline (SAST, DAST, SCA)
- automated deployment to staging, manual approval for prod

Technical Deep Dive:
- custom CodeBuild environments for different app types
- use AWS Lambda for additional pipeline steps

Business Impact:
faster delivery of new features, consistent security checks

Cultural Consideration:
devs had to get used to security being part of their workflow

c. Container Security:
Technical Implementation:
use Amazon ECR for container registry, implement image scanning

Detailed Process:
- scan all images on push to ECR
- block deployment of images with high severity vulnerabilities
- regular rescanning of all images

Technical Deep Dive:
- custom scanner for insurance-specific compliance checks
- integrate scanning results with SIEM

Business Impact:
prevents deployment of vulnerable containers

Cultural Consideration:
had to train devs on secure container practices

7. Endpoint and Device Security

a. Mobile Device Management (MDM):
Technical Implementation:
use VMware Workspace ONE for MDM

Detailed Process:
- enforce device encryption and passcodes
- ability to remote wipe corporate data
- control which apps can be installed

Technical Deep Dive:
- integrate MDM with our identity provider
- custom device compliance policies

Business Impact:
allows secure use of personal devices for work

Cultural Consideration:
some employees uncomfortable with corporate control of personal devices

b. Endpoint Detection and Response (EDR):
Technical Implementation:
use CrowdStrike Falcon for EDR

Detailed Process:
- monitor all endpoint activity
- auto-respond to known threats
- feed data to SIEM for correlation

Technical Deep Dive:
- custom detection rules for insurance-specific threats
- integrate with our incident response playbooks

Business Impact:
faster detection and response to endpoint threats

Cultural Consideration:
had to address concerns about performance impact of EDR software

8. Third-Party Risk Management

a. Vendor Assessment:
Technical Implementation:
use custom questionnaires and automated scanning

Detailed Process:
- initial assessment before engagement
- yearly reassessment of all vendors
- continuous monitoring of vendor security posture

Technical Deep Dive:
- integrate vendor risk scores with our overall risk management system
- use AI to analyze vendor responses and detect inconsistencies

Business Impact:
reduces risk from third-party relationships

Cultural Consideration:
procurement team had to adapt to new, more rigorous vendor selection process

b. API Security:
Technical Implementation:
use Amazon API Gateway for all external APIs

Detailed Process:
- implement strong authentication for all APIs
- rate limiting to prevent abuse
- input validation to prevent injection attacks

Technical Deep Dive:
- custom authorizers in API Gateway
- use AWS WAF for additional API protection

Business Impact:
enables secure integration with partners and customers

Cultural Consideration:
devs had to learn new ways of designing and implementing APIs

Remember: this is a journey, not a destination. Keep learning, adapting, and improving our security posture!