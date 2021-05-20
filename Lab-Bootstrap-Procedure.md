1. Install Proxmox on the host machine
1. Run the PVE playbook (`./playbooks/pve.yml`) to initialize the lab infrastructure
1. Create the networking VM using the below VM Creation Procedure
    * Use "net" as the VM name
    * Add `vmbr1` (the LAN bridge) to the VM
    * Configure the started VM with `./playbooks/net.yml`.

## VM Creation Procedure
1. Clone the target VM, choosing the desired name
1. Customize the VM hardware as required
1. Start the VM
1. Log in using `mleone@debian` (the default hostname)
1. Run `sudo updateVmHostname <vmName>`
1. Execute any requisite Ansible playbooks.