---
source-path: site-modules/profile_haproxy
---

# Migration Plan: profile_haproxy

**TLDR**: This module configures HAProxy as a load balancer with dynamic backend discovery via PuppetDB. It installs HAProxy (version 2.4.0), manages users/groups, deploys the main configuration from ERB templates, creates per-backend configuration files from EPP templates, sets up firewall rules (firewalld/ufw/none), configures systemd overrides, and optionally enables PuppetDB-based service discovery to automatically add web servers and API servers as backends. The module supports SSL termination, statistics interface, session persistence with stick tables, and datacenter-specific backend IP addressing.

## Service Type and Instances

**Service Type**: Load Balancer (HAProxy)

**Configured Instances**:
- **haproxy service**: Main load balancer daemon
  - Location/Path: /usr/sbin/haproxy
  - Port/Socket: 80 (HTTP), 443 (HTTPS if SSL enabled), 9000 (stats interface - port varies by node)
  - Key Config: Manages multiple backends with dynamic server discovery

**Backend Instances** (deep-merged across hierarchy):
- **webservers**: Round-robin load balancer for web tier
  - Servers: web1 (192.168.1.11), web2 (192.168.1.12), web3 (192.168.1.13) - datacenter dc1_fra overrides to 10.100.1.11, 10.100.1.12, 10.100.1.13 with -fra suffix
  - Port: 8080
  - Balance: roundrobin
  - Health: httpchk GET /health
  
- **api**: Least-connection load balancer for API tier
  - Servers: api1 (192.168.1.21), api2 (192.168.1.22) - datacenter dc1_fra overrides to 10.100.1.21, 10.100.1.22 with -fra suffix; node lb01.fra.example.com sets api1-fra weight to 200
  - Port: 9090
  - Balance: leastconn
  - Health: httpchk GET /api/health

- **internal_monitoring**: Prometheus monitoring endpoint (cluster haproxy_prod_fra only)
  - Servers: prometheus (10.100.2.10)
  - Port: 9090
  - Balance: roundrobin

## File Structure

**Manifests** (execution tree order):
```
site-modules/profile_haproxy/manifests/init.pp
site-modules/profile_haproxy/manifests/install.pp
site-modules/profile_haproxy/manifests/config.pp
site-modules/profile_haproxy/manifests/service.pp
site-modules/profile_haproxy/manifests/firewall.pp
site-modules/profile_haproxy/manifests/discover.pp
```

**Templates**:
```
site-modules/profile_haproxy/templates/haproxy.cfg.erb
site-modules/profile_haproxy/templates/backend.conf.epp
```

**Hiera Data** (module-level):
```
site-modules/profile_haproxy/data/common.yaml
site-modules/profile_haproxy/data/os/RedHat.yaml
site-modules/profile_haproxy/data/os/Debian.yaml
site-modules/profile_haproxy/data/environment/production.yaml
site-modules/profile_haproxy/data/environment/staging.yaml
site-modules/profile_haproxy/data/datacenter/dc1_fra.yaml
site-modules/profile_haproxy/data/cluster/haproxy_prod_fra.yaml
site-modules/profile_haproxy/data/nodes/lb01.fra.example.com.yaml
```

**Hiera Data** (environment-level - HIGHEST PRIORITY):
```
data/common.yaml
```

**Custom Facts**:
```
site-modules/profile_haproxy/lib/facter/haproxy_version.rb
```

**External Dependencies**:
```
migration-dependencies/stdlib/
migration-dependencies/concat/
migration-dependencies/firewall/
```

## Module Explanation

The module performs operations in this order:

### Entry Point: role::haproxy

1. **role::haproxy** (`site-modules/role/manifests/haproxy.pp`):
   - **Conditional**: if `$facts['kernel'].downcase == 'linux'`
     - `exec 'default'` → placeholder/no-op resource
   - `contain ::profile::base::base`
   - `contain ::profile::loadbalancer::haproxy`
   - **Ordering**: `Class['::profile::base::base'] -> Class['::profile::loadbalancer::haproxy']`

### Base Profile

2. **profile::base::base** (`site-modules/profile/manifests/base/base.pp`):
   - **Conditional**: if `$manage_utils == true`
     - `contain base_utils`
   - **Conditional**: if `$manage_ntp == true` and `$facts['kernel'] == 'Linux'`
     - `package 'chrony'` → ensure: `present`
     - `service 'chronyd'` → ensure: `running`, enable: `true`
   - **Conditional**: if `$manage_syslog == true` and `$facts['kernel'] == 'Linux'`
     - `package 'rsyslog'` → ensure: `present`
     - `service 'rsyslog'` → ensure: `running`, enable: `true`

