# ans-adcs

Builds a two-tier Active Directory Certificate Services PKI with ML-DSA (post-quantum) keys, following Microsoft's
[ML-DSA certification authority guide][ms-guide]:

| Tier | Inventory group | CA type | Key | Domain |
| --- | --- | --- | --- | --- |
| Offline root | `adcs_root` | Standalone root | ML-DSA-87 | Workgroup, powered off between jobs |
| Online subordinate | `adcs_subordinate` | Enterprise subordinate | ML-DSA-65 | Domain member |

The root's VM is powered on and off through the Proxmox API, so "offline" needs no one at a console. The subordinate
serves both CAs' CRLs and certificates over HTTP from IIS. Windows features come from [ans-features].

| Playbook | Job | What it does |
| --- | --- | --- |
| [site.yml](site.yml) | Build | Powers on the root, builds both CAs, signs the subordinate, powers the root off. |
| [playbook_root_crl.yml](playbook_root_crl.yml) | Root CRL | Powers on the root, signs a new CRL, publishes it on the subordinate, powers off. |

## How the build runs

1. **localhost:** creates a transfer folder and starts the root VM (`pvesh` on a node in the `proxmox` group).
2. **Root:** installs `ADCS-Cert-Authority` (ans_features), checks for Windows Server 2025 build 26100.32860
   (KB5087539) or later, writes `CAPolicy.inf`, runs `Install-AdcsCertificationAuthority -CAType StandaloneRootCA`,
   sets the CRL period, validity and HTTP-only CDP/AIA, and fetches its certificate and CRL to the controller.
3. **Subordinate:** installs `ADCS-Cert-Authority` and `Web-Server`, runs `Install-AdcsCertificationAuthority -CAType
   EnterpriseSubordinateCA -OutputCertRequestFile` as an Enterprise Admin, and fetches the request.
4. **Root:** submits the request, issues it (`certutil -resubmit`) and fetches the certificate. An already signed
   request is not signed again.
5. **Subordinate:** creates the IIS virtual directory (double escaping allowed for delta CRLs), copies the root
   certificate and CRL there and checks the CRL URL answers, trusts the root, publishes it to AD
   (`certutil -dspublish ... RootCA`), installs its own certificate, and sets its CRL, delta CRL and CDP/AIA.
6. **localhost:** shuts the root VM down and removes the transfer folder.

Each step checks the CA's state first, so re-running the job finishes a partly built PKI and changes nothing on a
finished one.

## Requirements

- Both CAs: Windows Server 2025 with KB5087539 (May 2026) or a later cumulative update, reached over PSRP as an
  administrator. The controller needs [requirements.txt](requirements.txt).
- Root: a workgroup VM (deploy it with `domain_join: false`), reached as the local administrator over NTLM.
- Subordinate: a domain member. The build needs an Enterprise Admins account, used through `runas` become.
- A DNS record for `ans_adcs_http_host` pointing at the subordinate, before the first run. The name goes into every
  certificate, so choose one that can move to another server later.
- Proxmox: SSH to a cluster node in the `proxmox` group, as for proxmox-deploy. `pvesh` finds the VM on any node.
- [requirements.yml](requirements.yml): `ansible.windows` and the ans_features role.

## Variables

Defaults and comments are in [roles/ans_adcs/defaults/main.yml](roles/ans_adcs/defaults/main.yml). Set the shared
ones on a parent group of both CAs (`adcs` in [inventory/hosts.yml](inventory/hosts.yml)).

