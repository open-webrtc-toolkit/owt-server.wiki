When deploying OWT in Kubernetes, you may find it's hard to expose public IP address and so many UDP port range for webrtc agent. In this article we will introduce how to use a stun server to avoid configuring webrtc agent in Kubernetes.
## stun server
We will use [coturn](https://github.com/coturn/coturn) to implement the stun/turn server. Follow steps below to install coturn:
```
docker run -itd --name=coturn --net=host ubuntu:18.04 bash
docker exec -it coturn bash
apt update -y
apt install coturn vim -y
service coturn stop
cp /etc/turnserver.conf /etc/turnserver.conf.original
```
Then uncomment following items and configure them in ```/etc/turnserver.conf```:
```
listening-port=3478
external-ip=xx.xx.xx.xx
```
Start coturn service with following command:
```
service coturn start
```
## Deploy OWT in Kubernetes
We will take the all-in-one OWT image as an example, you can separate OWT modules to independent images for a better deployment of different purposes. There are public ports or IP requirement for following 2 modules:   
**portal:** signaling server public IP and address  
**apps:** webserver ports  
