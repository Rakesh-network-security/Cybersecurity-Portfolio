
# Project 01: Localhost Network Reconnaissance

## 1. Objective
To identify open TCP ports on my own Windows computer using Nmap.

## 2. Lab Environment
- Operating System: Windows 11
- Tool: Nmap 7.993
- Target: 127.0.0.1
- Environment: My own computer

## 3. Command Used
```bash
nmap 127.0.0.1
```

## 4. Results
| Port | State | Service |
|---|---|---|
| 135 | Open | MSRPC |
| 445 | Open | Microsoft-DS |
| 4343 | Open | Unicall |
| 4449 | Open | Privatewire |

- Host status: Up
- Open TCP ports: 4
- Closed TCP ports: 996

## 5. Findings

Nmap identified four open TCP ports and 996 closed TCP ports on my local Windows computer.

- Port 135: Commonly associated with Microsoft RPC.
- Port 445: Commonly associated with Windows SMB file sharing.
- Port 4343: Identified by Nmap as Unicall.
- Port 4449: Identified by Nmap as Privatewire.

The service names are based on Nmap's default port mappings. Further service detection is required to confirm the actual running applications.

## 6. Security Understanding

An open port indicates that a service is listening for connections. It does not automatically indicate a vulnerability.

Unnecessary listening services may increase the system's attack surface.

Recommended security measures include:

- Reviewing active network services.
- Disabling unnecessary services where appropriate.
- Maintaining Windows Firewall rules.
- Applying operating system security updates.
- Performing further service identification.

A localhost scan does not establish whether these ports are accessible from external networks.


## 7. What I Learned
- Understanding localhost.
- Running a basic Nmap scan.
- Identifying open and closed ports.
- Interpreting Nmap results.

## 8. Conclusion
I successfully completed my first Nmap reconnaissance exercise against my own computer.

## 9. Evidence

The screenshot below shows the original Nmap scan performed on 3 December 2026.

![Nmap Localhost Scan Results](Evidence/01-nmap-localhost-result.png)
## Troubleshooting and Lessons Learned

During the initial exercise, I encountered two errors:

- I mistakenly entered 172.0.0.1 instead of the intended localhost address, 127.0.0.1.
- I entered the IP address without the Nmap command, resulting in a command-line error.

After correcting the target address and command syntax, I successfully completed the localhost scan.

These errors reinforced my understanding of loopback addressing, command-line syntax and the importance of verifying target addresses before conducting network scans.

The original screenshot has been retained to demonstrate the genuine learning and troubleshooting process.

