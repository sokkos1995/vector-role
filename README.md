# Ansible Role: vector-role

Installs [Vector](https://vector.dev/) from a `.deb` package and deploys a YAML configuration (typically to ship logs into ClickHouse).

## Requirements

- Target OS: Ubuntu (apt / deb)
- Network access to Vector package mirror
- ClickHouse reachable from the Vector host (for the sink)

## Role Variables

### Defaults (`defaults/main.yml`) — override these

| Variable | Default | Description |
|----------|---------|-------------|
| `vector_version` | `0.21.2` | Vector package version |
| `vector_url` | `https://packages.timber.io/vector/{{ vector_version }}/vector_{{ vector_version }}-1_amd64.deb` | Full URL of the `.deb` |
| `vector_deb_path` | `./vector.deb` | Download path on the remote host |
| `vector_config_path` | `vector.yml` | Path where config is rendered |
| `vector_config` | see below | Vector config dict (sources + sinks) |

Default `vector_config`:

```yaml
vector_config:
  sources:
    our_log:
      type: file
      ignore_older_secs: 600
      include:
        - /home/ubuntu/logs/*.log
      read_from: beginning
  sinks:
    to_clickhouse:
      type: clickhouse
      inputs:
        - our_log
      database: logs
      endpoint: "http://127.0.0.1:8123"
      table: my_table
      compression: gzip
      healthcheck: false
      skip_unknown_fields: true
```

In a multi-host inventory override the ClickHouse endpoint, for example:

```yaml
vector_config:
  sinks:
    to_clickhouse:
      endpoint: "http://{{ hostvars['clickhouse-01'].ansible_host }}:8123"
```

### Vars (`vars/main.yml`) — role internals

| Variable | Default | Description |
|----------|---------|-------------|
| `vector_package_mode` | `0644` | File mode for downloaded `.deb` |
| `vector_config_mode` | `0644` | File mode for config |

## Dependencies

None.

## Example Playbook

```yaml
- name: Install Vector
  hosts: vector
  roles:
    - role: vector-role
      vars:
        vector_version: "0.21.2"
        vector_config:
          sources:
            our_log:
              type: file
              include:
                - /home/ubuntu/logs/*.log
              read_from: beginning
          sinks:
            to_clickhouse:
              type: clickhouse
              inputs: [our_log]
              database: logs
              endpoint: "http://{{ hostvars['clickhouse-01'].ansible_host }}:8123"
              table: my_table
              compression: gzip
              healthcheck: false
              skip_unknown_fields: true
```

## License

MIT
