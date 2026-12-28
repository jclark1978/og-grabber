# og-next-generation-firewall

O R D E R I N G G U I D E
FortiGate NGFW
G-Series for branch, campus, enterprise perimeter, data center and carrier environments
This guide covers the current FortiGate G-series CONTENTS
portfolio, from the desktop 30G to the data center 01 Choosing a firewall 2
3800G. It starts with selection criteria and use cases, 02 What you need: bundles and SKUs 3
summarizes FortiGuard AI-powered security bundles, 03 Specifications 3
then lists specifications, ordering SKUs, licensing,
04 Ordering information 3
training and answers to common questions.
05 High availability licensing 5
06 Training and certification 6
07 Frequently asked questions 6
K E Y C A P A B I L I T I E S
■ Full G-series portfolio ■ Enterprise AI Service Bundle (809) recommended for
AI-era networks
30G desktop to 3800G data center, 1G to 400G ports
■ Per-model Firewall and Threat Protection throughput ■ FortiConverter migration included in the Enterprise
for every tier AI Service Bundle
■ HA licensing ■ GSLB, Hyperscale CGNAT and FortiCarrier options
for data center and carrier
every cluster member needs its own license and support
S T A R T H E R E
01 02 03
Pick your model Order the bundle License every HA unit
Match use cases and Firewall / Threat Start with the Enterprise AI Service Bundle Each cluster member needs its own FortiCare
Protection throughput to a G-series model — (809), then add AI add-ons — sections 02 and FortiGuard licenses — section 05.
section 01. and 04.
1

FORTIGATE NGFW ORDERING GUIDE
01 Choosing a firewall
1.1 Key selection considerations
Which FortiGuard services you need (IPS, malware, web and DNS, DLP, application and AI control) and whether encrypted traffic
Security requirements
must be inspected.
Match the metric to the traffic: Firewall for raw forwarding, Threat Protection and SSL Inspection with services on, IPS and IPsec
Throughput VPN for data center.
Interface connectivity Port count and speed (1G to 400G), dedicated WAN and FortiLink ports, and WiFi, LTE/5G, PoE or storage variants.
Redundancy WAN, power, IPsec VPN tunnels and device-level high availability. Every HA unit needs its own license and support (section 05).
Interconnect IPsec VPN capacity for site-to-site and data center interconnect designs.
Ease of migration FortiConverter moves configurations from third-party firewalls or older FortiGates. Included in the Enterprise AI Service Bundle.
1.2 Find your model by use case
FORM INTERFACES (FROM
USE CASE MODELS VARIANTS WHAT TO LOOK FOR
FACTOR PRODUCT MATRIX)
Up to 4 Gbps firewall.
FortiDeploy zero-touch
Small retail / home office 30G Desktop 4 × 1GE WiFi · storage
rollout across many small
sites.
1 to 2 dedicated WAN ports.
50G: 5 × 1GE WiFi · storage · PoE LTE/5G for cellular failover,
Branch office 50G, 70G Desktop 70G: 10 × 1GE 50G also 5G, DSL, SFP PoE for cameras, phones
and APs.
70G: 10 × 1GE 2 dedicated WAN ports for
70G: WiFi · PoE
Big retail / SMB 70G, 90G Desktop 90G: 8 × 1GE + 2 × 10GE Storage (71G, 91G) link redundancy, up to 28
shared Gbps firewall.
120G: 4 × 10GE, 26 × 1GE 10G uplinks and 10G
Large branch / campus
edge 120G, 200G 1 RU 200G: 8 × 10GE, 8 × 5GE, 14 Storage (121G, 201G) FortiLink ports for switch
× 1GE and AP aggregation.
4 × 25GE, 4 × 10GE, 2.5GE, 13 to 30 Gbps threat
1GE Storage (401G, 701G, 901G) protection. Self-hosted
Enterprise perimeter 400G, 700G, 900G 1 RU 400G and 700G add 8 × 900G: DC power management, log and report
5GE included.
3000G: 6 × 100GE, 16 ×
25GE 90 to 250 Gbps IPS and 105
Storage (3001G, 3501G,
Data center and hybrid 3500G: 2 × 400GE, 4 × to 210 Gbps IPsec VPN for
3000G, 3500G, 3800G 2 RU (3800G: 3 RU) 3801G)
cloud 100GE, 30 × 25GE 3800G: DC power segmentation and
3800G: 4 × 400GE, 6 × interconnect.
200GE, 18 × 50GE
Carrier-grade NAT on NP7;
Service provider / carrier 3000G, 3500G, 3800G As above As above Hyperscale (3000G, 3800G) GTP, PFCP and SCTP
FortiCarrier (all three)
inspection.
DNS-based GSLB across
Multi-site availability Any – – – data centers and hybrid
cloud (section 4.6).
1.3 Throughput by model and tier
Firewall and Threat Protection throughput for every G-series model. Use Threat Protection when security services are switched on.
MODEL FIREWALL (1518-BYTE) THREAT PROTECTION
BRANCH & SMB — DESKTOP · WIFI, LTE/5G, POE AND STORAGE VARIANTS · SECTIONS 4.1–4.2
30G — Small retail / home office 4 Gbps 500 Mbps
50G — Branch office 5 Gbps 1.1 Gbps
70G — Branch, big retail / SMB 10 Gbps 1.3 Gbps
90G — Big retail / SMB 28 Gbps 2.2 Gbps
120G — Large branch / campus edge 39 Gbps 2.8 Gbps
MID-RANGE — 1 RU · 10G FORTILINK AND 25G PORTS · SECTION 4.3
200G — Large branch / campus edge 39 Gbps 6 Gbps
400G — Enterprise perimeter 164 Gbps 13 Gbps
700G — Enterprise perimeter 164 Gbps 26 Gbps
900G — Enterprise perimeter 164 Gbps 30 Gbps
DATA CENTER — IPS 90–250 GBPS · HYPERSCALE & FORTICARRIER · SECTION 4.4
3000G — Data center / carrier 397 Gbps 80 Gbps
3500G — Data center / carrier 595 Gbps 105 Gbps
3800G — Data center / carrier 795 Gbps 200 Gbps
2