3. **base_utils** (`site-modules/base_utils/manifests/init.pp`):
   - **Conditional**: if `$manage_motd == true`
     - `file '/etc/motd'` → content from motd template
   - **Iterations**: `$utility_packages.each` — typical packages include vim, curl, wget, htop, net-tools
     - `package 'vim'` → ensure: `present`
     - `package 'curl'` → ensure: `present`
     - `package 'wget'` → ensure: `present`
     - `package 'htop'` → ensure: `present`
     - `package 'net-tools'` → ensure: `present`

### HAProxy Profile Wrapper

4. **profile::loadbalancer::haproxy** (`site-modules/profile/manifests/loadbalancer/haproxy.pp`):
   - `contain profile_haproxy`
   - Uses `fact('environment')` to determine environment context

### Main HAProxy Class

5. **profile_haproxy** (`site-modules/profile_haproxy/manifests/init.pp`):
   - Sets class parameters from Hiera (25 parameters total)
   - `contain profile_haproxy::install`
   - `contain profile_haproxy::config`
   - `contain profile_haproxy::service`
   - `contain profile_haproxy::firewall`
   - **Conditional**: if `$discovery_enabled == false` (default)
     - **Ordering**: `Class['profile_haproxy::install'] -> Class['profile_haproxy::config'] ~> Class['profile_haproxy::service']`
   - **Conditional**: if `$discovery_enabled == true`
     - `contain profile_haproxy::discover`
     - **Ordering**: `Class['profile_haproxy::install'] -> Class['profile_haproxy::config'] -> Class['profile_haproxy::discover'] ~> Class['profile_haproxy::service']`

### Installation Phase

6. **profile_haproxy::install** (`site-modules/profile_haproxy/manifests/install.pp`):
   - `package 'haproxy'` → ensure: `present`
   - **Conditional**: if `!empty($extra_packages)` → Loop runs 0 times (environment-level common.yaml sets `extra_packages: []`)
   - `group 'haproxy'` → ensure: `present`
   - `user 'haproxy'` → ensure: `present`, gid: `haproxy`, shell: `/sbin/nologin`, home: `/var/lib/haproxy`, system: `true`
   - `file '/etc/haproxy'` → ensure: `directory`, owner: `root`, group: `root`, mode: `0755`
   - `file '/etc/haproxy/conf.d'` → ensure: `directory`, owner: `root`, group: `root`, mode: `0755`
   - `file '/var/lib/haproxy'` → ensure: `directory`, owner: `haproxy`, group: `haproxy`, mode: `0755`
   - **Conditional**: if `$selinux_enabled == true` (RedHat OS)
     - `exec 'haproxy_selinux_connect'` → command: `/usr/sbin/setsebool -P haproxy_connect_any 1`, unless: `/usr/sbin/getsebool haproxy_connect_any | grep 'on'`

### Configuration Phase

7. **profile_haproxy::config** (`site-modules/profile_haproxy/manifests/config.pp`):
   - `file '/etc/haproxy/haproxy.cfg'` (template `haproxy.cfg.erb`) → owner: `root`, group: `root`, mode: `0644`
     - **Variables**: log_server, log_facility, log_level, global_maxconn, user, group, ssl_enabled, ssl_ciphers, ssl_min_version, connect_timeout, client_timeout, server_timeout, retries, stats_enabled, stats_port, stats_uri, stats_user, stats_password, backends
   - **Iterations**: `$backends.each` — runs 2 times (common), 3 times (cluster haproxy_prod_fra)
     - **webservers**:
       - `file '/etc/haproxy/conf.d/webservers.cfg'` (template `backend.conf.epp`) → mode: `0644`
       - Passes: backend_name=`webservers`, balance=`roundrobin`, port=`8080`, servers (hash with name, address, weight), health_check=`httpchk GET /health`, health_interval=`5s`, ssl_enabled=`false`
     - **api**:
       - `file '/etc/haproxy/conf.d/api.cfg'` (template `backend.conf.epp`) → mode: `0644`
       - Passes: backend_name=`api`, balance=`leastconn`, port=`9090`, servers (hash with name, address, weight), health_check=`httpchk GET /api/health`, health_interval=`10s`, ssl_enabled=`false`
     - **internal_monitoring** (cluster haproxy_prod_fra only):
       - `file '/etc/haproxy/conf.d/internal_monitoring.cfg'` (template `backend.conf.epp`) → mode: `0644`
       - Passes: backend_name=`internal_monitoring`, balance=`roundrobin`, port=`9090`, servers=[{name: prometheus, address: 10.100.2.10, weight: 100}], health_check=`httpchk GET /metrics`, health_interval=`30s`, ssl_enabled=`false`
   - `file '/etc/haproxy/errors'` → ensure: `directory`, owner: `root`, group: `root`, mode: `0755`
   - **Iterations**: `['503', '408'].each` — runs 2 times
     - **503**:
       - `file '/etc/haproxy/errors/503.http'` → content: HTTP error page, mode: `0644`
     - **408**:
       - `file '/etc/haproxy/errors/408.http'` → content: HTTP error page, mode: `0644`
   - **Conditional**: if `$stick_table_enabled == false` (environment override) — skips stick tables configuration file
   - **Notifies**: `file[haproxy.cfg] ~> service[haproxy]`, `file[webservers.cfg] ~> service[haproxy]`, `file[api.cfg] ~> service[haproxy]`

