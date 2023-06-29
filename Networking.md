# Kubernetes
[Tool for troubleshooting k8s network issues](https://github.com/nicolaka/netshoot)

# Interface manipulation
```
ip route    <-- show routes
ip link     <-- same as route
ip addr     <-- show interfaces
```

# Network Namespaces
```
ip netns add <name>       <-- Add a network namespace
ip netns                  <-- List network namespace
ip netns exec <name> ip link       <-- show network interfaces within the specified network namespace.
ip -n <name> link                  <-- shorthand for the above command
```

# SSH
================

<br>If you get the following SSH Error:

$ Received disconnect from host: 2: Too many authentication failures for root<br>
This could happen if you have (default on my system) five or more DSA/RSA identity files stored in your .ssh directory. In this case if the -i option isn't specified at the command line the ssh client will first attempt to login using each identity (private key) and next prompt for password authentication. However, sshd drops the connection after five bad login attempts (again default may vary).

So if you have a number of private keys in your .ssh directory you could disable Public Key Authentication at the command line using the -o optional argument.

For example:

$ ssh -o PubkeyAuthentication=no root@host<br>
==================<br>

# openssl
https://www.sslshopper.com/article-most-common-openssl-commands.html

Get certificate
* openssl s_client -host 10.0.0.10 -port 25555 -showcerts

Generate self-signed cert and key.
* openssl req -newkey rsa:4096 -nodes -sha512 -x509 -days 3650 -nodes -out concourse.pem -keyout concourse-key.pem
* https://workaround.org/ispmail/jessie/create-certificate

Create private key
* openssl genrsa -out my-private.key 2048

Create certificate signing request
* openssl req -new -key my-private.key -subj "/CN=mycommonname" -out my-request.csr
  * To add the user to a group, add a /O=<group> to the -subj option - i.e. -subj "/CN=mycommonname/Osystem:masters"

Show certificate details
* openssl x509 -in <cert file.[crt | pem] -text -noout

# CIDR
Tool to calculate CIDR ranges - http://www.ipaddressguide.com/cidr

# Trouble Shooting Tools
ifconfig (or ip link, ip addr) - for obtaining information about network interfaces<br>

while true; do nc -n -z 172.28.98.50 25555; sleep 1; done  
checks if a network connection has consistent connections.

ping - for validating, if target host is accessible from my machine. ping is also could be used for basic DNS diagnostics - we could ping host by IP-address or by its hostname and then decide if DNS works at all. And then traceroute or tracepath or mtr to look what's going on on the way to there.<br>

dig - diagnose everything DNS<br>

dmesg | less or dmesg | tail or dmesg | grep -i error - for understanding what the Linux kernel thinks about some trouble.<br>

netstat -antp + | grep smth - my most popular usage of netstat command, which shows information about TCP connections. Often I perform some filtering using grep. See also the new ss command (from iproute2 the new standard suite of Linux networking tools) and lsof as in lsof -ai tcp -c some-cmd.<br>

telnet <host> <port> - is very useful for communicating with various TCP-services(e.g. on SMTP, HTTP protocols), also we could check general opportunity to connect to some TCP port.<br>

iptables-save (on Linux) - to dump the full iptables tables<br>

ethtool - get all the network interface card parameters (status of the link, speed, offload parameters...)<br>

socat - the swiss army tool to test all network protocols (UDP, multicast, SCTP...). Especially useful (more so than telnet) with a few -d options.<br>

iperf - to test bandwidth availability<br>

openssl (s_client, ocsp, x509...) to debug all SSL/TLS/PKI issues.<br>

wireshark - the powerful tool for capturing and analyzing network traffic, which allows to analyze and catch many network bugs.<br>

iftop - show big users on the network/router.<br>

iptstate (on Linux) - current view of the firewall's connection tracking.<br>

arp (or the new (Linux) ip neigh) - show the ARP-table status.<br>

route or the newer (on Linux) ip route - show the routing table status.<br>

strace (or truss, dtrace or tusc depending on the system) - is useful tool which shows what system calls does the problem process, it also shows error codes(errno) when system calls fails. This information often says enough for understanding the system behavior and solving a problem. Alternatively, using breakpoints on some networking functions in gdb can let you find out when they are made and with which arguments.<br>

to investigate firewall issues on Linux: iptables -nvL shows how many packets are matched by each rule (iptables -Z to zero the counters). The LOG target inserted in the firewall chains is useful to see which packets reach them and how they have already been transformed when they get there. To get further NFLOG (associated with ulogd) will log the full packet.