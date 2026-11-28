### Create Proxmox VM machines if necessary
## Prepare VM tempalate

    ansible-playbook proxmox/create_vm_template.yml

## Create VMs

    ansible-playbook proxmox/create_vm.yml

## License

This is free software under the terms of the MIT license (check the
[COPYING file](/COPYING) included in this package).    