### Service Phase

8. **profile_haproxy::service** (`site-modules/profile_haproxy/manifests/service.pp`):
   - `file '/etc/systemd/system/haproxy.service.d'` → ensure: `directory`, owner: `root`, group: `root`, mode: `0755`
   - `file '/etc/systemd/system/haproxy.service.d/override.conf'` → content: systemd overrides (LimitNOFILE=65536, Restart=on-failure), mode: `0644`
   - `exec 'haproxy_systemd_reload'` → command: `/usr/bin/systemctl daemon-reload`, refreshonly: `true`, subscribe: `file[override.conf]`
   - `exec 'haproxy_config_check'` → command: `/usr/sbin/haproxy -c -f /etc/haproxy/haproxy.cfg`, refreshonly: `true`, subscribe: `file[haproxy.cfg]`
   - `service 'haproxy'` → ensure: `running`, enable: `true`, hasstatus: `true`, hasrestart: `true`, subscribe: `exec[haproxy_config_check]`
   - `file '/etc/logrotate.d/haproxy'` → content: logrotate configuration (daily, rotate 7, compress), mode: `0644`

### Firewall Phase

9. **profile_haproxy::firewall** (`site-modules/profile_haproxy/manifests/firewall.pp`):
   - **Conditional**: case `$firewall_provider` → value: `none` (environment override)
     - **Branch 'none'**: Firewall management disabled, no resources created

### Discovery Phase (Conditional)

10. **profile_haproxy::discover** (`site-modules/profile_haproxy/manifests/discover.pp`):
    - **Conditional**: if `$discovery_enabled == false` (default) → Class not included
    - If enabled:
      - **Exported resource**: `@@haproxy::balancermember[$facts['networking']['fqdn']]` → listening_service: `webservers`, server_names: `$facts['networking']['fqdn']`, ipaddresses: `$facts['networking']['ip']`, ports: `8080`, options: `check`
      - **Collector**: `<<| Haproxy::Balancermember <| listening_service == 'webservers' |> |>>`
      - **PuppetDB Query**: Queries for nodes with `Class['Profile::App_server']` in same puppet_environment
      - **Iterations**: `$app_servers.each` — dynamically iterates over PuppetDB query results

## Variables

**Variable Flow Summary**: 32 variables across 9 Hiera levels (8 module-level + 1 environment-level)

### Variable Definitions

**Environment-level L4 (common) - data/common.yaml - HIGHEST PRIORITY**

Migration note: These environment-level overrides take precedence over all module-level settings and affect all nodes globally.

- `profile_haproxy::package_name`: `haproxy` (type: string)
- `profile_haproxy::stats_password`: `test-haproxy-password` (type: string) — **SECURITY ISSUE**: plain text, overrides encrypted module-level value
- `profile_haproxy::firewall_provider`: `none` (type: string)
- `profile_haproxy::extra_packages`: `[]` (type: array)
- `profile_haproxy::ssl_enabled`: `false` (type: boolean)
- `profile_haproxy::stick_table_enabled`: `false` (type: boolean)

**Module-level L21 (common) - site-modules/profile_haproxy/data/common.yaml**

Migration note: Base defaults for all nodes, lowest priority within module hierarchy.

