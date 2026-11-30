# MIGRATION FROM PUPPET TO ANSIBLE

This repository contains a Puppet control repository with custom site modules implementing a role-and-profile pattern for multi-tier web application infrastructure. The migration involves converting 5 profile modules, 1 base utility module, 4 role definitions, and a sophisticated Hiera hierarchy with 21+ levels of data precedence. The codebase demonstrates advanced Puppet features including PuppetDB queries, custom facts, Ruby functions, exported resources, virtual resources, and templating with both ERB and EPP formats. Estimated timeline: **8-12 weeks** for a team of 2-3 engineers, with parallel workstreams recommended.

## Module Migration Plan

This repository contains Puppet modules that need individual migration planning:

### MODULE INVENTORY

**base_utils**:
- Description: Base utility module providing common helper types (create_dir, config_entry, managed_notify), custom Puppet 4+ functions (ensure_value, normalize_port), custom facts (base_utils_info), Bolt tasks (check_service) and plans (health_check, rolling_restart), and MOTD management with OS-specific package installation
- Path: site-modules/base_utils
- Technology: Puppet
- Key Features: Custom defined types for directory creation with ownership, Hiera integration with module-level data, OS-specific package lists (RedHat vs Debian families), custom Ruby fact for utility package detection, Bolt task integration for service health checks

**profile::base::base**:
- Description: Base operating system profile providing fundamental OS-level configuration for all node types including NTP time synchronization (chrony), syslog management (rsyslog), and integration with base_utils module
- Path: site-modules/profile/manifests/base/base.pp
- Technology: Puppet
- Key Features: Conditional inclusion of base_utils, NTP service with chronyd, rsyslog service management, OS-aware feature flags via Hiera lookup

**profile::loadbalancer::haproxy**:
- Description: Thin wrapper profile that delegates to profile_haproxy module for HAProxy load balancer deployment
- Path: site-modules/profile/manifests/loadbalancer/haproxy.pp
- Technology: Puppet
- Key Features: Environment-aware profile composition, delegation pattern to dedicated profile module

**profile::app::stack**:
- Description: Thin wrapper profile that delegates to profile_app_stack module for Python application stack deployment
- Path: site-modules/profile/manifests/app/stack.pp
- Technology: Puppet
- Key Features: Environment-aware profile composition, delegation pattern to dedicated profile module

**profile::cache::redis**:
- Description: Thin wrapper profile that delegates to profile_redis_cluster module for Redis cache layer deployment
- Path: site-modules/profile/manifests/cache/redis.pp
- Technology: Puppet
- Key Features: Environment-aware profile composition, delegation pattern to dedicated profile module

**profile_app_stack**:
- Description: Full-stack Python web application deployment orchestrator with strict dependency chain: Python 3 runtime and virtualenv setup, PostgreSQL database provisioning with user/database creation, Git-based application deployment via vcsrepo, pip dependency installation from requirements.txt, systemd service management via EPP templates, Alembic database migration execution, environment variable configuration, logrotate integration, health check scripts, database backup cron jobs, and environment-conditional Prometheus monitoring (node-exporter, pushgateway only in production via virtual resources)
- Path: site-modules/profile_app_stack
- Technology: Puppet
- Key Features: Custom Ruby function for PostgreSQL URL encoding (profile_app_stack::app_db_url), multi-stage orchestration (python → database → app → service → monitoring with notify/subscribe relationships), conditional localhost PostgreSQL installation, virtualenv creation and pip freeze idempotency checks, database migration with onlyif guards, virtual resource pattern for environment-specific monitoring

**profile_haproxy**:
- Description: HAProxy 2.x load balancer with advanced features including multi-backend configuration via deep-merged Hiera hash, dynamic backend discovery via PuppetDB queries and exported resources, SSL termination with configurable ciphers and TLS version, statistics dashboard with authentication, custom error pages (408, 503), firewall integration (firewalld on RedHat), stick-table session persistence (production-only), health checks with configurable intervals, and OS-specific package management
- Path: site-modules/profile_haproxy
- Technology: Puppet
- Key Features: 21-level Hiera hierarchy (per-node → cluster → datacenter → environment → OS family → common), backends hash deep merge across hierarchy levels enabling per-node backend server weight overrides, PuppetDB query for dynamic application server discovery, exported resource pattern for automatic balancer member registration, concat module for config fragment assembly, conditional stick-table configuration based on environment, custom HAProxy version fact, SELinux awareness on RedHat systems