**Table 2.1**

| Security requirements | Which FortiGuard services you need (IPS, malware, web and DNS, DLP, application and AI control) and whether encrypted traffic must be inspected. |
| --- | --- |
| Throughput | Match the metric to the traffic: Firewall for raw forwarding, Threat Protection and SSL Inspection with services on, IPS and IPsec VPN for data center. |
| Interface connectivity | Port count and speed (1G to 400G), dedicated WAN and FortiLink ports, and WiFi, LTE/5G, PoE or storage variants. |
| Redundancy | WAN, power, IPsec VPN tunnels and device-level high availability. Every HA unit needs its own license and support (section 05). |
| Interconnect | IPsec VPN capacity for site-to-site and data center interconnect designs. |
| Ease of migration | FortiConverter moves configurations from third-party firewalls or older FortiGates. Included in the Enterprise AI Service Bundle. |


**Table 2.2**

| USE CASE | MODELS | FORM FACTOR | INTERFACES (FROM PRODUCT MATRIX) | VARIANTS | WHAT TO LOOK FOR |
| --- | --- | --- | --- | --- | --- |
| Small retail / home office | 30G | Desktop | 4 × 1GE | WiFi · storage | Up to 4 Gbps firewall. FortiDeploy zero-touch rollout across many small sites. |
| Branch office | 50G, 70G | Desktop | 50G: 5 × 1GE 70G: 10 × 1GE | WiFi · storage · PoE 50G also 5G, DSL, SFP | 1 to 2 dedicated WAN ports. LTE/5G for cellular failover, PoE for cameras, phones and APs. |
| Big retail / SMB | 70G, 90G | Desktop | 70G: 10 × 1GE 90G: 8 × 1GE + 2 × 10GE shared | 70G: WiFi · PoE Storage (71G, 91G) | 2 dedicated WAN ports for link redundancy, up to 28 Gbps firewall. |
| Large branch / campus edge | 120G, 200G | 1 RU | 120G: 4 × 10GE, 26 × 1GE 200G: 8 × 10GE, 8 × 5GE, 14 × 1GE | Storage (121G, 201G) | 10G uplinks and 10G FortiLink ports for switch and AP aggregation. |
| Enterprise perimeter | 400G, 700G, 900G | 1 RU | 4 × 25GE, 4 × 10GE, 2.5GE, 1GE 400G and 700G add 8 × 5GE | Storage (401G, 701G, 901G) 900G: DC power | 13 to 30 Gbps threat protection. Self-hosted management, log and report included. |
| Data center and hybrid cloud | 3000G, 3500G, 3800G | 2 RU (3800G: 3 RU) | 3000G: 6 × 100GE, 16 × 25GE 3500G: 2 × 400GE, 4 × 100GE, 30 × 25GE 3800G: 4 × 400GE, 6 × 200GE, 18 × 50GE | Storage (3001G, 3501G, 3801G) 3800G: DC power | 90 to 250 Gbps IPS and 105 to 210 Gbps IPsec VPN for segmentation and interconnect. |
| Service provider / carrier | 3000G, 3500G, 3800G | As above | As above | Hyperscale (3000G, 3800G) FortiCarrier (all three) | Carrier-grade NAT on NP7; GTP, PFCP and SCTP inspection. |
| Multi-site availability | Any | – | – | – | DNS-based GSLB across data centers and hybrid cloud (section 4.6). |


**Table 2.3**

