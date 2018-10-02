# Installation (Ubuntu)
## Install Erlang
```
wget -O - 'https://dl.bintray.com/rabbitmq/Keys/rabbitmq-release-signing-key.asc' | sudo apt-key add -

sudo apt-get update

sudo apt-get install erlang-nox
```

## Install RabbitMQ
```
curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.deb.sh | sudo bash

sudo apt-get install rabbitmq-server socat
```
### Start RabbitMQ
```
sudo service rabbitmq-server start
```

### Install Managment Plugin
```
sudo rabbitmq-plugins enable rabbitmq_management
```