**profile_postgresql**:
- Description: PostgreSQL installation and configuration using official PGDG repository with version pinning (defaults to 15, configurable via Hiera), APT source management for Debian/Ubuntu systems, package installation (postgresql, postgresql-contrib, libpq-dev), and service management with strict dependency ordering
- Path: site-modules/profile_postgresql
- Technology: Puppet
- Key Features: PGDG repository GPG key verification, version-aware package naming using Hiera interpolation, OS-specific package lists and service names, Debian/Ubuntu focus with explicit OS support declarations

**profile_redis_cluster**:
- Description: Redis cache deployment using puppet-redis community module with cluster awareness via PuppetDB queries, custom fact for primary/replica role detection based on replicaof configuration, bind address configuration, requirepass authentication, maxmemory limits with eviction policies (allkeys-lru default), and append-only file persistence
- Path: site-modules/profile_redis_cluster
- Technology: Puppet
- Key Features: Custom redis_role fact (checks /etc/redis/conf.d/replica.conf for replicaof directive), PuppetDB query to discover cluster members, delegation to puppet-redis module for actual Redis installation, password-based authentication, AOF persistence with everysec fsync policy

**puppetdb_query_stub**:
- Description: Stub implementation of puppetdb_query function for testing and development environments without PuppetDB access, returns empty arrays and logs warnings when called
- Path: site-modules/puppetdb_query_stub
- Technology: Puppet
- Key Features: Ruby function implementation, development/testing safety mechanism, warning-level logging for debugging

**role::app_server**:
- Description: Composite role for application server nodes combining base OS profile, HAProxy load balancer, Python application stack, and Redis cache layer - implements the complete multi-tier application architecture on a single node (suitable for all-in-one development/testing deployments)
- Path: site-modules/role/manifests/app_server.pp
- Technology: Puppet
- Key Features: Multi-profile composition (base, loadbalancer, app, cache), Linux-specific exec path defaults, includes all infrastructure layers on one node

**role::app_stack**:
- Description: Dedicated application stack role combining base OS profile with Python application stack profile, enforcing strict dependency ordering (base before app)
- Path: site-modules/role/manifests/app_stack.pp
- Technology: Puppet
- Key Features: Profile composition with explicit ordering, Linux-specific exec path defaults, separation of concerns from load balancer layer

**role::haproxy**:
- Description: Dedicated HAProxy load balancer role combining base OS profile with HAProxy profile, enforcing strict dependency ordering (base before loadbalancer)
- Path: site-modules/role/manifests/haproxy.pp
- Technology: Puppet
- Key Features: Profile composition with explicit ordering, Linux-specific exec path defaults, separation of load balancer from application layer

**role::redis_cluster**:
- Description: Dedicated Redis cluster node role combining base OS profile with Redis cache profile, enforcing strict dependency ordering (base before cache)
- Path: site-modules/role/manifests/redis_cluster.pp
- Technology: Puppet
- Key Features: Profile composition with explicit ordering, Linux-specific exec path defaults, dedicated cache tier deployment

### Infrastructure Files

