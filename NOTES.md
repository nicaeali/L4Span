- pdu_session_setup_result pdu_session_manager_impl::setup_pdu_session(const e1ap_pdu_session_res_to_setup_item& session)
    - In this function, MARK is inserted between the SDAP and GTP-U. MARK represents the functionality of L4Span.

- drb_setup_result pdu_session_manager_impl::handle_drb_to_setup_item(pdu_session&                         new_session,
                                                                    const e1ap_drb_to_setup_item_ng_ran& drb_to_setup)
    - In this function, it installs the SDAP mapping and then creates and connects per-DRB PDCP and F1-U. In L4Span, it adds DRB ID in the MARK entity.
    - It also copies the QFI mapping in the L4Span, then connects the F1-U callback and sets the DL PDCP SN width

- pdu_session
    - This owns the MARK entity. 
    - There is one MARK per PDU session within a UE.

- mark.h holds the five-tuple-to-flow state and the per-DRB marking state.

** Follow one DL packet into the queue

- The goal is to read the QFI and identify the flow.
    - In the baseline, gtpu_tunnel_ngu_rx_impl::handle_pdu() reads the QFI from the N3 PDU Session Container and extracts the inner IP packet. 
    - In L4Span, gtpu_mark_adapter sends the packet and QFI to mark_entity_impl::handle_sdu(). MARK looks up the DRB and extracts the source/destination addresses and ports plus the transport protocol. The TCP and UDP branches record the five-tuple’s DRB. The flow-state helpers use last-seen timestamps to identify active classes on each DRB, with a one-second timeout checked on subsequent TCP/UDP arrivals. The class helper also counts already-CE packets as L4S for this bookkeeping; the marking branches use exact ECN values.

** Turn a report into the next marking probability

## POWDER Notes

- add user to the `docker` group:
```
sudo usermod -aG docker gulec
```

- list the named network namespaces:
```
ip nets list
```

- create network namespace for `ue1`:
```
sudo ip netns add ue1
```

- bring up the 5g core:
```
cd /opt/ocudu/docker
sudo docker compose up 5gc
```

ran:
    ipv4_address: ${OPEN5GS_IP:-10.53.1.2}

ran:
    ipv4_address: ${GNB_IP:-10.53.1.3}

gnb_compose_config.yml:
    content: |
      cu_cp:
        amf:
          addrs: ${OPEN5GS_IP:-10.53.1.2}
          bind_addrs: ${GNB_IP:-10.53.1.3}        

- 
```
ip route get 10.53.1.2
```
This is AMF's IP address. Host bridge's address is 10.53.1.1

```
gulec@node:~$ ip route get 10.53.1.2
10.53.1.2 dev br-beb626ca6bfe src 10.53.1.1 uid 47293
    cache
```

- gnb.yml:
```
cu_cp:
  amf:
    addr: 10.53.1.2
    port: 38412
    bind_addr: 10.53.1.1
    supported_tracking_areas:
      - tac: 7
        plmn_list:
          - plmn: "00101"
            tai_slice_support_list:
              - sst: 1
```

- Start the gNB:
```
sudo /opt/ocudu/build/apps/gnb/gnb -c /etc/ocudu/gnb.yml
```
```
12/14 18:42:44.888: [amf] INFO: gNB-N2 accepted[10.53.1.1]:50652 in ng-path module (../src/amf/ngap-sctp.c:113)
12/14 18:42:44.888: [amf] INFO: gNB-N2 accepted[10.53.1.1] in master_sm module (../src/amf/amf-sm.c:894)
12/14 18:42:44.901: [amf] INFO: [Added] Number of gNBs is now 1 (../src/amf/context.c:1277)
12/14 18:42:44.901: [amf] INFO: gNB-N2[10.53.1.1] max_num_of_ostreams : 30 (../src/amf/amf-sm.c:941)
```