- `profile_haproxy::package_name`: `haproxy` (type: string)
- `profile_haproxy::config_dir`: `/etc/haproxy` (type: string)
- `profile_haproxy::config_file`: `/etc/haproxy/haproxy.cfg` (type: string)
- `profile_haproxy::service_name`: `haproxy` (type: string)
- `profile_haproxy::user`: `haproxy` (type: string)
- `profile_haproxy::group`: `haproxy` (type: string)
- `profile_haproxy::stats_enabled`: `true` (type: boolean)
- `profile_haproxy::stats_port`: `9000` (type: integer)
- `profile_haproxy::stats_uri`: `/stats` (type: string)
- `profile_haproxy::stats_user`: `admin` (type: string)
- `profile_haproxy::stats_password`: `ENC[PKCS7,...]` (type: string) — eyaml encrypted
- `profile_haproxy::global_maxconn`: `4096` (type: integer)
- `profile_haproxy::client_timeout`: `30s` (type: string)
- `profile_haproxy::server_timeout`: `30s` (type: string)
- `profile_haproxy::connect_timeout`: `10s` (type: string)
- `profile_haproxy::retries`: `3` (type: integer)
- `profile_haproxy::ssl_enabled`: `false` (type: boolean)
- `profile_haproxy::ssl_cert_path`: `/etc/haproxy/certs` (type: string)
- `profile_haproxy::ssl_key_path`: `/etc/haproxy/private` (type: string)
- `profile_haproxy::ssl_ciphers`: `ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:...` (type: string)
- `profile_haproxy::ssl_min_version`: `TLSv1.2` (type: string)
- `profile_haproxy::log_server`: `127.0.0.1` (type: string)
- `profile_haproxy::log_facility`: `local0` (type: string)
- `profile_haproxy::log_level`: `info` (type: string)
- `profile_haproxy::backends`: (type: hash)

**Module-level L17 (OS family) - site-modules/profile_haproxy/data/os/RedHat.yaml**

Migration note: OS-specific variables for RedHat family, loaded conditionally based on OS family.

- `profile_haproxy::package_name`: `haproxy` (type: string)
- `profile_haproxy::config_dir`: `/etc/haproxy` (type: string)
- `profile_haproxy::firewall_provider`: `firewalld` (type: string)
- `profile_haproxy::firewall_zone`: `public` (type: string)
- `profile_haproxy::extra_packages`: `[haproxy-systemd-wrapper, policycoreutils-python-utils]` (type: array)
- `profile_haproxy::selinux_enabled`: `true` (type: boolean)

**Module-level L17 (OS family) - site-modules/profile_haproxy/data/os/Debian.yaml**

Migration note: OS-specific variables for Debian family, loaded conditionally based on OS family.

- `profile_haproxy::package_name`: `haproxy` (type: string)
- `profile_haproxy::config_dir`: `/etc/haproxy` (type: string)
- `profile_haproxy::firewall_provider`: `ufw` (type: string)
- `profile_haproxy::extra_packages`: `[hatop]` (type: array)
- `profile_haproxy::selinux_enabled`: `false` (type: boolean)

**Module-level L11 (datacenter) - site-modules/profile_haproxy/data/datacenter/dc1_fra.yaml**

Migration note: Datacenter-specific variables for Frankfurt datacenter, overrides default IPs and syslog server.

- `profile_haproxy::log_server`: `10.100.1.50` (type: string)
- `profile_haproxy::ntp_servers`: `[10.100.1.1, 10.100.1.2]` (type: array)
- `profile_haproxy::backends`: (type: hash) — deep merged with common.yaml

**Module-level L9 (environment) - site-modules/profile_haproxy/data/environment/production.yaml**

Migration note: Production environment overrides, sets higher resource limits and disables debug features.

- `profile_haproxy::global_maxconn`: `16384` (type: integer)
- `profile_haproxy::ssl_enabled`: `true` (type: boolean)
- `profile_haproxy::log_level`: `warning` (type: string)
- `profile_haproxy::client_timeout`: `60s` (type: string)
- `profile_haproxy::server_timeout`: `60s` (type: string)
- `profile_haproxy::stats_enabled`: `false` (type: boolean)
- `profile_haproxy::stick_table_enabled`: `true` (type: boolean)
- `profile_haproxy::stick_table_size`: `200k` (type: string)
- `profile_haproxy::stick_table_expire`: `30m` (type: string)
- `profile_haproxy::connect_timeout`: `30s` (type: string)

**Module-level L9 (environment) - site-modules/profile_haproxy/data/environment/staging.yaml**

Migration note: Staging environment overrides, sets lower resource limits and enables debug features.

