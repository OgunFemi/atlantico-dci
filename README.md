# Atlântico DCI · AI data center interconnect (portfolio project)

**Fictional** high-level design (HLD-DCI-001) for interconnecting two AI data centers in the Rio de Janeiro metro area. It covers requirements, architecture, optical engineering, bill of materials and risks, with an interactive link-budget bench.

**Live page:** https://ogunfemi.github.io/atlantico-dci/

## Scope

| Item | Design choice |
|---|---|
| Sites | DC Centro (Rio) ↔ DC Caxias, two diverse routes (45 km active, 68 km backup) |
| Capacity | 3.2 Tbps day one (4 × 800G), growth path to 25.6 Tbps without downtime |
| DC fabric | Non-blocking spine-leaf, RoCEv2 with PFC + ECN |
| DCI edge | IS-IS + SRv6 Flex-Algo (latency) underlay, BGP EVPN overlay, TI-LFA, MACsec |
| Optics | 800ZR+ coherent pluggables over an amplified open line system (OLS) |
| BOM | Two vendor options: single-vendor and multi-vendor |

## Link-budget bench

Change distance, fiber attenuation, connectors, mux/demux loss, ageing margin, wavelengths and rate per wave. The page recalculates fiber and total loss, one-way latency, effective RTT, route A/B delay difference, buffer headroom (BDP per port), total capacity and capacity left after a fiber cut.

## Notes

- Client "Atlas Compute" and all figures are fictional, for portfolio use.
- Equipment models are architecture references and must be checked against vendor datasheets before any real proposal.
- Single self-contained HTML file (in Portuguese). Open `index.html` in a browser or use the live page.

Author: Ogunfemi
