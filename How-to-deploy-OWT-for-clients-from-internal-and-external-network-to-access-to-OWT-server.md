In some cases, you may need to deploy OWT so that clients from internal network and external network to access to OWT server. Here is a introduction on how to implement this requirement.
## 1. Introduction
Clients will directly communicate with 3 OWT modules: portal, access agents(webrtc-agent/streaming-agent/sip-agent) and webapp sample(you can customize your own webapp). 

Portal: The signaling server, handling service requests from Socket.IO clients.

Access agents: There are 3 types of access agents in OWT to add streams in and out OWT: webrtc-agent, streaming-agent and sip agent. Currently for deploy OWT in internal network and clients from external network connect to OWT scenario, we don't have related configuration for sip agent, so sip clients from external network cannot access to OWT server deployed in internal network. We don't need extra configurations for streaming agent, because OWT can add streaming (RTSP/RTMP streams) in/out cross network. For webrtc-agent, we provide network settings for cross network scenario. So in this page, for access agent cross network configuration, we will mainly focus on webrtc agent.

webapp sample: The sample web application for reference, users should use their own application server

## 2. Deployment
###2.1 Environment
streaming agent: his agent spawning streaming accessing nodes which pull external streams from sources and push streams to rtmp/rtsp destinations for different For RTSP/RTMP streaming in/out service, streaming agent will be used as accessing Assume that your environment is listed as follow:
Deploy OWT on 2 devices in internal devices, 

device A with internal network only: 192.168.1.3, rabbitmq-server are configured with allowing external guest access as https://www.rabbitmq.com/access-control.html#loopback-users shows.
mongodb are configured with binding ip to 0.0.0.0
device B with both internal and external: internal ip: 192.168.1.5, external ip:10.232.2.4 and the network interface for external ip is eth0

you can deploy as follow:
on device A:

Modify portal/portal.toml：
regions = ["internal"]

Modify webrtc_agent/agent.toml:
regions = ["internal"]

Add preference parameter to createToken in extras/basic_example/public/scripts/index.js:
createToken(myRoom, 'user', 'presenter', preference:{isp: "", region: "internal"}, function(response) {

4.Add preference parameter to createToken in extras/basic_example/public/scripts/rest-sample.js:
var createToken = function (room, user, role, preference, callback, host) {
var body = {
room: room,
user: user,
role: role,
preference: preference
};

Add preference parse in createToken request in extras/basic_example/samplertcservice.js:
var preference = req.body.preference;
launch all modules including rabbitmq and mongodb, with the default configuration then clients in internal network can access to OWT.

on device B:

Modify portal/portal.toml:
ip_address = "10.232.2.4"
host = "192.168.1.3"
dataBaseURL = "192.168.1.3/owtdb"
[capacity]
regions = ["external"]

launch webrtc-agent on device B and configure webrtc_agent/agent.toml:
host = "192.168.1.3"
[capacity]
regions = ["external"]
[internal]
ip_address = "192.168.1.5"
[webrtc]
network_interfaces = [{name = "eth0", replaced_ip_address = "10.232.2.4"}]

launch app on device B and configure extras/basic_example/samplertcservice.js:
in createToken request in extras/basic_example/samplertcservice.js:
var preference = req.body.preference;

iceREST.API.init("sampleserviceid", "sampleservicekey", "https://192.168.1.3:3000/",false);
sampleserviceid and sampleservicekey should be the sampleserviceid and sampleservicekey printed on console when you run ./bin/init.sh on device A

Add preference parameter to createToken in extras/basic_example/public/scripts/index.js:
createToken(myRoom, 'user', 'presenter', preference:{isp: "", region: "external"}, function(response) {

Add preference parameter to createToken in extras/basic_example/public/scripts/rest-sample.js:
var createToken = function (room, user, role, preference, callback, host) {
var body = {
room: room,
user: user,
role: role,
preference: preference
};

Then clients in external network can access to OWT. Clients of both network can join the same room with this deployment