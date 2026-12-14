
# AWS EC2 Web Server Deployment Using Apache2

## 1. Project Overview
This project demonstrates how to launch an Ubuntu EC2 instance on AWS and host a static website using the Apache2 web server.

## 2. AWS Services and Technologies Used
- Amazon EC2
- Ubuntu Linux
- Apache2 Web Server
- AWS Security Groups
- HTML

## 3. Project Objectives
- Launch an EC2 instance.
- Configure Security Group inbound rules.
- Connect to the EC2 instance using SSH.
- Install and configure Apache2.
- Create a simple HTML webpage.
- Access the website through the EC2 public IP address.

## 4. Implementation Steps
1. Created an Ubuntu EC2 instance.
2. Configured Security Group inbound rules:
   - SSH (Port 22) – My IP
   - HTTP (Port 80) – Anywhere IPv4
3. Connected to the EC2 instance using SSH.
4. Updated Ubuntu packages.
5. Installed Apache2 web server.
6. Started and enabled the Apache2 service.
7. Created an HTML webpage inside `/var/www/html`.
8. Accessed the website using the EC2 public IP address.

## 5. Linux Commands Used

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl start apache2
sudo systemctl enable apache2
sudo systemctl status apache2
```

## 6. Project Results
- Successfully launched an Ubuntu EC2 instance.
- Successfully installed and configured Apache2.
- Successfully hosted a static HTML webpage.
- Verified website accessibility using the EC2 public IP address.

## 7. Screenshots
Refer to the screenshots folder for:
- EC2 instance details
- Security Group inbound rules
- Apache2 installation
- Apache2 service status
- HTML webpage
- Website output in browser

## 8. Conclusion
Successfully deployed a static website on AWS EC2 using Ubuntu Linux and Apache2. Configured Security Group rules to allow SSH and HTTP access and verified the website through the EC2 public IP address.
