# Origin research notes

What the vendor documentation says about the gNMI `origin` and module-name prefix, as of 2026-12-02.
Pages were read with a fetch tool that summarises them, so treat the wording as a pointer and confirm on the page.
A rule in `rules/origin-rules.json` exists only where the docs state something or a device test confirmed it.

| Vendor / OS | Origin | Module name on first element | Result | Source |
|---|---|---|---|---|
| Cisco IOS XE 17.15 | blank or `openconfig`, `rfc7951`, `legacy` listed | not stated | Native paths need `rfc7951` + module name: **tested** on a Catalyst 9300 | [guide](https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1715/b_1715_programmability_cg/m_1715_prog_gnmi.html) |
| Arista EOS | `eos_native` for native, blank = OpenConfig | not used (Sysdb/Smash paths) | documented | [OpenMgmt](https://aristanetworks.github.io/openmgmt/configuration/openconfig) |
| Juniper Junos | default `openconfig`; `genstate` for the genstate schema | not used in examples | OpenConfig documented; **native origin not stated** | [telemetry guide](https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-telemetry/topics/concept/dial-in-telemetry.html) |
| Nokia SR Linux 25.7 | default `native`; `openconfig`, `cli`, `srlinux_cli` | not stated | origin documented, prefix example only | [gNMI guide](https://documentation.nokia.com/srlinux/25-7/books/system-mgmt/gnmi.html) |
| Cisco IOS XR 24.x (NCS 5500 guide) | the native **module name is the origin** in the Get example (`Cisco-IOS-XR-pfi-im-cmd-oper`), `cli` also shown | bare elements in that example | example only. **The page needs a new "origin = module name" mode; not supported yet** | [guide](https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/programmability/24xx/configuration/guide/b-programmability-cg-ncs5500-24xx/use-grpc-protocol-to-define-network-operations-with-data-models.html) |
| Cisco NX-OS 10.4 | `DME`, `DEVICE`, `OPENCONFIG` listed for Subscribe; origin optional | not required | documented for Subscribe only; Get/Set rule not found | [guide](https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/programmability/cisco-nexus-9000-series-nx-os-programmability-guide-104x/m-gnmi.html) |
| Nokia SR OS 25.7 | not described | not used in examples | not stated | [gRPC guide](https://documentation.nokia.com/sr/25-7/7x50-shared/system-management/grpc.html) |
| NVIDIA Cumulus 5.19 | no origin flag in examples | not used in examples | not stated (NVOS not covered) | [gNMI streaming](https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Monitoring-and-Troubleshooting/gNMI-Streaming) |
| Dell Enterprise SONiC | uses a prefix target (`OC-YANG`) rather than an origin | module-prefixed in examples | example only (community docs) | [sonic-telemetry](https://github.com/sonic-net/sonic-telemetry/blob/master/doc/gNMI_usage_examples.md) |
| Huawei VRP | no gNMI page found | - | not stated | - |

## Getting the Capabilities output

Run this from a Linux server that can reach the device, then paste the whole output into the path finder. Replace the address, port and username; type the password at run time, do not save it in a file or script.

```
gnmic -a <device-ip>:<port> -u <username> -p '<password>' --insecure capabilities
```

JSON output, which the page also accepts:

```
gnmic -a <device-ip>:<port> -u <username> -p '<password>' --insecure -f json capabilities
```

If the device uses TLS, replace `--insecure` with `--skip-verify` (or `--tls-ca ca.pem` to verify the certificate).

| Part | Meaning |
|---|---|
| `-a` | Device address and gNMI port |
| `-u` / `-p` | Username and password |
| `--insecure` | Plain text, no TLS |
| `--skip-verify` | TLS without checking the certificate |
| `-f json` | Print JSON instead of text |

Ports: on the Catalyst 9300 (IOS XE 17.15.04) gnmic worked on 50052 without TLS and on 9339 with TLS. Ports for other vendors were not checked; use the port configured for gNMI on the device.

The output lists every supported YANG model with its organization and version, the supported encodings, and the gNMI version. It does not list the software release or the accepted origins, so type the release into the page and use the Origin and module name section for the origin.

## Enabling gNMI on a network device: vendor-neutral checklist

These are the steps that apply to any device, whatever the vendor. The exact commands differ per vendor, so each step says what to achieve and what to look for in the vendor guide. Links to the guides we read are in section 12.

How sure each statement is:
- **Seen** means we did it in this project, on the Catalyst 9300 (IOS XE 17.15.04).
- **Documented** means a vendor guide we read states it.
- **General** means standard practice that I have not verified for every vendor. Confirm it in the vendor guide before relying on it.

### 1. The checklist on one page

| # | Step | Goal |
|---|---|---|
| 1 | Check support | The software release and platform support gNMI, and any license or package is in place |
| 2 | Management access | The collector can reach the device on a management address |
| 3 | Time and names | The clock is correct (NTP) and the device has a hostname that resolves |
| 4 | Enable the gNMI server | The service listens on a known port |
| 5 | Choose the security mode | Plain text, one-way TLS or mTLS |
| 6 | Certificates (TLS modes) | A server certificate is installed and bound to the gNMI service |
| 7 | Account and permissions | A dedicated read-only account that is allowed to use gNMI |
| 8 | Open the network path | Firewalls and device ACLs allow the collector to the gNMI port |
| 9 | Verify in order | TCP, then TLS, then Capabilities, then a Get |
| 10 | Save and record | Save the configuration and record what the device supports |

### 2. Step 1: check support

- Confirm the release supports gNMI, and which RPCs: Capabilities, Get, Subscribe. Set is not needed for monitoring. (General)
- Check for a license or a separate software package. Some vendors ship the OpenConfig or gNMI support separately. Arista's guide, for example, says native paths need the `eos-native` provider enabled. (Documented, Arista)
- Note which models the device offers: OpenConfig, vendor native, or both. You find this in step 9.

### 3. Step 2: management access

- Pick the address the collector will use, and the management interface or VRF the gNMI service listens on. (General)
- Check the collector can reach that address at all (ping or TCP) before touching gNMI.

### 4. Step 3: time and names

- **NTP:** TLS certificates have start and end dates, so a wrong clock makes valid certificates fail. (General)
- **Hostname:** the name the collector connects to must match a name in the device certificate. IOS XE did not accept an IP address as a certificate name, so we used a hostname. (Seen)
- Make the name resolve on the collector with DNS or a hosts entry, or use the hostname override (SNI) in the credential profile. (Seen)

### 5. Step 4: enable the gNMI server

- Enable the service with the vendor's command and note the port.
- The port is set by the vendor and is configurable. 9339 is the registered gNMI port, but devices use others. Our Catalyst used 50052 for plain text and 9339 for TLS. (Seen)
- Some devices run a plain-text and a TLS server at the same time on different ports. The Cisco guide says so. (Documented, Cisco IOS XE)
- Check the service is running with the vendor's show command. On IOS XE: `show gnxi state detail`. (Seen)

### 6. Step 5: choose the security mode

| Mode | Wire | Certificates needed | Use |
|---|---|---|---|
| Plain text | TCP | none | Lab only. The username and password cross the network readable. |
| One-way TLS | TCP + TLS | Server certificate on the device. The collector trusts its CA. | Normal choice |
| mTLS | TCP + TLS | Server certificate on the device, client certificate on the collector, and a CA on the device that signs the client certificates | When the device must verify the collector too |

In all three modes the gNMI username and password travel as request headers. TLS protects them, plain text does not. (General)

### 7. Step 6: certificates (TLS modes only)

1. **Create or get a CA.** One CA can sign certificates for every device. Load its certificate into the collector once. (Seen)
2. **Create a device certificate per device.** The name (DNS) in the certificate must be that device's hostname. Use server authentication as the key usage. Use a key format the device accepts. IOS XE wanted a traditional PEM key encrypted with a password. (Seen)
3. **Install it on the device** with the vendor's import method (paste, file copy or enrolment).
4. **Bind it to the gNMI service.** A certificate that is installed but not bound is not used. On IOS XE this is `gnxi secure-trustpoint <trustpoint>`. (Seen)
5. **Check the service state.** Our Catalyst stayed in `State: Default` and rejected every call with `Device has not been provisioned` until step 4. After it, the state became `Provisioned`. Whether other devices behave this way is not known; check each device. (Seen on IOS XE only)
6. **mTLS only:** install the CA that signs client certificates on the device, enable client-certificate checking, and create a client certificate for the collector. (General)
7. Note the expiry date of every certificate and plan its replacement.

### 8. Step 7: account and permissions

- Create a dedicated account for monitoring. Do not use a personal login. (General)
- Give it the least access that works. For monitoring that is a read-only role. On IOS XE our account had privilege 15, which is more than monitoring needs. (Seen)
- If the device uses AAA (TACACS+ or RADIUS), check that gNMI logins are allowed through it. (General)
- Some devices can authenticate by client certificate alone, with no password. This is vendor specific. (General)

### 9. Step 8: open the network path

- Allow the collector's address to reach the gNMI port on any firewall between them. (General)
- Check device-side filters that limit management access, such as an ACL on the gNMI service or control-plane protection. (General)

### 10. Step 9: verify, in this order

Stopping at the first failure tells you which layer is wrong.

| Layer | Check | If it fails |
|---|---|---|
| TCP | Connect to the port (for example `nc -vz <host> <port>`) | Service not running, wrong port, or a firewall |
| TLS | `openssl s_client -connect <host>:<port> -servername <name>` | Certificate missing, not bound, name mismatch or untrusted CA |
| Capabilities | `gnmic -a <host>:<port> -u <user> -p '<password>' --insecure capabilities` (use `--skip-verify` or `--tls-ca ca.pem` for TLS) | Credentials, permissions, or the service state |
| Get | `gnmic ... -e json_ietf get --path '<path>'` for a simple leaf | Path or origin wrong, model not supported |

### 11. Step 10: save and record

- **Save the configuration.** The gNMI and certificate changes were made in the running config on IOS XE. A reload before saving removes them. On IOS XE: `write memory`. (Seen)
- **Record from Capabilities:** the supported models, the encodings (JSON, JSON_IETF, PROTO) and the gNMI version. Paste it into the path finder to find the paths. (Seen)
- **Record the software release,** and the origin that worked for the paths you use. The path finder's saved-results file is for that. (Seen)
- Cisco IOS XE accepted PROTO for Subscribe only, so use JSON_IETF for Get. (Seen)

### 12. Common errors

| What you see | Likely cause | Fix |
|---|---|---|
| Connection refused | gNMI server not enabled, or wrong port | Step 4 |
| Timeout | Firewall or ACL between collector and device | Step 8 |
| `x509: certificate signed by unknown authority` | Collector does not trust the CA | Load the CA certificate, or use skip-verify in a lab |
| `x509: ... doesn't contain any IP SANs` or name mismatch | Connected by IP, certificate has only a DNS name | Connect by the hostname, or set the hostname override (SNI) |
| `Unauthenticated` | Wrong username or password, or AAA blocks gNMI | Step 7 |
| `PermissionDenied` | Account role too low for the path | Step 7 |
| `FAILED_PRECONDITION: Device has not been provisioned` | gNMI service has no administrator-installed certificate (IOS XE) | Step 6 |
| Path not found or rejected | Wrong path, missing origin, or the device marks the leaf unsupported (deviation) | Check the origin and the model list |
| `Unimplemented` or encoding error | Encoding not supported for that call | Use JSON_IETF for Get |

### 13. Vendor guides to read for the exact commands

| Vendor | Guide | What to look for |
|---|---|---|
| Cisco IOS XE | https://www.cisco.com/c/en/us/td/docs/ios-xml/ios/prog/configuration/1715/b_1715_programmability_cg/m_1715_prog_gnmi.html | How to enable gNMI, certificates, namespace |
| Cisco IOS XR | https://www.cisco.com/c/en/us/td/docs/iosxr/ncs5500/programmability/24xx/configuration/guide/b-programmability-cg-ncs5500-24xx/use-grpc-protocol-to-define-network-operations-with-data-models.html | gRPC server, TLS |
| Cisco NX-OS | https://www.cisco.com/c/en/us/td/docs/dcn/nx-os/nexus9000/104x/programmability/cisco-nexus-9000-series-nx-os-programmability-guide-104x/m-gnmi.html | gNMI feature, origins |
| Arista EOS | https://aristanetworks.github.io/openmgmt/configuration/openconfig | gNMI and the eos-native provider |
| Juniper Junos | https://networkingdocs.hpe.com/documentation/us/en/software/junos/interfaces-telemetry/topics/concept/dial-in-telemetry.html | Dial-in telemetry setup |
| Nokia SR Linux | https://documentation.nokia.com/srlinux/25-7/books/system-mgmt/gnmi.html | gNMI server, origins |
| Nokia SR OS | https://documentation.nokia.com/sr/25-7/7x50-shared/system-management/grpc.html | gRPC server |
| NVIDIA Cumulus | https://docs.nvidia.com/networking-ethernet-software/cumulus-linux/Monitoring-and-Troubleshooting/gNMI-Streaming | gNMI streaming |
| Dell Enterprise SONiC | https://github.com/sonic-net/sonic-telemetry/blob/master/doc/gNMI_usage_examples.md | Telemetry service (community) |

We read these for the origin and path rules, not for the enable and certificate steps. Check each one for those before you rely on it. No Huawei page was found.

### 14. Rolling out to many devices

1. List the devices with vendor, release, management address and hostname.
2. Check the current state on each device before changing anything. Some may already work.
3. Create one CA. Create one certificate per device from it, using each device's hostname. A script makes this repeatable.
4. Load the CA into the collector once.
5. Apply the enable, certificate and account steps per vendor.
6. Run the verify steps in section 10 for every device and keep the results.
7. Save the configuration on each device.
8. Calendar the certificate expiry dates.

### 15. What this checklist does not cover

- The exact enable and certificate commands for vendors other than Cisco IOS XE. Use the guides in section 13.
- Whether wildcard certificates work on any device. Not checked.
- Automatic certificate enrolment (SCEP or similar). Not checked.
- Set and gNOI operations. Out of scope for monitoring.

## Open items
- Cisco IOS XR: add a mode where the origin is the module name of each path.
- Cisco NX-OS: confirm by test which origin Get uses for native (device) paths.
- Juniper native origin, SR OS, Cumulus/NVOS, Huawei: find a doc page or confirm with a test Get.
- Every row can be upgraded to **tested** from the page with *Worked on my device*, then exported and added to `rules/origin-rules.json`.