- `Puppetfile`: Forge module dependencies (stdlib 9.7.0, concat 9.0.2, firewall 8.1.3, vcsrepo 6.1.0, redis 11.0.0, systemd 7.1.0, inifile 6.1.1, apt 9.4.0) - migrate to ansible-galaxy requirements.yml with community.general, ansible.posix, and appropriate role equivalents
- `environment.conf`: Defines modulepath hierarchy (site-modules:modules:$basemodulepath) - Ansible equivalent is roles_path and collections_path in ansible.cfg
- `hiera.yaml`: Environment-level Hiera configuration with 4-level hierarchy (nodes → os → environment → common) - migrate to Ansible group_vars/host_vars directory structure with precedence matching
- `manifests/site.pp`: Node classifier defining default node configuration, test Git repository setup, and role assignment - migrate to Ansible inventory and playbooks
- `data/common.yaml`: Environment-wide defaults for NTP, SSH, syslog, and all profile configurations - migrate to group_vars/all.yml
- `data/environment/production.yaml`: Production environment overrides for NTP servers and syslog targets - migrate to group_vars/production.yml
- `data/environment/staging.yaml`: Staging environment overrides (assumed similar structure) - migrate to group_vars/staging.yml
- `site-modules/*/metadata.json`: Module metadata files (13 total) declaring dependencies, OS support, Puppet version requirements, and versioning - extract dependency information for requirements.yml
- `site-modules/*/data/*.yaml`: Module-level Hiera data with deep hierarchy (common → os → environment → datacenter → cluster → nodes) across profile_haproxy (21 levels), profile_app_stack, profile_postgresql, base_utils - migrate to role defaults/vars with Ansible precedence
- `site-modules/*/hiera.yaml`: Module-specific Hiera configurations (5 modules) - patterns migrated to role variable precedence
- `site-modules/*/templates/*.erb`: ERB templates (motd.erb, app.env.erb, haproxy.cfg.erb, backend.conf.epp, logrotate.conf.erb, redis.conf.erb) - convert to Jinja2 templates
- `site-modules/*/templates/*.epp`: EPP templates (app.service.epp, backend.conf.epp) - convert to Jinja2 templates
- `site-modules/*/files/*`: Static files (backup.sh, healthcheck.sh, 408.http, 503.http) - migrate to role files/ directories
- `site-modules/*/lib/facter/*.rb`: Custom facts (3 total: base_utils_info.rb, haproxy_version.rb, redis_role.rb) - migrate to Ansible custom facts or playbook tasks
- `site-modules/*/lib/puppet/functions/*.rb`: Custom Puppet functions (2 total: app_db_url.rb, puppetdb_query.rb) - migrate to Jinja2 filters or lookup plugins
- `site-modules/*/functions/*.pp`: Puppet 4+ language functions (2 total: ensure_value.pp, normalize_port.pp) - migrate to Jinja2 filters or default() usage
- `site-modules/base_utils/tasks/*.json` and `*.sh`: Bolt tasks (check_service) - migrate to Ansible modules or ad-hoc commands
- `site-modules/base_utils/plans/*.pp`: Bolt plans (health_check.pp, rolling_restart.pp) - migrate to Ansible playbooks with serial/strategy control
- `Vagrantfile`: Vagrant test environment configuration - update to use Ansible provisioner instead of Puppet
- `vagrant-provision.sh`: Vagrant provisioning script - replace with ansible-playbook calls
- `test/Containerfile` and `test/run.sh`: Container-based test environment - update to test Ansible playbooks

### Target Details

- **Operating System**: Based on metadata.json OS support declarations across modules, the primary target platforms are **Red Hat Enterprise Linux 8/9** and **Ubuntu 22.04/24.04** (also Debian 11/12 for PostgreSQL and HAProxy). The code is OS-aware with separate Hiera data files for RedHat vs Debian families, package name differences (e.g., vim-enhanced vs vim, haproxy-systemd-wrapper on RHEL, bind-utils vs dnsutils), and conditional logic for firewalld (RedHat) and SELinux. Default to **Red Hat Enterprise Linux 9** for net-new deployments unless existing infrastructure dictates otherwise.
- **Virtual Machine Technology**: Not explicitly specified in Puppet code. Vagrant configuration present suggests VirtualBox/libvirt for development. No VM-specific tools packages or configurations detected. Mark as **Not specified in source** - infer from actual deployment environment during migration.
- **Cloud Platform**: No cloud-specific configurations detected (no AWS CLI, Azure tools, cloud-init, metadata endpoint references). Infrastructure appears to be **on-premises or cloud-agnostic**. HAProxy backend configurations use private IP ranges (10.0.x.x, 10.100.x.x) suggesting private datacenter or VPC deployment.

## Migration Approach

### Key Dependencies to Address

**Puppet Forge Modules (Root Puppetfile):**
- **puppetlabs-stdlib (9.7.0)**: Replace with ansible.builtin modules and community.general collection. Functions like `ensure_packages`, `validate_*`, and `stdlib::ensure` have Ansible equivalents in package module with state: present, assert module, and variable validation
- **puppetlabs-concat (9.0.2)**: Replace with ansible.builtin.assemble module or template loops with blockinfile. The HAProxy backend configuration loop pattern should use with_dict or loop with Jinja2 templating
- **puppetlabs-firewall (8.1.3)**: Replace with ansible.posix.firewalld for RHEL systems and community.general.ufw for Ubuntu/Debian. HAProxy firewall rules need migration to firewalld_service or ufw_rule modules
- **puppetlabs-vcsrepo (6.1.0)**: Replace with ansible.builtin.git module. Application Git cloning pattern in profile_app_stack migrates directly to git module with version parameter
- **puppet-redis (11.0.0)**: Replace with community.general.redis or manual installation with template-based redis.conf deployment. Redis cluster configuration will need custom tasks for cluster setup
- **puppet-systemd (7.1.0)**: Replace with ansible.builtin.systemd module. Systemd service management, daemon-reload, and unit file creation patterns migrate directly
- **puppetlabs-inifile (6.1.1)**: Replace with community.general.ini_file module for INI file manipulation
- **puppetlabs-apt (9.4.0)**: Replace with ansible.builtin.apt_repository and ansible.builtin.apt_key modules. PGDG repository configuration migrates to apt_repository with key_url

