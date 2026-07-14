# Deployment as Systemd service

You can also install Safetransfer as (Linux) system service. Most distributions
use Systemd as main init system. You should **not** run Safetransfer with root privileges!

**Preparation**

```bash
# Create a target folder for Safetransfer
mkdir -p /opt/Safetransfer
cd /opt/Safetransfer

# Download and extract a prebuild
curl -sL https://github.com/psi-4ward/Safetransfer/releases/download/1.1.0-beta/Safetransfer-1.1.0-beta.tar.gz | tar xz --strip 1

# Install dependencies
npm install --production

# Add a user Safetransfer
sudo useradd --system Safetransfer

# Make Safetransfer owner of /opt/Safetransfer
sudo chown -R Safetransfer:Safetransfer /opt/Safetransfer
```

**Systemd unit file**

Grab the [Safetransfer.service](https://github.com/psi-4ward/Safetransfer/blob/master/docs/Safetransfer.service)
sample file, put it in `/etc/systemd/system/` and adjust to your needs.

```bash
cd /etc/systemd/system
sudo wget https://raw.githubusercontent.com/psi-4ward/Safetransfer/master/docs/Safetransfer.service

# Start the service
sudo systemctl start Safetransfer

# Show the status
sudo systemctl status Safetransfer

# Enable autostart on boot
sudo systemctl enable Safetransfer
```