| MODEL | FIREWALL (1518-BYTE) | THREAT PROTECTION |
| --- | --- | --- |
| BRANCH & SMB — DESKTOP · WIFI, LTE/5G, POE AND STORAGE VARIANTS · SECTIONS 4.1–4.2 |  |  |
| 30G — Small retail / home office | 4 Gbps | 500 Mbps |
| 50G — Branch office | 5 Gbps | 1.1 Gbps |
| 70G — Branch, big retail / SMB | 10 Gbps | 1.3 Gbps |
| 90G — Big retail / SMB | 28 Gbps | 2.2 Gbps |
| 120G — Large branch / campus edge | 39 Gbps | 2.8 Gbps |
| MID-RANGE — 1 RU · 10G FORTILINK AND 25G PORTS · SECTION 4.3 |  |  |
| 200G — Large branch / campus edge | 39 Gbps | 6 Gbps |
| 400G — Enterprise perimeter | 164 Gbps | 13 Gbps |
| 700G — Enterprise perimeter | 164 Gbps | 26 Gbps |
| 900G — Enterprise perimeter | 164 Gbps | 30 Gbps |
| DATA CENTER — IPS 90–250 GBPS · HYPERSCALE & FORTICARRIER · SECTION 4.4 |  |  |
| 3000G — Data center / carrier | 397 Gbps | 80 Gbps |
| 3500G — Data center / carrier | 595 Gbps | 105 Gbps |
| 3800G — Data center / carrier | 795 Gbps | 200 Gbps |

FORTIGATE NGFW ORDERING GUIDE
02 What you need: bundles and SKUs
Most FortiGate appliances are ordered as a hardware bundle that combines the appliance with FortiGuard AI-powered Security Services
and FortiCare support, then renewed with a matching renewal SKU. Start with a base bundle, then add AI services or deployment
options if needed.
BUNDLE OR SERVICE USE IT FOR OFFERED ON
BASE BUNDLE (PICK ONE)
Full protection for AI-era networks: everything in NGFW
Enterprise AI Service Bundle (recommended) 809 Service plus full AI visibility, data protection, inline 0-day 30G to 900G
prevention and FortiConverter
NGFW Service Bundle (formerly UTP) 950 Essential next-generation firewall protection 70G, 120G to 900G, 3000G to 3800G
Advanced Threat Protection 928 Data center deployments; sold with a separate hardware 3000G to 3800G
SKU
ADD-ONS AND OPTIONS
Inline AI Security · Agentic AI Operations 1435 · 1428 Recommended AI add-ons to either base bundle See section 4.7
SD-WAN · OT Security 1337/1329 · 159 Optional, by deployment See section 4.7
Full service contents, bundle comparison and AI add-on details are in the FortiGuard Security Services Ordering Guide:
fortinet.com/content/dam/fortinet/assets/data-sheets/og-fortiguard.pdf
2.1 Reading a SKU
HARDWARE BUNDLE RENEWAL / SERVICE SKU
FG 70G BDL 809 FC-10 GT70G 809 02-DD
Product Model Hardware Bundle code Bundle Service contract Model code Model code Bundle code Bundle Contract term 02-DD,
FG or FWF varies by model bundle code Service contract code DD =
12/24/36/48/60
BUNDLE AND SERVICE CODES
809 950 928
Enterprise AI Service Bundle NGFW Service Bundle (formerly UTP) Advanced Threat Protection (data center)
1337 1329 1435
SD-WAN bundle, 30G and 50G families SD-WAN bundle, 70G and above FortiGuard Inline AI Security
1428 189 589
FortiGuard Agentic AI Operations FortiConverter Migration Service FortiGuard AI Data Protection
159 247 577
FortiGuard OT Security Service 24×7 FortiCare Support FortiGuard Inline Sandbox
108 100 112
FortiGuard IPS Service Advanced Malware Protection FortiGuard URL, DNS & Video Filtering Service
100 covers antivirus, mobile malware and post-transfer sandbox. Model codes vary by model — see the renewal examples in section 04
(for example GT70G, F120G, FG2HG).
Decoding from the 2026Q4 pricelist descriptions; confirm against the current pricelist before ordering.
03 Specifications
Specifications are in the Product Matrix: performance, interfaces, dimensions, power and supported transceivers for every model live at
fortinet.com/content/dam/fortinet/assets/data-sheets/Fortinet_Product_Matrix.pdf Each model’s datasheet has the full detail, including
its transceiver list.
04 Ordering information
Bundle codes are explained in section 02. Each appliance in an HA cluster needs its own hardware or service SKU (section 05). SKUs
are from the Americas 2026 Q4 Mid price list.
4.1 Branch FortiGate (30G to 90G)
FORTIGATE 30G 50G 70G 90G
STANDARD
3


**Table 3.1**

