# PrestaShop Deployment and Security Assessment on AWS

## Project Overview

Deployed the PrestaShop e-commerce platform on an Ubuntu EC2 instance and connected it to a MySQL database hosted on Amazon RDS.

Separated the public-facing application from the database, restricted access with AWS security groups, configured the Linux web server, resolved deployment errors, and tested selected web-security controls.

> **Deployment status:** Decommissioned the AWS environment after completing the project. Preserved the configuration, screenshots, troubleshooting records, and assessment results in this repository.

---

## Architecture

```text
Client
  |
  | HTTP
  v
Amazon EC2
Ubuntu + Apache + PHP + PrestaShop
  |
  | MySQL 3306
  v
Amazon RDS
Private MySQL Database
```

### Access Controls

- Allowed public HTTP traffic to the EC2 instance
- Restricted SSH access to an approved IP address
- Disabled public access to Amazon RDS
- Allowed MySQL traffic from the EC2 security group only
- Removed the PrestaShop installation directory after setup
- Disabled Apache directory listing

---

## My Role

- Launched and configured Amazon EC2 and RDS resources
- Installed Apache, PHP, required extensions, and PrestaShop
- Connected PrestaShop to the RDS database
- Configured EC2 and RDS security groups
- Restricted SSH and database access
- Updated Apache rewrite settings
- Corrected file ownership and permissions
- Resolved package, extension, routing, and configuration errors
- Intercepted and modified HTTP requests with Burp Suite
- Tested directory exposure, SQL injection, and reflected-input handling
- Documented the architecture, controls, evidence, and results
- Decommissioned the environment after completing the assessment

---

## Tools and Technologies

`Amazon EC2` `Amazon RDS` `AWS VPC` `Security Groups`  
`Ubuntu` `Apache` `PHP` `MySQL` `SSH` `SCP`  
`PrestaShop` `Burp Suite`

---

## Deployment

### 1. Provisioned the EC2 Instance

- Selected Ubuntu 22.04 LTS
- Assigned a Free Tier-eligible instance type
- Allowed HTTP traffic
- Restricted SSH traffic to an approved IP address

[View EC2 instance screenshot](./Screenshots/Instance.png)

![Configured Amazon EC2 instance](./Screenshots/Instance.png)

---

### 2. Installed the Web Stack

Installed Apache, PHP, and the extensions required by PrestaShop.

```bash
sudo apt update
sudo apt install apache2 php php-mysql php-gd php-xml php-mbstring unzip php-intl -y
sudo a2enmod rewrite
sudo systemctl restart apache2
```

---

### 3. Provisioned the RDS Database

- Selected MySQL as the database engine
- Disabled public database access
- Created the application database
- Restricted inbound MySQL traffic to the EC2 security group

[View Amazon RDS screenshot](./Screenshots/RDS.png)

![Configured Amazon RDS database](./Screenshots/RDS.png)

---

### 4. Deployed PrestaShop

- Uploaded the installation package with SCP
- Extracted the application into the Apache web directory
- Connected PrestaShop to the RDS endpoint
- Completed the browser-based installation
- Removed the installation directory

#### Storefront

Verified that the deployed storefront loaded successfully.

[View storefront screenshot](./Screenshots/page.png)

![Deployed PrestaShop storefront](./Screenshots/page.png)

#### Administrator Login

Verified access to the PrestaShop administrator login page.

[View administrator login screenshot](./Screenshots/login.png)

![PrestaShop administrator login](./Screenshots/login.png)

#### Administration Dashboard

Verified access to the administration dashboard after completing the deployment.

[View dashboard screenshot](./Screenshots/Dashboard.png)

![PrestaShop administration dashboard](./Screenshots/Dashboard.png)

---

### 5. Applied File Permissions

Assigned the web files to the Apache service account and applied directory permissions.

```bash
sudo chown -R www-data:www-data /var/www/html
sudo chmod -R 755 /var/www/html
```

---

### 6. Disabled Directory Listing

