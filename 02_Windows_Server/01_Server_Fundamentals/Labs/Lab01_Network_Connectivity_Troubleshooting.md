# Lab 01: Troubleshooting Network Connectivity and Windows Firewall

**Network Applications | Solent University**

## 🎯 Objective

To identify and resolve network connectivity issues between two Windows servers by investigating their network configuration and Windows Firewall rules.

## 🧪 Lab Implementation

### Step 1: Checking the Network Configuration

The following commands were executed on Windows Server 2019 and Windows Server 2025 to identify their hostnames and network settings.

```powershell
hostname
ipconfig /all
```

| Configuration | Server 2019 | Server 2025 |
|---|---|---|
| IPv4 address | 10.10.10.10 | 10.10.10.5 |
| Subnet mask | 255.255.255.0 | 255.255.255.0 |
| Default gateway | 10.10.10.1 | 10.10.10.1 |
| DNS server | 10.10.10.1 | 8.8.8.8 |
| DHCP enabled | No | No |

Both servers were configured with static IP addresses within the same subnet.

### Step 2: Testing Network Connectivity

Connectivity was tested between the two servers using the `ping` command.

**Windows Server 2019:**

```powershell
ping 10.10.10.5
```

**Windows Server 2025:**

```powershell
ping 10.10.10.10
```

Both tests returned `Request timed out`, with 100% packet loss.

![Initial network configuration and connectivity tests on Windows Server 2019.](../Images/Lab01_Server2019_Initial_Config.png)

![Initial network configuration and connectivity tests on Windows Server 2025.](../Images/Lab01_Server2025_Initial_Config.png)

### Step 3: Testing Gateway Connectivity

The default gateway was tested from both servers to investigate the connectivity issue.

```powershell
ping 10.10.10.1
```

Both servers successfully communicated with the default gateway, with 0% packet loss. This suggested that the problem was related to communication between the servers rather than their general network connectivity.

### Step 4: Investigating Windows Firewall

The following PowerShell command was used to check the inbound IPv4 ICMP echo request rules.

```powershell
Get-NetFirewallRule -Name "FPS-ICMP4-ERQ-In*" | Format-Table Name, Enabled, Profile, Action
```

**Understanding the output:**

| Property | Description |
|---|---|
| Name | Identifies the firewall rule. |
| Enabled | Indicates whether the rule is active. |
| Profile | Identifies the network profiles to which the rule applies. |
| Action | Indicates whether traffic is allowed or blocked. |

The relevant firewall rules were disabled (`False`), suggesting that incoming ping requests were being blocked.

### Step 5: Configuring Windows Firewall

The inbound ICMPv4 echo request rules were enabled on both servers using the following command:

```powershell
Enable-NetFirewallRule -Name "FPS-ICMP4-ERQ-In*"
```

This allowed incoming IPv4 ping requests without disabling Windows Firewall.

### Step 6: Testing and Verification

The firewall configuration was verified using:

```powershell
Get-NetFirewallRule -Name "FPS-ICMP4-ERQ-In*" | Format-Table Name, Enabled, Profile, Action
```

The rules were now enabled (`True`).

The ping tests were repeated in both directions.

**Windows Server 2019:**

```powershell
ping 10.10.10.5
```

**Windows Server 2025:**

```powershell
ping 10.10.10.10
```

![Configuring inbound ICMPv4 firewall rules and verifying network connectivity on Windows Server 2019.](../Images/Lab01_Firewall_Configuration_and_Verification_Server_2019.png)

![Configuring inbound ICMPv4 firewall rules and verifying network connectivity on Windows Server 2025.](../Images/Lab01_Firewall_Configuration_and_Verification_Server_2025.png)

> The initial ping test still failed because the inbound ICMPv4 rules had only been enabled on the sending server. After enabling the rules on the destination server, the ping test was successful. This demonstrates that inbound firewall rules control traffic received by the destination machine.

Both servers successfully communicated with each other, confirming that the connectivity problem had been resolved.

## 🧰 Tools Used

- Hyper-V Manager
- Windows Server 2019
- Windows Server 2025
- Windows PowerShell
- Windows Defender Firewall
- Network diagnostic commands (`hostname`, `ipconfig`, `ping`)

## 🔐 Security Relevance

Windows Firewall protects systems by controlling incoming and outgoing network traffic. Instead of disabling the firewall entirely, specific rules were enabled to allow ICMPv4 echo requests.

In a production environment, these rules should be restricted to trusted network addresses and appropriate network profiles to minimise unnecessary exposure.

## 📌 Lessons Learned

- Devices within the same subnet may still be unable to communicate due to firewall restrictions.
- Successful gateway connectivity does not guarantee connectivity between devices.
- Inbound firewall rules must be configured on the destination machine to permit incoming ping requests.
- Systematic troubleshooting helps identify the cause of a network problem.
- Enabling specific firewall rules is more secure than disabling the entire firewall.