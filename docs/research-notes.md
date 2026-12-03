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

## Moving the gNMI service from `Default` to `Provisioned` on the Catalyst 9300

Device: Catalyst 9300-24T `PMG_TESTING`, IOS XE 17.15.04, address 192.0.2.1.
Source: the Cisco IOS XE 17.15 programmability guide, section "How to Enable the gNMI Protocol".

### 1. The problem

- Every gNMI call to the switch, on both ports, returned `FAILED_PRECONDITION: Device has not been provisioned`.
- `show gnxi state detail` showed `State: Default`.
- The secure gNMI server was still using the automatically generated self-signed certificate (`TP-self-signed-2551401822`). No administrator had ever installed a certificate for it.

### 2. The fix in one line

Create our own CA, sign a device certificate for `pmg-testing.local`, import it into a new trustpoint `GNMI-TP`, and bind it with `gnxi secure-trustpoint GNMI-TP`. The state then became `Provisioned`.

### 3. Why these choices

| Choice | Reason |
|---|---|
| Our own CA | The Cisco guide's flow is: make a CA, sign a device certificate, install it. A public certificate cannot be issued for an internal switch. |
| Name `pmg-testing.local` | The certificate name must match the name the client connects to. IOS XE rejected an IP address as a certificate name (`subject-alt-name 192.0.2.1`), so the certificate uses a hostname. |
| Traditional PEM key, 3DES-encrypted | This is the key format the Cisco guide uses with `pem terminal` import. |
| No client authentication | `gnxi secure-client-auth` was deliberately **not** enabled, because one-way TLS clients do not send a certificate. |

### 4. Step 1: create the certificates (on a PC with OpenSSL)

Files created: `ca.key`, `ca.pem`, `device.key`, `device.csr`, `device.pem`, `ext.cnf`, `keypass.txt`. Keep `ca.key`, `device.key` and `keypass.txt` private; do not commit or send them.

```
# random password for the device key, stored in keypass.txt
PW=$(openssl rand -base64 12 | tr -dc 'A-Za-z0-9' | head -c 12)
echo "$PW" > keypass.txt

# the CA (valid 10 years)
openssl genrsa -out ca.key 2048
openssl req -x509 -new -key ca.key -sha256 -days 3650 -subj "/CN=PMG-gNMI-Lab-CA" \
  -addext "basicConstraints=critical,CA:TRUE" -addext "keyUsage=critical,keyCertSign,cRLSign" -out ca.pem

# the device key (traditional PEM, 3DES-encrypted) and its request
openssl genrsa -traditional -des3 -passout pass:"$PW" -out device.key 2048
openssl req -new -key device.key -passin pass:"$PW" -subj "/CN=pmg-testing.local" -out device.csr

# certificate extensions: name pmg-testing.local, server authentication only
cat > ext.cnf <<'EOT'
basicConstraints=CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:pmg-testing.local
EOT

# sign the device certificate with the CA (valid 825 days)
openssl x509 -req -in device.csr -CA ca.pem -CAkey ca.key -CAcreateserial -sha256 -days 825 \
  -extfile ext.cnf -out device.pem

# checks
openssl verify -CAfile ca.pem device.pem
openssl x509 -in device.pem -noout -subject -issuer -ext subjectAltName -dates
```

### 5. Step 2: record the starting point (on the switch)

```
show running-config | section gnxi
show gnxi state detail
show crypto pki trustpoints
```

Recorded: `State: Default`, trustpoint `TP-self-signed-2551401822`, no `GNMI-TP`. The plain-text gNMI server (port 50052) was already enabled.

### 6. Step 3: import the certificates (PuTTY session on the switch)

The import used the `pem terminal` method, which needs no file transfer. The other option from the Cisco page was a PKCS12 file copied to bootflash with SCP.

1. Import, without creating the trustpoint first:
   ```
   crypto pki import GNMI-TP pem terminal password <password from keypass.txt>
   ```