| BUNDLE OR SERVICE | USE IT FOR | OFFERED ON |
| --- | --- | --- |
| BASE BUNDLE (PICK ONE) |  |  |
| Enterprise AI Service Bundle (recommended) 809 | Full protection for AI-era networks: everything in NGFW Service plus full AI visibility, data protection, inline 0-day prevention and FortiConverter | 30G to 900G |
| NGFW Service Bundle (formerly UTP) 950 | Essential next-generation firewall protection | 70G, 120G to 900G, 3000G to 3800G |
| Advanced Threat Protection 928 | Data center deployments; sold with a separate hardware SKU | 3000G to 3800G |
| ADD-ONS AND OPTIONS |  |  |
| Inline AI Security · Agentic AI Operations 1435 · 1428 | Recommended AI add-ons to either base bundle | See section 4.7 |
| SD-WAN · OT Security 1337/1329 · 159 | Optional, by deployment | See section 4.7 |


**Table 3.2**

| HARDWARE BUNDLE FG 70G BDL 809 Product Model Hardware Bundle code Bundle FG or FWF varies by model bundle code |  | RENEWAL / SERVICE SKU FC-10 GT70G 809 02-DD Service contract Model code Model code Bundle code Bundle Contract term 02-DD, Service contract code DD = 12/24/36/48/60 |
| --- | --- | --- |


**Table 3.3**

| FG | 70G | BDL | 809 |
| --- | --- | --- | --- |


**Table 3.4**

| FC-10 | GT70G | 809 | 02-DD |
| --- | --- | --- | --- |


**Table 3.5**

| FORTIGATE | 30G | 50G | 70G | 90G |
| --- | --- | --- | --- | --- |
| STANDARD |  |  |  |  |

FORTIGATE NGFW ORDERING GUIDE
FORTIGATE 30G 50G 70G 90G
Enterprise AI bundle FG-30G-BDL-809-DD FG-50G-BDL-809-DD FG-70G-BDL-809-DD FG-90G-BDL-809-DD
Renewal FC-10-FG30G-809-02-DD FC-10-GT50G-809-02-DD FC-10-GT70G-809-02-DD FC-10-0090G-809-02-DD
STORAGE VARIANT
Enterprise AI bundle FG-31G-BDL-809-DD FG-51G-BDL-809-DD FG-71G-BDL-809-DD FG-91G-BDL-809-DD
Renewal FC-10-GT31G-809-02-DD FC-10-GT51G-809-02-DD FC-10-GT71G-809-02-DD FC-10-0091G-809-02-DD
LTE/5G VARIANT
FG-50G-5G-BDL-809-DD
Enterprise AI bundle – – –
FG-51G-5G-BDL-809-DD
FC-10-F50G5-809-02-DD
Renewal – FC-10-F51G5-809-02-DD – –
POE VARIANT
FG-50G-SFP-POE-BDL-809-DD FG-70G-POE-BDL-809-DD
Enterprise AI bundle – –
FG-51G-SFP-POE-BDL-809-DD FG-71G-POE-BDL-809-DD
FC-10-F50GP-809-02-DD FC-10-G70GP-809-02-DD
Renewal – –
FC-10-F51GP-809-02-DD FC-10-G71GP-809-02-DD
NGFW Service Bundle (950) SKUs follow the same pattern, for example FG-70G-BDL-950-DD with renewal FC-10-GT70G-950-02-DD.
4.2 Branch FortiWiFi (30G to 70G)
FORTIWIFI 30G 50G 70G
STANDARD
Enterprise AI bundle FWF-30G-A-BDL-809-DD FWF-50G-A-BDL-809-DD FWF-70G-A-BDL-809-DD
Renewal FC-10-FW30G-809-02-DD FC-10-FW50G-809-02-DD FC-10-FW70G-809-02-DD
STORAGE VARIANT
Enterprise AI bundle FWF-31G-[RC]-BDL-809-DD FWF-51G-[RC]-BDL-809-DD FWF-71G-[RC]-BDL-809-DD
Renewal FC-10-WF31G-809-02-DD FC-10-FW51G-809-02-DD FC-10-FW71G-809-02-DD
LTE/5G AND POE VARIANTS
Enterprise AI bundle – FWF-50G-5G-II-[RC]-BDL-809-DD FWF-70G-POE-[RC]-BDL-809-DD
Renewal – FC-10-W50G5-809-02-DD FC-10-FW70P-809-02-DD
[RC] is a region code letter (for example A, B, D, E, I, N, P, S, V or Y). Standard FortiWiFi models shown with -A- carry region code A.
4.3 Mid-range FortiGate (120G to 900G)
FORTIGATE 120G 200G 400G 700G 900G
ENTERPRISE AI SERVICE BUNDLE (809)
Hardware bundle FG-120G-BDL-809-DD FG-200G-BDL-809-DD FG-400G-BDL-809-DD FG-700G-BDL-809-DD FG-900G-BDL-809-DD
Renewal FC-10-F120G-809-02-DD FC-10-FG2HG-809-02-DD FC-10-FG4H0-809-02-DD FC-10-G7H0G-809-02-DD FC-10-FG9H0-809-02-DD
NGFW SERVICE BUNDLE (950)
Hardware bundle FG-120G-BDL-950-DD FG-200G-BDL-950-DD FG-400G-BDL-950-DD FG-700G-BDL-950-DD FG-900G-BDL-950-DD
Renewal FC-10-F120G-950-02-DD FC-10-FG2HG-950-02-DD FC-10-FG4H0-950-02-DD FC-10-G7H0G-950-02-DD FC-10-FG9H0-950-02-DD
STORAGE VARIANT
Hardware bundle FG-121G-BDL-809-DD FG-201G-BDL-809-DD FG-401G-BDL-809-DD FG-701G-BDL-809-DD FG-901G-BDL-809-DD
Renewal FC-10-F121G-809-02-DD FC-10-F2H1G-809-02-DD FC-10-FG4H1-809-02-DD FC-10-G7H1G-809-02-DD FC-10-FG9H1-809-02-DD
4.4 Data center FortiGate (3000G to 3800G)
The Advanced Threat Protection bundle (928) is sold with a separately ordered hardware SKU.
FORTIGATE 3000G 3500G 3800G
ADVANCED THREAT PROTECTION BUNDLE (928)
Hardware FG-3000G FG-3500G FG-3800G
Services bundle FC-10-G3K0G-928-02-DD FC-10-G3K5G-928-02-DD FC-10-3K80G-928-02-DD
NGFW SERVICE BUNDLE (950)
Hardware bundle FG-3000G-BDL-950-DD FG-3500G-BDL-950-DD FG-3800G-BDL-950-DD
Renewal FC-10-G3K0G-950-02-DD FC-10-G3K5G-950-02-DD FC-10-3K80G-950-02-DD
LICENSES
Hyperscale LIC-FG30F-HYPSC – LIC-FG38G-HYPSC
FortiCarrier FCR-EUPG FCR-EUPG FCR-EUPG
4


