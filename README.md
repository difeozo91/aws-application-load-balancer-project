# aws-application-load-balancer-project

# AWS Application Load Balancer – Two EC2 Web Server Architecture

## Project Overview

This project demonstrates how to configure an AWS Application Load Balancer (ALB) to receive HTTP requests and route them to different EC2 web servers using path-based routing.

The architecture uses two EC2 instances hosting separate web applications:

- **Products Application:** EC2 Server 1
- **Checkout Application:** EC2 Server 2

The ALB evaluates incoming HTTP requests and forwards them to the appropriate target group based on the requested URL path.

**Deployment method:** AWS Management Console  
**Infrastructure as Code:** Not used  
**Region:** US East (Ohio) – `us-east-2`

---

## 1. Project Architecture

### Traffic Flow

```text
                         INTERNET USERS
                               |
                               |
                        HTTP - Port 80
                               |
                               v
                 APPLICATION LOAD BALANCER
                    alb-web-application
                               |
                     HTTP Listener :80
                               |
                  PATH-BASED ROUTING RULES
                       /          \
                      /            \
               /products          /checkout
                  |                   |
                  v                   v
             tg-products         tg-checkout
                  |                   |
                  v                   v
             EC2 SERVER 1        EC2 SERVER 2
           Products App         Checkout App
             Apache                Apache
             Port 80               Port 80
```

### AWS Resources

| Resource | Name | Purpose |
|---|---|---|
| Application Load Balancer | `alb-web-application` | Receives and routes HTTP requests |
| Target Group 1 | `tg-products` | Routes traffic to Products EC2 |
| Target Group 2 | `tg-checkout` | Routes traffic to Checkout EC2 |
| EC2 Instance 1 | `web-server-products` | Hosts the Products application |
| EC2 Instance 2 | `web-server-checkout` | Hosts the Checkout application |
| ALB Security Group | `alb-sg` | Allows incoming web traffic to the ALB |
| EC2 Security Group | `web-server-sg` | Allows HTTP traffic from the ALB to EC2 |

---

## 2. Application Load Balancer Configuration

**Load balancer name:** `alb-web-application`

| Configuration | Value |
|---|---|
| Load balancer type | Application Load Balancer |
| Scheme | Internet-facing |
| IP address type | IPv4 |
| Status | Active |
| Region | us-east-2 |
| Listener | HTTP:80 |
| Availability Zones | Two |

The ALB acts as the public-facing entry point for the application.

Users access the application through the ALB DNS name rather than directly accessing the EC2 instances.

---

## 3. Listener Rules – Path-Based Routing

The HTTP listener evaluates incoming requests and forwards them based on their URL paths.

| Priority | Path Condition | Action |
|---|---|---|
| 10 | `/products` and `/products/*` | Forward to `tg-products` |
| 20 | `/checkout` and `/checkout/*` | Forward to `tg-checkout` |
| Default | No matching rule | Return HTTP 404 |

### Products Rule

Requests matching:

```text
/products
/products/*
```

Are forwarded to:

```text
tg-products
```

### Checkout Rule

Requests matching:

```text
/checkout
/checkout/*
```

Are forwarded to:

```text
tg-checkout
```

### Default Rule

Unmatched requests receive:

```text
HTTP 404
Page not found
```

This is an intentional default response.

---

## 4. EC2 Server Configuration

### Server 1 – Products Application

**Instance name:** `web-server-products`

Operating system: Amazon Linux 2023  
Web server: Apache HTTP Server  
Service name: `httpd`  
Application directory:

```text
/var/www/html/
│
├── index.html
├── health
│
└── products/
    └── index.html
```

### Server 2 – Checkout Application

**Instance name:** `web-server-checkout`

Operating system: Amazon Linux 2023  
Web server: Apache HTTP Server  
Service name: `httpd`  
Expected application directory:

```text
/var/www/html/
│
├── index.html
├── health
│
└── checkout/
    └── index.html
```

### User Data Configuration

The EC2 instances use User Data to automate Apache installation and application setup during initial launch.

Products Server:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable httpd
systemctl start httpd

mkdir -p /var/www/html/products

cat > /var/www/html/index.html <<'EOF'
<h1>Products Application</h1>
<p>You are connected to EC2 Server 1.</p>
EOF

cat > /var/www/html/products/index.html <<'EOF'
<h1>Products Page</h1>
<p>This page is being served by web-server-products.</p>
EOF

echo "healthy" > /var/www/html/health
```

Checkout Server:

```bash
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl enable httpd
systemctl start httpd

mkdir -p /var/www/html/checkout

cat > /var/www/html/index.html <<'EOF'
<h1>Checkout Application</h1>
<p>You are connected to EC2 Server 2.</p>
EOF

cat > /var/www/html/checkout/index.html <<'EOF'
<h1>Checkout Page</h1>
<p>This page is being served by web-server-checkout.</p>
EOF

echo "healthy" > /var/www/html/health
```

---

## 5. EC2 Verification Commands

The following commands were used to verify the Products EC2 instance.

### Verify cloud-init execution

```bash
sudo cloud-init status --long
```

Observed result:

```text
status: done
DataSourceEc2
```

This confirms cloud-init completed. Application-specific verification is also required.

### Check application directory

```bash
sudo find /var/www/html -maxdepth 4 -print
```

Observed Products directory:

```text
/var/www/html
/var/www/html/products
/var/www/html/products/index.html
/var/www/html/index.html
/var/www/html/health
```

### Verify Apache

```bash
sudo systemctl status httpd
```

Observed result:

```text
Active: active (running)
```

Apache was successfully installed and running.

### Test local HTTP connectivity

```bash
curl -I http://localhost
```

Observed result:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.71 (Amazon Linux)
```

### Test Products application locally

