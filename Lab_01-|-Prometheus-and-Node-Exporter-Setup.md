# Lab_01

In this section of Lab we'll be starting  with : 
```
* Installing Prometheus
* Service Start of Prometheus
* Installing Node Exorter
* Service Start Node Exporter

```

## Before You Begin

### Prerequisites 
```
* A Linux VM or Machine
* A non-root sudo user, preferably one named prometheus
```

### Installing Prometheus Server

First, create a new directory to store all the files you download in this tutorial and move to it.

```shell
 mkdir ~/Prometheus

 cd ~/Prometheus
```
Use wget to download the latest build of the Prometheus server and time-series database from GitHub and Use tar to extract prometheus-2.2.1.linux-amd64.tar.gz:

```shell
wget https://github.com/prometheus/prometheus/releases/download/v2.2.1/prometheus-2.2.1.linux-amd64.tar.gz
tar -xvzf ~/Prometheus/prometheus-2.2.1.linux-amd64.tar.gz
```
### Create configuration and data directories for Prometheus
Prometheus needs a directory to store its data and configuration files. We will create /var/lib/prometheus for data and /etc/prometheus for configuration files.

```shell
mkdir -p /etc/prometheus/{rules,rules.d,files_sd}  /var/lib/prometheus
```
### Copy Prometheus binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.

```shell
cp prometheus promtool /usr/local/bin/
```

### Copy consoles and console_libraries to configuration files directory
Console files and libraries need to be placed under  /etc/prometheus/ directory.
```shell
cp -r consoles/ console_libraries/ /etc/prometheus/
```
Verify the installation by typing in the following command:

```shell
prometheus --version
```

### Create Prometheus system group and system user
```shell
groupadd --system prometheus
useradd -s /sbin/nologin -r -g prometheus prometheus
```
### Change directory permissions to Prometheus user and group
The ownership of Prometheus files and data should be its user and group.
```shell
 chown -R prometheus:prometheus /etc/prometheus/  /var/lib/prometheus/
 chmod -R 775 /etc/prometheus/ /var/lib/prometheus/
```

### Create systemd unit file:
We need to create a Service unit file for managing Prometheus service. We will put the file under /etc/systemd/system directory. The name of the file has to end with .service 

$  cat /etc/systemd/system/prometheus.service
```bash
[Unit]
Description=Prometheus systemd service unit
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=prometheus
Group=prometheus
ExecReload=/bin/kill -HUP $MAINPID
ExecStart=/usr/local/bin/prometheus \
--config.file=/etc/prometheus/prometheus.yml \
--storage.tsdb.path=/var/lib/prometheus \
--web.console.templates=/etc/prometheus/consoles \
--web.console.libraries=/etc/prometheus/console_libraries \
--web.listen-address=0.0.0.0:9090

SyslogIdentifier=prometheus
Restart=always

[Install]
WantedBy=multi-user.target
```

### Start and enable Prometheus service
Start and enable Prometheus service to start on boot.
```shell
 systemctl start prometheus
 systemctl enable prometheus
```

Once it starts, use a browser to view Prometheus web interface, which is available at http://your_server_ip:9200 

## Installing Node Exporter

<p> Prometheus was developed for the purpose of monitoring web services. In order to monitor the metrics of your server, you should install a tool called Node Exporter. Node Exporter, as its name suggests, exports lots of metrics (such as disk I/O statistics, CPU load, memory usage, network statistics, and more) in a format Prometheus understands.
Enter the Prometheus directory and use wget to download the latest build of Node Exporter which is available on GitHub and untar it. </p>

```shell
wget https://github.com/prometheus/node_exporter/releases/download/v0.15.1/node_exporter-0.15.1.linux-amd64.tar.gz
tar -xvzf ~/Prometheus/node_exporter-0.15.1.linux-amd64.tar.gz
```

### Copy Node_exporter binary files to a directory in your $PATH
Preferred directory to put third party binaries on Linux is  /usr/local/bin/ since it is in $PATH by default and it doesn't interfere with system binaries.
```shell
 cp node_exporter /usr/local/bin
``` 
## Adding a node_exporter user
We can now add a user to handle the exporting of our metrics. This user will be a system user (-r) who will be unable to get a shell (-s /bin/false) also modify the file permission
```shell
 useradd -rs /bin/false node_exporter
 chown node_exporter:node_exporter /usr/local/bin/node_exporter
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
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target
```
Save the file and exit the text editor.

Reload systemd so that it reads the configuration file you just created.
```shell
sudo systemctl daemon-reload
```
At this point, Node Exporter is available as a service which can be managed using the systemctl command. Enable it so that it starts automatically at boot time.
```shell
 systemctl enable node_exporter.service
```
You can now either reboot your server, or use the following command to start the service manually:
```shell
systemctl start node_exporter.service
```
Once it starts, use a browser to view Node Exporter's web interface, which is available at http://your_server_ip:9100/metrics. 