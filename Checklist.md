# ✅ VPN Configuration Checklist (Network Administrator Best Practices)

> Use this checklist as a secure baseline for **remote-access** and **site-to-site** VPNs. Tailor to your org's policy.


## 1) Planning & Requirements
- [ ] Define business use case(s): remote workforce, vendor access, site-to-site, cloud access.
- [ ] Choose VPN type: Remote Access (SSL/IPsec) or Site-to-Site.
- [ ] Identify user groups and **least-privilege** access requirements.
- [ ] Determine supported platforms (Windows, macOS, iOS, Android, Linux).
- [ ] Select VPN solution (firewall appliance, router, OpenVPN, StrongSwan, commercial).
- [ ] Allocate static public IPs and DNS records for gateways/portals.
- [ ] Document success criteria (availability, latency, concurrent users).

## 2) Server & Network Preparation
- [ ] Use a **dedicated** VPN gateway (avoid co-hosting production apps).
- [ ] Place in **DMZ** or protected network with only required inbound ports.
- [ ] Apply OS and VPN software **patches**; enable auto-updates or a patch cadence.
- [ ] Harden OS: minimal packages, disable unused services, time sync (NTP), secure SSH.
- [ ] Configure firewall rules (ingress/egress) to explicit allow-list.
- [ ] Set accurate **time** (NTP) for cert validation, MFA, and logs.

## 3) Authentication & Identity
- [ ] Enforce **MFA** for all users (TOTP, push, or hardware tokens).
- [ ] Integrate with **central directory** (AD/LDAP/RADIUS/SAML/OIDC).
- [ ] Prohibit shared accounts; require unique user identities.
- [ ] Disable legacy/weak auth (PAP/CHAP/MS-CHAPv2); prefer EAP-TLS or strong methods.
- [ ] Implement lockout/alerting on repeated failures and impossible travel.

## 4) Encryption & Protocols
- [ ] Prefer **IKEv2/IPsec** or **OpenVPN (TLS 1.2/1.3)**. Avoid PPTP and L2TP without IPsec.
- [ ] Ciphers: **AES-256-GCM** (or AES-256-CBC where GCM is unavailable).
- [ ] Integrity: **SHA-256** or stronger (avoid MD5/SHA1).
- [ ] PFS: Enable **Perfect Forward Secrecy**; DH Group **14** (2048-bit) or stronger; prefer ECDHE.
- [ ] Key exchange lifetimes reasonable (e.g., IKE 8h, child SA 1h) with rekey.
- [ ] Disable weak/obsolete suites (3DES, RC4, NULL).

## 5) Certificates, Keys & PKI
- [ ] Stand up an internal **PKI/CA** or use a trusted CA; maintain CRL/OCSP.
- [ ] Minimum RSA 2048-bit or ECDSA P-256 keys; protect private keys.
- [ ] Automate certificate issuance/renewal; track expirations.
- [ ] Pin server certificates on clients where feasible.
- [ ] Restrict key/cert access via filesystem permissions or HSM.

## 6) Access Control & Segmentation
- [ ] Apply **least privilege**: map groups to specific subnets and services.
- [ ] Separate **admin** VPN profile from general user profile.
- [ ] Decide **split tunneling** policy: default route via VPN (most secure) or restrict to corp subnets with business justification.
- [ ] Enforce ACLs at the gateway (e.g., allow RDP/SSH only to admin jump hosts).
- [ ] Restrict lateral movement; segment sensitive systems (PCI/PHI).

## 7) Logging, Monitoring & Alerts
- [ ] Enable connection logs (auth success/failure, source IP, duration, device).
- [ ] Log configuration changes and admin actions.
- [ ] Ship logs to SIEM/central logging (e.g., Syslog, ELK, Splunk).
- [ ] Set alerts for anomalies (unusual geos, off-hours, brute force).
- [ ] Regular log review cadence (weekly) + incident runbooks.

## 8) Performance, HA & Reliability
- [ ] Size bandwidth and concurrent session capacity for peak usage + headroom.
- [ ] Configure **HA/failover**: redundant gateways, state sync if supported.
- [ ] Monitor latency, throughput, CPU/memory, tunnel counts.
- [ ] QoS for critical apps (VoIP/ERP); DSCP markings where supported.
- [ ] Test roaming & unstable network scenarios (mobile, coffee shop Wi-Fi).

## 9) Endpoint Posture & Client Configuration
- [ ] Enforce OS patch level and **EDR/AV** before VPN connection (NAC/posture).
- [ ] Disable access from rooted/jailbroken or unmanaged devices.
- [ ] Lock client config (no user-editable crypto parameters).
- [ ] Use always-on VPN for high-risk roles; disable if conflicts with local regulations.
- [ ] Provide clear user instructions and a help channel.

## 10) Maintenance, Audits & Lifecycle
- [ ] Quarterly user access reviews; deprovision inactive users promptly.
- [ ] Rotate **pre-shared keys** (if used) and secrets on personnel changes.
- [ ] Annual penetration test of VPN exposure and configs.
- [ ] Keep runbooks/diagrams current; version control configs.
- [ ] Schedule periodic crypto review to adopt stronger suites as standards evolve.


### Acceptance Check (Sign-off)
- [ ] Security review complete (crypto, auth, ACLs).
- [ ] Functional tests passed (multi-OS clients, roaming, HA failover).
- [ ] Monitoring + alerting verified in SIEM.
- [ ] Documentation delivered (SOP, user guide, recovery steps).
