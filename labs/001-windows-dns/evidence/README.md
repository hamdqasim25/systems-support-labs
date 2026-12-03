# Lab 001 screenshots

| Screenshot | Finding |
| --- | --- |
| [Working baseline](00-baseline.png) | Ethernet listed both DNS servers. Windows resolved `example.com` and connected to `1.1.1.1` on TCP port 443. |
| [Lookup after the IPv4 DNS change](01-ipv4-change-lookup.png) | After clearing the cache, the default lookup still returned two IPv4 addresses and the TCP check succeeded. |
| [Direct query to IPv4 loopback](01-ipv4-loopback.png) | Ethernet showed `127.0.0.1` for IPv4 DNS and a separate IPv6 resolver. Querying `127.0.0.1` directly returned “No response from server.” |
| [Direct query to the IPv6 resolver](02-ipv6-resolver.png) | The IPv6 resolver answered the same A-record query with two IPv4 addresses. |
| [DNS fault reproduced](03-dns-fault.png) | The lookup failed with error `10054` while the direct TCP connection to `1.1.1.1:443` succeeded. |
| [PowerShell retest](04-dns-restored.png) | The original DNS settings were back in place. A fresh lookup returned two A records, and `Test-NetConnection` confirmed TCP connectivity. |
| [Browser retest](05-browser-restored.png) | Edge InPrivate opened `https://example.com`, confirming the original user task worked again. |

[Read the closed support ticket](../README.md)
