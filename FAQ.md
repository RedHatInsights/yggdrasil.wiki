## How do I connect to a broker using an HTTP/HTTPS proxy?

`yggd` supports the `http_proxy` and `HTTPS_PROXY` environment variable convention for configuring an HTTP proxy. To configure the `yggd` systemd service to use a proxy, simply create a systemd drop-in file and include the `Environment=` directive:

```
mkdir -p /etc/systemd/system/yggd.service.d
cat /etc/systemd/system/yggd.service.d/proxy.conf << EOF
[Service]
Environment=HTTPS_PROXY=http://proxy.corp.com:8888
EOF
```