# Milestone - 4: Nested Virtualization & Templates
## Overview:
- **Deploy Nested ESXi Hosts (Nested Virtualization)**
- **Configure DNS & Autostart for Core Systems**
- **Create and Convert VMs into Templates**
- **Deploy New VMs from Templates using Custom Specs**

## Part 1: Nested Virtualization
### DNS Configuration:
Add DNS and PTR records for nested ESXi hosts on your domain controller:
```py
nested1: 10.0.17.20
nested2: 10.0.17.30
nested3: 10.0.17.40
