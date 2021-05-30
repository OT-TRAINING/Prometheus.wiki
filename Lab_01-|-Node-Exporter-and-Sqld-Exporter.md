# Lab_01 

# Installing Node Exporter

Now we will install the Prometheus Node Exporter on our existing server and configure it as a Service so that it keeps running in the background.

We will download the node exporter binary from the Prometheus downloads page at https://prometheus.io/download/#node_exporter

```shell
cd /etc/
wget https://github.com/prometheus/node_exporter/releases/download/v0.18.1/node_exporter-0.18.1.linux-amd64.tar.gz
tar -xvzf node_exporter-0.18.1.linux-amd64.tar.gz
rm -rf node_exporter-0.18.1.linux-amd64.tar.gz
mv node_exporter-0.18.1.linux-amd64 node_exporter
cd node_exporter
```

### Copy Node_exporter binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.
```shell
 cp node_exporter /usr/local/bin
 node_exporter --version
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
sudo systemctl daemon-reload
sudo systemctl start node_exporter 
sudo systemctl enable node_exporter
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

After this restart the prometheus service.

```shell
sudo systemctl restart prometheus
sudo systemctl status prometheus
```
<p> 9090 is Prometheus itself. Prometheus exposes information related to its internal metrics and performance and allows it to monitor itself.9100 is the Node Exporter Prometheus process. This exposes information about the Node, such as disk space, memory and CPU usage. Prometheus uses the configuration to scrape the targets, collect and store the metrics before making them available via API that allows dashboards, graphing and alerting. </p>

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/2.png">

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/3.png">



# Installing Sql Exporter

I am assuming that you have already setup [MySQL Server](https://docs.rackspace.com/support/how-to/install-mysql-server-on-the-ubuntu-operating-system/). We can install multiple exporter's, check this [Exporters](https://prometheus.io/download/)

```shell
cd /etc/
wget https://github.com/prometheus/mysqld_exporter/releases/download/v0.13.0-rc.0/mysqld_exporter-0.13.0-rc.0.linux-amd64.tar.gz
tar -xvzf mysqld_exporter-0.13.0-rc.0.linux-amd64.tar.gz 
rm -rf mysqld_exporter-0.13.0-rc.0.linux-amd64.tar.gz
mv mysqld_exporter-0.13.0-rc.0.linux-amd64 mysqld_exporter
cd mysqld_exporter
```

### Copy mysqld_exporter binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.
```shell
cp mysqld_exporter /usr/local/bin
mysqld_exporter --version
``` 
### Configuration Changes in MySQL

For setting up MySQL monitoring, we need a user with reading access on all databases which we can achieve by an existing user also but the good practice is that we should always create a new user in the database for new service.

```shell
CREATE USER 'mysqld_exporter'@'localhost' IDENTIFIED BY 'password' WITH MAX_USER_CONNECTIONS 2;
```

After creating a user we simply have to provide permission to that user.

```shell
GRANT PROCESS, REPLICATION CLIENT, SELECT ON *.* TO 'mysqld_exporter'@'localhost';
```

Now, the service file for mysql_exporter which will gonna access our mysql database 

$ vi /etc/systemd/system/mysqld_exporter.service
```shell
[Unit]
Description=MySQL Exporter Service
Wants=network.target
After=network.target

[Service]
Environment="DATA_SOURCE_NAME=mysqld_exporter:password@unix(/var/run/mysqld/mysqld.sock)"
Type=simple
ExecStart=/usr/local/bin/mysqld_exporter
Restart=always

[Install]
WantedBy=multi-user.target
```

Now start and check the service is running.

```shell
sudo systemctl daemon-reload
sudo systemctl start mysqld_exporter 
sudo systemctl enable mysqld_exporter
sudo systemctl status mysqld_exporter
```

If you go and visit the http://localhost:9104/metrics, you will be able to see them.

For scrapping metrics from mysqld_exporter in Prometheus we have to make some configuration changes in Prometheus, the changes are not fancy, we just have to add another job for mysqld_exporter, like this:-

```shell
vi /etc/prometheus/prometheus.yml
```

```shell
- job_name: 'mysqld_exporter'
    static_configs:
      - targets: ['localhost:9104']
```

After this restart the prometheus service.

```shell
sudo systemctl restart prometheus
sudo systemctl status prometheus
```

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/4.png">

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/5.png">




