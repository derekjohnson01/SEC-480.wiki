## Ansible playbook commands
```
# DHCP config on fw-blue1
ansible-playbook -i hosts.yml dhcp_blue.yml

# Provision Rocky VMs
ansible-playbook -i hosts2.yml configure_rocky.yml --ask-become-pass

# Revert Rocky VMs back to DHCP
ansible-playbook -i hosts2.yml revert_rocky.yml

# Provision Ubuntu VMs
ansible-playbook -i ubuntu-hosts.yml configure_ubuntu.yml --ask-become-pass

# VyOS config deployment
ansible-playbook -i hosts.yml vyos_config.yml
```
## Ansible utility commands
```
# Install required collections
ansible-galaxy collection install vyos.vyos
ansible-galaxy collection install ansible.netcommon

# Test connectivity to hosts
ansible -i hosts2.yml all -m ping
```
## SSH key distribution
```
ssh-copy-id -i ~/.ssh/ansible_key derek@<host ip>
```
## vyos commands
```
configure
set protocols static route 10.0.5.0/24 next-hop 10.0.17.200
commit
save
show ip route
show dhcp server leases
```
## Ansible modules used in playbook
* vyos.vyos.vyos_config - push vyos config lines
* vyos.vyos.vyos_command - run vyos show command
* authorized_key - deploy ssh pub key
* copy - drop files like sudoers and netplan
* hostname - set system hostname
* lineinfile - edit /etc/hosts
* shell - run nmcli and netplan commands
* template - deploy Jinja2 templates
* debug - print output for verification

## Verification commands on host
```
hostname
ip addr show
sudo whoami
cat ~/.ssh/authorized_keys
```

## Ubuntu netplan commands
```
sudo netplan apply
cat /etc/netplan/00-installer-config.yaml
```