**Module-Specific Dependencies:**
- **profile_haproxy/Puppetfile**: Duplicates root Puppetfile dependencies (stdlib, concat, firewall) - consolidate into single requirements.yml
- **profile_redis_cluster/Puppetfile**: Version mismatch (stdlib 9.6.0 vs 9.7.0) - standardize on latest compatible versions in Ansible requirements

**Custom Functions and Facts:**
- **profile_app_stack::app_db_url (Ruby function)**: Migrate to Jinja2 filter or simple template expression with url_encode filter. Password URL encoding logic can be handled with `password | urlencode`
- **puppetdb_query (Ruby function)**: Replace with Ansible dynamic inventory or tower/controller for node discovery. Static backend definitions via group_vars recommended for initial migration
- **base_utils::ensure_value (Puppet function)**: Replace with Jinja2 `default()` filter or `| default(default_value)`
- **base_utils_info (custom fact)**: Migrate to ansible.builtin.package_facts module or custom fact script in /etc/ansible/facts.d/
- **haproxy_version (custom fact)**: Migrate to ansible.builtin.command with version parsing in task or custom fact module
- **redis_role (custom fact)**: Migrate to ansible.builtin.stat task checking replica.conf presence or custom fact script

**PuppetDB Dependencies:**
- **Exported Resources**: HAProxy's `@@haproxy::balancermember` pattern and collection via `<<| |>>` requires migration to Ansible facts caching, service discovery, or static inventory groups
- **PuppetDB Queries**: profile_haproxy::discover and profile_redis_cluster use `puppetdb_query()` for dynamic node discovery - replace with Ansible inventory groups, group membership checks, or integration with external service discovery (Consul, etcd)

### Security Considerations

**Secrets Management:**
- **Hiera eyaml Encryption**: Multiple data files contain `ENC[PKCS7,...]` encrypted values:
  - `profile_app_stack::db_password` in profile_app_stack/data/common.yaml (database credentials)
  - `profile_haproxy::stats_password` in profile_haproxy/data/common.yaml (HAProxy stats authentication)
  - Both appear to be PKCS7-encrypted via hiera-eyaml
  - Migrate to **Ansible Vault** using ansible-vault encrypt_string for inline encryption or separate vaulted variable files
  - Create vault password file and integrate into ansible.cfg or playbook execution
- **Hardcoded Test Credentials**: data/common.yaml contains plaintext test credentials:
  - `profile_app_stack::db_password: "test-db-password"`
  - `profile_app_stack::secret_key: "test-secret-key"`
  - `profile_haproxy::stats_password: "test-haproxy-password"`
  - `profile_redis_cluster::redis_password: "test-redis-password"`
  - All test credentials must be replaced with vaulted production values during migration
  - Implement variable precedence so development/testing uses separate (less secure) credentials
- **Environment Variable Secrets**: profile_app_stack creates .env file with DATABASE_URL and SECRET_KEY - ensure .env file has mode 0600 and is owned by application user (preserved from Puppet)
- **SSL/TLS Certificates**: profile_haproxy references ssl_cert_path and ssl_key_path - implement certificate deployment via Ansible with encrypted private keys in vault
- **Database Credentials**: PostgreSQL user creation in profile_app_stack::database uses plaintext password in psql command - ensure migration uses no_log: true on database creation tasks
- **Redis Authentication**: requirepass configuration in profile_redis_cluster - vault the redis_password variable
- **Credential Type Summary** (5+ modules use credentials):
  - Database passwords (PostgreSQL): 1 encrypted + 1 plaintext test value
  - Application secrets (SECRET_KEY, session keys): 1 encrypted + 1 plaintext test value
  - Service passwords (HAProxy stats, Redis auth): 2 encrypted + 2 plaintext test values
  - SSL private keys (HAProxy): referenced but not stored in repo (external file source)

