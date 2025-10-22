# Ansible-Project
Monitor VMs via Ansible 

1. Create Two or more ec2 instances via terraform for target ( Make sure you have seperate Ec2 Instance for ansible master )
 provider "aws"{
    region = "us-east-2"
}

resource "aws_instance" "example" {
  count         = 2
  ami           = "ami-0cfde0ea8edd312d4"
  instance_type = "t2.micro"
  key_name      = "Jenkins" 
  tags = {
    Name = "Web-${count.index+1}"
    Env = "Dev"
  }
}
2. 
 Step 1: Update the System
sudo apt update && sudo apt upgrade -y

Step 2: Add the Ansible PPA
Ansible provides an official maintained PPA (for latest versions):
sudo add-apt-repository --yes --update ppa:ansible/ansible

Step 3: Install Ansible
sudo apt install ansible -y

# Install AWS CLI & Configure with Access Keys of AWS
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
sudo apt install unzip
unzip awscliv2.zip
sudo ./aws/install
aws configure

3. Install Ansible-core &  aws plugin
   sudo apt install ansible-core
4. kl
5. k
6. j
7. ik
8. j
9. k
10. 


