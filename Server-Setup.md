# [Docker](https://www.docker.com/)

[Install Documentation](https://docs.docker.com/engine/install/ubuntu/)

## Uninstall old versions

```shell
sudo apt-get remove docker docker-engine docker.io containerd runc
```

## Set up the repository

```shell
sudo apt-get update
```

```shell
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release
```

## Add Docker’s official GPG key:

```shell
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

## Use the following command to set up the stable repository

```shell
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

## Install Docker Engine

```shell
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin
```

## Verify that Docker Engine is installed correctly by running the hello-world image

```shell
sudo docker run hello-world
```

# Nginx

## Install Nginx

```shell
sudo apt install nginx
```
