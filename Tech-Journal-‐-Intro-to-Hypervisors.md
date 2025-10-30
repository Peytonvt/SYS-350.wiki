Scenario:

You work for a medium sized business (200 employees) that has found itself in need of a home grown virtualization solution, on premises with physical hardware. You need to be able to host ~100 VMs & 100 containers, mostly Linux, that serve external web apps, internal services, and developer platforms.

Consider the following (rough estimations for hardware are fine):

Hardware:

Server-grade rack-mounted solutions (can use resources from a second hand market like savemyserver, but don't worry about budget or pricing).
RAM & CPU resource needs.
Consider Intel VT & AMD-V
SSD vs HDD (and why)
RAID cards, NICS (what speeds?)
etc.
Compare at least 2 different hypervisor options

Licensing costs
Compatibility
Scalability
Features
Network and Storage

Research a basic network design for a small-mid scale hypervisor implementation
Compare options for VM storage
NFS, iSCSI, direct attached, etc.
Will there be separate vlans for storage
Redundancy considerations

Peyton Pajak-Leavy
9/7/2025
SYS-350-01
Intro to Hypervisors
For this assignment, I will research and determine the type of hardware and hypervisor setup a
company of approximately 200 people might require. This hypothetical company plans to run
approximately 100 virtual machines and 100 containers, primarily using Linux. These would be
used for services, developer platforms, and internal services. To host that many VMs
and containers, the company would require multiple servers. For a setup this size, rack-
mounted servers would be best. As for implementation, 3-4 servers work together in a cluster,
so that if one server fails, the remainder can keep the system running. Firstly, the CPUs should
support Intel VT or AMD-V, which are virtualization technologies built into the hardware. A
server CPU with at least 24 cores would provide computational power for each VM. RAM is also
another huge factor. Assuming each VM averages around 4GB and each container averages
around 1-2 GB, each server would need at least 512 GB of RAM to handle the workloads.
SSDs, especially NVMe, are much better than HDDs for virtual machines because they are
significantly faster and won't bottleneck performance. HDDs, on the other hand, are great for
backups; a RAID or ZFS setup would help with redundancy in case of disk failure. Each server
should have at least 10 GB network cards, possibly higher, especially if storage is contained on
the network. Two NICs per server, bonded together, would provide redundancy if one fails.
VMware ESXi and Proxmox VE both came up extensively in my research. VMware ESXi
is seemingly the most widely used among companies. It is very reliable and has lots of useful
features, like live migration of VMs, and powerful management tools. The downside is that it costs a
lot in terms of licensing and requires you to be careful when it comes to hardware compatibility.
Proxmox VE, on the other hand, is an open-source and free virtualization platform. It is built on
Linux KVM also supports containers directly. It does seem easier to experiment with since it
doesn't require a special license, but it does not contain all the fancy features VMware has. In
short, VMware is expensive but very polished and professional, while Proxmox is cheaper and
more flexible with less entry-level support. As for storage options, there are a few options that
came up during my research. DAS, or Direct-Attached-Storage, is a simple and fast storage
option since disks are stored inside the server. NFS (Network File System) is a shared storage
option over the network. It's easy to set up, but it can get slower if there's heavy traffic. iSCSI is
also a network-based storage system, but with block-level access, which is more complex but
can be faster and more reliable. Ceph or distributed storage spreads data across multiple
servers for redundancy, but it involves more hardware and setup to function properly.
For this particular use case, I think that network storage (NFS or iSCI) with redundancy would
make the most sense. This would allow for VMs to move between hosts if needed.
A basic network design would split traffic into different VLANs so things don’t interfere
with each other. For example, assigning a VLAN for management (so admins can connect to
hypervisors), a VLAN for storage (NFS/iSCSI), and one VLAN for VM traffic (user-facing apps).
Additionally, a final VLAN for live migration traffic. Using multiple VLANs like this helps to keep
performance stable and adds some security. As for redundancy, since the business can’t afford
to lose its services, redundancy becomes extremely important. For this scenario, at least 3
Servers are required so the cluster can survive if one goes down. Redundant network cards and
switches are required. RAID or replicated storage should be implemented so that one disk
failing doesn’t take the system out. A backup system must be implemented separately from the
main servers.
In conclusion, building this kind of virtualization setup takes a lot of planning. My
main takeaway from this is that servers need strong CPUs with virtualization support and lots of
RAM. SSDs are essential over HDDs for performance. Networking should be at least 10 GB
with redundancy. While VMware offers the safest enterprise choice, it costs more, while Linux KVM also supports containers directly. It does seem easier to experiment with since it
doesn't require a special license, but it does not contain all the fancy features VMware has. In
short, VMware is expensive but very polished and professional, while Proxmox is cheaper and
more flexible with less entry-level support. As for storage options, there are a few options that
came up during my research. DAS, or Direct-Attached-Storage, is a simple and fast storage
option since disks are stored inside the server. NFS (Network File System) is a shared storage
option over the network. It's easy to set up, but it can get slower if there's heavy traffic. iSCSI is
also a network-based storage system, but with block-level access, which is more complex but
can be faster and more reliable. Ceph or distributed storage spreads data across multiple
servers for redundancy, but it involves more hardware and setup to function properly.
For this particular use case, I think that network storage (NFS or iSCI) with redundancy would
make the most sense. This would allow for VMs to move between hosts if needed.
A basic network design would split traffic into different VLANs so things don’t interfere
with each other. For example, assigning a VLAN for management (so admins can connect to
hypervisors), a VLAN for storage (NFS/iSCSI), and one VLAN for VM traffic (user-facing apps).
Additionally, a final VLAN for live migration traffic. Using multiple VLANs like this helps to keep
performance stable and adds some security. As for redundancy, since the business can’t afford
to lose its services, redundancy becomes extremely important. For this scenario, at least 3
Servers are required so the cluster can survive if one goes down. Redundant network cards and
switches are required. RAID or replicated storage should be implemented so that one disk
failing doesn’t take the system out. A backup system must be implemented separately from the
main servers.
In conclusion, building this kind of virtualization setup takes a lot of planning. My
main takeaway from this is that servers need strong CPUs with virtualization support and lots of
RAM. SSDs are essential over HDDs for performance. Networking should be at least 10 GB
with redundancy. While VMware offers the safest enterprise choice, it costs more, while
Proxmox is cheaper and flexible. Storage and network design need to be planned carefully for
reliability.
