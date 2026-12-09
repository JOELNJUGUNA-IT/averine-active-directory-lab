# CyberLab DNS Validation and Domain Controller Discovery

## Objective

Verify that CLIENT01 uses DC01 for DNS and can resolve internal records
and discover the Active Directory domain controller for cyberlab.local.

## Validation results

| Check | Command | Observed result |
|---|---|---|
| Client DNS configuration | `ipconfig /all` | CLIENT01 used DC01 (`192.168.157.10`) for DNS and DHCP. |
| Forward lookup (A) | `nslookup dc01.cyberlab.local` | Returned `192.168.157.10`. |
| Reverse lookup (PTR) | `nslookup 192.168.157.10` | Returned `DC01.cyberlab.local`. |
| Alias lookup (CNAME) | `nslookup files.cyberlab.local` | The alias pointed to `fileserver.cyberlab.local` at `192.168.157.50`. |
| LDAP service lookup (SRV) | `nslookup -type=SRV _ldap._tcp.dc._msdcs.cyberlab.local` | DNS advertised `dc01.cyberlab.local` on port `389`. |
| Domain controller discovery | `nltest /dsgetdc:cyberlab.local /force` | CLIENT01 discovered `\\DC01.cyberlab.local` and the command completed successfully. |

## Troubleshooting

The first `nltest` attempt displayed the help menu because I put spaces
around the colon. I corrected the syntax and reran the command successfully.

## Evidence

- [Forward DNS lookup](screenshots/02-forward-dns-lookup-dc01.png)
- [Reverse DNS lookup](screenshots/03-reverse-dns-lookup-dc01.png)
- [DNS alias lookup](screenshots/04-dns-alias-files.png)
- [LDAP SRV lookup](screenshots/05-dns-srv-ldap-dc01.png)
- [Domain controller discovery](screenshots/06-domain-controller-discovery.png)