# ARMBIAN-Multitool-RK3318
ARMBIAN tool for RK3318
A guide to installing Armbian on the H96 Max V11 (RK3318_V1.4 blue PCB)
 
<img width="1490" height="1508" alt="H96-Max-v11_PCB(front)- jpg cb675bd018663038d43a69c414afe19e" src="https://github.com/user-attachments/assets/f0476e67-115a-4e07-b5e2-7194e807d1c8" />

# What you will need  
    • Your H96 Max V11 TV box with the power supply and the HDMI cable that came with it;  
    • A TV or a monitor with an HDMI port;  
    • A wired USB keyboard (or a wireless one with a USB dongle);  
    • An Ethernet cable to connect to a router on your home network that has Internet access;  
    • A Micro SD card (minimum 1GB, more if you're going to back up Android on your box before overwriting it with Armbian);  
    • A USB card reader for Micro SD cards;  
    • A Windows PC connected to your home network;  

# Installation steps  
* Download the  Armbian image [here](https://github.com/armbian/community/releases) (search for a version with Rk3318-box_resolute_current in namefile) and a copy of Multitool avaible [here](https://github.com/pistapasta/ARMBIAN-Multitool-RK3318/releases/download/Multitool/multitool.img.xz);  
* Burn the Multitool on the SD card using [Rufus](https://rufus.ie/) (no need to change any settings, just click "SELECT" and locate multitool.img.xz or drag and drop the file on Rufus and then click "START");
* Connect your TV box to the TV or monitor, connect the keyboard, plug in the Multitool SD card and then plug in the power cord;  
* Wait a minute (while SD card partitions are being resized) for the Multitool main menu to appear, then select "Shutdown";  
* Unplug the power cord and the SD card, then plug the SD card into your PC. Two new drives should appear, labeled BOOTSTRAP and MULTITOOL. If you see both, skip the next step. If you only see the BOOTSTRAP, proceed to the next step;  
  ◦ Start Disk Management (press Win+X, K).   
  ◦ Scroll down the list of disks (use the scrollbar, because mouse wheel doesn't work there) to locate your SD card, and on the MULTITOOL partition right-click, then press C, and click "Add", "OK";  
* Open the MULTITOOL drive in Windows Explorer (or your favorite file manager) and copy the downloaded Armbian image to the images folder;  
* Safely remove (eject) the SD card, plug it into the TV box and plug in the power cord. The Multitool main menu will appear in a few seconds;  
* If you don't care about stock Android firmware on your TV box, skip the next step. If you want to back up the Android firmware, proceed to the next step;  
* In the Multitool main menu select "Backup flash" and click through (there will be only one option). Name your backup file. Wait for the backup to finish. The backup file will be saved to the backups folder on the SD card's MULTITOOL partition;  
* Now it's time to replace Android with Armbian. In the Multitool main menu select "Burn image to flash" and click through (there will be only one option). Wait for the process to complete, then in the main menu select "Shutdown";  
* Unplug the power cord and the SD card, then replug the power cord. Wait a few minutes for Armbian to get everything ready for its first launch, and then follow the initial setup prompts;  
* You will be taken to the login prompt. Log in with the name/password for the regular user you've created;  
* Connect your TV box to your home network router with an Ethernet cable;  
* In Armbian, enter the command `sudo cat /run/motd.dynamic` and note the IP address assigned by the router to the TV box;  
* Now you will need to connect to your TV box on the home network via the SSH protocol. If you're running Windows 10 or later, press `Win+X`, `I`, `Enter`. A PowerShell/Terminal window will open. Enter the following command, substituting the words in angle brackets with actual values: `ssh <IP address from the previous step> -l <name for the regular user>`. Type `yes` at the prompt asking if you really want to connect to this unknown host. At the next prompt that appears, enter the password for the regular user you've created. Skip the next step;  
* If you're running an older version of Windows, you will need to download [PuTTY](https://putty.org/), an SSH and Telnet client, set up an SSH connection to your TV box with the IP address above and log in with the name/password for the regular user;  
* Now it's time to fix the settings for the Wi-Fi chip that doesn't work out of the box on the H96 Max V11. To delete the old settings, copy the command `sudo rm -f /usr/lib/firmware/brcm/brcmfmac4334-sdio.rockchip,rk3318-box.txt` and paste it by right-clicking in the SSH window, then press Enter;  
* To create the new settings file, enter (copy-paste) the command `sudo nano /usr/lib/firmware/brcm/brcmfmac4334-sdio.rockchip,rk3318-box.txt`  
* The nano text editor will open with a new empty file;  
* Now open [this small text file](https://github.com/pistapasta/ARMBIAN-Multitool-RK3318/blob/main/brcmfmac4334-sdio.rockchip%2Crk3318-box.txt), copy all the text in raw (you can simply select the copy button inside the frame);  
* Switch to the SSH window, right-click to paste the copied text to nano then press `Ctrl-S` to save and `Ctrl-X` to exit;  
* Enter (or copy-paste) the command `sudo reboot -f` to reboot Armbian. After that you can either close the SSH window and proceed with the physical console or start a new SSH session once Armbian has restarted;  
* Enter (or copy-paste) the command `sudo apt update && sudo apt install armbian-config`  
* After the update and installation is completed, run `armbian-config` to configure various software and hardware settings (including Wi-Fi). It is recommended to select "Freeze" in System settings to disable Armbian kernel upgrades because our kernel is compiled with custom patches enabling HDMI output on H96 Max V11 to work properly that are unavailable in other kernel versions.  

# Install Home Assistant  

### Autologin after boot-up
First, you need to activate autologin after boot-up:  
* Press `Win+X`, `I`, `Enter`. A PowerShell/Terminal window will open.  
* Enter the following command, substituting the words in angle brackets with actual values: `ssh <IP address from the previous step> -l <name for the regular user>`  
* Enter this command (make sure you change YOUR_USER with your real user)  
  ```
  sudo mkdir -p /etc/systemd/system/getty@tty1.service.d
  sudo tee /etc/systemd/system/getty@tty1.service.d/autologin.conf >/dev/null <<'EOF'
  [Service]
  ExecStart=
  ExecStart=-/sbin/agetty --autologin YOUR_USER --noclear %I $TERM
  EOF
  ```  
* insert user password  
* After that, you need to reboot with these commands:  
  ```
  sudo systemctl daemon-reload
  sudo systemctl enable getty@tty1.service
  sudo reboot
  ```
### Install Home Assistant  
* Run the following commands as root (`su -` or `sudo su -` on machines with sudo installed):  
* Transition from the default Debian networking service ifupdown to NetworkManager and systemd-resolved, run the following commands:
  ```
  apt install \
  network-manager \
  systemd-resolved
  ```  
* Install Docker-CE, OS Agent and Supervised dependencies which aren't part of the package dependencies with this command:
  ```
  apt install \
  curl \
  udisks2
  ```  
* Install Docker-CE with the following command (you need to wait some time...):
  ```
  curl -fsSL get.docker.com | sh
  ```  
* Install the OS-Agent:  
  * first you need to download the .deb package from [Home-Assistant/OS-Agent](https://github.com/home-assistant/os-agent/releases)  make sure your deb file is aarch64 (eg. os-agent_1.14.1_linux_aarch64.deb)  
    ```wget https://github.com/home-assistant/os-agent/releases/download/1.14.1/os-agent_1.14.1_linux_aarch64.deb```  
  * Next install the package:  
    ```sudo dpkg -i os-agent_1.14.1_linux_aarch64.deb```  
  * You can test if the installation was successful by running:  
    ```busctl introspect --system io.hass.os /io/hass/os```  
    Make sure this not return an error.  
* Install the Home Assistant Supervised Debian Package  
  ```
  mkdir -p /opt/homeassistant/config /opt/esphome/config
  cd /opt/homeassistant
  cat > docker-compose.yml << 'EOF'
  services:
  homeassistant:
    container_name: homeassistant
    image: ghcr.io/home-assistant/home-assistant:stable
    volumes:
      - /opt/homeassistant/config:/config
      - /etc/localtime:/etc/localtime:ro
      - /run/dbus:/run/dbus:ro
    restart: unless-stopped
    privileged: true
    network_mode: host

  esphome:
    container_name: esphome
    image: ghcr.io/esphome/esphome
    volumes:
      - /opt/esphome/config:/config
      - /etc/localtime:/etc/localtime:ro
    restart: unless-stopped
    privileged: true
    network_mode: host
  EOF
  
  docker compose up -d

  docker ps 
  ```  
### After installation you can access to device with these address:  
**Home Assistant:** `http://BOX_IP:8123`  
**ESPHome dashboard:** `http://BOX-IP:6052`  

### Setup Zero-Tier Access   

* Register on [Zero-Tier Site](https://central.zerotier.com/)  
* Create a new Network and copy the ID (make sure your network is private)  
* Press `Win+X`, `I`, `Enter`. A PowerShell/Terminal window will open.  
* Enter the following command, substituting the words in angle brackets with actual values: `ssh <IP address from the previous step> -l <name for the regular user>`
* Enter ``` sudo armbian-config --cmd ZTR001 ``` and wait the installation.  
* enter ``` sudo zerotier-cli join <NETWORK_ID> ``` where <NETWORK_ID> is the ID copied before.  
* Return on [Zero-Tier Site](https://central.zerotier.com/) and allow all Pending Authorizations.
Now by this site you can edit all network parameters and all Pending Authorizations. 
