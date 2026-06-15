# CNRoutingAssignment

> Module:Computer Networks  
> Assignment:Router Configuration and Routing Protocols using Cisco Packet Tracer  

---

##  Repository Structure

```
CNRoutingAssignment/
│
├── Task1_BasicRouterConfig/
│   └── Task1_BasicConfig.pkt          # Basic router configuration (hostname + console password)
│
├── Task2_StaticRouting/
│   └── Task2_StaticRouting.pkt        # Static routing across three networks
│
├── Task3_DynamicRouting/
│   ├── Task3A_RIP.pkt                 # RIP dynamic routing configuration
│   └── Task3B_EIGRP.pkt              # EIGRP dynamic routing configuration
│
└── README.md



##  Task 1 – Basic Router Configuration

### What's Configured
- Router hostname set to `KandyNSBM_39333`
- Console access password: `NSBM`
- Console login authentication enabled

### Key Commands
Router(config)# hostname KandyNSBM
Router(config)# line console 0
Router(config-line)# password NSBM
Router(config-line)# login

---

## Task 2 – Static Routing Configuration


### IP Address Scheme

| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| BusinessRouter | Gi0/0 (LAN) | 192.168.2.1 | 255.255.255.0 |
| BusinessRouter | Gi0/1 (→Computing) | 12.0.0.1 | 255.255.255.252 |
| BusinessRouter | Gi0/2 (→Science) | 10.0.0.1 | 255.255.255.252 |
| ComputingRouter | Gi0/0 (LAN) | 192.168.1.1 | 255.255.255.0 |
| ComputingRouter | Gi0/1 (→Business) | 12.0.0.2 | 255.255.255.252 |
| ComputingRouter | Gi0/2 (→Science) | 11.0.0.1 | 255.255.255.252 |
| ScienceRouter | Gi0/0 (LAN) | 192.168.3.1 | 255.255.255.0 |
| ScienceRouter | Gi0/1 (→Business) | 10.0.0.2 | 255.255.255.252 |
| ScienceRouter | Gi0/2 (→Computing) | 11.0.0.2 | 255.255.255.252 |


### Static Routes Configured

BusinessRouter
```
ip route 192.168.1.0 255.255.255.0 12.0.0.2
ip route 192.168.3.0 255.255.255.0 10.0.0.2
```

ComputingRouter
```
ip route 192.168.2.0 255.255.255.0 12.0.0.1
ip route 192.168.3.0 255.255.255.0 11.0.0.2
```

ScienceRouter
```
ip route 192.168.2.0 255.255.255.0 10.0.0.1
ip route 192.168.1.0 255.255.255.0 11.0.0.1
```

---

##  Task 3 – Dynamic Routing Configuration                                                            

### IP Address Scheme

| Device | Interface | IP Address | Subnet Mask |
|--------|-----------|------------|-------------|
| KandyNSBM | Gi0/0 (LAN) | 172.16.0.1 | 255.255.0.0 |
| KandyNSBM | Gi0/1 (→Colombo) | 14.0.0.1 | 255.255.255.252 |
| ColomboNSBM | Gi0/0 (→Kandy) | 14.0.0.2 | 255.255.255.252 |
| ColomboNSBM | Gi0/1 (→Galle) | 15.0.0.1 | 255.255.255.252 |
| GalleNSBM | Gi0/0 (LAN) | 173.16.0.1 | 255.255.0.0 |
| GalleNSBM | Gi0/1 (→Colombo) | 15.0.0.2 | 255.255.255.252 |
| PC4 | NIC | 172.16.0.10 | 255.255.0.0 |
| PC5 | NIC | 173.16.0.10 | 255.255.0.0 |

---

### Part A – RIP Routing

RIP version 2 is configured on all three routers to dynamically exchange routing information.

KandyNSBM
```
router rip
 version 2
 network 172.16.0.0
 network 14.0.0.0
 no auto-summary
```

ColomboNSBM
```
router rip
 version 2
 network 14.0.0.0
 network 15.0.0.0
 no auto-summary
```

GalleNSBM
```
router rip
 version 2
 network 173.16.0.0
 network 15.0.0.0
 no auto-summary
```

---

### Part B – EIGRP Routing

RIP was removed (`no router rip`) and EIGRP configured with AS number 10.

KandyNSBM
```
router eigrp 10
 network 172.16.0.0 0.0.255.255
 network 14.0.0.0 0.0.0.3
 no auto-summary
```

ColomboNSBM
```
router eigrp 10
 network 14.0.0.0 0.0.0.3
 network 15.0.0.0 0.0.0.3
 no auto-summary
```

GalleNSBM
```
router eigrp 10
 network 173.16.0.0 0.0.255.255
 network 15.0.0.0 0.0.0.3
 no auto-summary
```



## Author

| Field | Details |
|-------|---------|
| Name| Bhagya Ranaweera |
| Student ID| 39333 |
| Module | Computer Networks |
| Institution | NSBM Green University |
