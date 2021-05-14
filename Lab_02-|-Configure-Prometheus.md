# Lab_02

Till the previous lab we saw, how to setup and start our service. This Lab will take you with :
```bash
* Configuration
* Prometheus.yml
```

## Let's Begin

The Prometheus server requires a configuration file that defines the endpoints to scrape along with how frequently the metrics should be accessed.

The first half of the configuration defines the intervals.

$ vi /etc/prometheus/prometheus.yml

```yaml
global:
  scrape_interval:     15s
  evaluation_interval: 15s
```

The second half defines the servers and ports that Prometheus should scrape data from. In this example, we have defined two targets running on different ports.

```yaml
scrape_configs:
  - job_name: 'prometheus'

    static_configs:
      - targets: ['127.0.0.1:9090', '127.0.0.1:9100']
        labels:
          group: 'prometheus'
```
<p> 9090 is Prometheus itself. Prometheus exposes information related to its internal metrics and performance and allows it to monitor itself.9100 is the Node Exporter Prometheus process. This exposes information about the Node, such as disk space, memory and CPU usage. Prometheus uses the configuration to scrape the targets, collect and store the metrics before making them available via API that allows dashboards, graphing and alerting. </p>


