This was tested on an Ubuntu image / Docker container:

```bash
cd ~
apt update && apt upgrade
apt install wget unzip
wget https://github.com/dalenewman/Transformalize/releases/download/v0.8.30-beta/linux-x64-tfl.zip
unzip linux-x64-tfl.zip
chmod +x ./tfl
sudo cp ./tfl /usr/local/bin
tfl --version
```

Now you should be able to run `tfl`

If it throws an error in regards to internationalization, your distro doesn't this library that .NET Core 3.1 depends on:

```bash
wget http://ftp.us.debian.org/debian/pool/main/i/icu/libicu57_57.1-6+deb9u4_amd64.deb
apt install dpkg
dpkg -i libicu57_57.1-6+deb9u4_amd64.deb
```