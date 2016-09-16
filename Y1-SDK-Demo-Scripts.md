## Assumptions

* `son-sdk-catalogue` locally running
* `son-cli` installed and workspace configured to use SDK catalogue `cat1`
* `son-emu` installed (or running in Vagrant VM)

## Preparation
```bash
# run SDK catalogues (add http://127.0.0.1:4012 to workspace.yml in e.g. ~/.son-workspace)
cd son-catalogue/son-sdk-catalogue/
docker-compose up -d

# clone example service projects
git clone git@github.com:sonata-nfv/son-examples.git

# build example containers
cd son-examples/vnfs
./build.sh
```

# Y1 Review Demo: FW and vTC service

This demo uses multiple terminal windows. The comment before each command indicates where it should be executed.

* Terminal 1 (T1): son-emu 
* Terminal 2 (T2): son-cli
* Terminal 3 (T3): interaction with traffic generator container (docker attach)
* Browser 1 (B1): Browser window showing the vTC dashboard (to be opened during the demo) 
* Browser 2 (B2): Browser window showing the SDK monitoring Grafana dashboard (to be opened during the demo, localhost:3000) 
* RoboMongo 1 (R1): Robo Mongo to show content of catalogues

```bash

### 
### Part 1: Demonstrate descriptors and project contents
###
cd son-examples/service-projects/sonata-fw-vtc-service-emu
# T2: show contents of descriptors (any editor)
subl .

###
### Part 2: Demonstrate son-sdk-catalogue
###
# T2: publish a descriptor to the SDK catalogue
son-publish --component sources/vnf/vtc-vnf/vtc-vnfd.yml

# R1: show descriptor in catalogue data base with RoboMongo

# T2: delete published descriptor file to show how it is pulled form the catalogue during packaging
rm sources/vnf/vtc-vnf/vtc-vnfd.yml

###
### Part 3: Demonstrate packaging
###
# T2: package service
son-package --project . -n sonata-fw-vtc-service

###
### Part 4: Demonstrate emulator / monitoring
###
# T1: start son-emu with 2-PoP demo topology
sudo python son-emu/src/emuvim/examples/sonata_y1_demo_topology_1_w_ls_and_mon_and_sap.py 

# T2: upload service package
son-push http://127.0.0.1:5000 -U target/sonata-fw-vtc-service.son 

# T2: instantiate service
son-push http://127.0.0.1:5000 -D last

# (wait ~30seconds until the complete service is up)

# T2: list running containers (and get IP of vTC dashboard)
son-emu-cli compute list

# B1: open vTC dashboard and configure the vTC
# B1: browser: e.g.: 172.17.0.12:8080, sign-up (test@test.com:test), in=input/out=output, button: start, dashboard: home

# T2: Activate monitoring so the next steps can be visualized in the monitoring (metrics are defined in msd.yml)
sudo son-monitor msd -f msd.yml

# B2: show the monitored metrics in the Grafana dashboard (son-monitor-fw-vtc-service)

# T1: demonstrate emulator CLI and basic service connectivity
vtc_vnf ifconfig
ns_serviceout ifconfig

# T1: Send some pings through the service to have something to monitor
ns_servicein ping -c10 ns_serviceout

# B1: show the ping traffic in the vTC dashboard
# B2: show the ping traffic in the monitoring dashboard 

# T3: attach to traffic generator container
docker attach mn.ns_servicein

# T3: run the PCAP traffic replay
./start_pcap_replay.sh &

# B1: show the PCAP traffic in the dashboard graph (traffic classification can be seen)

# T3: send additional iperf UDP traffic through chain (simulate attack)
iperf -u -t 300 -c 203.0.0.1 -b 50M

# B1: show the iperf traffic in the dashboard graph
# B2: show the iperf traffic in the monitoring dashboard 

###
### Part 5: Demonstrate VNF reconfiguration / API testing
###
# T2: list running containers (and get IP of fw_vnf)
son-emu-cli compute list

# T2: use vFW API to block the iperf traffic (like the SSM would do)
curl -X POST http://172.17.0.10:8080/stats/flowentry/add -v -d '{"dpid": 1, "cookie": 200, "priority": 1000, "match": {"dl_type": 0x0800, "nw_proto": 17, "udp_dst": 5001}}'

# B1: show the iperf traffic in the dashboard graph (it should not arrive at the vTC anymore: drop in the top left grpah)

#(end of wp 3demo)

# push package to SP to hand over to WP4
cd son-examples/service-projects/sonata-fw-vtc-service-sp/
son-push -U target/sonata-fw-vtc-service-sp.son http://sp.int3.sonata-nfv.eu:32001


```

## Other useful commands

```bash

# run terminator with preset demo layout (in the demo VM)
terminator -l sonata 

# manually add backward link to chain
son-emu-cli network add -src ns_serviceout:serviceout -dst ns_servicein:servicein

# tcp replay preparation and execution
tcpprep --auto=client --pcap=getall.pcap --cachefile=input.cache
tcprewrite --endpoints=200.0.0.1:202.0.0.2 --skipbroadcast --cachefile=input.cache -i getall.pcap -o output.pcap
tcpreplay -i servicein --loop=0 output.pcap

# check the installed flowrules in the fw_vnf (via Docker)
docker exec -it mn.fw_vnf ovs-ofctl dump-flows ovs1

# T2: check the installed flowrules in the fw_vnf (via its REST API)
curl -X GET http://172.17.0.10:8080/stats/flow/1


# if the vTC stops forwarding, the pfbridge util needs to be restarted
pkill pfbridge
cd ~/gowork/src/pfring_web_api/vtc/PF_RING/userland/examples
./pfbridge -a $IFIN -b $IFOUT -d "http://"$IPP":8086" &


```


## TODOs

* -