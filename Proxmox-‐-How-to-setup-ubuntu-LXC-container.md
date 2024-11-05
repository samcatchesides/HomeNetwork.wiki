Connect to Proxmox via browser

Click Create CT (along top of screen)
Enter a hostname, password

**Next **

Select Local Storage
Choose a template (Ubuntu 22.04)

**Next **

Storage, go with defaults

**Next **

CPU X cores

**Next **

Memory
Memory (MiB) 4096
Swap (MiB) 4096

**Next **

Network
Choose a static IP Address or go with DHCP
Gateway (IPv4) 192.168.1.1

**Next **

DNS - Leave on "use host settings"

**Next **

Confirm
Create server, start 

**Next **

Seerver is available, select it and click Start
Switch to Console
Run _Sudo Apt Update_ to update software
Run _Sudo Apt Upgrade_ to update software
Run _sudo apt install nfs-common_ to install NFS 

