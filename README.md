# harbor-on-starlingx

Edit certificate and values files as per your setup.

Persistence options

1. general (CephRBD) / ReadWriteOnce

Uses the CephRBD storage class. Default and typically appropriate for AIO-SX configurations where only a single replica of Harbor would be used.

2. CephFS / ReadWriteMany

Allows multi-pod access to shared storage. Use for AIO-DX and Standard setups where you would most likely configure Harbor with multiple replicas.



You should add a DNS/hosts entry (IP address depends on your own server):
```
69.167.148.64 core.harbor.domain
```
in /etc/hosts on the StarlingX controller OR any system that will need remote access to the.

