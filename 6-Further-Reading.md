## RFCs
Some protocols have multiple RFCs, this list only contains the most recent ones.
- XDR serialization: [RFC 4506](https://datatracker.ietf.org/doc/html/rfc4506)
- SUN RPC protocol: [RFC 5531](https://datatracker.ietf.org/doc/html/rfc5531)
- rpcbind protocol: [RFC 1833](https://datatracker.ietf.org/doc/html/rfc1833)
- NFSv3 and mount protocol: [RFC 1813](https://datatracker.ietf.org/doc/html/rfc1813)
- NFSv4 protocol: [RFC 7530](https://datatracker.ietf.org/doc/html/rfc7530)
- NFSv4.1 protocol: [RFC 5661](https://datatracker.ietf.org/doc/html/rfc5661)
- NFSv4.2 protocol: [RFC 7862](https://datatracker.ietf.org/doc/html/rfc7862)
- RPC-with-TLS: [RFC9289](https://datatracker.ietf.org/doc/html/rfc9289)

## Authentication Methods
- Overview of technical details: [Solaris Documentation](https://docs.oracle.com/cd/E23824_01/html/821-1671/rpcproto-54618.html)
- Weaknesses of Diffie-Hellman: [Stronger security for NFS](https://docstore.mik.ua/orelly/networking_2ndEd/nfs/ch12_05.htm)

## Attacks
- The original no_subtree_check attack: [NFS File Handle Security Technical Report](https://www.fsl.cs.stonybrook.edu/docs/nfscrack-tr/index.html)
- Accessing file systems that are not exported [linux](https://lore.kernel.org/linux-nfs/20210111192507.GB2600@fieldses.org/)
- Privilege escalation with no_root_squash on clients with nosuid: [NFS Share no_root_squash - Linux Privilege Escalation](https://juggernaut-sec.com/nfs-no_root_squash/)
- Privilege escalation on an NFS server using hardlinks: [Abusing Hardlinks Via NFS](https://pentestmonkey.net/blog/nfs-hardlink)


## NFS Client Libaries
- libnfs, a C library for NFSv3 with Python and Rust Bindings, low level: [GitHub - sahlberg/libnfs: NFS client library](https://github.com/sahlberg/libnfs)
- pynfs, the library developed by the linux-nfs project for testing both NFSv3 and NFSv4, low level: [pynfs](http://git.linux-nfs.org/?p=bfields/pynfs.git)
- anfs, a new asynchronous Python libary for NFSv3, high level: [GitHub - skelsec/anfs: Asynchronous NFSv3 client in pure Python](https://github.com/skelsec/anfs)

## Other links
More information on how RPCSEC_GSS is implemented on Linux: [gssd](http://www.citi.umich.edu/projects/nfsv4/gssd/)