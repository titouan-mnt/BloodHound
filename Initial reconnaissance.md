---
subtitle: Initial reconnaissance
author: Titouan Menoret, Hugo Hamet
---

> All our reports take for granted the initial reconnaissance done using the information given by the subject. This document is just used to facilitate the work for the other writeups.  
> No sensitive information will be found here, it simply lays the foundation of what constitutes the AD we're supposed to pentest.

## AD Shares
We first connect to the project's VPN, then list the services we can connect to as an anonymous user, then using the given credentials:
```
nxc smb 10.42.0.0/24 --shares
nxc smb 10.42.0.0/24 --shares -u pentester -p 'Password123!'
```
### AD Default password
Here, connecting to the following share (one of the many listed by the two commands noted above):
```
SMB 10.42.0.42 445    DC01    HUB    READ    A public share for all HOUNDLABS's employees
```

We can connect to it, and get the [`onboarding_memo.pdf`](Annexes/onboarding_memo.pdf).
```
smbclient //10.42.0.42/HUB -U pentester%'Password123!'
> get onboarding_memo.pdf
```
Inside this file we can find the default password for all new users of the AD : `F3nR1rS3c!`

## AD Hosts
Generate the hosts present in the AD and add them to your configuration:
```
nxc smb 10.42.0.0/24 --shares -u pentester -p 'Password123!' --generate-hosts-file hosts.txt
cat hosts.txt >> /etc/hosts
```

Here, we found where the _Domain Controller_ (DC) lives: `10.42.0.42`
```
10.42.0.42    DC01.HOUNDLABS.EPI    HOUNDLABS.EPI    DC01
```