- `profile_haproxy::global_maxconn`: `2048` (type: integer)
- `profile_haproxy::ssl_enabled`: `false` (type: boolean)
- `profile_haproxy::log_level`: `debug` (type: string)
- `profile_haproxy::stats_enabled`: `true` (type: boolean)
- `profile_haproxy::stick_table_enabled`: `false` (type: boolean)

**Module-level L3 (cluster) - site-modules/profile_haproxy/data/cluster/haproxy_prod_fra.yaml**

Migration note: Cluster-specific overrides for production Frankfurt cluster, adds monitoring backend and strengthens SSL.

- `profile_haproxy::global_maxconn`: `32768` (type: integer)
- `profile_haproxy::ssl_ciphers`: `ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:...` (type: string)
- `profile_haproxy::ssl_min_version`: `TLSv1.3` (type: string)
- `profile_haproxy::backends`: (type: hash) — deep merged, adds internal_monitoring backend

**Module-level L1 (per-node, HIGHEST module priority) - site-modules/profile_haproxy/data/nodes/lb01.fra.example.com.yaml**

Migration note: Node-specific overrides for lb01 node, enables stats on custom port and adjusts backend weights.

- `profile_haproxy::stats_enabled`: `true` (type: boolean)
- `profile_haproxy::stats_port`: `9001` (type: integer)
- `profile_haproxy::backends`: (type: hash) — deep merged, modifies api backend server weights

### Variable Migration Summary

- **Common defaults**: 24 variables from common.yaml (base configuration for all nodes)
- **OS-specific variables**: 6 variables that vary by operating system family (3 RedHat, 3 Debian)
- **Environment-specific variables**: 15 variables that vary by deployment environment (9 production, 5 staging)
- **Datacenter-specific variables**: 3 variables for Frankfurt datacenter
- **Cluster-specific variables**: 4 variables for production Frankfurt cluster
- **Host-specific variables**: 3 variables for individual host lb01.fra.example.com
- **Environment-level overrides**: 6 variables that override all module-level settings globally
- **Encrypted variables**: 1 variable needing secure storage (stats_password - currently plain text in environment-level, should use Ansible Vault)

### Cross-Level Overrides

Variables defined at multiple Hiera levels:

- **profile_haproxy::package_name**: defined at [environment-level common, module-level common, OS RedHat, OS Debian], merge strategy: first (environment-level wins)
- **profile_haproxy::stats_password**: defined at [environment-level common (plain text), module-level common (encrypted)], merge strategy: first (environment-level plain text wins - **SECURITY ISSUE**)
- **profile_haproxy::firewall_provider**: defined at [environment-level common, OS RedHat, OS Debian], merge strategy: first (environment-level 'none' disables OS-specific firewall configs)
- **profile_haproxy::extra_packages**: defined at [environment-level common, OS RedHat, OS Debian], merge strategy: first (environment-level empty array prevents OS-specific package installation)
- **profile_haproxy::ssl_enabled**: defined at [environment-level common, module-level common, production, staging], merge strategy: first (environment-level false overrides production true)
- **profile_haproxy::stick_table_enabled**: defined at [environment-level common, production, staging], merge strategy: first (environment-level false overrides production true)
- **profile_haproxy::global_maxconn**: defined at [module-level common, production, staging, cluster haproxy_prod_fra], merge strategy: first (cluster value 32768 is highest priority within module hierarchy)
- **profile_haproxy::stats_enabled**: defined at [module-level common, production, staging, node lb01], merge strategy: first (node-level takes highest priority within module hierarchy)
- **profile_haproxy::stats_port**: defined at [module-level common, node lb01], merge strategy: first (node-level 9001 overrides common 9000)
- **profile_haproxy::log_server**: defined at [module-level common, datacenter dc1_fra], merge strategy: first (datacenter-specific 10.100.1.50 overrides common 127.0.0.1)
- **profile_haproxy::log_level**: defined at [module-level common, production, staging], merge strategy: first (environment-specific overrides common)
- **profile_haproxy::backends**: defined at [module-level common, datacenter dc1_fra, cluster haproxy_prod_fra, node lb01], merge strategy: deep (all levels merge recursively)

### Merge Strategy Notes

- Variables using `deep` merge: `profile_haproxy::backends` - Hash values are recursively merged across all hierarchy levels (cluster adds internal_monitoring, datacenter changes server IPs, node changes weights)
- Variables using `first` (default): All other variables - First value found wins, no merging

## Custom Types and Providers

### Custom Fact: haproxy_version

**File**: `site-modules/profile_haproxy/lib/facter/haproxy_version.rb`

**Purpose**: Detects installed HAProxy version by executing `haproxy -v` and parsing output

