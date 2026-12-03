# Linux hosts (Desktops and Ubuntu nodes)

The end devices in CML are Linux nodes, so they are configured with `ip` commands. Find the port name first with `ip -br link`. It is `eth0` on a Desktop and `ens2` on an Ubuntu node.

> These settings are lost when a node restarts. Type them again after a restart.

## Addressing

| Device | Node type | Port | IP address | Default gateway | Hostname |
|---|---|---|---|---|---|
| Staff-PC-1 | Desktop | eth0 | 192.168.10.11/24 | 192.168.10.1 | Staff-PC-1 |
| Staff-PC-2 | Desktop | eth0 | 192.168.10.12/24 | 192.168.10.1 | Staff-PC-2 |
| Guest-PC-1 | Desktop | eth0 | 192.168.30.11/24 | 192.168.30.1 | Guest-PC-1 |
| External-Attacker | Desktop | eth0 | 203.0.113.66/24 | 203.0.113.1 | External-Attacker |
| DMZ-Web-Server | Ubuntu | ens2 | 192.168.20.10/24 | 192.168.20.1 | DMZ-Web-Server |
| Internet-Sim | Ubuntu | ens2 | 203.0.113.10/24 | 203.0.113.1 | Internet-Sim |

## Commands (example: Staff-PC-1)

```text
sudo ip addr add 192.168.10.11/24 dev eth0
sudo ip link set eth0 up
sudo ip route add default via 192.168.10.1
sudo hostname Staff-PC-1
```

On a Desktop where `sudo` is not found, drop `sudo`. Open a new terminal tab afterwards so the prompt shows the new hostname.

## Web servers (Ubuntu nodes)

DMZ-Web-Server:

```text
mkdir -p ~/www && cd ~/www
echo "DMZ-Web-Server" > index.html
sudo python3 -m http.server 80
```

Internet-Sim (same steps, different page text):

```text
mkdir -p ~/www && cd ~/www
echo "Internet-Sim" > index.html
sudo python3 -m http.server 80
```

Always run `cd ~/www` before starting the server. Started from the home folder, the server lists the folder contents instead of showing the page. The server keeps running in its terminal and prints one log line per request with the source address.

## Test commands

```text
ping -c 2 <ip>
wget -T 3 -qO- http://<ip>
curl -m 3 http://<ip>
```

A blocked ping ends with `100% packet loss`. A blocked web request ends with `download timed out` (wget) or `Connection timed out` (curl).
