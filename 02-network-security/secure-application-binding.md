

\# Lab 1.3A: Secure Application Binding and Network Exposure Validation



\## Objective



Deploy a temporary HTTP service and restrict its direct network exposure while maintaining intended local functionality.



\## Environment



\- Ubuntu Server 24.04 LTS virtual machine

\- Windows 11 host

\- VMware virtual network

\- Python 3 HTTP server

\- Linux socket inspection utilities

\- Windows PowerShell



\## Security Requirements



\- Permit local applications to communicate with the HTTP service.

\- Prevent direct remote connections to the service.

\- Run the application without unnecessary administrative privileges.

\- Stop the service after testing.



\## Threat and Risk Analysis



An application listening on unnecessary network interfaces increases its potential attack surface.



A backend service intended exclusively for local communication does not require a non-loopback network listener.



Restricting the listening address reduces direct network exposure.



\## Architecture



```mermaid

flowchart TD

&#x20;   W\[Windows Host]

&#x20;   subgraph VM\[Ubuntu Server VM]

&#x20;       N\[Non-loopback Network Interface]

&#x20;       C\[Local HTTP Client]

&#x20;       P\[Python HTTP Server]

&#x20;       C -->|HTTP request succeeds| P

&#x20;   end

&#x20;   W -->|TCP 8000 test| N

&#x20;   N -.->|No applicable listener| P

```



The Python application listens exclusively on 127.0.0.1:8000.



\## Implementation



\### 1. Establish the baseline



Execute on Ubuntu:



```bash

ss -tuln

```



Confirm that no existing listener is present on TCP port 8000.



\### 2. Prepare the test environment



Execute:



```bash

LAB\_DIR=$(mktemp -d)

echo "Cybersecurity lab: local service operational" > "$LAB\_DIR/index.html"

```



A temporary directory and synthetic file are used to avoid serving unrelated filesystem contents.



\### 3. Deploy the restricted service



Execute:



```bash

python3 -m http.server 8000 --bind 127.0.0.1 --directory "$LAB\_DIR"

```



The application is restricted to IPv4 loopback and runs without elevated privileges.



\### 4. Validate socket configuration



From a separate Ubuntu terminal:



```bash

sudo ss -tulnp

```



The expected state is a listening Python process on 127.0.0.1:8000.



\### 5. Perform positive testing



From the Ubuntu VM:



```bash

curl http://127.0.0.1:8000/

```



The application should return the synthetic test message.



\### 6. Perform negative testing



From Windows PowerShell, substitute the VM's actual IPv4 address:



```powershell

Test-NetConnection -ComputerName "<VM\_IP>" -Port 8000

```



The TCP connectivity test should fail while the local HTTP service remains operational.



\### 7. Stop the application



Press Ctrl+C in the terminal running the Python service.



Verify that the listening socket has been removed:



```bash

ss -tuln

```



\## Validation Results



| Test | Expected | Observed | Result |

|---|---|---|---|

| Baseline inspection | No port 8000 listener | No listener observed | PASS |

| Socket inspection | IPv4 loopback binding | 127.0.0.1:8000 | PASS |

| Local HTTP request | Successful response | HTTP 200 and expected content | PASS |

| Remote TCP connection | Connection fails | TcpTestSucceeded: False | PASS |

| Post-cleanup inspection | Listener removed | No port 8000 listener observed | PASS |



\## Evidence



\- \[Baseline inspection](../evidence/lab-1.3a/baseline.txt)

\- \[Socket inspection](../evidence/lab-1.3a/socket-inspection.txt)

\- \[Local HTTP test](../evidence/lab-1.3a/local-http-test.txt)

\- \[Remote connectivity test](../evidence/lab-1.3a/remote-connectivity-test.txt)

\- \[Cleanup validation](../evidence/lab-1.3a/cleanup-validation.txt)



\## Security Findings



The Python process was observed listening on the IPv4 loopback address on TCP port 8000.



The local HTTP request succeeded while the remote TCP connection attempt from the Windows host failed.



These findings support the conclusion that the implemented binding restricted direct access through the VM's non-loopback interface while preserving local functionality.



\## Limitations and Residual Risks



\- Loopback binding does not implement authentication or authorization.

\- Other local processes may still communicate with the service.

\- Proxies and tunnels may introduce indirect access paths.

\- Testing was limited to the specified lab environment.

\- The Python HTTP server is intended for development and testing, not production deployment.

\- The temporary test directory remains after stopping the application unless separately removed.



\## Security+ SY0-701 Alignment



\- 1.1: Security control categories and functions

\- 1.3: Change management and validation

\- 2.5: Security mitigation techniques

\- 3.2: Securing enterprise infrastructure

\- 4.1: Applying security techniques to computing resources



\## Conclusion



The implementation successfully reduced unnecessary direct network exposure while maintaining intended application functionality. Positive and negative testing provided evidence that the lab met its defined security requirements.
