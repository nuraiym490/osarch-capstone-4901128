# Architecture

## 1\. Overview des

The environment is a virtual laboratory that models the standard setup for a
fifteen-person Almaty startup. It runs on one hypervisor (VMware Workstation)
on a single team laptop and contains two machines:

|Node|Role|OS|
|-|-|-|
|lnx-srv|File server (Samba), SSH target|Ubuntu Server 24.04 LTS, no desktop|
|win-client|Employee workstation|Windows 11|

The Windows node uses a service hosted on the Linux node (a Samba file share)
and manages the Linux node over SSH.

## 2\. Network diagram des


                         Internet
                             |
                      (VMware NAT, VMnet8)
                        192.168.5.0/24
                             |
                       \\\[NAT adapter]
                             |
                  +----------------------+
                  |       lnx-srv        |
                  |  Ubuntu Server 24.04 |
                  |  Samba, SSH          |
                  +----------------------+
                  \\\[host-only adapter]
                  192.168.114.10/24
                             |
                 host-only network (VMnet1)
                      192.168.114.0/24
                             |
                  192.168.114.20/24
                  \\\[host-only adapter]
                  +----------------------+
                  |      win-client      |
                  |    Windows 11   |
                  +----------------------+


* **VMnet1 (host-only, 192.168.114.0/24)** is the internal network. All traffic
between the two nodes uses it.
* **VMnet8 (NAT, 192.168.5.0/24)** is connected to the Linux node only and is
used for apt updates. The Windows node has no internet access by design.

## 3\. Addressing table

|Host|Adapter|IP|Mask|Gateway|DNS|
|-|-|-|-|-|-|
|lnx-srv|1: host-only (VMnet1)|192.168.114.10|255.255.255.0|none|none (hosts file)|
|lnx-srv|2: NAT (VMnet8)|DHCP from VMware (192.168.5.x)|255.255.255.0|provided by VMware|provided by VMware|
|win-client|1: host-only (VMnet1)|192.168.114.20|255.255.255.0|none|none (hosts file)|

Addressing scheme on the internal network:

|Range|Use|
|-|-|
|192.168.114.1|reserved by VMware (host adapter)|
|192.168.114.10|Linux server|
|192.168.114.20|Windows client|
|192.168.114.100-200|free, for future employee machines|

DHCP on VMnet1 is **disabled** so that no dynamic address can collide with the
static ones. \[CHECK: confirm DHCP is turned off in the Virtual Network Editor.]

## 4\. Name resolution des

There is no DNS server. Each node resolves the other by name through its hosts
file:

|Node|File|Entry|
|-|-|-|
|lnx-srv|/etc/hosts|192.168.114.20  win-client|
|win-client|C:\\\\Windows\\\\System32\\\\drivers\\\\etc\\\\hosts|192.168.114.10  lnx-srv|

Check: ping win-client from Linux and ping lnx-srv from Windows both succeed.

## 5\. Services

|Service|Node|Used by|Notes|
|-|-|-|-|
|Samba file share \\\\\\\\lnx-srv\\\\work|lnx-srv|Windows users|access restricted to the staff and admins groups|
|OpenSSH server|lnx-srv|Windows (ssh admin@lnx-srv)|\[CHECK: key-based login enabled?]|

## 6\. Accounts and groups

|Node|Group|Can|Cannot|
|-|-|-|-|
|lnx-srv|staff|read and write /srv/share/work|access /srv/share/config|
|lnx-srv|admins|everything staff can, plus change /srv/share/config||
|win-client|staff|||
|win-client|admins|||

## 7\. Reasoning des

* **Host-only for the internal network.** It does not depend on the external
network, so the internal addresses are the same on every machine we build the
lab on. See Decision 3 in decisions.md.
* **NAT only on the Linux node.** Only one node needs the internet (for apt),
so the Windows node stays isolated.
* **Static addresses.** Servers and the workstation must be reachable at a
known address for the file share, SSH and the runbooks.
* **A /24 subnet.** It has room for growth (254 addresses) and uses the simple
mask 255.255.255.0. The range is private (RFC 1918) and does not overlap with
the NAT network (192.168.5.0/24) or common home and campus networks.
* **Hosts file instead of DNS.** With two nodes, a DNS server is more to
maintain than it is worth. See decisions.md.
* **Samba instead of an nginx page.** Windows opens an SMB share natively, and a
share lets us demonstrate group permissions directly. See Decision 2 in
decisions.md.

## 8\. Known limitations

* The nodes cannot be reached from another physical machine (host-only).
* The hosts file does not scale beyond a handful of machines; a real company
would run a DNS server.
* The Windows node has no internet access, so updates must be installed
another way. amira check plz if mention nuzhno
* The subnet numbers come from the VMware setup on our laptops. On a different
machine the same subnet has to be set manually in the Virtual Network Editor.

## 9\. Resources per VM

|Node|vCPU|RAM|Disk||
|-|-|-|-|-|
|lnx-srv|||||
|win-client|||||



