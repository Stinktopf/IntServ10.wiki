# Setup JupyterHub on OpenStack

## Setup Rancher
### Prerequisites
Please run this installation process on **Ubuntu 20.4 LTS** or above.

### Preparation
1. Install Curl:
```
sudo apt update & sudo apt -y install curl
```
2. Install the **terraform CLI** by following [this](https://learn.hashicorp.com/tutorials/terraform/install-cli) tutorial from HashiCorp.
2. Clone [this](https://github.com/Stinktopf/IntServ10/) repository into a new folder:
```
git clone https://github.com/Stinktopf/IntServ10.git
```

### Configuration
1. Change the directory to the openstack folder inside the repository `cd <your-folder>/openstack/`.
2. Open the file terraform.tfvars `vim terraform.tfvars` or `nano terraform.tfvars`.
3. Fill in your information and make sure, that the security group rules in `secgroups.tf` **do not endanger your network security**❗
4. Save and return to the CLI.

### Terraform Rancher on OpenStack
1. Initialize the terraform project:
```
terraform init
```
2. Deploy the terraform project:
```
terraform apply --auto-approve
```
3. After 4 - 6 minutes, the setup should terminate with a admin authentication error, which indicates, that everything is working fine. 🤡
4. If you want to undo everything you just done, run: `terraform destroy --auto-approve`.

### Access Rancher
1. Open your openstack and search for the floating-ip of your rancher server.
2. SSH into your rancher server instance, by using the key which you provided in the configuration step.
3. Obtain your rancher container-id with:
```
sudo docker ps
```
4. Insert the container-id into the following command to obtain the password for rancher:
```
sudo docker logs <container-id> 2>&1 | grep "Bootstrap Password:"
```
5. Please insert the floating-ip of your rancher-server into the following url and open it in your browser: 
```
https://<floating-ip-of-your-rancher-server>
```

6. Insert the password.
7. Change the password.

### Enable the OpenStack driver
Activate the OpenStack Node Driver under `Cluster Management > Drivers > Node Drivers > OpenStack`.

### Creating a Node template
1. Create a new Node Template under `Cluster Management > RKE1 Configuration > Node Templates > Add Template > OpenStack`.
2. Open your OpenStack and download the `clouds.yaml` file under `API Access > Donwload OpenStack RC File Button`
3. If you want to setup the monitoring later on, create a template with a flavor which has at least 6 cores and 8Gi RAM in the next step.
4. Fill in the following information, name the template and save:
```yaml
Parameter: <Value> # Example (... implies a shortening, you have to write the full text)

authURL: <authentication-url-from-the-coulds.yaml-file> # http://localhost:5000/v3
availabilityZone: <availability-zone> # nova
domainName: <domain-name> # Default
falvorName: <flavor-name> # m1.large
floatingipPool: <floating-ip-pool> # public1
imageId: <image-id> # 75e7bc17-...-fcf2cd114d60
ipVersion: <ip-version> # 4
keypairName: <keypair-name-from-openstack> # RancherKeypair
netname: <net-name> # demo-demo (use the net in which your rancher server operates)
password: <tenant-password> # NGcmaTHoRNrybhs9 (use the password of your openstack project)
privateKeyFile: <ssh-private-key> # -----BEGI...VATE KEY----- (use the key file from @keypairName)
region: <region-name> # RegionOne
secGroups: <sec-groups-name> # demo-demo (use the security group of your rancher server)
sshPort: <ssh-port> # 22
sshUser: <ssh-username> # ubuntu (specific to your image)
tenantDomainName: <project-domain-name> # Default
tenantName: <tenant-name> # IntServ10
userDomainName: <user-domain-name> # Default
username: <username> # IntServ10
volumeSize: 0
```

### Creating a RKE template
1. Create a new RKE Template under `Cluster Management > RKE1 Configuration > RKE Templates > Add Template`.
2. Name it.
3. Click on `Edit as YAML` and insert the following under `rancher_kubernetes_engine_config` (only the auth url needs `'...'`):
```yaml
cloud_provider:
    name: openstack
    openstackCloudProvider:
      block_storage:
        bs-version: v2
        ignore-volume-az: true
        trust-device-path: false
      global:
        auth-url: '<auth-url>' # http://localhost:5000/v3 (the '...' are necesarry)
        domain-name: <domain-name> # Default
        tenant-id: <project-id> # 524...b41
        username: <username> # IntServ10
        password: <password> # NGcmaTHoRNrybhs9
      load_balancer:
        create-monitor: false
        floating-network-id: <floating-network-id> # c5ed0f0a-...-0c1944573650 (external net)
        lb-version: v2
        manage-security-groups: true
        monitor-max-retries: 0
        subnet-id: <subnet-id> # a53788a0-...-4929168afef7 (use the id of the subnet of a network)
        use-octavia: true # true if your openstack uses octavia load-balancers
      metadata:
        request-timeout: 0
```
4. Scroll down to `Kubernetes Options` and set the network provider to `Flannel`.
5. Save.

### Start your first Kubernetes cluster
1. Open `Cluster Management > Create Button > OpenStack`
2. Give your cluster a name.
3. Give your pod a name and for the sake of testing it, check `etcd`, `Control Plane` and `Worker`.
4. Choose your node template.
5. Under `Cluster Options` check `Use an existing RKE Template and revision` and choose your RKE template.
6. Create the Cluster.

If your cluster is stuck in SSH authentication, check if you inserted the correct DNS Server in the terraform files and if you provided the correct SSH username and private key to your cluster. If your cluster can not connect to the other clients check if the security group opens the [right](https://rancher.com/docs/rancher/v2.5/en/installation/requirements/ports/) ports.

## Setup Longhorn as storage provider 
1. Open `Cluster > Projects/Namespaces`
2. Create a new project called `Storage`
3. Click on `Cluster Tools`
4. Install Longhorn in the "Storage"-project
5. Longhorn is now your standard storage provider and you can access the UI in the `Longhorn`-menu.

## Setup Prometheus and Grafana for monitoring
1. Open `Cluster > Projects/Namespaces`
2. Create a new project called `Monitoring`
3. Click on `Cluster Tools`
4. Install Monitoring in the "Monitoring"-project
5. Monitoring is now enabled and you can access the UI in the `Monitoring`-menu.