2. The switch asks three things in order. For each one, paste the whole file (including the BEGIN and END lines) and then type `quit` on its own line:

   | Prompt | Paste |
   |---|---|
   | `Enter PEM-formatted CA certificate.` | contents of `ca.pem` (answer `yes` if it asks to accept the CA) |
   | `Enter PEM-formatted encrypted private key.` | contents of `device.key` |
   | `Enter PEM-formatted certificate.` | contents of `device.pem` |
3. Expected: `% PEM files import succeeded.`
4. Set the revocation check, then verify:
   ```
   configure terminal
    crypto pki trustpoint GNMI-TP
     revocation-check none
     exit
   end
   show crypto pki certificates GNMI-TP
   ```
   The output must list the device certificate with subject `cn=pmg-testing.local` and the CA certificate.

#### Two errors we hit

| Error | Cause | Fix |
|---|---|---|
| `Trustpoint 'GNMI-TP' is in use` / already exists | We created `GNMI-TP` before the import. A PEM import wants to create the trustpoint itself. | `no crypto pki trustpoint GNMI-TP`, then run the import again without creating it first. |
| `Unable to decode key` | Wrong key password. The password typed was not the one in `keypass.txt`. | Use the exact password from `keypass.txt` (it is random, so copy it, do not retype it). |

### 7. Step 4: bind the certificate to the secure gNMI server

```
configure terminal
 gnxi secure-trustpoint GNMI-TP
end
show gnxi state detail
```

The result: **`State: Provisioned`**.

If the state does not change, wait about 30 seconds and check again. If it still does not change, restart the secure server:
```
no gnxi secure-server
(wait 10 seconds)
gnxi secure-server
```

### 8. Step 5: test from a client

On the Linux server, map the hostname in `/etc/hosts` so the client connects to the name that is in the certificate:
```
192.0.2.1   pmg-testing.local
```
Then:
```
gnmic -a pmg-testing.local:9339 -u PMG -p '<password>' --tls-ca ca.pem capabilities
gnmic -a 192.0.2.1:50052 -u PMG -p '<password>' --insecure capabilities
```
Result: both returned the model list, and the switch accepted the gNMI Get requests that followed. Port 9339 is the TLS port and 50052 is the plain-text port.

Connecting to the IP with certificate checking fails, because the certificate has only the DNS name. The alternatives are the `/etc/hosts` entry above or a hostname override (SNI) on the client.

### 9. What is proven and what is not

- Proven: installing the certificate and binding it with `gnxi secure-trustpoint` moved the state from `Default` to `Provisioned`, and gNMI calls then worked on both ports.
- **Not confirmed:** `write memory`. The change was made in the running config. If the switch reloads before the configuration is saved, it returns to the self-signed certificate and `Default`. Save after the tests pass:
  ```
  write memory
  ```
- Not found in the Cisco 17.15 page: any mention of the `Provisioned` state or why `Default` blocks gNMI. The explanation above comes from what changed, not from Cisco documentation.

### 10. Undo

```
configure terminal
 gnxi secure-trustpoint TP-self-signed-2551401822
end
```
To remove the new trustpoint completely: `no crypto pki trustpoint GNMI-TP`.

### 11. Dates to remember

- The CA is valid 10 years, the device certificate 825 days. Replace the device certificate before it expires, using the same steps with a new `device.pem`.
- The device key password in `keypass.txt` and the PMG login password were both shown in earlier chat sessions. Treat them as lab-only and change them if they are reused elsewhere.

## Open items
- Cisco IOS XR: add a mode where the origin is the module name of each path.
- Cisco NX-OS: confirm by test which origin Get uses for native (device) paths.
- Juniper native origin, SR OS, Cumulus/NVOS, Huawei: find a doc page or confirm with a test Get.
- Every row can be upgraded to **tested** from the page with *Worked on my device*, then exported and added to `rules/origin-rules.json`.
