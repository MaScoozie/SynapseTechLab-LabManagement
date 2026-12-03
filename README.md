# SynapseTechLab

A simulated small-enterprise IT environment built and run on a single home-lab host: an Active Directory domain with Exchange email, an internal certificate authority, a hardened Linux web server, ZFS backup storage, and a pfSense firewall separating a server subnet from a client subnet.

The lab began as a structured build following *How to Build a Home Lab* by Joshua N. Jenkins, plus bonus sections. This repo documents it **as built**, including the real problems I hit and how I diagnosed and fixed them.

**Author:** Mason Flynn

---

## Skills demonstrated

| Area | What I did |
| --- | --- |
| Windows Server & AD | Domain controller, OUs, users, Group Policy (password, lockout, Kerberos encryption types), DNS forward and reverse zones, forwarders |
| PKI | AD CS Enterprise Root CA; CA-signed certificates for Exchange, Apache and the pfSense web UI; root trust deployed by GPO |
| Email | Exchange Server 2019, mailboxes, OWA, end-to-end mail flow |
| Networking & security | pfSense firewall between two subnets, egress lockdown with aliases, default-deny with logging, OpenVPN |
| Linux | Ubuntu Server (Apache2 + TLS), Ubuntu Desktop domain join with SSSD/Kerberos, netplan and NetworkManager |
| Storage & backup | TrueNAS ZFS pool, SMB share, snapshot restore test; full lab backup with robocopy |
| Troubleshooting | 11 documented incidents, from DNS and routing to licensing and certificates (see below) |
| Hardware | 10-inch rack, keystone patch panel, managed switch, headless host managed over RDP |

---

## Architecture

```mermaid
flowchart LR
    subgraph LAN["LAN · VMnet2 · 192.168.5.0/24"]
        DC["DC (Windows Server 2019)<br/>192.168.5.4 · AD, DNS, root CA"]
        EX["Exchange Server 2019<br/>192.168.5.8 · mail, OWA"]
        WEB["Website (Ubuntu Server)<br/>192.168.5.11 · Apache2 + TLS"]
        NAS["TrueNAS CE 25.10<br/>192.168.5.15 · SMB, ZFS"]
    end
    FW{{"pfSense<br/>LAN .5.254 · OPT1 .6.254"}}
    subgraph OPT1["OPT1 · VMnet3 · 192.168.6.0/24"]
        TS["TechSupport (Windows client)<br/>192.168.6.10"]
        DEV["Dev01 (Ubuntu Desktop)<br/>192.168.6.20"]
    end
    WAN(("Internet<br/>via VMware NAT"))
    LAN --- FW --- OPT1
    FW --- WAN
```

Servers sit on the LAN subnet; client machines sit on OPT1. All traffic between them crosses pfSense, so every host's default gateway is its subnet's pfSense address (.254). Domain machines resolve DNS through the DC, which forwards outside lookups to pfSense.

### Host and physical build

- **Host:** Dell OptiPlex 3050 Micro (i5-7500T, 16 GB RAM, 512 GB NVMe), Windows 10 Pro, VMware Workstation
- **Rack:** 10-inch, 8U, with a keystone patch panel, TP-Link TL-SG108E managed switch, and a 3-bay USB DAS
- **Operation:** runs headless in the rack and is managed over RDP; BIOS set for AC power recovery and Wake-on-LAN

---

## VM inventory

| VM | OS | Role | IP | Network | RAM |
| --- | --- | --- | --- | --- | --- |
| SynapseTechLab.FW | pfSense | Firewall / router between subnets | 192.168.5.254, 192.168.6.254 | VMnet2 + VMnet3 | 2 GB |
| SynapseTechLab.DC | Windows Server 2019 | Domain controller, DNS, AD CS root CA | 192.168.5.4 | LAN | 4 GB |
| SynapseTechLab.Exchange | Windows Server 2019 | Exchange Server 2019 | 192.168.5.8 | LAN | 8 GB |
| SynapseTechLab.Website | Ubuntu Server 26.04 LTS | Apache2 web server with TLS | 192.168.5.11 | LAN | 2 GB |
| TrueNAS | TrueNAS CE 25.10 | SMB backup share, ZFS snapshots | 192.168.5.15 | LAN | 4 GB |
| TechSupport | Windows Enterprise | Domain-joined workstation | 192.168.6.10 | OPT1 | 3 GB |
| Dev01 | Ubuntu Desktop | Domain-joined dev machine (SSSD/Kerberos) | 192.168.6.20 | OPT1 | 4 GB |

