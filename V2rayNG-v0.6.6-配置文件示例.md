V2rayNG v0.6.6

- [x] Use CoreLib : AndroidLibV2rayLite
https://github.com/2dust/AndroidLibV2rayLite
- [x] Use Local Dns : Overture v1.5-rc1
https://github.com/shawn1m/overture

Configuration example : Enable local DNS
```
{
	"dns": {
		"servers": [{
			"address": "127.0.0.1",
			"port": 8053
		}]
	},
	"inbounds": [{
		"port": 10808,
		"protocol": "socks",
		"settings": {
			"auth": "noauth",
			"udp": true
		},
		"sniffing": {
			"destOverride": ["http", "tls"],
			"enabled": true
		}
	}],
	"log": {
		"loglevel": "warning"
	},
	"outbounds": [{
		"mux": {
			"enabled": false
		},
		"protocol": "vmess",
		"settings": {
			"vnext": [{
				"address": "server-ip",
				"port": server-port,
				"users": [{
					"alterId": 22,
					"id": "UUID",
					"security": "chacha20-poly1305"
				}]
			}]
		},
		"streamSettings": {
			"network": "tcp",
			"security": ""
		},
		"tag": "proxy"
	}, {
		"protocol": "freedom",
		"settings": {},
		"tag": "direct"
	}, {
		"protocol": "blackhole",
		"settings": {
			"response": {
				"type": "http"
			}
		},
		"tag": "block"
	}],
	"routing": {
		"settings": {
			"domainStrategy": "IPIfNonMatch",
			"rules": [{
				"domain": ["services.googleapis.cn"],
				"outboundTag": "proxy",
				"type": "field"
			}, {
				"ip": ["geoip:private"],
				"outboundTag": "direct",
				"type": "field"
			}, {
				"ip": ["geoip:cn"],
				"outboundTag": "direct",
				"type": "field"
			}, {
				"domain": ["geosite:cn"],
				"outboundTag": "direct",
				"type": "field"
			}]
		},
		"strategy": "rules"
	}
}

```