**Table 4.1**

| FORTIGATE | 30G | 50G | 70G | 90G |
| --- | --- | --- | --- | --- |
| Enterprise AI bundle | FG-30G-BDL-809-DD | FG-50G-BDL-809-DD | FG-70G-BDL-809-DD | FG-90G-BDL-809-DD |
| Renewal | FC-10-FG30G-809-02-DD | FC-10-GT50G-809-02-DD | FC-10-GT70G-809-02-DD | FC-10-0090G-809-02-DD |
| STORAGE VARIANT |  |  |  |  |
| Enterprise AI bundle | FG-31G-BDL-809-DD | FG-51G-BDL-809-DD | FG-71G-BDL-809-DD | FG-91G-BDL-809-DD |
| Renewal | FC-10-GT31G-809-02-DD | FC-10-GT51G-809-02-DD | FC-10-GT71G-809-02-DD | FC-10-0091G-809-02-DD |
| LTE/5G VARIANT |  |  |  |  |
| Enterprise AI bundle | – | FG-50G-5G-BDL-809-DD FG-51G-5G-BDL-809-DD | – | – |
| Renewal | – | FC-10-F50G5-809-02-DD FC-10-F51G5-809-02-DD | – | – |
| POE VARIANT |  |  |  |  |
| Enterprise AI bundle | – | FG-50G-SFP-POE-BDL-809-DD FG-51G-SFP-POE-BDL-809-DD | FG-70G-POE-BDL-809-DD FG-71G-POE-BDL-809-DD | – |
| Renewal | – | FC-10-F50GP-809-02-DD FC-10-F51GP-809-02-DD | FC-10-G70GP-809-02-DD FC-10-G71GP-809-02-DD | – |


**Table 4.2**

| FORTIWIFI | 30G | 50G | 70G |
| --- | --- | --- | --- |
| STANDARD |  |  |  |
| Enterprise AI bundle | FWF-30G-A-BDL-809-DD | FWF-50G-A-BDL-809-DD | FWF-70G-A-BDL-809-DD |
| Renewal | FC-10-FW30G-809-02-DD | FC-10-FW50G-809-02-DD | FC-10-FW70G-809-02-DD |
| STORAGE VARIANT |  |  |  |
| Enterprise AI bundle | FWF-31G-[RC]-BDL-809-DD | FWF-51G-[RC]-BDL-809-DD | FWF-71G-[RC]-BDL-809-DD |
| Renewal | FC-10-WF31G-809-02-DD | FC-10-FW51G-809-02-DD | FC-10-FW71G-809-02-DD |
| LTE/5G AND POE VARIANTS |  |  |  |
| Enterprise AI bundle | – | FWF-50G-5G-II-[RC]-BDL-809-DD | FWF-70G-POE-[RC]-BDL-809-DD |
| Renewal | – | FC-10-W50G5-809-02-DD | FC-10-FW70P-809-02-DD |


