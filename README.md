# Setup 

1. Download the client
  - from [here](https://foldingathome.org/start-folding/)

## if using linux
    - on debian or debian based distros, download the .deb and install with `sudo apt install ./fah*.deb`

### Install required stuff
```bash
wget http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo dpkg -i libssl1.1_1.1.1f-1ubuntu2_amd64.deb
sudo apt update
sudo apt install ocl-icd-libopencl1
```

### on other distros like arch:

#### download needed files

```bash
# Install an AUR helper if you don't have one (yay is popular)
sudo pacman -S --needed git base-devel
git clone https://aur.archlinux.org/yay.git
cd yay
makepkg -si

### Install Folding@home and NVIDIA requirements

yay -S foldingathome
sudo pacman -S nvidia cuda ocl-icd
```

#### Download and extract

```bash

cd /tmp
wget https://download.foldingathome.org/releases/public/fah-client/debian-10-64bit/release/fah-client_8.4.9-64bit-release.tar.bz2
tar -xjf fah-client_8.4.9-64bit-release.tar.bz2

# Create fah user and directories
sudo useradd -r -s /bin/false fah-client
sudo mkdir -p /etc/foldingathome
sudo mkdir -p /var/lib/fah
sudo mkdir -p /var/log/foldingathome

# Copy files
sudo cp fah-client_8.4.9-64bit-release/fah-client /usr/bin/
sudo chmod +x /usr/bin/fah-client
sudo chown -R fah-client:fah-client /var/lib/fah /var/log/foldingathome
```

#### create and run this setup file: 
```bash
sudo tee /etc/systemd/system/fah-client.service << 'EOF'
[Unit]
Description=Folding@home client
Documentation=https://foldingathome.org/
After=network.target

[Service]
Type=simple
User=fah-client
Group=fah-client
WorkingDirectory=/var/lib/fah
ExecStart=/usr/bin/fah-client --config /etc/foldingathome/config.xml
Restart=on-failure
RestartSec=60

[Install]
WantedBy=multi-user.target
EOF
```

#### update config 

`sudo nano /etc/fah-client/config.xml`

```bash
<config>
  <web-enable v='true'/>
  <allow v='0.0.0.0/0'/>
  <account-token v='YOUR_ACCOUNT_TOKEN_HERE'/>
  <machine-name v='MACHINE NAME HERE'/>
</config>
```

note: the token can be found by logging in to fold@homeclient on another device. Regenarate after use

#### start service
```bash
# Enable and start the service
sudo systemctl enable --now fah-client.service

# Check status
sudo systemctl status fah-client.service
```