**Additional Security Configurations:**
- **SSH Hardening**: data/common.yaml sets `ssh::client_alive_interval: 300` and `ssh::permit_root_login: false` - migrate to ansible.builtin.lineinfile or community.general.sshd_config module
- **Firewall Rules**: profile_haproxy uses puppetlabs-firewall module with OS-specific providers (firewalld on RHEL) - ensure firewall rules are migrated to appropriate Ansible modules
- **SELinux**: profile_haproxy/data/os/RedHat.yaml enables SELinux awareness and includes policycoreutils-python-utils - migrate SELinux boolean/policy management to ansible.posix.seboolean or selinux module
- **User/Group Creation**: profile_app_stack creates system users/groups with specific ownership and permissions - preserve security context in Ansible user/group modules
- **Log File Permissions**: Application log directories use mode 0755, service uses dedicated user/group - maintain least-privilege access in Ansible file modules

### Technical Challenges

**1. Hiera Deep Merge Hierarchy (21 Levels)**
- **Challenge**: profile_haproxy implements an extremely complex Hiera hierarchy with 21 levels of data precedence: nodes (L1) → cluster (L5) → datacenter (L9) → environment (L9) → os (L17) → common (L21). The backends hash uses deep merge across all levels, allowing per-node server weight overrides while inheriting base backend configuration
- **Impact**: profile_haproxy/data/nodes/lb01.fra.example.com.yaml overrides only the API backend servers while inheriting all other configuration from lower levels
- **Mitigation**: 
  - Implement Ansible variable precedence hierarchy using host_vars > group_vars with explicit group membership (e.g., groups: [fra_cluster, dc1_fra, production, haproxy])
  - Use hash_behaviour=merge in ansible.cfg (deprecated) OR explicitly use combine filter in templates: `{{ default_backends | combine(env_backends, cluster_backends, host_backends, recursive=True) }}`
  - Document the precedence order clearly in inventory structure
  - Consider reducing hierarchy complexity to 4-5 levels (host_vars → cluster → environment → os → all) for maintainability

**2. PuppetDB Dynamic Resource Discovery**
- **Challenge**: profile_haproxy::discover and profile_redis_cluster use PuppetDB queries and exported resources to dynamically discover backend servers at catalog compilation time. This enables automatic HAProxy backend pool updates when application servers are added/removed
- **Impact**: Static Ansible inventory cannot replicate real-time node discovery without external orchestration
- **Mitigation**:
  - **Phase 1 (Initial Migration)**: Use static inventory groups (e.g., [app_servers], [redis_cluster]) with explicit host membership. HAProxy backend configuration uses hostvars loop: `{% for host in groups['app_servers'] %}`
  - **Phase 2 (Dynamic Discovery)**: Implement dynamic inventory plugin (e.g., from CMDB, Consul, Netbox) or use ansible.builtin.add_host based on API queries
  - **Phase 3 (Service Discovery)**: Integrate with external service discovery (Consul-template, confd) for HAProxy backend updates outside Ansible
  - Consider implementing a handler-based approach where application server changes trigger HAProxy configuration updates

**3. Custom Ruby Facts and Functions**
- **Challenge**: 3 custom Ruby facts (base_utils_info, haproxy_version, redis_role) and 2 Ruby functions (app_db_url, puppetdb_query) provide dynamic data at catalog compilation time
- **Impact**: Ansible has different fact gathering mechanisms and cannot execute arbitrary Ruby code
- **Mitigation**:
  - **base_utils_info**: Migrate to Ansible setup module with package_facts and custom fact file in /etc/ansible/facts.d/base_utils.fact (can be JSON/INI or executable script)
  - **haproxy_version**: Use ansible.builtin.command to execute `haproxy -v` and register result, parse with regex_search filter
  - **redis_role**: Use ansible.builtin.stat or ansible.builtin.slurp to check /etc/redis/conf.d/replica.conf for 'replicaof' string, set fact based on result
  - **app_db_url**: Replace with Jinja2 template expression using string concatenation and urlencode filter
  - **puppetdb_query**: See challenge #2 mitigation above
  - Create playbook tasks to gather custom facts early in play execution and set_fact for later task usage

