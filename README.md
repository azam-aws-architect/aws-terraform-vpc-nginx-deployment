# Project 43: Automated AWS Infrastructure & Web Server Deployment using Terraform

## Project Overview
This project demonstrates the automation of a custom AWS network infrastructure alongside a web server deployment using **Terraform (Infrastructure as Code)**. Instead of using the default AWS network components, this project provisions a custom Virtual Private Cloud (VPC), configures routing for public internet access, and automatically deploys an Nginx web server on an Amazon EC2 instance using bootstrap scripts.

## Architecture Components
By running the Terraform configuration, the following resources are automatically created and managed on AWS:
1. **Custom VPC:** A dedicated network isolation block (`10.0.0.0/16`).
2. **Public Subnet:** A specific subnet area (`10.0.1.0/24`) designed for public-facing resources.
3. **Internet Gateway (IGW):** Attached to the custom VPC to allow communication between the VPC and the internet.
4. **Custom Route Table:** Configured with a default route (`0.0.0.0/0`) directing internet traffic towards the IGW.
5. **Route Table Association:** Explicitly links the public subnet to the custom route table.
6. **Security Group:** A dynamic firewall blocking all traffic except incoming **HTTP (Port 80)** and **SSH (Port 22)**, while allowing all outbound traffic.
7. **EC2 Instance (Ubuntu 22.04 LTS):** Launched inside the custom public subnet with an automated `user_data` shell script that updates the OS, installs the Nginx server, and deploys a custom web page.

---

## Step-by-Step Deployment Commands

Here is the exact sequence of commands executed via AWS CloudShell to launch and manage this infrastructure:

### 1. File Configuration & Appending Code
First, we created and configured our `main.tf` file using the `nano` editor and automated script injection to append our security group and compute resources:
```bash
nano main.tf

cat << 'EOF' >> main.tf

# 6. Security Group for Web Server
resource "aws_security_group" "web_sg" {
  name        = "project43-web-sg"
  description = "Allow HTTP and SSH traffic"
  vpc_id      = aws_vpc.main_vpc.id

  ingress {
    description = "HTTP from anywhere"
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    description = "SSH from anywhere"
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }

  tags = {
    Name = "Project43-Web-SG"
  }
}

# 7. EC2 Instance Deployment
resource "aws_instance" "web_server" {
  ami                    = "ami-0c7217cdde317cfec" # Ubuntu 22.04 LTS AMI in us-east-1
  instance_type          = "t2.micro"
  subnet_id              = aws_subnet.public_subnet.id
  vpc_security_group_ids = [aws_security_group.web_sg.id]

  user_data = <<-EOF
              #!/bin/bash
              sudo apt-get update -y
              sudo apt-get install -y nginx
              sudo systemctl start nginx
              sudo systemctl enable nginx
              echo "<h1>Welcome to Project 43 - Automated via Terraform!</h1>" | sudo tee /var/www/html/index.html
              EOF

  tags = {
    Name = "Project43-WebServer"
  }
}
EOF

cat main.tf
terraform apply
terraform output -json | grep -i public_ip || aws ec2 describe-instances --filters "Name=tag:Name,Values=Project43-WebServer" "Name=instance-state-name,Values=running" --query "Reservations[*].Instances[*].PublicIpAddress" --output text
terraform destroy
