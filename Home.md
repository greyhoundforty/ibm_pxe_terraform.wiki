## Getting Started

## Generate an SSH Key
If you don't already have an SSH key generated, you will need to create one. The SSH key will be used to authenticate with our PXE instance for Ansible communication. 

```
ssh-keygen -o -t rsa -b 4096
```

## Clone the repository

```
git clone https://github.com/greyhoundforty/ibm_pxe_terraform.git
cd ibm_pxe_terraform
```

## Update `install.yml` with your SSH Key
Replace `your_public_ssh_key_here` with your Public SSH Key 

```
nano/vi install.yml
```

## Configuring the provider
Copy the credentials template file and update it with your IBM Cloud details. More information about provider variables can be found [here](https://ibm-cloud.github.io/tf-ibm-docs/#authentication).

```
cp credentials.tfvars.tpl credentials.tfvars
```

### Initialize Terraform
Run the `terraform init` command to initialize the directory containing your Terraform files. 

```
terraform init
```

## Create the initial Terraform plan
The [plan](https://www.terraform.io/docs/commands/plan.html) command is used create an execution plan based on your Terraform files. 

```
terraform plan -var-file='./credentials.tfvars' -out project.tfplan
```

If everything is configured correctly you should see a bunch of output that looks like this:

```
  + ibm_compute_vm_instance.pxe_server
      id:                           <computed>
      block_storage_ids.#:          <computed>
      cores:                        <computed>
      datacenter:                   "wdc06"
      disks.#:                      <computed>
      domain:                       "cdetesting.com"
      file_storage_ids.#:           <computed>
      flavor_key_name:              "B1_8X16X100"
      hostname:                     "pxewdc06"
      hourly_billing:               "true"
      ip_address_id:                <computed>
      ip_address_id_private:        <computed>
      ipv4_address:                 <computed>
      ipv4_address_private:         <computed>
      ipv6_address:                 <computed>
      ipv6_address_id:              <computed>
      ipv6_enabled:                 "false"
      ipv6_static_enabled:          "false"
      local_disk:                   "false"
      memory:                       <computed>
      network_speed:                "1000"
      os_reference_code:            "UBUNTU_16_64"
      private_interface_id:         <computed>
      <yada yada yada>
```

## Deploy your infrastructure
With our plan created we can now get to the task at hand of actual deploying infrastructure assets. 

```
terraform apply project.tfplan
```

## Run Ansible Playbooks 

```
ansible-playbook -i Hosts/inventory.env Playbooks/deploy-environment.yml
```