**Parameters**:
- Confined to: `kernel == 'Linux'`
- Returns: Version string in format X.Y.Z (e.g., '2.4.0') or nil if not installed

**Ansible Equivalent**:

Use `ansible.builtin.command` or `shell` module with `haproxy -v 2>/dev/null`, register result and parse with `regex_search` filter. For custom facts, create `/etc/ansible/facts.d/haproxy.fact` executable script returning JSON.

```yaml
- name: Get HAProxy version
  command: haproxy -v
  register: haproxy_version_raw
  changed_when: false
  failed_when: false

- name: Parse HAProxy version
  set_fact:
    haproxy_version: "{{ haproxy_version_raw.stdout | regex_search('version\\s+(\\d+\\.\\d+\\.\\d+)', '\\1') | default([None]) | first }}"
```

## Dependencies

**External module dependencies**:
- `puppetlabs-stdlib` (v9.7.0) — provides standard library functions
- `puppetlabs-concat` (v9.0.2) — file fragment concatenation (not actively used in this module)
- `puppetlabs-firewall` (v8.1.3) — firewall resource types (referenced but not used due to firewall_provider='none')

**System package dependencies**:
- `haproxy` — main load balancer package
- `chrony` — NTP client (from profile::base::base)
- `rsyslog` — system logging (from profile::base::base)
- Utility packages: vim, curl, wget, htop, net-tools (from base_utils)
- **OS-specific packages** (disabled by environment-level override):
  - RedHat: `haproxy-systemd-wrapper`, `policycoreutils-python-utils`
  - Debian: `hatop`, `ufw`

**Service dependencies**:
- **Ordering**: profile::base::base must complete before profile_haproxy
- **Internal ordering**: install → config → service (with notification chain)
- **Service relationships**: 
  - Config files notify service restart
  - Systemd override triggers daemon-reload before service restart
  - Config check exec must succeed before service restart

## Puppet Facts Used

- `$facts['kernel']` — OS kernel name (Linux), used for conditionals in role::haproxy, profile::base::base
- `$facts['kernel'].downcase` — lowercase kernel name for case-insensitive comparison
- `$facts['networking']['fqdn']` — fully qualified domain name, used in discover.pp for exported resource naming and server identification
- `$facts['networking']['ip']` — primary IP address, used in discover.pp for backend server IP
- `$facts['puppet_environment']` — Puppet environment name (production/staging/etc), used in PuppetDB queries to filter nodes
- `fact('environment')` — environment context (alternative syntax), used in profile::loadbalancer::haproxy
- `$selinux_enabled` — SELinux status (from Hiera, OS-specific), determines if SELinux booleans should be set

**Ansible Equivalents**:
- `ansible_kernel` → kernel name
- `ansible_fqdn` → fully qualified domain name
- `ansible_default_ipv4.address` → primary IP address
- `environment` variable or inventory group membership → environment context
- `ansible_selinux.status` → SELinux status

## Template Conversion Notes

### Template: haproxy.cfg.erb

**Variables Used** (19 total):
- `@log_server`, `@log_facility`, `@log_level`
- `@global_maxconn`, `@user`, `@group`
- `@ssl_enabled`, `@ssl_ciphers`, `@ssl_min_version`, `@ssl_cert_path`
- `@connect_timeout`, `@client_timeout`, `@server_timeout`, `@retries`
- `@stats_enabled`, `@stats_port`, `@stats_uri`, `@stats_user`, `@stats_password`
- `@backends` (hash iteration)

**Ruby Logic Blocks** (2):
1. **SSL Configuration Block**: `<% if @ssl_enabled -%>` — renders SSL bind ciphers, options, and DH params (skipped when ssl_enabled=false)
2. **Stats Listener Block**: `<% if @stats_enabled -%>` — renders statistics interface bind, auth, and settings (enabled on staging/lb01, disabled on production)

**Conditional Rendering**:
- SSL frontend bind and redirect — only rendered when ssl_enabled=true (currently false)
- Stats listener section — only rendered when stats_enabled=true

**Iterations**:
- `@backends.each` loop — comments for each backend (actual backend config in separate files)

**Ansible Jinja2 Conversion**:
- Replace `<%= @variable %>` with `{{ variable }}`
- Replace `<% if @condition -%>` with `{% if condition %}`
- Replace `<% @hash.each do |key, value| -%>` with `{% for key, value in hash.items() %}`

### Template: backend.conf.epp

