```
tun:
 enable: true
 device-url: dev://clash0
 dns-listen: 0.0.0.0:53

dns:
 enable: true
 listen: 0.0.0.0:5300
 enhanced-mode: fake-ip
 fake-ip-range: 198.18.0.1/16

 nameserver:  
  - 114.114.114.114
```  