**Table 4.3**

| FORTIGATE | 120G | 200G | 400G | 700G | 900G |
| --- | --- | --- | --- | --- | --- |
| ENTERPRISE AI SERVICE BUNDLE (809) |  |  |  |  |  |
| Hardware bundle | FG-120G-BDL-809-DD | FG-200G-BDL-809-DD | FG-400G-BDL-809-DD | FG-700G-BDL-809-DD | FG-900G-BDL-809-DD |
| Renewal | FC-10-F120G-809-02-DD | FC-10-FG2HG-809-02-DD | FC-10-FG4H0-809-02-DD | FC-10-G7H0G-809-02-DD | FC-10-FG9H0-809-02-DD |
| NGFW SERVICE BUNDLE (950) |  |  |  |  |  |
| Hardware bundle | FG-120G-BDL-950-DD | FG-200G-BDL-950-DD | FG-400G-BDL-950-DD | FG-700G-BDL-950-DD | FG-900G-BDL-950-DD |
| Renewal | FC-10-F120G-950-02-DD | FC-10-FG2HG-950-02-DD | FC-10-FG4H0-950-02-DD | FC-10-G7H0G-950-02-DD | FC-10-FG9H0-950-02-DD |
| STORAGE VARIANT |  |  |  |  |  |
| Hardware bundle | FG-121G-BDL-809-DD | FG-201G-BDL-809-DD | FG-401G-BDL-809-DD | FG-701G-BDL-809-DD | FG-901G-BDL-809-DD |
| Renewal | FC-10-F121G-809-02-DD | FC-10-F2H1G-809-02-DD | FC-10-FG4H1-809-02-DD | FC-10-G7H1G-809-02-DD | FC-10-FG9H1-809-02-DD |


**Table 4.4**

| FORTIGATE | 3000G | 3500G | 3800G |
| --- | --- | --- | --- |
| ADVANCED THREAT PROTECTION BUNDLE (928) |  |  |  |
| Hardware | FG-3000G | FG-3500G | FG-3800G |
| Services bundle | FC-10-G3K0G-928-02-DD | FC-10-G3K5G-928-02-DD | FC-10-3K80G-928-02-DD |
| NGFW SERVICE BUNDLE (950) |  |  |  |
| Hardware bundle | FG-3000G-BDL-950-DD | FG-3500G-BDL-950-DD | FG-3800G-BDL-950-DD |
| Renewal | FC-10-G3K0G-950-02-DD | FC-10-G3K5G-950-02-DD | FC-10-3K80G-950-02-DD |
| LICENSES |  |  |  |
| Hyperscale | LIC-FG30F-HYPSC | – | LIC-FG38G-HYPSC |
| FortiCarrier | FCR-EUPG | FCR-EUPG | FCR-EUPG |

FORTIGATE NGFW ORDERING GUIDE
4.5 Deployment services
QuickStart deploys a pre-defined configuration into the customer environment and includes knowledge transfer. FortiDeploy provides
zero-touch provisioning: order one per purchase order to link the devices. Remote resource (per day), after-hours and travel SKUs are in
the price list.
SERVICE SKU
FORTIGATE DEPLOYMENT QUICKSTART
Models 30 to 90 FP-10-QSNGFW-DP1-00-00
Models 100 to 900 FP-10-QSNGFW-DP2-00-00
Models 1000 to 7000 (incl. 3000G) FP-10-QSNGFW-DP3-00-00
ZERO-TOUCH PROVISIONING
FortiDeploy (one per purchase order) FDP-SINGLE-USE
4.6 Global Service Load Balancing (GSLB)
A DNS-based cloud service that keeps applications available across data centers and hybrid cloud during outages or traffic spikes.
One-Click GSLB on FortiGate syncs FQDNs with VIP or ZTNA servers. Licenses are stackable and include global application load
balancing, DNS services, application visibility and 24×7 support. No license is needed on the FortiGate; register the GSLB license on the
same account as the FortiGates.
FortiAppSec Cloud GSLB
FORTIAPPSEC CLOUD GSLB SKU
DNS, 100 QPS FC1-10-UCAPF-330-02-DD
Health checks, 10 advanced FC1-10-UCAPF-332-02-DD
4.7 Add-on and a la carte services
Example SKUs are for the FortiGate 70G. For other models, use the model code from that model’s renewal SKU (for example F120G or
FG4H0) and confirm availability in the current price list.
SERVICE CODE EXAMPLE SKU (FORTIGATE 70G)
RECOMMENDED AI ADD-ONS
FortiGuard Inline AI Security 1435 FC-10-GT70G-1435-02-DD
FortiGuard Agentic AI Operations Service 1428 FC-10-GT70G-1428-02-DD
OPTIONAL BY DEPLOYMENT
SD-WAN Service Bundle (30G and 50G families use code
1337) 1329 FC-10-GT70G-1329-02-DD
FortiGuard OT Security Service 159 FC-10-GT70G-159-02-DD
A LA CARTE
24×7 FortiCare Support 247 FC-10-GT70G-247-02-DD
FortiConverter Migration Service 189 FC-10-GT70G-189-02-DD
FortiGuard AI Data Protection 589 FC-10-GT70G-589-02-DD
FortiGuard IPS Service 108 FC-10-GT70G-108-02-DD
Advanced Malware Protection (antivirus, mobile malware,
100 FC-10-GT70G-100-02-DD
post-transfer sandbox)
FortiGuard URL, DNS & Video Filtering Service 112 FC-10-GT70G-112-02-DD
FortiGuard Inline Sandbox Service 577 FC-10-GT70G-577-02-DD
05 High availability licensing
Each appliance in an HA cluster needs its own license and FortiCare contract. This includes FortiCare Support, IPS, AntiVirus, Web
Filtering, Mobile Malware, FortiClient, FortiCloud and additional virtual domains (VDOMs). All FortiGates in the cluster must have the
same level of licensing. Every cluster member covers:
■ FortiCare support ■ FortiGuard services
■ Same license level ■ VDOMs / FortiClient / cloud
Note: Every cluster member is licensed — not just the primary.
5