RAM is the main constraint: the firewall, DC and Exchange together use 14 of the host's 16 GB, so VMs are run in planned groups.

---

## Identity and services

**Active Directory** (domain `SynapseTechLab.org`)

- 14 users across IT, HR and Developers OUs under an Organization OU
- Password policy: 12-character minimum, complexity on, 24 remembered, 90-day maximum age. Lockout after 5 bad attempts for 15 minutes
- AD-integrated reverse lookup zones for both subnets; static A records for the firewall and web server

**Group Policy**

| GPO | Linked to | Sets |
| --- | --- | --- |
| Default Domain Policy | Domain | Password, lockout and Kerberos ticket policy |
| Default Domain Controllers Policy | Domain Controllers OU | Kerberos encryption: AES128, AES256 and future types allowed; DES and RC4 blocked |
| Allowing Remote Desktop | Organization OU | Enables Remote Desktop for staff and workstations |
| Mount share drive | Domain | Maps a network share drive |

**Certificates (AD CS)**

- Enterprise Root CA on the DC; root trust reaches every domain machine through Group Policy, with no manual imports
- CA-issued certificates for `exchange.synapsetechlab.org` (IIS and SMTP), `www.synapsetechlab.org` (Apache) and `firewall.synapsetechlab.org` (pfSense web UI), each with subjectAltNames for the names clients actually use

**Exchange Server 2019:** mailboxes, OWA with no certificate warnings, confirmed end-to-end mail flow, Office 2019 deployed with the Office Deployment Tool.

**Web server:** Ubuntu Server running Apache2 on ports 80 and 443, managed over SSH, with a CA-signed certificate.

**Backup:** TrueNAS SMB share on a ZFS pool, with a restore tested end to end: write a file from Windows, snapshot, delete, restore from `.zfs/snapshot/`.

### Firewall policy (pfSense)

- **LAN egress is default-deny.** Only web (TCP 80/443 through a `Web_Ports` alias), NTP (UDP 123), ICMP, and DNS and HTTPS to pfSense itself are allowed out. The default deny logs every block.
- **OPT1 (clients) cannot reach the firewall's web UI or RDP.** Administration happens only from the LAN side.
- The web UI uses a certificate from the domain CA, so it loads as secure on domain machines.

---

## Troubleshooting case studies

Each of these was a real failure in the lab.

### 1. Exchange could not reach the other subnet
- **Symptom:** traffic between Exchange and the client subnet failed, even with correct firewall rules.
- **Cause:** Exchange's default gateway was 192.168.5.1 (the host's virtual adapter) instead of pfSense at 192.168.5.254.
- **Fix:** corrected the gateway. **Lesson:** a wrong gateway breaks cross-subnet traffic silently, so check routing before firewall rules.

### 2. Ubuntu domain join failed with a Kerberos encryption-type error
- **Symptom:** Dev01 kept failing SSSD/Kerberos authentication.
- **Cause:** "Configure encryption types allowed for Kerberos" in the Default Domain Controllers Policy, a server-side setting.
- **Fix:** set it to allow AES128, AES256 and future types, and block DES and RC4. **Lesson:** when a client error survives client-side fixes, check the server and its policy.

### 3. DNS records did not take effect
- **Symptom:** pfSense host overrides did nothing for domain machines, and A records created in DNS Manager disappeared.
- **Cause:** domain machines use the DC for DNS, not pfSense. DNS Manager also rolls back an A record when its PTR record fails because no reverse zone exists.
- **Fix:** created records on the DC with `Add-DnsServerResourceRecordA`, then added reverse zones for both subnets. **Lesson:** know which server is authoritative for each client.