**Variables Used** (10 total):
- `$backend_name`, `$balance`, `$port`
- `$servers` (array of hashes)
- `$health_check` (optional), `$health_interval` (optional)
- `$ssl_enabled`
- Within server iteration: `$server['name']`, `$server['address']`, `$server['weight']`

**Ruby Logic Blocks** (3):
1. **Health Check Block**: `<%- if $health_check { -%>` — renders health check option if defined
2. **Health Interval Block**: `<%- if $health_interval { -%>` — renders default-server interval if defined
3. **SSL Server Option**: `<% if $ssl_enabled { %>` — appends SSL verify none to server line if enabled

**Iterations**:
- `$servers.each |$server|` — renders server line for each backend server with name, address:port, check, weight, and optional SSL

**Ansible Jinja2 Conversion**:
- Replace `<%- | param1, param2 | -%>` with Jinja2 set statements or task variables
- Replace `<%= $variable %>` with `{{ variable }}`
- Replace `<%- if $condition { -%>` with `{% if condition %}`
- Replace `<%- $array.each |$item| { -%>` with `{% for item in array %}`
- Use template module with `loop` over backends hash to generate separate config files

## PuppetDB Dependencies

### Exported Resources

**Resource**: `@@haproxy::balancermember[$facts['networking']['fqdn']]`
- **Location**: profile_haproxy::discover
- **Purpose**: Web servers export themselves as HAProxy backend members
- **Attributes**:
  - listening_service: `webservers`
  - server_names: `$facts['networking']['fqdn']`
  - ipaddresses: `$facts['networking']['ip']`
  - ports: `8080`
  - options: `check`
- **Migration Notes**: This pattern enables automatic backend discovery where web servers register themselves in PuppetDB and load balancers collect those registrations. In Ansible, this requires either dynamic inventory (service registry), facts-based discovery with delegation, or external orchestration.
- **Ansible Equivalent**: Use `add_host` module with `groups: haproxy_webservers_pool` to dynamically build inventory, or use dynamic inventory script querying service registry (Consul, etcd), or implement config management database with `delegate_to: localhost` and `lineinfile` to maintain backend server lists.

### Resource Collectors

**Collector**: `Haproxy::Balancermember <| listening_service == 'webservers' |>`
- **Location**: profile_haproxy::discover
- **Purpose**: Collects all exported balancermember resources tagged for webservers backend
- **Migration Notes**: This collector pattern queries PuppetDB for all nodes that exported the balancermember resource with listening_service='webservers'. The load balancer uses this to automatically discover and configure backend servers without manual intervention.
- **Ansible Equivalent**: Query inventory for hosts in `haproxy_webservers_pool` group, or query service registry API, then template backend configuration with discovered servers.

### PuppetDB Queries

**Query**:
```
resources[certname, parameters] {
  type = 'Class' and title = 'Profile::App_server'
  and certname in resources[certname] {
    type = 'Class' and title = 'Profile::Base'
    and parameters.environment = '${facts['puppet_environment']}'
  }
}
```
- **Location**: profile_haproxy::discover
- **Purpose**: Finds all nodes that have Profile::App_server class AND Profile::Base class with matching environment parameter
- **Result**: Returns certnames and parameters of app servers in same environment
- **Usage**: Populates `$app_servers` variable for iteration to create API backend members
- **Migration Notes**: This query implements environment-aware service discovery by finding all app servers in the same Puppet environment. It ensures load balancers only discover backends in their own environment (production, staging, etc.). Migration requires implementing similar environment-based filtering in Ansible inventory or service discovery.
- **Ansible Equivalent**:
  - Use dynamic inventory with group membership: `groups['app_servers'] | intersect(groups[environment])`
  - Query external CMDB/inventory source via URI module
  - Use service discovery integration (Consul catalog API, Kubernetes endpoints)
  - Example: `hostvars | dict2items | selectattr('value.app_server_role', 'defined') | selectattr('value.environment', 'equalto', ansible_environment)`

**Migration Strategy**:
- **Option 1**: Static inventory with group membership — define webservers and api servers in inventory, use group membership for backend pool management
- **Option 2**: Dynamic inventory — write custom inventory script querying service registry or CMDB
- **Option 3**: Facts-based discovery — use `setup` module with `delegate_to` and `run_once` to gather facts from all nodes, filter by role/environment, build backend lists
- **Option 4**: External orchestration — use external service (Consul template, confd) to watch service registry and update HAProxy config

## Checks for the Migration