**Table 5.1**

| SERVICE | SKU |
| --- | --- |
| FORTIGATE DEPLOYMENT QUICKSTART |  |
| Models 30 to 90 | FP-10-QSNGFW-DP1-00-00 |
| Models 100 to 900 | FP-10-QSNGFW-DP2-00-00 |
| Models 1000 to 7000 (incl. 3000G) | FP-10-QSNGFW-DP3-00-00 |
| ZERO-TOUCH PROVISIONING |  |
| FortiDeploy (one per purchase order) | FDP-SINGLE-USE |


**Table 5.2**

| FORTIAPPSEC CLOUD GSLB | SKU |
| --- | --- |
| DNS, 100 QPS | FC1-10-UCAPF-330-02-DD |
| Health checks, 10 advanced | FC1-10-UCAPF-332-02-DD |


**Table 5.3**

| SERVICE | CODE | EXAMPLE SKU (FORTIGATE 70G) |
| --- | --- | --- |
| RECOMMENDED AI ADD-ONS |  |  |
| FortiGuard Inline AI Security | 1435 | FC-10-GT70G-1435-02-DD |
| FortiGuard Agentic AI Operations Service | 1428 | FC-10-GT70G-1428-02-DD |
| OPTIONAL BY DEPLOYMENT |  |  |
| SD-WAN Service Bundle (30G and 50G families use code 1337) | 1329 | FC-10-GT70G-1329-02-DD |
| FortiGuard OT Security Service | 159 | FC-10-GT70G-159-02-DD |
| A LA CARTE |  |  |
| 24×7 FortiCare Support | 247 | FC-10-GT70G-247-02-DD |
| FortiConverter Migration Service | 189 | FC-10-GT70G-189-02-DD |
| FortiGuard AI Data Protection | 589 | FC-10-GT70G-589-02-DD |
| FortiGuard IPS Service | 108 | FC-10-GT70G-108-02-DD |
| Advanced Malware Protection (antivirus, mobile malware, post-transfer sandbox) | 100 | FC-10-GT70G-100-02-DD |
| FortiGuard URL, DNS & Video Filtering Service | 112 | FC-10-GT70G-112-02-DD |
| FortiGuard Inline Sandbox Service | 577 | FC-10-GT70G-577-02-DD |


**Table 5.4**

| ■ FortiCare support | ■ FortiGuard services |
| --- | --- |
| ■ Same license level | ■ VDOMs / FortiClient / cloud |

