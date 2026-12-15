# 04 – DNS and Active Directory

**University:** Solent University  
**Course:** Network Applications  
**Topic:** Active Directory – DNS Integration

## 1. Overview

The **Domain Name System (DNS)** is a network service responsible for resolving domain names into IP addresses.

In an Active Directory environment, DNS also plays an essential role in helping computers locate Domain Controllers and the services they provide.

For example, when a user logs in to a domain-joined computer, the computer needs to locate a Domain Controller to authenticate the user.

![DNS and Active Directory](../Images/04_DNS_and_Active_Directory.png)

Active Directory relies on DNS for:

- **Name resolution:** Finds the IP address of a computer
  or server using its name.

- **Domain Controller discovery:** Helps computers find
  available Domain Controllers within the domain.

- **Locating authentication services:** Helps computers find
  the services responsible for verifying user identities.

- **Locating other Active Directory services:** Helps computers
  find services such as the Global Catalog.

⚡ **DNS helps computers locate domain services, while AD DS provides those services.**

## 2. DNS Zones

A **DNS Zone** is a managed collection of DNS records.

DNS servers use zones to organise information about computers, servers and network services.

There are two main types of lookup zones:

### Forward Lookup Zone

A **Forward Lookup Zone** contains DNS records used to find IP addresses and network services using names.

For example, the `acme.local` zone may contain the following records:

| Hostname | IP address |
|---|---|
| dc01.acme.local | 192.168.1.10 |
| dc02.acme.local | 192.168.1.11 |
| pc01.acme.local | 192.168.1.20 |

When a client knows the hostname but needs its IP address, it performs a forward lookup.

### Reverse Lookup Zone

A **Reverse Lookup Zone** contains DNS records used to find hostnames using IP addresses.

For example, a reverse lookup zone for the `192.168.1.0/24` network may contain the following records:

| IP address | Hostname |
|---|---|
| 192.168.1.10 | dc01.acme.local |
| 192.168.1.11 | dc02.acme.local |
| 192.168.1.20 | pc01.acme.local |

When a client knows the IP address but needs its hostname, it performs a reverse lookup.

⚡ **Forward lookup zones are essential for Active Directory service discovery, while reverse lookup zones are optional but useful for network administration and troubleshooting.**

## 3. DNS Records

A **DNS Record** is an individual entry within a DNS zone that stores information about a computer, server or service.

Each DNS record has a **record type**, which identifies the kind of information it contains.

For example, some records store IP addresses, while others identify servers providing specific network services.

### Common DNS Record Types

| Type | Meaning | Purpose |
|---|---|---|
| A | Address | Associates a hostname with an IPv4 address. |
| AAAA | Quad A | Associates a hostname with an IPv6 address. |
| PTR | Pointer | Associates an IP address with a hostname. |
| SRV | Service | Identifies servers providing a specific service and its port number. |

### DNS Records and Zones

Different record types are stored within the appropriate DNS lookup zones.

| Record type | Lookup zone | Example |
|---|---|---|
| A | Forward | dc01.acme.local → 192.168.1.10 |
| AAAA | Forward | dc01.acme.local → fd00::10 |
| PTR | Reverse | 192.168.1.10 → dc01.acme.local |
| SRV | Forward | LDAP → dc01.acme.local, port 389 |

### How DNS Records Are Used

When a client queries DNS, it requests a particular type of information.

For example:

- **A:** What is the IPv4 address of DC01?
- **AAAA:** What is the IPv6 address of DC01?
- **PTR:** Which hostname is associated with this IP address?
- **SRV:** Which server provides the LDAP service?

DNS searches for the requested record and returns the corresponding information if available.

⚡ **A DNS zone organises DNS records, while the record type identifies what information each record contains.**

## 4. Domain Controller Discovery

**Domain Controller Discovery** is the process through which a client computer locates a Domain Controller within an Active Directory domain.

DNS plays an essential role in this process.

### Domain Controller Registration

When a server becomes a Domain Controller, DNS needs to know where the Domain Controller is and which services it provides.

This information is registered automatically when DNS is correctly configured.