| Variable | Default | Purpose |
| --- | --- | --- |
| `ans_adcs_root_ca_name`, `ans_adcs_sub_ca_name` | `""` | CA common names; letters, digits and hyphens. |
| `ans_adcs_ca_dn_suffix` | `""` | Optional DN suffix, such as `O=Example,C=US`. |
| `ans_adcs_root_parameter_set`, `ans_adcs_sub_parameter_set` | `87`, `65` | ML-DSA parameter sets. |
| `ans_adcs_http_host` | `""` | Host name of the CRL and AIA URLs, served by IIS on the subordinate. |
| `ans_adcs_iis_site`, `_virtual_directory`, `_physical_path` | `Default Web Site`, `CertEnroll`, `C:\PKI\CertEnroll` | IIS location. |
| `ans_adcs_root_validity_years` | `20` | Root certificate lifetime. |
| `ans_adcs_sub_validity_years` | `10` | Lifetime of the subordinate certificate the root issues. |
| `ans_adcs_issued_validity_years` | `2` | Longest lifetime the subordinate issues. |
| `ans_adcs_root_crl_period[_units]` | `Months`, `6` | Root CRL lifetime; schedule `playbook_root_crl.yml` inside it. |
| `ans_adcs_sub_crl_*` | 1 week, delta 1 day | Subordinate CRL, delta CRL and overlap. |
| `ans_adcs_enterprise_admin_user`, `_password` | `""` | Enterprise Admins account for the subordinate (secret). |
| `ans_adcs_root_backup_password` | `""` | When set, backs up the root key and database to the work folder (secret). |
| `ans_adcs_root_vmid` | `0` | Proxmox VM id of the root CA (set on the root host). |
| `ans_adcs_root_power_off` | `true` | Shut the root down at the end of each job. |
| `ans_adcs_min_build`, `ans_adcs_min_ubr` | `26100`, `32860` | Lowest Windows build allowed. |

## Ascender setup

- Inventory: groups `adcs_root`, `adcs_subordinate` (children of `adcs`) and `proxmox`, with the variables above.
  Real names and addresses go only there.
- Credentials: a Machine credential for each CA (root: local administrator; subordinate: domain admin), one for the
  Proxmox node, and a custom credential type that injects `ans_adcs_enterprise_admin_user`,
  `ans_adcs_enterprise_admin_password` and `ans_adcs_root_backup_password` as extra vars.
- Job templates: **PKI build** (`site.yml`) and **PKI root CRL** (`playbook_root_crl.yml`), the second on a monthly
  schedule.

## Limits and open points

- Microsoft documents PowerShell only for the root. The subordinate's `Install-AdcsCertificationAuthority` call with
  an ML-DSA provider and `-OutputCertRequestFile` follows the same parameters but has not been run yet.
- No certificate templates are published (`LoadDefaultTemplates=0`). Template support for ML-DSA keys, and which
  clients can validate ML-DSA chains, are not documented; keep the existing RSA CA for WinRM and other enrollment.
- Only the Microsoft Software Key Storage Provider supports ML-DSA, so the root key is a file on the root VM. Set
  `ans_adcs_root_backup_password` and copy the backup off the VM.
- If a job fails between powering the root on and off, the root stays running; re-run the job or shut it down.
- The CA state check treats a configured CA without `CACertHash` in its registry key as waiting for its certificate.

## Development and CI

The workflows and lint configs are the shared ones from `ans-template`:

- **Ansible CI** (`.github/workflows/ansible-ci.yml`), on every pull request: `yamllint`,
  `ansible-playbook --syntax-check`, `ansible-lint`.
- **Linting Validation** (`.github/workflows/ci.yml`), on pull requests: markdownlint, linkspector, yamllint.

Run the same checks locally:

```sh
python3 -m venv .venv && . .venv/bin/activate
pip install "ansible-core>=2.16" "ansible-lint>=6" "yamllint>=1.30" -r requirements.txt
ansible-galaxy install -r requirements.yml
yamllint -f parsable .
ansible-playbook -i inventory/hosts.yml --syntax-check site.yml
ansible-playbook -i inventory/hosts.yml --syntax-check playbook_root_crl.yml
ansible-lint .
npx markdownlint-cli2 "**/*.md" "#.venv"
```

Add a line under `## [Unreleased]` in [CHANGELOG.md](CHANGELOG.md) with each change.

## License

MIT, see [LICENSE](LICENSE).

[ans-features]: https://github.com/SAL9000-HomeLab/ans-features
[ms-guide]: https://learn.microsoft.com/en-us/windows-server/identity/ad-cs/configure-ml-dsa-certification-authority