**4. Strict Dependency Ordering with Notify/Subscribe Chains**
- **Challenge**: profile_app_stack implements strict 5-stage orchestration with chained dependencies and notification: `python → database → app ~> service → monitoring` using Class containment, ordering arrows (->), and notify (~>)
- **Impact**: Ansible's task ordering is linear by default; notify/handler pattern differs from Puppet's refresh behavior
- **Mitigation**:
  - Preserve ordering using sequential task blocks or separate plays with pre_tasks/tasks/post_tasks
  - Use Ansible handlers for service restart triggers (map Puppet ~> notify to handler notification)
  - Database migrations (exec onlyif) map to ansible.builtin.command with creates/changed_when logic
  - Profile_app_stack::service subscribe to .env file changes maps to notify handler on file task
  - Consider using ansible.builtin.meta: flush_handlers between critical phases if immediate restart required
  - Virtual resources pattern (monitoring only in production) maps to when: ansible_facts['environment'] == 'production' conditionals

**5. Exported Resources and Collection Pattern**
- **Challenge**: profile_haproxy::discover uses exported resources (`@@haproxy::balancermember`) and resource collection (`<<| listening_service == 'webservers' |>>`) to automatically register/discover load balancer members across nodes
- **Impact**: Ansible has no direct equivalent to exported resources; requires alternative coordination mechanism
- **Mitigation**:
  - **Option A (Inventory-Based)**: Use Ansible inventory groups and hostvars iteration - HAProxy nodes iterate over groups['app_servers'] to build backend configuration
  - **Option B (Fact Caching)**: Enable fact caching (redis/json file) and have application servers register themselves via local fact, HAProxy nodes read cached facts from other nodes
  - **Option C (External Registry)**: Use external service registry (Consul, etcd) with consul-template or confd to manage HAProxy backend configuration outside Ansible
  - **Option D (Orchestration Run)**: Two-pass playbook where first pass gathers facts from all nodes, second pass configures HAProxy using gathered facts (requires coordination)
  - Recommended: Start with Option A for simplicity, migrate to Option C for production scale

**6. Virtual Resources for Conditional Component Installation**
- **Challenge**: profile_app_stack::monitoring declares virtual resources (@package, @service, @cron) that are only realized in production environments, allowing single codebase to handle multi-environment deployment
- **Impact**: Ansible doesn't have virtual resources; must use conditionals on every task
- **Mitigation**:
  - Replace Puppet virtual resources with when conditionals: `when: environment == 'production'`
  - Use task-level tags (e.g., tags: [monitoring]) for selective execution
  - Create separate monitoring role and conditionally include it: `when: environment == 'production'`
  - Consider using ansible.builtin.include_role with when to avoid code duplication

**7. Multi-Format Templating (ERB + EPP)**
- **Challenge**: Repository uses both ERB templates (6 files: motd.erb, app.env.erb, haproxy.cfg.erb, logrotate.conf.erb, redis.conf.erb) and EPP templates (2 files: app.service.epp, backend.conf.epp)
- **Impact**: Jinja2 syntax differs from both ERB (<%= %>) and EPP (<%- -%>); iteration, conditionals, and variable access patterns need conversion
- **Mitigation**:
  - Create conversion guide mapping ERB/EPP patterns to Jinja2 equivalents
  - ERB `<%= @variable %>` → Jinja2 `{{ variable }}`
  - ERB `<% @array.each do |item| %>` → Jinja2 `{% for item in array %}`
  - EPP `<%- | Hash $params | -%>` parameter declaration → Jinja2 template variables passed via template module vars parameter
  - Test each converted template independently before integration
  - Validate output by comparing rendered files from Puppet vs Ansible on test systems

**8. Bolt Task and Plan Migration**
- **Challenge**: base_utils includes Bolt tasks (check_service.json/sh) and plans (health_check.pp, rolling_restart.pp) for orchestration operations
- **Impact**: Ansible has different orchestration primitives (playbooks, roles, ad-hoc commands)
- **Mitigation**:
  - Bolt tasks → Ansible ad-hoc commands or simple playbooks with script module
  - Bolt plans → Ansible playbooks with serial/strategy control for rolling restarts
  - health_check plan → Ansible playbook with uri module for HTTP checks or custom healthcheck script execution
  - rolling_restart plan → Ansible playbook with `serial: 1` or `serial: "30%"` for staged service restarts
  - Preserve task modularity by creating separate utility playbooks

### Migration Order

Recommended migration sequence based on dependency analysis and risk assessment:

**Phase 1: Foundation (Weeks 1-2)**
1. **base_utils** (Low Risk, Foundation)
   - Rationale: No dependencies, provides utility functions used by other modules
   - Deliverables: Ansible role with custom facts, filters for ensure_value/normalize_port, file management tasks
   - Validation: Deploy to test nodes, verify MOTD, package installation, custom facts

