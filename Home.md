# Welcome to the K3s Cluster and Load Balancer Using Terraform Wiki!

Creating a K3s cluster in a private subnet with an NGINX load balancer in a public subnet using Terraform involves multiple steps. This solution will use AWS as the cloud provider.

**Key Components:**
1. K3s Cluster: Lightweight Kubernetes distribution, running in private subnets.
2. NGINX Load Balancer: Exposes services running in the K3s cluster to the internet.
3. VPC: Creates a custom VPC with public and private subnets.
4. Security Groups: Controls access to the instances.

**Prerequisites:**
1. Terraform
2. AWS CLI
3. Kubectl

## Step 1: Define VPC, Subnets, and Security Groups

First, define the VPC, public, and private subnets. Security groups will control inbound and outbound traffic.

```
# VPC Configuration
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

# Public Subnet
resource "aws_subnet" "public" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
  map_public_ip_on_launch = true
}

# Private Subnet
resource "aws_subnet" "private" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.2.0/24"
}

# Internet Gateway for Public Subnet
resource "aws_internet_gateway" "igw" {
  vpc_id = aws_vpc.main.id
}

# Public Route Table
resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.igw.id
  }
}

resource "aws_route_table_association" "public_association" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

# NAT Gateway for Private Subnet
resource "aws_eip" "nat" {
  vpc = true
}

resource "aws_nat_gateway" "nat" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public.id
}

# Private Route Table with NAT Gateway
resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.nat.id
  }
}

resource "aws_route_table_association" "private_association" {
  subnet_id      = aws_subnet.private.id
  route_table_id = aws_route_table.private.id
}
```

## Step 2: Create Security Groups

Create security groups for the K3s nodes and the NGINX load balancer.

```
# Security Group for K3s (private subnet)
resource "aws_security_group" "k3s_sg" {
  vpc_id = aws_vpc.main.id

  # Allow traffic from the LB (public subnet)
  ingress {
    from_port   = 6443
    to_port     = 6443
    protocol    = "tcp"
    cidr_blocks = ["10.0.1.0/24"]  # Public subnet CIDR
  }

  # Allow internal traffic between nodes
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["10.0.2.0/24"]  # Private subnet CIDR
  }

  # Allow outbound traffic
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# Security Group for NGINX (public subnet)
resource "aws_security_group" "nginx_sg" {
  vpc_id = aws_vpc.main.id

  # Allow inbound HTTP/HTTPS traffic
  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  # Allow outbound traffic
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

**NOTE: Always review your security group rules to minimize exposure to unnecessary traffic.**

## Step 3: Create K3s Cluster in Private Subnet

Launch EC2 instances in the private subnet and install K3s using Terraform user data.

```
# K3s EC2 Instances in Private Subnet
resource "aws_instance" "k3s_master" {
  ami           = "ami-0abcdef1234567890"  # Replace with appropriate AMI for your region
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.private.id
  security_groups = [aws_security_group.k3s_sg.id]

  user_data = <<-EOF
    #!/bin/bash
    curl -sfL https://get.k3s.io | INSTALL_K3S_EXEC="server --tls-san $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)" sh -
  EOF
}

resource "aws_instance" "k3s_worker" {
  ami           = "ami-0abcdef1234567890"  # Replace with appropriate AMI for your region
  instance_type = "t3.medium"
  subnet_id     = aws_subnet.private.id
  security_groups = [aws_security_group.k3s_sg.id]

  user_data = <<-EOF
    #!/bin/bash
    curl -sfL https://get.k3s.io | K3S_URL="https://$(aws_instance.k3s_master.private_ip):6443" K3S_TOKEN="your-token" sh -
  EOF
}
```

**NOTE: SSH Access - Ensure you can access the K3s nodes for troubleshooting.**

## Step 4: Set Up NGINX Load Balancer in Public Subnet

Deploy an NGINX load balancer in the public subnet to route traffic to the K3s cluster.

```
# NGINX Load Balancer EC2 Instance in Public Subnet
resource "aws_instance" "nginx_lb" {
  ami           = "ami-0abcdef1234567890"  # Replace with appropriate AMI for your region
  instance_type = "t3.micro"
  subnet_id     = aws_subnet.public.id
  security_groups = [aws_security_group.nginx_sg.id]

  user_data = <<-EOF
    #!/bin/bash
    sudo apt update
    sudo apt install -y nginx
    sudo tee /etc/nginx/conf.d/k3s.conf > /dev/null <<EOL
    upstream k3s_backend {
        server ${aws_instance.k3s_master.private_ip}:80;
    }

    server {
        listen 80;
        location / {
            proxy_pass http://k3s_backend;
        }
    }
    EOL
    sudo systemctl restart nginx
  EOF
}
```

**NOTE: Kubernetes Ingress - You can extend this setup by configuring NGINX as a reverse proxy for Kubernetes Ingress controllers.**

## Step 5: Outputs and Finishing Touches

Finally, the necessary information for managing the infrastructure will be output.

```
output "k3s_master_private_ip" {
  value = aws_instance.k3s_master.private_ip
}

output "nginx_lb_public_ip" {
  value = aws_instance.nginx_lb.public_ip
}
```

***

### Deploying the Blueprint

1. Initialize Terraform:

```
terraform init
```

2. Apply the configuration:

```
terraform apply
```

After Terraform finishes applying the infrastructure, the K3s cluster will run in the private subnet, while the NGINX load balancer in the public subnet will expose services running on K3s.