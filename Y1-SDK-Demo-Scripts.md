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

```bash

### 
### demonstrate descriptors and project contents
###
cd son-examples/service-projects/sonata-fw-vtc-service-emu
# T2: show contents of descriptors (any editor)
subl .

###
### demonstrate son-sdk-catalogue
###
# T2: publish a descriptor to the SDK catalogue
son-publish --component sources/vnf/snort-vnf/snort-vnfd.yml

# T2: delete published descriptor file to show how it is pulled form the catalogue during packaging
rm ources/vnf/snort-vnf/snort-vnfd.yml

###
### demonstrate packaging
###
# T2: package service
cd son-examples/service-projects/sonata-fw-vtc-service-emu
son-package --project . -n sonata-fw-vtc-service

###
### demonstrate emulator / monitoring
###
# T1: start son-emu with 2-PoP demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1_w_ls_and_mon_and_sap.py 

# T2: upload service package
son-push http://127.0.0.1:5000 -U target/sonata-fw-vtc-service.son 

# T2: instantiate service
son-push http://127.0.0.1:5000 -D last

# (wait ~30seconds until the complete service is up)

# T2: list running containers (and get IP of vTC dashboard)
son-emu-cli compute list

# B1: open vTC dashboard and configure the vTC
# B1: browser: e.g.: 172.17.0.8:8080, sign-up (test@test.com:test), in=input/out=output, button: start, dashboard: home

# T1: demonstrate emulator CLI and basic service connectivity
vtc_vnf ifconfig
ns_serviceout ifconfig
ns_servicein ping -c10 ns_serviceout

# B1: show the ping traffic in the dashboard graph

# T3: attach to traffic generator container
docker attach mn.ns_servicein

# T3: send iperf UDP traffic through chain
iperf -u -b 1M -t 30 -c 203.0.0.1

# B1: show the iperf traffic in the dashboard graph

# T3: run the PCAP traffic replay (this is broken at the moment, the switch seems to block the traffic)
./start_pcap_replay.sh

# B1: show the PCAP traffic in the dashboard graph (traffic classification can be seen)


# TODO continue (show monitoring)
# TODO continue (curl call to block iperf traffic, show drop in graph)





```

## TODOs

* integrate son-publish / son-catalogue step
* integrate son-monitor steps

## Other useful commands

```bash

# manually add backward link to chain
son-emu-cli network add -src ns_serviceout:serviceout -dst ns_servicein:servicein

# tcp replay preparation and execution
tcpprep --auto=client --pcap=getall.pcap --cachefile=input.cache
tcprewrite --endpoints=200.0.0.1:202.0.0.2 --skipbroadcast --cachefile=input.cache -i getall.pcap -o output.pcap
tcpreplay -i servicein --loop=0 output.pcap


```