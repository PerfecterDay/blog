# Grafana
{docsify-ignore}

## 下载开源dashboard
https://grafana.com/grafana/dashboards/


chrome 浏览器会屏蔽一些端口（如6000），访问这些端口会直接报 `net::ERR_UNSAFE_PORT` 错误，需要手动允许访问。


```
- job_name: cap
    metrics_path: /cap/actuator/prometheus
    scrape_interval: 15s
    static_configs:
      - targets: ['127.0.0.1:9000']   # 每个实例一个
        labels:
          env: uat
```


homebrew 安装重置密码：
```
/opt/homebrew/opt/grafana/bin/grafana cli \
  --config /opt/homebrew/etc/grafana/grafana.ini \
  --homepath /opt/homebrew/opt/grafana/share/grafana \
  --configOverrides cfg:default.paths.data=/opt/homebrew/var/lib/grafana \
  admin reset-admin-password 'admin!'
```