**Files to verify**:
- `/etc/haproxy/haproxy.cfg` — main configuration file (644, root:root)
- `/etc/haproxy/conf.d/webservers.cfg` — webservers backend config (644, root:root)
- `/etc/haproxy/conf.d/api.cfg` — api backend config (644, root:root)
- `/etc/haproxy/conf.d/internal_monitoring.cfg` — monitoring backend config (644, root:root) - cluster haproxy_prod_fra only
- `/etc/haproxy/errors/503.http` — HTTP 503 error page (644, root:root)
- `/etc/haproxy/errors/408.http` — HTTP 408 error page (644, root:root)
- `/etc/systemd/system/haproxy.service.d/override.conf` — systemd overrides (644, root:root)
- `/etc/logrotate.d/haproxy` — logrotate configuration (644, root:root)
- `/var/lib/haproxy/` — runtime directory (755, haproxy:haproxy)
- `/etc/haproxy/conf.d/` — backend config directory (755, root:root)
- `/etc/haproxy/errors/` — error pages directory (755, root:root)

**Service endpoints to check**:
- Port 80 (HTTP) — frontend listener
- Port 443 (HTTPS) — SSL frontend listener (if ssl_enabled=true, currently disabled)
- Port 9000 (stats) — statistics interface (staging default, production disabled)
- Port 9001 (stats) — statistics interface (node lb01.fra.example.com)
- Backend health checks:
  - webservers: 192.168.1.11-13:8080 (dc1_fra: 10.100.1.11-13:8080) — GET /health
  - api: 192.168.1.21-22:9090 (dc1_fra: 10.100.1.21-22:9090) — GET /api/health
  - internal_monitoring: 10.100.2.10:9090 — GET /metrics (cluster haproxy_prod_fra only)

**Templates rendered**:
- `haproxy.cfg.erb` → `/etc/haproxy/haproxy.cfg` (1 time per node)
- `backend.conf.epp` → `/etc/haproxy/conf.d/webservers.cfg` (1 time per node)
- `backend.conf.epp` → `/etc/haproxy/conf.d/api.cfg` (1 time per node)
- `backend.conf.epp` → `/etc/haproxy/conf.d/internal_monitoring.cfg` (1 time for cluster haproxy_prod_fra only)

## Pre-flight checks

```bash
# haproxy service status
systemctl status haproxy  # should be active (running) and enabled

# haproxy configuration validation
haproxy -c -f /etc/haproxy/haproxy.cfg  # should exit 0 (configuration valid)

# Port listening verification
ss -tlnp | grep haproxy  # should show binds on 80, and stats port

# Frontend HTTP check
curl -I http://localhost:80  # should return response from default backend

# Stats interface (staging/lb01 only)
curl https://localhost:9000/stats  # should return HTML stats page

# Stats interface (node lb01.fra.example.com)
curl https://localhost:9001/stats  # should return HTML stats page

# Systemd override verification
systemctl show haproxy | grep LimitNOFILE  # should show 65536

# SELinux boolean check (RedHat only)
getsebool haproxy_connect_any  # should be on

# Syslog output verification
tail -f /var/log/messages | grep haproxy  # should show HAProxy logging to syslog

# Backend connectivity - webservers (common/staging/production)
curl -I http://192.168.1.11:8080/health  # web1 health check
curl -I http://192.168.1.12:8080/health  # web2 health check
curl -I http://192.168.1.13:8080/health  # web3 health check

# Backend connectivity - webservers (datacenter dc1_fra)
curl -I http://10.100.1.11:8080/health  # web1-fra health check
curl -I http://10.100.1.12:8080/health  # web2-fra health check
curl -I http://10.100.1.13:8080/health  # web3-fra health check

# Backend connectivity - api (common/staging/production)
curl -I http://192.168.1.21:9090/api/health  # api1 health check
curl -I http://192.168.1.22:9090/api/health  # api2 health check

# Backend connectivity - api (datacenter dc1_fra)
curl -I http://10.100.1.21:9090/api/health  # api1-fra health check
curl -I http://10.100.1.22:9090/api/health  # api2-fra health check

# Backend connectivity - internal_monitoring (cluster haproxy_prod_fra only)
curl -I http://10.100.2.10:9090/metrics  # prometheus health check

# File permissions verification
ls -la /etc/haproxy/haproxy.cfg  # should be 644 root:root
ls -la /etc/haproxy/conf.d/webservers.cfg  # should be 644 root:root
ls -la /etc/haproxy/conf.d/api.cfg  # should be 644 root:root
ls -ld /var/lib/haproxy  # should be 755 haproxy:haproxy
```