Configured Apache to block directory browsing.

```apache
Options -Indexes
```

---

## Troubleshooting

### Missing PHP Extensions

**Problem:** PrestaShop reported missing PHP dependencies during installation.

**Action:** Installed the required PHP extensions and restarted Apache.

**Result:**on routing.

---

### Incorrect Installation Package

**Problem:** The initial package did not contain the expected production files.

**Action:** Replaced the package with the correct PrestaShop release.

**Result:** Continued the installation with the required files.

---

### Routing Error

**Problem:** The application returned a `404` response after assigning the public address.

**Action:** Reviewed the Apache rewrite and application-routing settings.

**Result:** Restored access to the storefront.

---

## Security Assessment

### Scope

Tested the authorized lab environment for:

- Directory exposure
- SQL injection behavior
- Reflected-input handling
- Database network exposure
- Administrative access restrictions

Used Burp Suite to intercept, modify, and inspect HTTP requests and responses.

---

## Test 1: Directory Exposure

### Method

Requested a web directory to determine whether Apache exposed its contents.

### Result

Received a `403 Forbidden` response.

### Interpretation

Confirmed that Apache blocked directory browsing for the requested path. The result did not evaluate every directory or file on the server.

(./Screenshots/img_error.png)

./Screenshots/img_error.png

---

## Test 2: SQL Injection Attempt

### Method

Inserted a SQL injection test string into the PrestaShop search parameter and intercepted the request with Burp Suite.

```http
GET /index.php?controller=search&s=' OR 1=1--
```

### Request

./Screenshots/sql_request.png

./Screenshots/sql_request.png

### Result

Received a `400 Bad Request` response. The tested payload did not produce the intended query-manipulation result.

./Screenshots/sql_response.png

./Screenshots/sql_response.png

### Interpretation

Did not reproduce SQL injection with the tested request. The response did not identify which application or server control rejected the input, and the test did not constitute a complete SQL injection assessment.

---

## Test 3: Reflected-Input Handling

### Method

Inserted controlled special characters into the search parameter and inspected the returned HTML with Burp Suite.

### Request

./Screenshots/xss_request.png

./Screenshots/xss_request.png

### Result

Observed encoded characters in the returned response instead of direct browser interpretation.

./Screenshots/xss_response.png

./Screenshots/xss_response.png

### Interpretation

Confirmed output encoding for the tested input. The result did not prove protection across every parameter, page, or cross-site scripting context.

---

## Findings

| ID | Control or Test | Observed Result | Status |
|---|---|---|---|
| PS-01 | Directory exposure | Apache returned `403 Forbidden` | Not exposed in the tested path |
| PS-02 | SQL injection attempt | Server returned `400 Bad Request` | Not reproduced |
| PS-03 | Reflected-input handling | Application encoded the tested input | Script execution not observed |
| PS-04 | RDS public exposure | Disabled direct public access | Restricted |
| PS-05 | Database network access | Allowed MySQL traffic from EC2 only | Restricted |
| PS-06 | SSH exposure | Allowed SSH from an approved IP only | Restricted |

---

## Outcome

- Deployed PrestaShop on Amazon EC2
- Connected the application to an Amazon RDS database
- Restricted SSH and database traffic with security groups
- Resolved web-server and application configuration errors
- Disabled directory browsing
- Removed installation files
- Tested selected web-security controls with Burp Suite
- Preserved implementation and assessment evidence
- Decommissioned the AWS resources after completing the project

---

## Limitations

- Used HTTP without documenting an HTTPS configuration
- Tested selected inputs rather than the complete application
- Performed manual checks rather than a complete penetration test
- Did not treat a rejected payload as proof against an entire vulnerability class
- Decommissioned the environment, so no live demonstration remains available

---

## Screenshot Directory

./Screenshots/

---

## Responsible Use

Conducted all testing against an authorized AWS lab environment created for this project. Decommissioned the environment after completing the deployment and assessment.

---

../README.md
