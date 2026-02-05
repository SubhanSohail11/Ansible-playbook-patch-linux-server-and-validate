# Linux Patching, Reboot, and Service Validation Playbook

This Ansible playbook automates the full lifecycle of patching a Linux server, rebooting it safely, validating that critical services and applications come back online, and triggering a rollback if something fails. It is designed for RedHat-based and Debian/Ubuntu-based systems and provides a reliable, repeatable workflow for maintaining server health during patch cycles.

This is especially useful for engineers who need to keep track of system state, ensure uptime, and maintain consistent patching standards across environments.

---

## Features

### Automated OS Patching  
- Uses `yum` for RedHat/CentOS/Rocky/Alma  
- Uses `apt` for Ubuntu/Debian  
- Automatically detects OS family

### Conditional Reboot  
- Reboots only when patching results indicate changes  
- Waits for the server to come back online

### ✔ Service Validation  
Ensures critical system services are running after reboot:
- `ssh`
- `cron`  
(More can be added as needed.)

### Application Health Check  
Validates that your application process (e.g., `myapp`) is running after patching.


