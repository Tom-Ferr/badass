# BADASS — Network Infrastructure & Virtualisation

A network infrastructure project focused on virtual network topologies, routing protocols and overlay networking. Built with **GNS3**, **Docker**, **FRRouting (FRR)** and Linux networking tools.

The project explores the configuration of virtual routers, VXLAN tunnels and BGP EVPN architectures through three progressive phases.

## Project Structure

```text
BADASS/
├── P1/
│   ├── P1.gns3project
│   ├── Dockerfile
│   ├── daemons
│   └── script.sh
├── P2/
│   ├── P2.gns3project
│   ├── host_tde-cama-1
│   ├── host_tde-cama-2
│   ├── routeur_tde-cama-1
│   ├── routeur_tde-cama-2
│   └── script.sh
└── P3/
    ├── P3.gns3project
    ├── host_tde-cama-1
    ├── host_tde-cama-2
    ├── host_tde-cama-3
    ├── routeur_tde-cama-1
    ├── routeur_tde-cama-2
    ├── routeur_tde-cama-3
    ├── routeur_tde-cama-4
    └── script.sh
```

## Technologies

- **GNS3** — Network topology simulation.
- **Docker** — Container-based virtual routers and hosts.
- **FRRouting (FRR)** — Routing protocol implementation.
- **Linux networking** — Network interfaces, IP addressing, bridges and VXLAN.
- **BGP / OSPF / IS-IS** — Dynamic routing protocols.
- **VXLAN / BGP EVPN** — Overlay networking and Ethernet VPN control plane.
- **Bash** — Infrastructure setup and configuration automation.

## Project Phases

### P1 — Virtual Routers and Routing Infrastructure

The first phase establishes the virtual router environment.

A custom Docker image is built from the official FRRouting image, with the required routing daemons enabled.

Enabled FRR services:

- BGP (`bgpd`)
- OSPF (`ospfd`)
- IS-IS (`isisd`)

The GNS3 topology provides the environment in which the virtual routers and hosts operate.

**Build the router image:**

```bash
cd P1
chmod +x script.sh
./script.sh
```

The script builds the `routeur_tde-cama` Docker image and pulls the Alpine Linux image used for hosts.

### P2 — VXLAN Overlay Networking

The second phase explores Layer 2 overlay networking using VXLAN.

Two virtual routers establish a VXLAN tunnel over an IP network. Linux bridges connect the VXLAN interfaces to the local host-facing interfaces.

The configuration explores two VXLAN modes:

- **Unicast:** Static remote VTEP configuration.
- **Multicast:** VXLAN traffic sent through a multicast group.

The active configuration uses multicast group `239.1.1.1` and UDP destination port `4789`.

Each router is configured with:
- An IP address on its underlay interface.
- A VXLAN interface.
- A Linux bridge connecting the VXLAN and host-facing interfaces.

The host configuration scripts assign IP addresses to the corresponding network interfaces.

### P3 — BGP EVPN Fabric

The third phase introduces a BGP EVPN architecture over an OSPF underlay.

The topology consists of a central route reflector and three VTEP routers.

**Underlay routing**

OSPF provides IP connectivity between the routers. Each router has a loopback address used as its BGP peering endpoint.

**BGP EVPN control plane**

The central router is configured as a BGP route reflector. It establishes an internal BGP peer group and enables the L2VPN EVPN address family.

The VTEP routers establish BGP sessions with the route reflector and activate the EVPN address family.

**VXLAN data plane**

Each VTEP creates a VXLAN interface and connects it to a Linux bridge. The configuration uses `advertise-all-vni` to advertise locally configured VXLAN Network Identifiers through BGP EVPN.

This phase brings together:
- OSPF underlay routing.
- Internal BGP peering.
- BGP route reflection.
- L2VPN EVPN.
- VXLAN interfaces and Linux bridging.
- VTEP connectivity.

## Requirements

- GNS3
- Docker Engine
- Linux environment with support for network namespaces and VXLAN.
- FRRouting Docker image.
- Alpine Linux Docker image.
- Linux networking utilities, including `ip` and `brctl`.

Docker must be running, and the required containers must be available before executing the phase configuration scripts.

## Running the Labs

1. Open the corresponding `.gns3project` file in GNS3.
2. Start the topology and its Docker containers.
3. From the corresponding phase directory, execute its `script.sh` to apply the node-specific configuration scripts.

For P2 and P3, the helper script identifies running containers by hostname and executes the corresponding configuration file inside each container.

The router and host configuration files are intended to be applied to their matching GNS3 nodes.

## Learning Objectives

- Building virtual network infrastructure with Docker and GNS3.
- Configuring routing services with FRRouting.
- Understanding dynamic routing protocols, including BGP, OSPF and IS-IS.
- Implementing VXLAN overlay networks.
- Configuring Linux bridges and virtual network interfaces.
- Understanding BGP EVPN and route-reflector architectures.
- Automating network configuration with Bash.

## Project Context

BADASS is an infrastructure and networking project exploring virtualised routing environments and modern data-centre networking concepts, progressing from containerised routers to VXLAN overlays and BGP EVPN fabrics.