2. **profile::base::base** (Low Risk, Foundation)
   - Rationale: Depends only on base_utils, required by all role definitions
   - Deliverables: Base role with NTP, syslog, OS utilities
   - Validation: Apply to test nodes of each OS family (RHEL9, Ubuntu 24.04), verify chronyd, rsyslog

**Phase 2: Data Services (Weeks 3-4)**
3. **profile_postgresql** (Moderate Risk, Database Foundation)
   - Rationale: Required by profile_app_stack, relatively simple PGDG repo + package installation
   - Deliverables: PostgreSQL role with APT repository, package installation, service management
   - Validation: Deploy to test database node, verify PostgreSQL 15/16 installation, create test database

4. **profile_redis_cluster** (Moderate Risk, Cache Layer)
   - Rationale: Optional dependency for app_server role, requires PuppetDB migration strategy
   - Deliverables: Redis role with configuration templating, cluster awareness via inventory groups
   - Validation: Deploy to test Redis nodes, verify cluster configuration, authentication, persistence

**Phase 3: Application Layer (Weeks 5-7)**
5. **profile_app_stack** (High Complexity, Core Application)
   - Rationale: Complex multi-stage deployment with database, Git, Python virtualenv, systemd integration
   - Deliverables: Application stack role with database provisioning, Git deployment, service management, monitoring
   - Validation: Deploy complete application stack to test node, verify database migrations, service startup, health checks
   - Testing: Extensive testing of dependency chain, idempotency, restart behavior, database migration rollback

**Phase 4: Load Balancing (Weeks 7-9)**
6. **profile_haproxy** (Highest Complexity, Deep Hiera, PuppetDB)
   - Rationale: Most complex module with 21-level Hiera hierarchy, PuppetDB queries, exported resources
   - Deliverables: HAProxy role with deep variable merging, backend discovery, SSL configuration
   - Validation: Deploy to test load balancer, configure backends via group_vars, test SSL termination, stats dashboard
   - Testing: Multi-environment testing (staging/production), node-level overrides, dynamic backend addition/removal

**Phase 5: Wrapper Profiles and Roles (Weeks 9-10)**
7. **profile::loadbalancer::haproxy, profile::app::stack, profile::cache::redis** (Low Risk, Delegation)
   - Rationale: Thin wrappers, migrate after underlying modules proven
   - Deliverables: Optional compatibility roles if delegation pattern needed, otherwise merge into roles directly

8. **role::*** (All 4 roles: app_server, app_stack, haproxy, redis_cluster) (Low Risk, Composition)
   - Rationale: Simple profile composition, migrate after all profiles complete
   - Deliverables: Playbooks or role composition (via dependencies in meta/main.yml)
   - Validation: Deploy each role to dedicated test node, verify complete stack functionality

**Phase 6: Infrastructure and Orchestration (Weeks 10-11)**
9. **puppetdb_query_stub** (Low Priority, Testing Infrastructure)
   - Rationale: Development/testing utility, migrate dynamic inventory strategy instead
   - Deliverables: Document dynamic inventory approach, implement inventory plugin if needed

10. **Bolt Tasks and Plans** (Operational Tooling)
    - Rationale: Operational playbooks, migrate after core infrastructure stable
    - Deliverables: health_check.yml playbook, rolling_restart.yml playbook with serial control

**Phase 7: Testing and Validation (Weeks 11-12)**
11. **Integration Testing**
    - Multi-tier deployment: base → database → application → load balancer
    - Multi-environment testing: staging and production with Hiera hierarchy validation
    - Security validation: Ansible Vault encryption, credential rotation, SSL configuration
    - Performance testing: Idempotency run times, fact gathering overhead

12. **Documentation and Handoff**
    - Ansible inventory structure guide with group hierarchy
    - Variable precedence documentation mapping from Hiera
    - Playbook execution procedures and ansible-vault workflows
    - Troubleshooting guide for common migration issues

### Assumptions

**Environment and Infrastructure:**
- Existing Puppet infrastructure has PuppetDB running and exported resources are actively used in production (affects migration complexity for HAProxy and Redis modules)
- Control repository assumes Puppet 7.x based on metadata.json requirements across all modules (some features like EPP templating, Puppet 4+ functions)
- Hiera 5 (hiera.yaml version: 5) is in use with eyaml encryption backend configured
- Target Ansible version will be 2.14+ (for ansible.builtin modules) or 2.15+ (for latest features)
- Existing nodes can run both Puppet and Ansible during migration transition period (hybrid management)
- fact('environment') and $facts['environment'] references assume environment fact is populated (may be Puppet server-side or custom fact)

