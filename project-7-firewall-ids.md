# Project 7: Firewall + IDS Mini Setup

## Objective

Configure and demonstrate a layered network security system by using
`iptables` as a firewall to control network traffic, and Suricata as an
Intrusion Detection System (IDS) to monitor and detect suspicious activity
such as Nmap scanning, in a controlled lab environment.

## Steps Performed

### Part A — Firewall (iptables)

1. **Identify network interfaces:**
   ```bash
   ip addr
   ```
   Used to determine the interface Suricata would monitor and the test
   machine's IP.

2. **Review the existing iptables configuration:**
   ```bash
   sudo iptables -L -v -n
   ```
   Displays the `INPUT` (incoming), `OUTPUT` (outgoing), and `FORWARD`
   (routed) chains and their current policies (`ACCEPT` allows traffic,
   `DROP` blocks it).

3. **Add a DROP rule** for a selected port (e.g. 8080):
   ```bash
   sudo iptables -A INPUT -p tcp --dport 8080 -j DROP
   ```
   Verified with `sudo iptables -L -v -n`.

4. **Add an ACCEPT rule** for a selected port (e.g. SSH, 22):
   ```bash
   sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
   ```
   Re-verified the rule set, confirming the firewall could selectively
   allow and block traffic.

### Part B — IDS (Suricata)

5. **Install Suricata:**
   ```bash
   sudo apt update
   sudo apt install suricata -y
   suricata --version
   ```

6. **Identify the monitoring interface** with `ip addr` and select the
   interface connected to the lab network.

7. **Configure Suricata** by editing `/etc/suricata/suricata.yaml`,
   confirming the `HOME_NET` setting correctly describes the lab network.

8. **Update detection rules:**
   ```bash
   sudo suricata-update
   ls /var/lib/suricata/rules/
   ```

9. **Start the service:**
   ```bash
   sudo systemctl start suricata
   sudo systemctl status suricata
   ```
   A running/active status confirmed Suricata was monitoring traffic.

### Part C — Generate and Observe Alerts

10. **Generate scanning traffic** against the authorized test VM:
    ```bash
    nmap -sV <TEST_VM_IP>
    ```
    `-sV` performs service/version detection on the target. The scan was
    run only against the authorized lab/test machine.

11. **Monitor Suricata's alert log:**
    ```bash
    sudo tail -f /var/log/suricata/fast.log
    ```
    Suricata generated alerts when its rules matched the scanning activity.

12. **Examine the detailed event log** for richer context:
    ```bash
    sudo tail -n 20 /var/log/suricata/eve.json
    ```
    Includes source/destination IP, ports, protocol, timestamp, and
    alert/event details.

13. **Re-check firewall counters:**
    ```bash
    sudo iptables -L -v -n
    ```
    Packet/byte counters were reviewed to confirm traffic had matched the
    configured firewall rules.

## Observations

1. `iptables` was successfully configured to control inbound traffic via
   `ACCEPT`/`DROP` rules on selected TCP ports, verified with
   `sudo iptables -L -v -n`.
2. Suricata was successfully installed and configured as the IDS.
3. Suricata monitored traffic and logged alerts in `fast.log`, including
   events such as invalid ICMPv4 checksums and unknown Ethertypes.
4. Nmap traffic was generated against the authorized test VM; the scan
   confirmed the target was reachable, with the scanned TCP ports reported
   as filtered (consistent with the firewall rules in place).
5. Suricata's logs confirmed it was actively observing and recording
   network events during the scan.

## Conclusion

This project demonstrated layered network security by combining `iptables`
(preventive control — allowing/blocking traffic by rule) with Suricata
(detective control — monitoring and alerting on suspicious activity). Nmap
was used in the controlled lab to generate scanning traffic that Suricata
successfully detected and logged. Combining a firewall with an IDS provides
stronger protection than either alone: the firewall restricts what traffic
is permitted, while the IDS continuously monitors and flags suspicious
behavior that occurs within or around those rules.
