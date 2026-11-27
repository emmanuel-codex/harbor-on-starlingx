# harbor-on-starlingx

Edit certificate and values files as per your setup.

## Persistence options

1. general (CephRBD) / ReadWriteOnce

Uses the CephRBD storage class. Default and typically appropriate for AIO-SX configurations where only a single replica of Harbor would be used.

2. CephFS / ReadWriteMany

Allows multi-pod access to shared storage. Use for AIO-DX and Standard setups where you would most likely configure Harbor with multiple replicas.

## Registry DB Size (persistence:persistentVolumeClaim:registry:size)

Default size, if not specified, is 5 GiB. Increase (e.g. size: 100Gi) based on the expected number and size of images stored.

## Expose Options

### NodePort (uncommented in the example above)

To expose Harbor externally using fixed ports (e.g. 30002–30004), if these ports are unavailable, please choose and configure alternative ports that are not in use.

Useful for smaller or single-node AIO-SX configurations.

The main advantage here is that this can be used regardless of whether you have a FQDN for your system or not.

### Ingress (commented out in the example above)

This option provides more user friendly/readable URLs for harbor. However, this option is ONLY usable if yourdomain.com and subdomains like harbor.yourdomain.com and notary.yourdomain.com are configured in a DNS server as the OAM FLOATING IP Address of StarlingX.


You should add a DNS/hosts entry (IP address depends on your own server) as an example:
```
69.167.148.64 core.harbor.domain
```
in /etc/hosts on the StarlingX controller OR any system that will need remote access to the. For permanent DNS entry in StarlingX use the system command. 

