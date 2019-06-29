# VBoxVMDriver

This is the default VM driver for kutti. It allows for creation and management of networks and vms for running Kubernetes.

## Some Design Decisions
- For networking, we use VirtualBox NAT Networks, one per cluster. This will allow us to isolate clusters, and use port forwarding to allow external access
- For each node, we start with a pre-configured image packaged as an .ova file. This image needs to have VirtualBox Guest Additions installed
- Each node receives an IP address from VirtualBox DHCP.
