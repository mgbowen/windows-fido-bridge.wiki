windows-fido-bridge requires OpenSSH 8.3 on the client. You can use the following instructions to get a Linux distro that has a version of OpenSSH that's new enough:

### Debian 11 (bullseye)

Install Debian 10 (buster) from [the Microsoft Store](https://www.microsoft.com/en-us/p/debian/9msvkqc78pk6), then run the following commands to upgrade your installation to bullseye:

```
sudo mv /etc/apt/sources.list /etc/apt/sources.list.orig
cat << EOF | sudo tee /etc/apt/sources.list > /dev/null
deb http://deb.debian.org/debian bullseye main
deb http://security.debian.org/debian-security bullseye-security main
EOF

sudo apt update
sudo apt upgrade
sudo apt full-upgrade
sudo apt autoremove --purge
```