### 4. TrueNAS pool vanished after reboot
- **Symptom:** the ZFS pool was missing after each restart, and paths were double-nested (`/mnt/mnt/backups`).
- **Cause:** the pool was created with `zpool create` instead of TrueNAS's import workflow, and `-m` clashed with TrueNAS's `/mnt/<pool>` convention.
- **Fix:** imported the pool through TrueNAS, dropped `-m`, and identified disks by `/dev/disk/by-path/`.

### 5. Firewall tests gave false passes
- **Symptom:** rules appeared to work when tested.
- **Cause:** testing from the machine being hardened bypasses its own rules.
- **Fix:** verified every rule from a separate machine.

### 6. Dev01 dropped off the domain
- **Symptom:** Dev01 couldn't authenticate domain users, although `realm list` still showed it joined.
- **Cause:** its adapter had moved to VMware NAT, putting it outside the lab with no route or DNS to the DC. A stale `dhcp4: yes` in netplan also kept overriding the static address.
- **Fix:** moved it to the client subnet, set a static address with `nmcli`, removed the interface from the netplan file, and confirmed `kinit` returned an AES256 ticket. **Lesson:** check the network layer before suspecting the domain join.

### 7. The DC shut itself down every hour
- **Symptom:** the DC powered off mid-session.
- **Cause:** its Windows Server evaluation had expired (0xC004FC07), and the licensing service shut it down hourly (event 1074).
- **Fix:** `slmgr /rearm` and a restart, giving 180 more days. **Lesson:** when a server goes down on its own, read the System log (events 1074, 6008, 41) before guessing.

### 8. The internal web site was "Not secure"
- **Symptom:** the HTTPS site loaded but browsers flagged it.
- **Cause:** Apache used a self-signed certificate with a misspelled name and no subjectAltName.
- **Fix:** generated a key and request with `openssl req` (SANs for name and IP), signed it on the DC with `certreq` and the WebServer template, and pointed Apache at it. **Lesson:** an internal CA only helps if every service uses its certificates, with the names clients really type.

### 9. Exchange could not activate: dead DNS forwarders
- **Symptom:** `slmgr /ato` failed with 0x80072EE7; `nslookup` from Exchange timed out, yet lookups on the DC itself succeeded.
- **Cause:** the DC's forwarders were the placeholder IPv6 addresses `fec0:0:0:ffff::1–3`. The DC waited 3 seconds on each before falling back to root hints, and Exchange gave up after 2.
- **Fix:** `Set-DnsServerForwarder -IPAddress 192.168.5.254`, then cleared the cache; activation succeeded. **Lesson:** a fallback that eventually works can hide a broken primary path, so test from the client.

### 10. The LAN firewall rules did nothing
- **Symptom:** the rule set had specific allows and a default deny, but every LAN host could reach anything.
- **Cause:** pfSense's default "allow LAN to any" rules sat above the deny, and the first match wins. Two RDP rules never matched either, because same-subnet traffic never crosses the firewall.
- **Fix:** backed up the config, built a `Web_Ports` alias, added specific allows, disabled the allow-any rules, enabled deny logging, and tested every path. **Lesson:** read a rule set in order; one broad rule above a deny makes everything below it dead code.

### 11. The firewall's web UI was untrusted
- **Symptom:** the pfSense UI showed ERR_CERT_AUTHORITY_INVALID on every domain machine.
- **Cause:** pfSense served a certificate from its own internal CA, and an earlier CA-issued certificate had no private key on pfSense.
- **Fix:** created the signing request on pfSense so it kept the key, signed it on the DC with `certreq`, imported the result, and switched the web UI to it. **Lesson:** the key stays where the request is made; only the signed certificate travels.

---

## Roadmap

- Rebuild the lab on a new hypervisor (Hyper-V or Proxmox) using only this documentation
- Add a Docker host for Jellyfin and Immich
- Migrate parts of the lab to Azure as an AZ-104 capstone

A full backup of the current VMware lab (243 GB) is kept on the DAS as a rollback copy.
