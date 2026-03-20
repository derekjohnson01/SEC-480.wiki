## Goal of the lab
<p>Configure a vyos firewall using a ansible playbook where the user sets the vyos password and it copies over a vyos config with two configurable IP addresses for two interfaces along with other minimal vyos configuration like NAT and routing.</p>

### Initial configuration and gathering user input.
```
---
- name: Configure VyOS FW-Blue1
  hosts: fw-blue1
  gather_facts: false
  vars_prompt:
    - name: vyos_password
      prompt: "Enter the new VyOS password"
      private: true
      confirm: true

  vars:
    wan_ip: "10.0.17.200"
    lan_ip: "10.0.5.2"

  tasks:
    - name: Generate SHA-512 password hash
      delegate_to: localhost
      ansible.builtin.set_fact:
        password_hash: "{{ vyos_password | password_hash('sha512') }}"
```

### Deploying jinja template to Vyos end point
```
- name: Deploy config.boot from Jinja2 template
      ansible.builtin.template:
        src: config.boot.j2
        dest: /config/config.boot
```

### Restart the host
```
- name: Reboot VyOS to apply configuration
      ansible.builtin.shell: nohup bash -c "sleep 2 && reboot" &
      async: 0
      poll: 0
```

### Polling for ssh to be back up
```
name: Wait for VyOS to come back online
      delegate_to: localhost
      ansible.builtin.wait_for:
        host: "{{ ansible_host }}"
        port: 22
        delay: 10
        timeout: 300
        state: started
```
<p>This is a really important part of the playbook because it allows ansible to not fail while the system is restarting by polling the ssh service on the host on port 22.</p>
