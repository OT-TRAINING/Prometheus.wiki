# Lab_01 

# Installing Node Exporter

Now we will install the Prometheus Node Exporter on our existing server and configure it as a Service so that it keeps running in the background.

We will download the node exporter binary from the Prometheus downloads page at https://prometheus.io/download/#node_exporter

```shell
wget https://github.com/prometheus/node_exporter/releases/download/v0.18.1/node_exporter-0.18.1.linux-amd64.tar.gz
tar -xvzf ~/Prometheus/node_exporter-0.18.1.linux-amd64.tar.gz
```

### Copy Node_exporter binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.
```shell
 cp node_exporter /usr/local/bin
``` 

## Running Node Exporter as a Service
To make it easy to start and stop Node Exporter, let us now convert it into a service.
$ vi /etc/systemd/system/node_exporter.service

```shell
[Unit]
Description=Node Exporter
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```
Save the file and exit the text editor.

Now start and check the service is running.

```shell
systemctl daemon-reload
sudo systemctl start node-exporter 
sudo systemctl enable node-exporter
sudo systemctl status node_exporter
```
Once it starts, use a browser to view Node Exporter's web interface, which is available at http://your_server_ip:9100/metrics. 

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

# Installing Sql Exporter

We can install multiple exporter's, check this [Exporters](https://prometheus.io/download/)

```shell
wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.13.0-rc.0/mysqld_exporter-0.13.0-rc.0.linux-amd64.tar.gz
tar -xvzf mysqld_exporter-0.13.0-rc.0.linux-amd64.tar.gz 
```

### Copy mysqld_exporter binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.
```shell
 cp mysqld_exporter /usr/local/bin
``` 


