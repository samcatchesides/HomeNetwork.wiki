Home Network

# Broadband
Provided by Virgin Media Business
Enters Property on the Front Right (stood on the path looking at the house) corner, into the living room.
Uses the standard Virgin Media router, in modem only mode (so it only provides the connection, and has nothing to do with the network other than passing that through)

# Router
Ubiquiti EdgeRouter X SFP 

# PiHole

# NAS
Synology DS1813+ (Kermit)

## Storage Pool 1 - 90.9TB
RAID type: Synology Hybrid RAID (SHR) (With data protection for 1-drive fault tolerence)
* Drive 1: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 2: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 3: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 4: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 5: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 6: WDC WD140EDFZ-11A0VA0 (HDD) 12.7TB
* Drive 7: Seagate ST16000NE000-2RW103 (HDD) 14.6TB
* Drive 8: Seagate ST16000NM001G-2KK103 (HDD) 14.6TB

## Docker
* home_assistant - **LEGACY - Replaced** with Raspberry Pi
* PiHole
* lidarr
* prowlarr
* radarr
* sonarr

# Proxmox Cluster

## proxmox1
* Intel Nuc
* cpu: i7-1370p
* Ram: 64gb
* Storage:
*   1 x 2tb nvme
*   1 x 2tb ssd

# Minecraft Server - Hosted within Proxmox
Setup based loosely on the guide here:
https://pimylifeup.com/ubuntu-minecraft-bedrock-server/

If this needs launching connect to proxmox, 101 (minecraftBedrock), console, navigate to /home/mcserver/minecraft_bedrock
Run the command "LD_LIBRARY_PATH=. ./bedrock_server" and it will lauch.
UPGRADE - 

Copy the /home/mcserver/minecraft_bedrock folder, I tend to append the name with todays date (so its clear which copy is from when). Eg today /home/mcserver/minecraft_bedrock2024_12_12

Now follow the guide for new setup, but once complete copy the server.properties over from the backup into the ./minecraft_bedrock folder.. /world should still exist.
