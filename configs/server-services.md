# Server Settings (done in the Packet Tracer GUI)

The two servers do not have a configuration file to paste. Their settings are made in the Packet Tracer device window, on the Desktop and Services tabs. This file lists exactly what to set.

## SRV-DNS (10.10.0.226)

**Desktop > IP Configuration**

| Field | Value |
| --- | --- |
| IP Address | 10.10.0.226 |
| Subnet Mask | 255.255.255.240 |
| Default Gateway | 10.10.0.225 |
| DNS Server | 10.10.0.226 |

**Services > DNS**

- DNS Service: On
- Domain name: `company.local`

| Name | Type | Address |
| --- | --- | --- |
| srv-dns | A Record | 10.10.0.226 |
| srv-web | A Record | 10.10.0.227 |
| intranet | A Record | 10.10.0.227 |
| core-sw1 | A Record | 10.10.0.161 |
| asw-f1 | A Record | 10.10.0.162 |
| asw-f2 | A Record | 10.10.0.163 |
| asw-srv | A Record | 10.10.0.164 |
| hr-printer | A Record | 10.10.0.98 |
| finance-printer | A Record | 10.10.0.130 |
| sales-printer | A Record | 10.10.0.66 |

The staff VLANs are told to use this server for DNS in their DHCP pools, so a PC that picks up an address by DHCP can open `http://intranet.company.local` without being told an IP address.

## SRV-WEB (10.10.0.227)

**Desktop > IP Configuration**

| Field | Value |
| --- | --- |
| IP Address | 10.10.0.227 |
| Subnet Mask | 255.255.255.240 |
| Default Gateway | 10.10.0.225 |
| DNS Server | 10.10.0.226 |

**Services > HTTP**

- HTTP Service: On
- HTTPS Service: On
- Edit `index.html` to a short page, for example:

```html
<html>
  <head><title>Company Intranet</title></head>
  <body>
    <h1>Company Intranet</h1>
    <p>Internal web server for the company network lab.</p>
  </body>
</html>
```

Test it from a staff PC by opening `http://10.10.0.227` and then `http://intranet.company.local`.

## Guest DNS

Guest clients are given 8.8.8.8 by the guest DHCP pool. They are not allowed to query the internal DNS server, because the guest ACL blocks all traffic from VLAN 60 to the 10.10.0.0/24 network.
