# Subnet on host via bridge interface
Host IP : 192.168.1.2
Virtual Subnet on Host : 192,168.15.0/24

```
ip link add v-net-0 type bridge       <-- adds a bridge interface on the host to create a virtual network on the host
ip link set dev v-net-0 up            <-- turn the interface up
ip addr add 192.168.15.5/24 dev v-net-0   <-- assign an ip to the bridge network interface
```
Next step is to connect the namespaces to the virtual switch. Create a link between the namespace interface and the bridge interface. In the example, there is a "red" network namespace.
```
ip link add veth-red type veth peer name veth-red-br      <-- create the virtual ethernet link/pipe
ip link set veth-red netns red                            <-- attach the pipe to the "red" namespace.
ip link set veth-red-br master v-net-0                    <-- set the bridge network as the master associated with the pipe.
ip -n red addr add 192.168.15.1 dev veth-red              <-- assign an address to the veth-red interface in the "red" network namespace.
ip -n red link set veth-red up                            <-- turn the interface up 
```
Next add routes from container network namespaces through the bridge network.
```
ip -n red ip route add 192.168.1.0/24 via 192.168.15.5    <-- Add a route through the bridge network
iptables -t nat -A POSTROUTING -s 192.168.15.0/24 -j MASQUERADE   <-- Add a NAT rule for all traffic coming from the virtual subnet.
ip -n red ip route add default via 192.168.15.5           <-- Add a default route through the bridge network
```
To gain access to an app running in the red namespace listening on port 80, use port forwarding on the main host.
```
iptables -t nat -A PREROUTING --dport 80 --to-destination 192.168.15.1:80 -J DNAT
```