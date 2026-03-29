# Docker Setup Guide - Fix 'docker: command not found' on Windows 11

## Install Podman (Recommended)
```
winget install -e --id RedHat.Podman --accept-source-agreements
```
Restart terminal. Test `podman run --rm -it kalilinux/kali-rolling`

## Docker Desktop
Download https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe

## Use Kali Docker
Clone https://gitlab.com/kalilinux/build-scripts/kali-docker
cd kali-docker
./build.sh kali-rolling amd64

Done.