FORTIGATE NGFW ORDERING GUIDE
06 Training and certification
FCP: FortiGate Administrator
Learn to use the most common FortiGate features. Interactive labs cover firewall policies, user authentication, high availability, SSL VPN,
site-to-site IPsec VPN, the Fortinet Security Fabric, and network protection with security profiles such as IPS, antivirus, web filtering
and application control.
■ Course description (prerequisites, agenda, objectives): training.fortinet.com/local/staticpage/view.php?page=library_fortigate-
administrator
■ Training offering (SKUs, purchasing, delivery): training.fortinet.com/local/staticpage/view.php?page=purchasing_process
07 Frequently asked questions
Performance and hardware
Bundles and licensing
How is Threat Protection throughput measured?
What security services should I deploy with FortiGate NGFW?
With Firewall, IPS, Application Control and Malware Protection
Fortinet bundles FortiGate appliances with FortiGuard AI-powered enabled, and logging on.
Security Services and FortiCare support, consolidating AI-driven
services against known, unknown, zero-day and emerging AI-based
Which transceivers does a FortiGate support?
threats. The Enterprise AI Service Bundle is recommended for
maximum protection: it stops malicious content, protects against Each FortiGate datasheet lists the supported transceivers, typically at
web-based threats, secures IT and IoT devices, gives automated the end under Ordering information.
visibility into security posture, and helps keep applications, users and
data safe. See section 02.
Migration
How do I migrate from a third-party device, or from an older
What does the Enterprise AI Service Bundle (809) cover? FortiGate to a newer one?
Application Control including Shadow AI, LLM Detection and Agent FortiConverter Service provides hassle-free migration from a wide
Detection; IPS; Data Protection; Inline Sandbox; Antispam; AI-based range of legacy firewalls to FortiGate NGFWs. This one-time service
Malware Prevention; URL, DNS and Video Filtering; FortiConverter; uses best practices and automated processes to reduce errors and
IoT Security; Security Rating; and FortiCare Premium support. redundancy. It is part of the Enterprise AI Service Bundle and is also
sold a la carte. For example, when migrating to a new FortiGate 70G,
What does the NGFW Service Bundle (950, formerly UTP) add FC-10-GT70G-189-02-DD; the “189” in the SKU denotes the a la
include? carte FortiConverter service.
Application Control with Shadow AI visibility; IPS; Advanced Malware
Protection; URL, DNS and Video Filtering; Antispam Service; and Carrier and data center add-ons
FortiCare Premium support. For more detail see the FortiGuard What is the Hyperscale license?
Security Services ordering guide:
It accelerates Carrier Grade NAT (CGNAT) directly in Fortinet’s NP7
fortinet.com/content/dam/fortinet/assets/data-sheets/og-
security processing unit, primarily for service providers offering ultra-
fortiguard.pdf
high-scale CGNAT. More:
docs.fortinet.com/document/fortigate/7.0.6/hyperscale-firewall-
Which AI add-on services are available? guide/941439/whats-new
FortiGuard Inline AI Security (1435) inspects AI prompts inline and
enforces AI guardrails. The FortiGuard Agentic AI Operations Service What is the FortiCarrier license?
(1428) adds agentic AI operations, MCP tools, skills and secure MCP
It inspects and content-checks GPRS Tunneling Protocol (GTP) and
access, and the FortiAI Inference Service. Both add to either base
Packet Forwarding Control Protocol (PFCP) traffic in carrier networks,
bundle.
and lets the FortiGate act as an SCTP firewall. More:
docs.fortinet.com/document/fortigate/7.2.0/fortios-
What are typical licenses for data center deployments? carrier/899244/fortios-carrier
Most use cases are covered by the Advanced Threat Protection
bundle (928) and the NGFW Service Bundle (950), which provide Do I need to install a GSLB license on FortiGate?
extensive coverage for device, content and web-based threats.
No. No additional license is required on the FortiGates, but the GSLB
license should be registered on the same account as the FortiGates.
Do I need a license for high availability (HA) deployments?
Yes. All HA cluster members need valid support contracts and valid
FortiGuard licenses; covering only the primary unit is not enough.
Every unit needs a support contract to open a support ticket against
it, and every unit must be licensed for all required services, because
all cluster units communicate with the FortiGuard Distribution
Network and any unit could become the primary.
6

FORTIGATE NGFW ORDERING GUIDE
www.fortinet.com
Copyright © 2026 Fortinet, Inc. All rights reserved. Fortinet®, FortiGate®, FortiCare® and FortiGuard®, and certain other marks are registered trademarks of Fortinet, Inc., and other Fortinet names herein may also be registered
and/or common law trademarks of Fortinet. All other product or company names may be trademarks of their respective owners. Performance and other metrics contained herein were attained in internal lab tests under ideal
conditions, and actual performance and other results may vary. Network variables, different network environments and other conditions may affect performance results. Nothing herein represents any binding commitment by
Fortinet, and Fortinet disclaims all warranties, whether express or implied, except to the extent Fortinet enters a binding written contract, signed by Fortinet’s SVP Legal and above, with a purchaser that expressly warrants that
the identified product will perform according to certain expressly-identified performance metrics and, in such event, only the specific performance metrics expressly identified in such binding written contract shall be binding on
Fortinet. For absolute clarity, any such warranty will be limited to performance in the same ideal conditions as in Fortinet’s internal lab tests. Fortinet disclaims in full any covenants, representations, and guarantees pursuant
hereto, whether express or implied. Fortinet reserves the right to change, modify, transfer, or otherwise revise this publication without notice, and the most current version of the publication shall be applicable.
NGFW-OG-R30-20261228
7
