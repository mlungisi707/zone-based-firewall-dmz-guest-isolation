<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=230&section=header&text=ZONE-BASED%20FIREWALL&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=ROUTER--ON--A--STICK%20%C2%B7%20DMZ%20%C2%B7%20GUEST%20ISOLATION%20%C2%B7%20DROP%20COUNTERS&descSize=20&descAlignY=60" width="100%" alt="banner"/>

![Platform](https://img.shields.io/badge/Platform-Cisco%20Modeling%20Labs-0A66C2?style=for-the-badge)
![Firewall](https://img.shields.io/badge/Firewall-Zone--Based%20Inspect-D73A49?style=for-the-badge)
![Segmentation](https://img.shields.io/badge/Segmentation-4%20Zones%20%2B%20VLANs-2EA44F?style=for-the-badge)
![DMZ](https://img.shields.io/badge/DMZ-Web%20Only-8957E5?style=for-the-badge)
![Design](https://img.shields.io/badge/Design-Router--on--a--Stick-F08C00?style=for-the-badge)
![Evidence](https://img.shields.io/badge/Evidence-19%20Screenshots-1F6FEB?style=for-the-badge)

**A Cisco IOS zone-based firewall that protects Staff, DMZ and Guest zones from the Outside, with every allowed flow and every blocked flow backed by a screenshot.**

</div>

---

## 📑 Contents

1. [Network design](#s01)
2. [Foundation: VLANs, trunk and router](#s02)
3. [Security zones and default deny](#s03)
4. [Policies for Staff and Guest](#s04)
5. [Outside to DMZ and the attacker test](#s05)
6. [Failure tests and counters](#s06)
7. [Troubleshooting matrix](#s07)
8. [Design decisions and notes](#s08)
9. [Repository structure](#s09)

---

## 🎯 At a glance

| Skill | What was built | Proof |
|---|---|---|
| VLANs and 802.1Q trunk | 3 VLANs on Core-Switch and one trunk to the router | Fig 02, 03 |
| Router-on-a-stick | Sub-interfaces G0/1.10, .20, .30 plus a separate Outside port G0/0 | Fig 04 |
| Security zones | INSIDE (Staff), DMZ, GUEST, OUTSIDE | Fig 07 |
| Default deny | Everything between zones is blocked until a policy exists | Fig 05, 06, 08, 09, 10 |
| Stateful inspection policies | Staff, Guest and Outside policies, web only where needed | Fig 11 to 15 |
| Failure tests | Hacked DMZ server, policy removed and restored | Fig 16, 17 |
| Counters | Matched classes and dropped packets on the router | Fig 18, 19 |

---

<a id="s01"></a>

## 🧭 01 · Network design

![Section](https://img.shields.io/badge/Four%20Zones%20%C2%B7%20Router--on--a--Stick%20%C2%B7%20Linux%20Hosts-0A66C2?style=for-the-badge)

**What it is.** One IOSv router (`ZBF-Edge-FW`) is the firewall. One trunk (G0/1) carries the Staff, DMZ and Guest VLANs from `Core-Switch`. A separate physical port (G0/0) connects the Outside network, where a web server (`Internet-Sim`) and an attacker (`External-Attacker`) live. The end devices are Linux nodes.

<p align="center">
  <img src="images/01-topology.png" alt="CML topology with ZBF-Edge-FW, two switches and six end devices" width="95%">
</p>
<p align="center"><em>Figure 01 · The CML topology. G0/1 is the trunk for VLANs 10, 20 and 30. G0/0 is the separate Outside link.</em></p>

### Cabling

| # | From | To | Network |
|---|---|---|---|
| 1 | ZBF-Edge-FW G0/1 | Core-Switch E0/0 | Trunk VLAN 10, 20, 30 |
| 2 | ZBF-Edge-FW G0/0 | Outside-Switch E0/0 | 203.0.113.0/24 |
| 3 | Core-Switch E0/1 | Staff-PC-1 | VLAN 10 · 192.168.10.0/24 |
| 4 | Core-Switch E0/2 | Staff-PC-2 | VLAN 10 · 192.168.10.0/24 |
| 5 | Core-Switch E0/3 | DMZ-Web-Server (ens2) | VLAN 20 · 192.168.20.0/24 |
| 6 | Core-Switch E1/0 | Guest-PC-1 | VLAN 30 · 192.168.30.0/24 |
| 7 | Outside-Switch E0/1 | Internet-Sim (ens2) | 203.0.113.0/24 |
| 8 | Outside-Switch E0/2 | External-Attacker | 203.0.113.0/24 |

### Addressing and zones

| Device | IP address | Gateway | Zone |
|---|---|---|---|
| ZBF-Edge-FW G0/1.10 | 192.168.10.1/24 | n/a | INSIDE |
| ZBF-Edge-FW G0/1.20 | 192.168.20.1/24 | n/a | DMZ |
| ZBF-Edge-FW G0/1.30 | 192.168.30.1/24 | n/a | GUEST |
| ZBF-Edge-FW G0/0 | 203.0.113.1/24 | n/a | OUTSIDE |
| Staff-PC-1 | 192.168.10.11/24 | 192.168.10.1 | INSIDE |
| Staff-PC-2 | 192.168.10.12/24 | 192.168.10.1 | INSIDE |
| DMZ-Web-Server | 192.168.20.10/24 | 192.168.20.1 | DMZ |
| Guest-PC-1 | 192.168.30.11/24 | 192.168.30.1 | GUEST |
| Internet-Sim | 203.0.113.10/24 | 203.0.113.1 | OUTSIDE |
| External-Attacker | 203.0.113.66/24 | 203.0.113.1 | OUTSIDE |

### Policy plan

| Direction | Allowed | Everything else |
|---|---|---|
| INSIDE to OUTSIDE | ICMP, HTTP, HTTPS | Dropped |
| INSIDE to DMZ | HTTP, HTTPS | Dropped (ping is blocked) |
| GUEST to OUTSIDE | HTTP, HTTPS | Dropped |
| OUTSIDE to DMZ | HTTP, HTTPS | Dropped |
| Any other direction (DMZ to Staff, Outside to Staff, Guest to Staff or DMZ) | Nothing, no zone-pair exists | Dropped |

---

<a id="s02"></a>

## 🧱 02 · Foundation: VLANs, trunk and router

![Section](https://img.shields.io/badge/VLANs%20%C2%B7%20802.1Q%20Trunk%20%C2%B7%20Sub--interfaces-0E8A6D?style=for-the-badge)

**What it is.** The base network with no firewall yet. Core-Switch holds the three VLANs and one trunk. The router has one sub-interface per VLAN and acts as the default gateway for each. This is the **before** state.

<p align="center">
  <img src="images/02-switch-trunk-encapsulation-quirk.png" alt="Trunk mode rejected until encapsulation dot1q is set" width="95%">
</p>
<p align="center"><em>Figure 02 · Simulator quirk. On the iol-l2 switch, <code>switchport mode trunk</code> is rejected while the encapsulation is Auto. After <code>switchport trunk encapsulation dot1q</code> the trunk comes up and the allowed list is set to 10, 20, 30.</em></p>

<p align="center">
  <img src="images/03-core-switch-vlans-and-trunk.png" alt="show vlan brief and show interfaces trunk on Core-Switch" width="95%">
</p>
<p align="center"><em>Figure 03 · VLAN 10 STAFF on Et0/1 and Et0/2, VLAN 20 DMZ on Et0/3, VLAN 30 GUEST on Et1/0. Et0/0 is trunking with 802.1q and VLANs 10, 20, 30 allowed and active.</em></p>

<p align="center">
  <img src="images/04-router-interfaces-up.png" alt="show ip interface brief on ZBF-Edge-FW" width="95%">
</p>
<p align="center"><em>Figure 04 · G0/0 holds 203.0.113.1 and the three sub-interfaces G0/1.10, G0/1.20 and G0/1.30 hold the gateway addresses. All are up/up.</em></p>

### Before and after: no firewall

<p align="center">
  <img src="images/05-before-staff-reaches-everything.png" alt="Staff-PC-1 pings every network successfully" width="95%">
</p>
<p align="center"><em>Figure 05 · <strong>Before</strong> · Staff-PC-1 gets replies from its gateway, the DMZ server, Guest-PC-1, Internet-Sim and the attacker. With no zones, the router forwards everything.</em></p>

<p align="center">
  <img src="images/06-before-attacker-reaches-staff-and-dmz.png" alt="External-Attacker pings Staff-PC-1 and the DMZ server successfully" width="95%">
</p>
<p align="center"><em>Figure 06 · <strong>Before</strong> · External-Attacker reaches Staff-PC-1 (192.168.10.11) and the DMZ server (192.168.20.10). This is the exposure the firewall must remove.</em></p>

---

<a id="s03"></a>

## 🚧 03 · Security zones and default deny

![Section](https://img.shields.io/badge/Zones%20%C2%B7%20Default%20Deny%20%C2%B7%20Self%20Zone-2EA44F?style=for-the-badge)

**What it is.** A zone is a named group of interfaces. Once an interface joins a zone, traffic between different zones is dropped unless a zone-pair policy allows it. This section adds the zones and nothing else.

```text
zone security INSIDE
zone security DMZ
zone security GUEST
zone security OUTSIDE
!
interface GigabitEthernet0/1.10
 zone-member security INSIDE
interface GigabitEthernet0/1.20
 zone-member security DMZ
interface GigabitEthernet0/1.30
 zone-member security GUEST
interface GigabitEthernet0/0
 zone-member security OUTSIDE
```

> **The tricky idea:** traffic to the router itself belongs to the built-in `self` zone, which is open by default. That is why Staff-PC-1 can still ping its gateway in Figure 08 while every other zone is blocked.

<p align="center">
  <img src="images/07-zones-and-members.png" alt="show zone security output" width="95%">
</p>
<p align="center"><em>Figure 07 · <code>show zone security</code>: INSIDE holds G0/1.10, DMZ holds G0/1.20, GUEST holds G0/1.30 and OUTSIDE holds G0/0.</em></p>

### Before and after: zones with no policy

<p align="center">
  <img src="images/08-after-zones-staff-blocked-to-outside.png" alt="Staff-PC-1 reaches its gateway but not Internet-Sim" width="95%">
</p>
<p align="center"><em>Figure 08 · <strong>After</strong> · Staff-PC-1 still reaches its gateway (self zone) but gets 100% packet loss to Internet-Sim (203.0.113.10).</em></p>

<p align="center">
  <img src="images/09-after-zones-attacker-blocked-to-staff.png" alt="External-Attacker gets 100 percent loss to Staff-PC-1" width="95%">
</p>
<p align="center"><em>Figure 09 · <strong>After</strong> · External-Attacker now gets 100% packet loss to Staff-PC-1. Compare with Figure 06.</em></p>

<p align="center">
  <img src="images/10-before-policy-web-blocked.png" alt="Staff-PC-2 web requests time out" width="95%">
</p>
<p align="center"><em>Figure 10 · <strong>Before the policies</strong> · Staff-PC-2 web requests to the DMZ server and to Internet-Sim both time out. The web servers are running, so the firewall is the cause.</em></p>

---

<a id="s04"></a>

## 🔎 04 · Policies for Staff and Guest

![Section](https://img.shields.io/badge/Class--maps%20%C2%B7%20Policy--maps%20%C2%B7%20Zone--pairs-8957E5?style=for-the-badge)

**What it is.** A class-map says which traffic to match, a policy-map says what to do with it, and a zone-pair binds the policy to one direction between two zones. `inspect` makes the firewall stateful: it tracks the session and lets the reply back in automatically.

```text
class-map type inspect match-any ICMP-AND-WEB
 match protocol icmp
 match protocol http
 match protocol https
class-map type inspect match-any WEB-TRAFFIC
 match protocol http
 match protocol https
!
policy-map type inspect INSIDE-TO-OUTSIDE-POLICY
 class type inspect ICMP-AND-WEB
  inspect
 class class-default
  drop
policy-map type inspect INSIDE-TO-DMZ-POLICY
 class type inspect WEB-TRAFFIC
  inspect
 class class-default
  drop
policy-map type inspect GUEST-TO-OUTSIDE-POLICY
 class type inspect WEB-TRAFFIC
  inspect
 class class-default
  drop
!
zone-pair security IN-TO-OUT-ZP source INSIDE destination OUTSIDE
 service-policy type inspect INSIDE-TO-OUTSIDE-POLICY
zone-pair security IN-TO-DMZ-ZP source INSIDE destination DMZ
 service-policy type inspect INSIDE-TO-DMZ-POLICY
zone-pair security GUEST-TO-OUT-ZP source GUEST destination OUTSIDE
 service-policy type inspect GUEST-TO-OUTSIDE-POLICY
```

> **The tricky idea:** no zone-pair exists from OUTSIDE to INSIDE, yet Staff gets answers from Internet-Sim. The return traffic is allowed because the firewall remembers the session that Staff started. `class class-default` with `drop` is written on purpose, so the router counts the packets it drops (Figure 18).

<p align="center">
  <img src="images/11-four-zone-pairs.png" alt="show zone-pair security with four zone-pairs" width="95%">
</p>
<p align="center"><em>Figure 11 · <code>show zone-pair security</code> lists the four zone-pairs: IN-TO-OUT-ZP, IN-TO-DMZ-ZP, GUEST-TO-OUT-ZP and OUT-TO-DMZ-ZP (added in section 05). There is no pair that starts in OUTSIDE and ends in INSIDE.</em></p>

### Before and after: Staff

<p align="center">
  <img src="images/12-staff-web-and-ping-allowed.png" alt="Staff-PC-2 loads both web pages, pings Outside, cannot ping the DMZ" width="95%">
</p>
<p align="center"><em>Figure 12 · <strong>After</strong> · Staff-PC-2 loads both web pages (Internet-Sim and DMZ-Web-Server), pings Internet-Sim successfully, and gets 100% loss when it pings the DMZ server. Staff is web only to the DMZ. Compare with Figure 10.</em></p>

### Before and after: Guest

<p align="center">
  <img src="images/13-guest-web-only.png" alt="Guest-PC-1 loads Internet-Sim only" width="95%">
</p>
<p align="center"><em>Figure 13 · Guest-PC-1 loads the Internet-Sim page. The DMZ web request times out, and pings to Internet-Sim and to Staff-PC-1 show 100% loss. A guest gets web access to the Outside and nothing else.</em></p>

---

<a id="s05"></a>

## 🛡️ 05 · Outside to DMZ and the attacker test

![Section](https://img.shields.io/badge/DMZ%20%C2%B7%20Web%20Only%20%C2%B7%20Attacker%20Test-D73A49?style=for-the-badge)

**What it is.** The DMZ web server must be reachable from the Outside, but only for web traffic. The attacker should open the page and nothing more.

```text
policy-map type inspect OUTSIDE-TO-DMZ-POLICY
 class type inspect WEB-TRAFFIC
  inspect
 class class-default
  drop
!
zone-pair security OUT-TO-DMZ-ZP source OUTSIDE destination DMZ
 service-policy type inspect OUTSIDE-TO-DMZ-POLICY
```

<p align="center">
  <img src="images/14-attacker-dmz-web-only.png" alt="External-Attacker before and after the OUTSIDE to DMZ policy" width="95%">
</p>
<p align="center"><em>Figure 14 · <strong>Before</strong> the policy the attacker's web request to 192.168.20.10 times out. <strong>After</strong> it, the same request prints <code>DMZ-Web-Server</code>, while pings to the DMZ server, Staff-PC-1 and Guest-PC-1 all show 100% loss.</em></p>

<p align="center">
  <img src="images/15-dmz-server-log-sources.png" alt="DMZ web server log with three source addresses" width="95%">
</p>
<p align="center"><em>Figure 15 · The DMZ server's own log shows who got through: 192.168.10.12 (Staff-PC-2), 192.168.10.11 (Staff-PC-1) and 203.0.113.66 (External-Attacker). Guest-PC-1 never appears, because Guest has no policy to the DMZ.</em></p>

---

<a id="s06"></a>

## 🌐 06 · Failure tests and counters

![Section](https://img.shields.io/badge/Hacked%20DMZ%20%C2%B7%20Policy%20Removal%20%C2%B7%20Counters-F08C00?style=for-the-badge)

**What it is.** Tests that try to break the design on purpose, then read the router's counters.

<p align="center">
  <img src="images/16-compromised-dmz-blocked.png" alt="DMZ-Web-Server cannot reach Staff, Guest or Outside" width="95%">
</p>
<p align="center"><em>Figure 16 · <strong>Hacked DMZ test</strong> · From DMZ-Web-Server, pings to Staff-PC-1 and Guest-PC-1 show 100% loss and a web request to Internet-Sim times out after 3 seconds. A compromised DMZ server cannot move sideways or call out.</em></p>

<p align="center">
  <img src="images/17-policy-removed-then-restored.png" alt="Staff-PC-2 web request fails after policy removal and works after restore" width="95%">
</p>
<p align="center"><em>Figure 17 · <strong>Remove and restore</strong> · With the INSIDE-TO-DMZ policy removed from IN-TO-DMZ-ZP, Staff-PC-2's web request times out. After the policy is put back, the same request prints <code>DMZ-Web-Server</code>.</em></p>

<p align="center">
  <img src="images/18-router-drop-and-inspect-counters.png" alt="Counters for OUT-TO-DMZ-ZP" width="95%">
</p>
<p align="center"><em>Figure 18 · Counters for OUT-TO-DMZ-ZP. The <code>http</code> class matched traffic and 20 TCP packets were inspected. <code>class-default</code> shows <strong>Drop 2 packets, 128 bytes</strong>, which are the attacker's 2 pings to the DMZ server.</em></p>

<p align="center">
  <img src="images/19-staff-to-outside-policy-counters.png" alt="Counters for IN-TO-OUT-ZP" width="95%">
</p>
<p align="center"><em>Figure 19 · Counters for IN-TO-OUT-ZP. ICMP matched 3 packets and HTTP matched 2 packets. <code>class-default</code> shows 0 dropped packets, so everything Staff sent to the Outside matched an allowed class.</em></p>

---

<a id="s07"></a>

## 🧰 07 · Troubleshooting matrix

![Section](https://img.shields.io/badge/Symptoms%20%C2%B7%20Causes%20%C2%B7%20Fixes-57606A?style=for-the-badge)

| Symptom | Likely cause | How it was tested | Result | Evidence |
|---|---|---|---|---|
| `switchport mode trunk` rejected | Trunk encapsulation is still Auto on iol-l2 | Set `switchport trunk encapsulation dot1q`, then `switchport mode trunk` | Trunk up, VLANs 10, 20, 30 allowed | Fig 02, 03 |
| Staff can ping the gateway but nothing else after zones | Zones exist but no zone-pair policy yet | Pinged gateway and Internet-Sim from Staff-PC-1 | Gateway answers (self zone), Outside is dropped | Fig 08 |
| Attacker reaches Staff before the firewall | No zones, router forwards everything | Pinged Staff-PC-1 from External-Attacker before and after zones | Replies before, 100% loss after | Fig 06, 09 |
| Web request times out although the server runs | No policy for that direction | Removed and restored the INSIDE-TO-DMZ policy | Timeout without policy, page with policy | Fig 10, 17 |
| Zone-pair showed the wrong zones after a bad paste | A pair with that name already existed with other zones | Removed the pair and created it again | Four correct zone-pairs | Fig 11 |
| Web server showed a folder listing instead of the page | Server was started in the home folder, not `~/www` | Ran `cd ~/www` and restarted the server | Page prints `DMZ-Web-Server` | Fig 15, 17 |
| Ping to DMZ fails but web works | Policy allows only HTTP and HTTPS to the DMZ | Pinged and browsed from Staff-PC-2 and from the attacker | Web works, ping drops | Fig 12, 14 |

---

<a id="s08"></a>

## 📝 08 · Design decisions and notes

![Section](https://img.shields.io/badge/Decisions%20%C2%B7%20Limits%20%C2%B7%20Simulator%20Notes-0969DA?style=for-the-badge)

**Design decisions**

- **Zones instead of ACLs.** A zone-based firewall is stateful. Staff starts a session and the reply is allowed back without a second rule.
- **Four zones, not three.** Guest is separate from Staff, so a guest can reach the Outside but never Staff or the DMZ.
- **A physical Outside port.** The Outside network sits on G0/0, not on another VLAN of the same trunk, so the untrusted side has its own wire.
- **Web only to the DMZ.** Staff and the attacker can only use HTTP and HTTPS to the DMZ. Ping is blocked on purpose to show how narrow a policy can be.
- **Explicit `class-default drop`.** It gives a packet counter for dropped traffic (Figure 18).
- **No DMZ policy to other zones.** A hacked DMZ server has no allowed path out (Figure 16).

**Limits**

- There is no NAT in this lab. The Outside uses the 203.0.113.0/24 documentation range and sees private Staff addresses.
- The firewall allows ICMP, HTTP and HTTPS only. It does not inspect application content.

**Notes on the simulator**

- On the iol-l2 switch, set `switchport trunk encapsulation dot1q` before `switchport mode trunk` (Figure 02).
- The Desktop nodes print a fixed `ttl=42` in every ping reply, so TTL is not used as proof of hop count.
- End-device IP addresses are set with `ip addr` commands and are lost when a node restarts. See `configs/linux-hosts.md`.
- The two web servers use `python3 -m http.server 80`, which needs no internet.
- A long command can scroll sideways in the router console. `terminal width 200` fixes it.

---

<a id="s09"></a>

## 📂 Repository structure

```text
zone-based-firewall-dmz-guest-isolation/
├── README.md
├── configs/
│   ├── zbf-edge-fw.txt
│   ├── core-switch.txt
│   ├── outside-switch.txt
│   └── linux-hosts.md
└── images/
    ├── 01-topology.png
    ├── 02-switch-trunk-encapsulation-quirk.png
    ├── 03-core-switch-vlans-and-trunk.png
    ├── 04-router-interfaces-up.png
    ├── 05-before-staff-reaches-everything.png
    ├── 06-before-attacker-reaches-staff-and-dmz.png
    ├── 07-zones-and-members.png
    ├── 08-after-zones-staff-blocked-to-outside.png
    ├── 09-after-zones-attacker-blocked-to-staff.png
    ├── 10-before-policy-web-blocked.png
    ├── 11-four-zone-pairs.png
    ├── 12-staff-web-and-ping-allowed.png
    ├── 13-guest-web-only.png
    ├── 14-attacker-dmz-web-only.png
    ├── 15-dmz-server-log-sources.png
    ├── 16-compromised-dmz-blocked.png
    ├── 17-policy-removed-then-restored.png
    ├── 18-router-drop-and-inspect-counters.png
    └── 19-staff-to-outside-policy-counters.png
```

---

<div align="center">

Built and documented by [@mlungisi707](https://github.com/mlungisi707)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" width="100%" alt="footer"/>

</div>