- The **Netlogon service** registers SRV records in DNS, advertising the services provided by the Domain Controller.
- The Domain Controller's hostname and IPv4 address are registered in DNS using an A record.

The DNS server stores these records in its DNS zones.

For example:

| Record type | Information stored |
|---|---|
| A | DC01 has the IPv4 address 192.168.1.10. |
| SRV | DC01 provides the LDAP service for acme.local on port 389. |

⚡ DNS does not need to contact the Netlogon service every time a client sends a query because the information is already stored in its DNS records.

### How a Client Locates a Domain Controller

Imagine PC01 wants to join the `acme.local` domain but does not know where the Domain Controller is.

1. **Client:** Sends a DNS query asking where it can find a Domain Controller for `acme.local`.
2. **DNS:** Checks its SRV records and returns the hostname `dc01.acme.local`.
3. **Client:** Uses DNS to resolve the hostname to an IP address through an A record.
4. **DNS:** Returns the IP address `192.168.1.10`.
5. **Client:** Contacts DC01, checks its availability and continues the domain-joining process.

![Domain Controller Discovery](../Images/04_Domain_Controller_Discovery.png)

DNS provides the information needed to locate the Domain Controller, but it does not perform authentication or check whether the Domain Controller is available.

⚡ **Netlogon registers → DNS stores → Client queries → Client contacts the Domain Controller.**

## 5. Active Directory-Integrated DNS

DNS and AD DS are two separate server roles that can run on the same server or on separate servers.

When both roles are installed on a Domain Controller, DNS can use the Active Directory database to store its DNS zone information.

### Standard DNS vs Active Directory-Integrated DNS

Windows DNS supports two different ways of storing primary DNS zone information.

- **Standard DNS zone:** DNS records are stored in a separate DNS zone file.
- **Active Directory-integrated DNS zone:** DNS records are stored inside the Active Directory database (`NTDS.dit`).

| Component | Standard DNS | AD-Integrated DNS |
|---|---|---|
| Storage | DNS zone file | Active Directory database |
| Synchronisation | DNS zone transfers | Active Directory replication |
| Active Directory required | No | Yes |
| Secure dynamic updates | Not supported | Supported |

Installing both AD DS and DNS on the same server does not automatically mean that every DNS zone is integrated with Active Directory.

The difference depends on how the DNS zone is configured and where its records are stored.

### How Active Directory-Integrated DNS Works

Imagine we have two Domain Controllers, DC01 and DC02, both running AD DS and DNS and hosting the same AD-integrated DNS zone.

1. **DC01:** Receives a new DNS record.
2. **DNS:** Stores the record inside the Active Directory database on DC01.
3. **AD Replication:** Synchronises the new record with DC02.
4. **DC02:** Can now use the new DNS record to respond to client queries.

Both DNS servers can provide the same DNS information once replication is complete.

### Benefits of Active Directory-Integrated DNS

- **Automatic replication:** DNS records are synchronised using the existing Active Directory replication mechanism.
- **Redundancy:** If one DNS server becomes unavailable, clients can use another configured DNS server hosting the same zone.
- **Multi-master updates:** Multiple writable Domain Controllers hosting the same DNS zone can accept DNS record updates.
- **Secure dynamic updates:** Only authorised computers, servers and accounts can automatically create or modify DNS records according to their permissions.

⚡ **AD-integrated DNS uses Active Directory to store, replicate and protect DNS zone information.**

## 6 DNS Verification and Troubleshooting

The following commands help identify DNS problems in an Active Directory environment.

| Command | Purpose |
|---|---|
| `ipconfig /all` | Checks which DNS servers the computer is configured to use. |
| `nslookup dc01.acme.local` | Checks whether the Domain Controller's hostname resolves to an IP address. |
| `nslookup -type=SRV _ldap._tcp.dc._msdcs.acme.local` | Checks whether Domain Controller discovery records exist. |
| `nltest /dsgetdc:acme.local` | Checks whether the computer can locate a Domain Controller. |
| `dcdiag /test:dns` | Runs DNS diagnostic tests on a Domain Controller. |

⚡ Incorrect DNS configuration can cause problems with domain joining, user authentication, Group Policy and access to domain services.