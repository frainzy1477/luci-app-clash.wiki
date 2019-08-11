NB: Settings->Access Control fake-ip 不支持不走代理, redir-host 可以了.
 fake-ip 你也可以在config.yaml的rule加 - SRC-IP-CIDR,192.168.1.201/32,DIRECT 不走代理

1. 不要改你的设备的网络设置，将网关设置或者DNS

2. 停用DNS转发

3. Config.yaml dns
```

dns:
 enable: true
 # ipv6: false
 listen: 0.0.0.0:5300
 enhanced-mode: fake-ip
 #fake-ip-range: 198.18.0.1/16
 nameserver: 
  - 101.132.183.99
  - 119.29.29.29 
  - 114.114.114.114
  - 114.114.115.115    
  - tls://dns.rubyfish.cn:853
  - https://1.1.1.1/dns-query
```
