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

### Creating a Node template

### Creating a RKE template

### Starting your first Kubernetes cluster

### Setup Longhorn as storage provider 

### Setup Prometheus and Grafana for monitoring