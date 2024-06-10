This article will demonstrate steps-by-steps how to migrate from Valet+ and/or Valet Pro Max to DevilBox.

# Prerequisites (choose one)

* OrbStack (Highly Recommended for best performance on macOS)
* Docker Desktop (virtioFS must be chosen)
* Colina

# Stop all Valet service(s)
```bash
valet(-pro) stop
valet(-pro) stop --dnsmasq

# valet-pro is only available for Valet Pro Max users. Use valet if you are still using Valet/Valet+.
```

# Installation of DevilBox

```bash
cd ~/
git clone https://github.com/devilbox-community/devilbox Workspace
cd Workspace
cp env-example .env
cp compose/docker-compose.override.yml-magento2 docker-compose.override.yml
echo "export DEVILBOX_CONTAINERS=\"bind httpd php php74 php81 php82 mysql redis elastic\"" >> ~/.zprofile
echo "export DEVILBOX_PATH=\"$HOME/Workspace\"" >> ~/.zprofile
```

# Migrate existing project of Valet

**NOT TESTED YET - USE AT YOUR OWN RISK - COPY PROJECT OVER IF SOMETHING WENT WRONG**

```bash
cd ~/Workspace/data
mv www www-old
ln -snf ../../Sites www
# Use below command if relative path symlink doesn't work
# ln -snf ~/Sites www
```

# Usage

```bash
cd ~/Workspace
./dvl.sh up   # for relating up/down/restart commands, see ./dvl help
./dvl.sh init # use this to initialize a totally new project
```