```bash
curl -I http://localhost/products/
```

The observed response was HTTP 301, redirecting to the directory URL with a trailing slash. This is normal Apache directory behavior.

To follow redirects and display the page content:

```bash
curl -L http://localhost/products/
```

### Test health endpoint

```bash
curl -i http://localhost/health
```

Expected result:

```text
HTTP/1.1 200 OK

healthy
```

---

## 6. Security Group Configuration

### ALB Security Group – `alb-sg`

Expected inbound rule:

| Type | Protocol | Port | Source |
|---|---|---|---|
| HTTP | TCP | 80 | `0.0.0.0/0` |

This permits internet users to reach the public-facing ALB.

### EC2 Security Group – `web-server-sg`

Observed inbound configuration:

| Type | Protocol | Port | Source |
|---|---|---|---|
| SSH | TCP | 22 | `0.0.0.0/0` |
| HTTP | TCP | 80 | `alb-sg` |

The HTTP rule restricts access to the EC2 web servers to traffic originating from the ALB security group.

**Security improvement:** Restrict SSH port 22 to a trusted administrator IP address instead of allowing SSH from all IPv4 addresses.

### Important Security Concept

The EC2 instances do not need to accept HTTP traffic directly from every internet address.

The intended traffic flow is:

```text
Internet
   |
   v
ALB Security Group
   |
   v
EC2 Security Group
   |
   v
Apache Web Server
```

This reduces direct exposure of the backend instances.

---

## 7. Target Group Configuration

### Products Target Group

| Setting | Configuration |
|---|---|
| Name | `tg-products` |
| Target type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Health check path | `/health` |
| Success code | 200 |
| Intended registered instance | `web-server-products` |

### Checkout Target Group

| Setting | Configuration |
|---|---|
| Name | `tg-checkout` |
| Target type | Instances |
| Protocol | HTTP |
| Port | 80 |
| Health check path | `/health` |
| Success code | 200 |
| Intended registered instance | `web-server-checkout` |

Target registration and healthy status must be verified in the AWS console before declaring the project operational.

---

## 8. Troubleshooting and Lessons Learned

### Issue 1 – Direct EC2 Public IP Timed Out

**Observed behavior:**

Accessing the EC2 public IP directly in the browser produced:

```text
ERR_CONNECTION_TIMED_OUT
```

**Investigation:**

Apache was running locally, but the EC2 security group allowed HTTP only from `alb-sg`.

**Explanation:**

Direct browser traffic did not originate from the ALB security group, so the EC2 security group blocked the connection.

**Lesson learned:**

A running web server does not automatically mean it is publicly accessible. Security groups control network access independently of the application service.

### Issue 2 – HTTPS Versus HTTP

The ALB initially was accessed using HTTPS.

Our configured listener was HTTP on port 80, not HTTPS on port 443.

**Resolution:**

Use the HTTP protocol for this project until an HTTPS listener and TLS certificate are configured.

### Issue 3 – ALB Default 404 Response

Accessing the ALB DNS name without an application path returned:

```text
Page not found
```

This was expected because the default listener action was configured to return HTTP 404.

### Issue 4 – Products Path Returning 404

Accessing:

```text
/products
```

continued to return the default 404 response.

The listener configuration was reviewed and showed:

- Priority 10: `/products` and `/products/*`
- Forward action: `tg-products`
- Priority 20: `/checkout` and `/checkout/*`
- Forward action: `tg-checkout`
- Default action: Fixed HTTP 404

The exact Products path condition and the target group health still require further verification.

**Current troubleshooting status:** The Products ALB routing issue is unresolved. Do not mark the end-to-end application test as successful until it is corrected.

---

## 9. End-to-End Testing Plan

Use the ALB DNS name with HTTP.

| Test | URL path | Expected result |
|---|---|---|
| Products | `/products` | Products application from Server 1 |
| Checkout | `/checkout` | Checkout application from Server 2 |
| Unknown route | `/unknown` | HTTP 404 |
| Default route | `/` | HTTP 404 |

Before testing, verify:

- Both EC2 instances are running.
- Both Apache services are active.
- Both health endpoints return HTTP 200.
- Each instance is registered in the correct target group.
- Both target groups report healthy targets.
- Listener rules forward to the correct target groups.
- The ALB security group permits inbound HTTP traffic.

---

## 10. Project Learning Objectives

By completing this project, the following Cloud Engineering concepts are demonstrated:

1. Application Load Balancer architecture.
2. Layer 7 load balancing.
3. HTTP listeners and listener rules.
4. Path-based routing.
5. EC2 instance deployment.
6. Linux web server installation and configuration.
7. EC2 User Data and cloud-init.
8. Target group registration.
9. Application health checks.
10. Security group relationships.
11. Public versus backend network access.
12. Troubleshooting application and network connectivity.

---

## 11. Project Status

**Architecture and core resource configuration:** In progress.

Completed and observed:
- ALB created and active.
- HTTP:80 listener configured.
- Products and Checkout listener rules created.
- Default 404 response configured.
- Products EC2 instance launched.
- Products User Data execution checked.
- Apache confirmed running on Products server.
- Products application files confirmed.
- Local HTTP response confirmed.

Remaining verification:
- Checkout EC2 application and Apache status.
- Both target group registrations.
- Both target group health statuses.
- Exact Products path matching.
- Successful end-to-end Products and Checkout browser tests.

---

## 12. Cleanup and Cost Management

AWS resources can generate charges while running.

After the project is complete:

1. Delete the Application Load Balancer.
2. Delete the target groups.
3. Terminate the EC2 instances.
4. Remove unused security groups.
5. Review remaining EBS volumes, snapshots, and public IPv4 resources.
6. Review AWS Billing for outstanding charges.

Always verify that no unwanted billable resources remain.

