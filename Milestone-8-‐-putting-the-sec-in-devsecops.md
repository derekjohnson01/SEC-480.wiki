# Wazuh server and client Ansible Playbook Documentation

## wazuh-single.yml

This playbook deploys all Wazuh central components (Indexer, Manager, Filebeat, and Dashboard) on a single host. It has two plays.

### Play 1: Certificate Generation

```yaml
- hosts: aio
```

Targets the `aio` host group from the inventory file. This is the server that will run all Wazuh components.

```yaml
  roles:
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/wazuh-indexer
      perform_installation: false
```

Runs the Wazuh indexer role but skips the actual installation. With `perform_installation: false`, the role only generates the TLS certificates that all Wazuh components need for encrypted communication.

```yaml
  become: no
```

Certificate generation doesn't need root privileges, so privilege escalation is turned off for this play.

```yaml
  vars:
    indexer_node_master: true
    instances:
      node1:
        name: node-1
        ip: 127.0.0.1
        role: indexer
```

`indexer_node_master: true` makes this node responsible for generating certificates. The `instances` block defines which nodes need certificates. Since this is a single-node deployment, there's only one entry. The `name` field (`node-1`) must match the indexer node name used during installation. The IP is `127.0.0.1` because everything runs on the same machine.

```yaml
  tags:
    - generate-certs
```

Tags this play so you can run it independently with `--tags generate-certs` if you ever need to regenerate certificates without reinstalling.

---

### Play 2: Install All Components

```yaml
- hosts: aio
  become: yes
  become_user: root
```

Targets the same `aio` host. This time privilege escalation is enabled because installing packages and configuring services requires root.

```yaml
  roles:
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/wazuh-indexer
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/ansible-wazuh-manager
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/ansible-filebeat-oss
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/wazuh-dashboard
```

Installs four components in order. The **Wazuh Indexer** is the OpenSearch-based search engine that stores all security data. The **Wazuh Manager** is the core server that receives agent data, processes rules, and generates alerts. **Filebeat OSS** ships alerts from the Manager to the Indexer. The **Wazuh Dashboard** is the web UI for viewing alerts and managing the environment.

```yaml
  vars:
    single_node: true
    minimum_master_nodes: 1
    indexer_node_master: true
    indexer_network_host: 127.0.0.1
```

`single_node: true` disables multi-node cluster features since everything is on one host. `minimum_master_nodes: 1` sets the quorum to 1 (only matters in multi-node clusters but must be set). `indexer_network_host: 127.0.0.1` binds the indexer to localhost since all components are local.

```yaml
    filebeat_node_name: node-1
    filebeat_output_indexer_hosts:
      - 127.0.0.1
```

Sets Filebeat's node name to `node-1`, which must match the certificate CN from Play 1. `filebeat_output_indexer_hosts` tells Filebeat where to send data — localhost, since the indexer is on the same machine.

```yaml
    instances:
      node1:
        name: node-1
        ip: 127.0.0.1
        role: indexer
```

Repeats the instance definition from Play 1 so the installation knows which certificates belong to this node.

```yaml
    ansible_shell_allow_world_readable_temp: true
```

Prevents Ansible from erroring out when temp files are created with world-readable permissions. The Wazuh dashboard role requires this setting.

---

## wazuh-client.yml

This playbook installs the Wazuh agent on endpoints and registers them with the manager.

```yaml
- hosts: wazuh-agents
  become: yes
  become_user: root
```

Targets all hosts in the `wazuh-agents` inventory group. These are the endpoints you want monitored. Agent installation requires root, so privilege escalation is enabled.

```yaml
  roles:
    - role: /etc/ansible/roles/wazuh-ansible/roles/wazuh/ansible-wazuh-agent
```

Installs the Wazuh Agent, a lightweight daemon that collects logs, monitors file integrity, runs security assessments, and forwards everything to the Wazuh Manager.

```yaml
  vars:
    wazuh_managers:
      - address: 10.0.5.30
        port: 1514
        protocol: tcp
```

Tells the agent where to find the Wazuh Manager. `address` is the manager's IP. `port: 1514` is the default port for agent-to-manager encrypted event data. `protocol: tcp` is recommended over UDP for reliable delivery.

```yaml
        api_port: 55000
        api_proto: 'https'
        api_user: wazuh
```

Connection details for the Wazuh Manager REST API, which handles agent registration. The API listens on port 55000 over HTTPS, and `wazuh` is the default API user.

```yaml
        max_retries: 5
        retry_interval: 5
```

If the agent can't reach the manager on the first attempt, it will retry up to 5 times, waiting 5 seconds between each attempt.