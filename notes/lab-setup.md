# Lab Setup

Prefix Docker commands with sudo if your user lacks Docker access.

## Check user and group membership
    id

## Download Juice Shop
    docker pull bkimminich/juice-shop
    docker images

## Run it, reachable only from this machine
    docker run -d --name juice-shop-lab --restart unless-stopped \
      -p 127.0.0.1:3001:3000 bkimminich/juice-shop

## Check it is running
    docker ps

## Install Burp Suite
    cd ~/Downloads
    chmod +x burpsuite_linux_v2026_12_4.sh
    ./burpsuite_linux_v2026_12_4.sh
