# Setup JupyterHub on OpenStack

## Setup Rancher
### Prerequisites
Please run this installation process on any **Ubuntu 20.4 LTS** or above.

### Preparations
1. Install curl `sudo apt update & sudo apt -y install curl`
2. Install the **terraform cli** by following [this](https://learn.hashicorp.com/tutorials/terraform/install-cli) tutorial from HashiCorp
2. Clone [this](https://github.com/Stinktopf/IntServ10/) repository `git clone https://github.com/Stinktopf/IntServ10/` into a new folder

### Configurations
1. Change the directory to the openstack folder inside the repository `cd <your-folder>/opentack/`
2. Open the file terraform.tfvars `vim terraform.tfvars` or `nano terraform.tfvars`
3. Fill in your information
4. Save and return to the cli

### Terraform Rancher on OpenStack
1. Run `terraform init`
2. Run `terraform apply --auto-approve`
3. After 4 - 6 minutes, the setup should terminate with a admin auth error, which indicates, that everything is working fine
4. If you want to destroy everything you just created run `terraform destroy --auto-approve`

### Access Rancher
1. Open your openstack and search for the floating-ip of your rancher server
2. SSH into your rancher server instance, by using the key which you provided in the configuration step
3. Run `sudo docker ps` and remember your container id
4. Run `sudo docker logs <container-id> 2>&1 | grep "Bootstrap Password:"` and copy the password
5. Open `https://<floating-ip-of-your-rancher-server>` in your browser
6. Insert the password which you obtained with SSH
7. Change the password for Rancher

### Creating a Node template

### Creating a RKE template

### Starting your first Kubernetes cluster

### Setup Longhorn as storage provider 

### Setup Prometheus and Grafana for monitoring