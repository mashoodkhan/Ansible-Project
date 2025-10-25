# Ansible-Project
Monitor VMs via Ansible 

1. Create Two or more ec2 instances via terraform for target ( Make sure you have seperate Ec2 Instance for ansible master )
2. Master machine must have aws-cli configure with terraform
 provider "aws"{
    region = "us-east-2"
}

resource "aws_instance" "example" {
  count         = 2
  ami           = "ami-0cfde0ea8edd312d4"
  instance_type = "t2.micro"
  key_name      = "test" 
  tags = {
    Name = "Web-${count.index+1}"
    Env = "Dev"
  }
}
Ansible Project To Monitor VMs Health
 Step 1: Update the System
sudo apt update && sudo apt upgrade -y

Step 2: Add the Ansible PPA
Ansible provides an official maintained PPA (for latest versions):
sudo add-apt-repository --yes --update ppa:ansible/ansible

 Step 3: Install Ansible
sudo apt install ansible -y

# Step 4: Install venv module if not already present
sudo apt install python3-venv -y

# Step 5: Create a virtual environment
python3 -m venv ansible-env

# Step 6: Activate it
source ansible-env/bin/activate

# Step 4: Install required Python packages
pip install boto3 botocore docker

ansible-galaxy collection install amazon.aws

Copying Pub Key
#!/bin/bash

# Define vars
PEM_FILE="test.pem"
PUB_KEY=$(cat ~/.ssh/id_rsa.pub)
USER="ubuntu"  
INVENTORY_FILE="inventory/aws_ec2.yaml"

# Extract hostnames/IPs from dynamic inventory
HOSTS=$(ansible-inventory -i $INVENTORY_FILE --list | jq -r '._meta.hostvars | keys[]')

for HOST in $HOSTS; do
  echo "Injecting key into $HOST"
  ssh -o StrictHostKeyChecking=no -i $PEM_FILE $USER@$HOST "
    mkdir -p ~/.ssh && \
    echo \"$PUB_KEY\" >> ~/.ssh/authorized_keys && \
    chmod 700 ~/.ssh && \
    chmod 600 ~/.ssh/authorized_keys
  "
done