- Bring up the UE: 
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```

- Check the UE IP address:
```
sudo ip netns exec ue1 ip addr show dev tun_srsue
```

- Make sure dependencies are installed. Skip UHD driver install:
```
dpkg -l build-essential git cmake pkg-config libfftw3-dev libmbedtls-dev libsctp-dev libyaml-cpp-dev libgtest-dev libzmq3-dev iperf3 tcpdump
```

## L4Span

- Create a directory on node
```
sudo mkdir /local/l4span
sudo chown "$(id -un)" /local/l4span
cd /local/l4span
mkdir results
```

- Build the baseline and L4Span srsRAN:
```
git clone https://github.com/srsran/srsRAN_Project.git srsran-baseline
git -C srsran-baseline checkout 9d5dd742a70e82c0813c34f57982f9507f1b6d5d
cmake -S srsran-baseline -B build-baseline -DENABLE_ZEROMQ=ON
cmake --build build-baseline --target srscu srsdu

git clone https://github.com/PrincetonUniversity/L4Span.git srsran-l4span
git -C srsran-l4span checkout 8b39e8c53a304191a8dc9e528ab22460a6e4e344
cmake -S srsran-l4span -B build-l4span -DENABLE_ZEROMQ=ON
cmake --build build-l4span --target srscu srsdu
```

- Create CU/DU yaml files. They will be different from the L4Span repository since we are doing simulated RF experiments.
```
cd /local/l4span
cat > cu.yml <<'YAML'
cu_cp:
  amf:
    addr: 10.53.1.2
    bind_addr: 10.53.1.1
    supported_tracking_areas:
      - tac: 7
        plmn_list:
          - plmn: "00101"
            tai_slice_support_list:
              - sst: 1
  f1ap:
    bind_addr: 127.0.10.1
cu_up:
  nru:
    bind_addr: 127.0.10.1
  upf:
    bind_addr: 10.53.1.1
YAML

cat > du.yml <<'YAML'
f1ap:
  cu_cp_addr: 127.0.10.1
  bind_addr: 127.0.10.3
nru:
  bind_addr: 127.0.10.3
ru_sdr:
  device_driver: zmq
  device_args: tx_port=tcp://127.0.0.1:2000,rx_port=tcp://127.0.0.1:2001
  srate: 11.52
cell_cfg:
  dl_arfcn: 368500
  band: 3
  channel_bandwidth_MHz: 10
  common_scs: 15
  plmn: "00101"
  tac: 7
  pdcch:
    common:
      ss0_index: 0
      coreset0_index: 6
    dedicated:
      ss2_type: common
      dci_format_0_1_and_1_1: false
  prach:
    prach_config_index: 1
log:
  rlc_level: info
YAML

cp cu.yml cu-mark.yml
cat >> cu-mark.yml <<'YAML'
log:
  mark_level: info
YAML
```

## Pause

- I wanted to containerize (not sure if that is the right word) the built baseline and L4Span srsRAN. I am trying it for the first time so there might be some errors.

```
cd /local/l4span
read -r -p "GitHub username (lowercase): " GH_USER
REPO="ghcr.io/$GH_USER/l4span-ran"
BASELINE="$REPO:baseline-9d5dd742a7-native"
L4SPAN="$REPO:l4span-8b39e8c-native"

mkdir -p image-stage/baseline image-stage/l4span ran-release

cat > Dockerfile.ran <<'EOF'
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y \
    libstdc++6 libfftw3-single3 libmbedcrypto7 libsctp1 libyaml-cpp0.7 libzmq5 \
    && rm -rf /var/lib/apt/lists/*
COPY srscu srsdu /usr/local/bin/
EOF

cp build-baseline/apps/cu/srscu build-baseline/apps/du/srsdu image-stage/baseline/
cp build-l4span/apps/cu/srscu build-l4span/apps/du/srsdu image-stage/l4span/

sudo docker build -f Dockerfile.ran -t "$BASELINE" image-stage/baseline
sudo docker build -f Dockerfile.ran -t "$L4SPAN" image-stage/l4span
```

Create a GitHub classic token with write:packages. 
```
sudo docker login ghcr.io -u "$GH_USER"

set -o pipefail
sudo docker push "$BASELINE" | tee ran-release/baseline-push.log
sudo docker push "$L4SPAN" | tee ran-release/l4span-push.log
```