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

## Open items
- Cisco IOS XR: add a mode where the origin is the module name of each path.
- Cisco NX-OS: confirm by test which origin Get uses for native (device) paths.
- Juniper native origin, SR OS, Cumulus/NVOS, Huawei: find a doc page or confirm with a test Get.
- Every row can be upgraded to **tested** from the page with *Worked on my device*, then exported and added to `rules/origin-rules.json`.
