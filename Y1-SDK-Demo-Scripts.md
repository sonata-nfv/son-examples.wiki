## Assumptions

* `son-sdk-catalogue` locally running
* `son-cli` installed and workspace configured to use SDK catalogue `cat1`
* `son-emu` installed (or running in Vagrant VM)

## Preparation
```bash
# clone example service projects
git clone git@github.com:sonata-nfv/son-examples.git
```

# Y1 Review Demo: FW and vTC service

```bash
# TODO: Packaging

# T1: start son-emu with 2-PoP demo topology
sudo python src/emuvim/examples/sonata_y1_demo_topology_1_w_ls_and_sap.py

# T2: upload service package
son-push http://127.0.0.1:5000 -U target/sonata-fw-vtc-service.son 

# T2: instantiate service
son-push http://127.0.0.1:5000 -D last

# T2: list running containers (and get IP of vTC dashboard)
son-emu-cli compute list




```