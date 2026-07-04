## AWS Nginx HTTPS Custom Domain Deployment

### Project Overview

My Cloud & DevOps portfolio was previously hosted behind an Application Load Balancer (ALB) as part of earlier Auto Scaling and high-availability projects. While the architecture functioned correctly, I identified an opportunity to reduce ongoing AWS costs.

For a personal portfolio website with low traffic requirements, maintaining a dedicated Application Load Balancer introduced unnecessary expense without providing significant operational benefits. Since the site did not require load balancing, multi-instance distribution, or automatic failover, I decided to simplify the architecture.

To optimize costs while maintaining a professional deployment, I migrated the portfolio to a standalone Amazon EC2 instance running Nginx. I then configured a custom domain using Amazon Route 53 and secured the site with HTTPS using Let’s Encrypt SSL certificates.

The result is a significantly more cost-efficient architecture that still provides a custom domain, encrypted traffic, automatic certificate renewal, and a production-style user experience.
⸻

### Business Outcome

* Eliminated Application Load Balancer costs
* Maintained custom domain access
* Maintained HTTPS encryption
* Reduced infrastructure complexity
* Preserved professional portfolio accessibility
* Gained hands-on experience with Nginx and Let’s Encrypt certificate management


### Architecture

Internet
   ▼
Route 53
   ▼
olusolafatoba.com
www.olusolafatoba.com
   ▼
EC2 Instance (Amazon Linux 2023)
   ▼
Nginx Web Server
   ▼
Let's Encrypt SSL Certificate
   ▼
HTTPS Secure Website

⸻

### AWS Services Used

* Amazon EC2
* Amazon VPC
* Public Subnet
* Internet Gateway
* Security Groups
* Route 53
* Nginx
* Let’s Encrypt (Certbot)
* Linux CLI

⸻

### Project Objectives

* Deploy a portfolio website on EC2
* Configure Nginx as a web server
* Connect a custom domain
* Configure Route 53 DNS records
* Secure the website with HTTPS
* Enable automatic SSL certificate renewal

⸻

### Deployment Steps

1. Launch EC2 Instance

Created an Amazon Linux 2023 EC2 instance.

#### Verified:

* Public subnet association
* Public IPv4 assignment
* Internet Gateway connectivity
* Security Group configuration

⸻

2. Configure Security Groups

Allowed inbound traffic for:

Protocol	Port	Purpose
TCP	22	SSH
TCP	80	HTTP
TCP	443	HTTPS

⸻

3. Install Nginx

sudo dnf update -y
sudo dnf install nginx -y

Enable and start Nginx:

sudo systemctl enable nginx
sudo systemctl start nginx

Verify:

sudo systemctl status nginx

⸻

4. Deploy Portfolio Website

Copied custom HTML portfolio into:

/usr/share/nginx/html/index.html

Verified locally:

curl http://localhost

Returned portfolio HTML successfully.

⸻

5. Configure Route 53

Created hosted zone:

olusolafatoba.com

Configured records:

Root Domain

A Record
olusolafatoba.com

Pointed to EC2 public IP.

WWW Subdomain

A Record
www.olusolafatoba.com

Pointed to same public IP.

⸻

6. Install Certbot

sudo dnf install certbot python3-certbot-nginx -y

⸻

7. Request SSL Certificate

sudo certbot --nginx \
-d olusolafatoba.com \
-d www.olusolafatoba.com

Certificate successfully issued and installed.

⸻

#### HTTPS Verification

Certbot output:

Successfully deployed certificate for olusolafatoba.com
Successfully deployed certificate for www.olusolafatoba.com
Congratulations!
You have successfully enabled HTTPS

Browser verification:

Connection is secure

HTTPS successfully enabled.

⸻

#### Troubleshooting & Challenges

Challenge 1: Public IP Changes

The instance was launched from an Auto Scaling Group launch template.

When instances were replaced:

Old Public IP → Lost
New Public IP → Assigned

DNS records had to be updated to the active EC2 public IP.

⸻

#### Challenge 2: Website Accessible via Public IP but Not Domain

Observed:

curl http://localhost

returned:

HTTP/1.1 200 OK

while the domain did not load.

Root Cause:

DNS records still pointed to a previous IP address.

Resolution:

Updated Route 53 A records to the new EC2 public IP.

⸻

#### Challenge 3: Existing SSL Certificate

Certbot detected an existing certificate:

You have an existing certificate that has exactly the same domains

Solution:

Selected:

1
Attempt to reinstall this existing certificate

Certificate was successfully redeployed.

⸻

Validation Commands

Check Nginx:

sudo systemctl status nginx

Check web server response:

curl -I http://localhost

Check public accessibility:

curl -I http://<public-ip>

Verify public IP:

curl ifconfig.me

Validate Nginx configuration:

sudo nginx -t

Reload Nginx:

sudo systemctl reload nginx

⸻

Skills Demonstrated

* Linux Administration
* Nginx Configuration
* DNS Management
* Route 53
* HTTPS Deployment
* SSL/TLS Management
* AWS Networking
* Security Groups
* Troubleshooting
* Infrastructure Debugging
* Cloud Operations

⸻

Final Outcome

<img width="1440" height="900" alt="Screenshot 2026-07-04 at 10 33 02 AM" src="https://github.com/user-attachments/assets/431875d5-0ad0-4fa4-b23a-b9e52f278777" />
Successfully deployed a Cloud & DevOps portfolio website on a custom domain using Amazon EC2, Nginx, Route 53, and Let’s Encrypt SSL certificates.

Live Website

https://olusolafatoba.com

#### Status

✅ Custom Domain Configured

✅ Route 53 DNS Resolution Working

✅ Nginx Running

✅ HTTPS Enabled

✅ SSL Certificate Installed

✅ Automatic Certificate Renewal Configured

✅ Production-Style Deployment Completed
