# ezHealthKonnect downloads

ezHealthKonnect is a healthcare integration engine: it receives HL7 v2, FHIR, C-CDA, X12, NCPDP and other data, transforms it and delivers it.

This repository holds the installers only. ezHealthKonnect is **source-available** under the [Elastic License 2.0 with an additional permission for client services](LICENSE) ([FAQ](LICENSE_FAQ.md)); it is not open source.

## Download

Get the installer from [Releases](../../releases). This is pre-release software: try it with test data first.

| Your server | File |
|---|---|
| Windows 10/11 or Windows Server 2019+, x64 | `ezHealthKonnect-Setup-Win64.exe` |
| Linux x86_64 with systemd | `ezHealthKonnect-Setup-Linux-x64` |
| Linux Arm64 with systemd | `ezHealthKonnect-Setup-Linux-arm64` |

**Windows:** right-click the installer and choose *Run as administrator*.

**Linux:**

```bash
chmod +x ezHealthKonnect-Setup-Linux-x64
sudo ./ezHealthKonnect-Setup-Linux-x64
```

Check your download against `SHA256SUMS.txt` before running it.

## Installation registration

Each installation registers with the developers. When setup finishes it sends once: the administrator's email address and the server's name, public IP address, operating system, processor type, time zone, product version, edition and a random installation ID. It never sends messages or patient data.

## Questions and feedback

Use the contact form at <https://www.ezinteropsolutions.com/>.
