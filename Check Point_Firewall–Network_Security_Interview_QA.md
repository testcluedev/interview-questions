# Check Point Firewall – Network Security Interview Q&A

## 1. What are the main differences between Check Point hardware appliances and virtual firewalls?
- **Hardware Appliance**: Purpose-built device with dedicated CPU, memory, and acceleration cards for firewall processing. Comes with Check Point GAiA OS pre-installed.  
- **Virtual Firewall**: Runs on a hypervisor (VMware, KVM, Hyper-V) or cloud platform (AWS, Azure). Shares hardware with other VMs and is more flexible for scaling but may have lower performance depending on host resources.

---

## 2. Can you explain the steps to install a Check Point firewall gateway from scratch?
1. Boot the appliance or VM with the GAiA OS image.
2. Perform the initial configuration (IP address, hostname, admin password).
3. Connect to the web interface or CLI to configure management settings.
4. Define the gateway in SmartConsole (Security Management Server).
5. Establish SIC between gateway and management server.
6. Push initial security policy.

---

## 3. What are the supported platforms for deploying a virtual Check Point firewall?
- VMware ESXi  
- KVM  
- Microsoft Hyper-V  
- OpenStack  
- Public clouds: AWS, Azure, Google Cloud Platform (CloudGuard)

---

## 4. How do you perform a clean install vs. an upgrade of a Check Point firewall?
- **Clean Install**: Re-image the device with the GAiA OS ISO, losing all previous configuration. Used for fresh deployments or recovery.
- **Upgrade**: Use CPUSE (Check Point Upgrade Service Engine) or advanced upgrade methods to retain existing configuration and update to a newer version.

---

## 5. How is a security policy created and installed in Check Point Firewalls?
- Policies are created in **SmartConsole** under the **Security Policies** tab.
- Define rules for source, destination, service, and action (accept/drop).
- Install the policy on selected gateways to enforce the rules.

---

## 6. Can you explain the difference between the Access Control Policy and the NAT Policy?
- **Access Control Policy**: Determines whether traffic is allowed or blocked based on rule matching.
- **NAT Policy**: Translates source/destination IPs or ports, typically for public access to internal resources.

---

## 7. What is the function of the Check Point Management Server, and how does it interact with gateways?
- Stores and manages security policies, objects, and configurations.
- Pushes policies to gateways over SIC.
- Collects logs from gateways for analysis.

---

## 8. What is SIC (Secure Internal Communication) in Check Point, and why is it required?
- **SIC** encrypts and authenticates communication between Check Point components (e.g., management server and gateways).
- Uses certificates for mutual authentication.
- Without SIC, policy installation and log transfer cannot occur.

---

## 9. If SIC is broken between the gateway and management server, how do you re-establish it?
1. Reset SIC on the gateway (via GAiA web UI or CLI: `cpconfig`).
2. Create a new one-time password on the gateway.
3. In SmartConsole, edit the gateway object and enter the new one-time password.
4. Test SIC and push policy.

---

## 10. Where do you configure static routes on a Check Point firewall — on the gateway or management server? Why?
- Routes are configured **directly on the gateway** (via GAiA web UI or CLI).
- The management server does not handle data plane routing; it’s for control and policy management.

---

## 11. Can routing be managed centrally from the management server in Check Point? Explain the limitations.
- Direct routing configuration is **not managed** from the management server.
- However, scripts or orchestration tools can push config to gateways.
- Centralized routing control is not natively integrated into SmartConsole.

---

## 12. How do you verify route configuration and connectivity on a Check Point firewall gateway?
- CLI commands:
  - `show route` – displays routing table.
  - `ping <IP>` – tests connectivity.
  - `traceroute <IP>` – traces the route path.

---

## 13. What HA options are available for Check Point firewalls in on-premises deployments?
- **ClusterXL**:
  - Active/Standby (High Availability mode)
  - Active/Active (Load Sharing mode)
- VRRP (Virtual Router Redundancy Protocol) for interoperability with non-Check Point devices.

---

## 14. Can you describe the differences between Active/Standby and Active/Active configurations?
- **Active/Standby**: One gateway processes traffic while the other is on standby; failover occurs if the active fails.
- **Active/Active**: Both gateways process traffic simultaneously; sessions are distributed.

---

## 15. How does high availability work for Check Point firewalls deployed in cloud environments (e.g., AWS, Azure)?
- Uses **CloudGuard HA** templates:
  - In AWS: Uses route table updates and Elastic IP reassignment for failover.
  - In Azure: Uses Azure Load Balancer or scripts to update UDR (User Defined Routes).
- Session sync may be limited depending on cloud platform capabilities.

---

## 16. What is ClusterXL and how does it maintain session synchronization between gateways?
- **ClusterXL** is Check Point’s HA and load sharing technology.
- It synchronizes session tables, NAT tables, and connection states between members to ensure uninterrupted traffic during failover.

---

## 17. Can you walk through the TCP 3-way handshake process?
1. **SYN**: Client sends SYN to initiate a connection.
2. **SYN-ACK**: Server responds with SYN-ACK to acknowledge.
3. **ACK**: Client sends ACK, completing the handshake and establishing a TCP session.

---

## 18. What does the TCP RST flag indicate, and in what scenarios might you see it?
- **RST** means "reset" — used to abruptly terminate a connection.
- Seen when:
  - Application is not listening on the port.
  - Firewall or host rejects the connection.
  - Protocol error occurs.

---

## 19. What does the TCP FIN flag indicate, and how does it differ from RST in connection termination?
- **FIN**: Gracefully closes a connection, allowing both sides to finish sending remaining data.
- **RST**: Immediately drops the connection without completing data transfer.

---

## 20. How would you troubleshoot an application connectivity issue if you see repeated TCP RST packets in the firewall logs?
- Check if firewall policy is dropping or rejecting traffic.
- Verify the application is running and listening on the target port.
- Ensure there’s no asymmetric routing causing state mismatch.
- Use packet captures (`tcpdump`, `fw monitor`) to trace traffic flow.

---