**Network and Service Discovery:**
- PuppetDB queries in profile_haproxy::discover and profile_redis_cluster are actively used in production OR static backend configuration in Hiera data files is complete enough for initial migration
- DNS resolution works for certname-based addressing (PuppetDB queries return certnames used as addresses in some cases)
- Private IP ranges (10.0.0.0/8, 10.100.0.0/16) in HAProxy backend configurations indicate private datacenter or VPC deployment
- Exported resources for HAProxy balancer members are in active use OR can be replaced with static inventory groups initially

**Data and Secrets:**
- Hiera eyaml encryption keys (PKCS7 private/public keypair) are available for decrypting ENC[PKCS7,...] values during migration
- Production credentials differ from test credentials in data/common.yaml (test-db-password, test-secret-key, etc.)
- Ansible Vault password strategy will be determined (file-based, prompt, or external script)
- SSL/TLS certificates referenced in profile_haproxy (ssl_cert_path, ssl_key_path) exist in external secure storage or Puppet file server

**Application and Database:**
- Python applications deployed by profile_app_stack have requirements.txt in Git repository root
- Alembic database migrations are optional (onlyif check for migrations/env.py) - some applications may not use Alembic
- PostgreSQL version preference (15 vs 16) is defined in Hiera data - confirm target version before migration
- Application Git repositories are accessible from target nodes (may require SSH key deployment for private repos)
- Database is local (localhost) for all-in-one deployments OR remote database connection details are in environment-specific Hiera data

**Operating System and Packages:**
- Target operating systems are RHEL 8/9 or Ubuntu 22.04/24.04 based on metadata.json operatingsystem_support declarations
- Package availability assumptions: python3, python3-pip, python3-venv, git, build-essential (Ubuntu) or python3-devel, gcc (RHEL)
- HAProxy package available via distribution repos or specific repository configuration is documented
- Redis package strategy: distribution package vs puppet-redis approach (unclear if puppet-redis uses upstream Redis or distribution package)

**Modulepath and File Structure:**
- environment.conf modulepath (site-modules:modules:$basemodulepath) means environment-specific modules override Forge modules
- No conflicts exist between site-modules and Forge modules with same name
- Vagrant test environment (Vagrantfile, vagrant-provision.sh) is actively maintained and can be updated to use ansible_local provisioner
- Container test environment (test/Containerfile, test/run.sh) is for CI/CD pipeline testing and can be updated for Ansible testing

**Hiera Data Ambiguities:**
- profile_haproxy data hierarchy includes datacenter and cluster levels not visible in provided tree (truncation?) - need confirmation of complete data/ directory structure
- Lookup merge behavior (lookup_options with merge: deep) is used only where explicitly declared - default is first-found
- Hiera interpolation syntax (%{lookup('key')}, %{facts.os.distro.codename}) is used extensively - confirm all interpolated keys exist
- Some Hiera keys referenced in manifests may not have data file definitions (relying on parameter defaults)

**Migration Tooling and Process:**
- puppet-to-ansible conversion tools (e.g., puppet-retrospec, r10k to ansible-galaxy mappings) may assist but manual review required for complex modules
- Testing strategy will include parallel runs (Puppet and Ansible) for validation before cutover
- Rollback procedure exists if Ansible migration encounters blocking issues
- Team has Ansible experience or training will be provided before migration execution

**Unknown/Needs Clarification:**
- Complete datacenter/cluster/node hierarchy structure (assumed from Hiera paths but partial tree visibility)
- Whether profile_haproxy backends hash in production has significantly more complexity than example in common.yaml
- If any modules use Puppet's data types (Sensitive, Deferred) beyond visible type definitions in base_utils/types/
- Whether custom resource types (beyond defined types) exist in lib/puppet/type/ directories (not visible in tree)
- PuppetDB query complexity and frequency in production (affects dynamic inventory strategy choice)
- If any modules use Puppet's deferred functions or catalog compilation optimizations that may affect migration
- Actual secrets management backend (hiera-eyaml, Vault integration, encrypted data bags) - assumed eyaml from ENC[PKCS7] pattern
- Whether role::app_server (all-in-one) is used in production or only for development (affects migration priority)
