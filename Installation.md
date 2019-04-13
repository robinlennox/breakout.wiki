## Installation
Breakout is installed by running the following commands in your terminal.

### On Server

```sh
sudo bash -c "$(wget https://raw.githubusercontent.com/robinlennox/breakout/master/setup/install_server.sh -O -)"
```

### On Client
```sh
sudo docker run --net="host" --privileged=true -h breakout --name breakout -itd robinlennox/docker_breakout
sudo docker exec -i -t breakout /bin/sh
```

### Setup Auto Tunnel
The following will automatically setup a unique account and SSH keys on both the client and the server waiting for the callback which will be used to create the tunnel automatically.
```sh
sudo docker exec -i -t breakout /bin/sh
addUserDocker <CALLBACK_USER>@<CALLBACK_IP> <CALLBACK_PORT> "<DROP_LOCATION>"
```
An example would be:
```sh
sudo docker exec -i -t breakout /bin/sh
addUserDocker root@1.2.3.4 22 "Dropped at Office 123"
```