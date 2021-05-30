# Lab_02


## Queries 

Now that we have some scrape targets, we can begin to run some more interesting queries that involve multiple scrape targets.

* ``node_memory_MemFree``

* ``scrape_duration_seconds{instance="localhost:9100"}
, scrape_duration_seconds{job="node_exporter"}`` # we can filter for 1 target by including either the instance, or job labels

Now, 

**Instant Vector :** A set of time series containing a single sample for each time series, all sharing the same timestamp.
**Range Vector :** A set of time series containing a range of data points over time for each time series.

* ``node_netstat_Tcp_InSegs{instance="localhost:9100"}[5m]`` # Return a whole range of node_netstat_Tcp_InSegs (in this case 5 minutes) for the same vector, making it a range vector.

**Press the graph, we get an error saying that expression type "range vector" for range query, must be Scalar or instant Vector**

https://prometheus.io/docs/prometheus/latest/querying/functions/

## Custom Rules

Time series queries can quickly become quite complicated to remember and type using the Expression Browser in the default Prometheus User Interface.

Example query

* ``node_memory_MemFree_bytes``

* ``node_memory_MemFree_bytes / node_memory_MemTotal_bytes``

* ``100 - (100 * node_memory_MemFree / node_memory_MemTotal)``

Rather than remembering and typing this query every time, we can create a **recording rule** that will run at a chosen interval and make the data available as a time series.

### Example 1

```shell
cd /etc/prometheus # Enter in the prometheus Directory 
vi prometheus_rules.yml # Create a file named prometheus_rules.yml
```

```shell
groups:
  - name: custom_rules
    rules:
      - record: node_memory_MemFree_percent
        expr: 100 - (100 * node_memory_MemFree_bytes / node_memory_MemTotal_bytes)
```

Save it and we can now verify the syntax is ok. Prometheus now comes with a tool called Promtool which you can use to check your rules files and other things. We will check our rules file is ok.

```shell
/usr/local/bin/promtool check rules prometheus_rules.yml
```

The response should contain SUCCESS otherwise there was a problem with your prometheus_rules.yml file.

Now lets add the prometheus_rules.yml reference to the prometheus.yml rule_files section.

```shell
vi /etc/prometheus/prometheus.yml
```
```
# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
   - "prometheus_rules.yml" # Just include the file
  # - "second_rules.yml"

```

And restart the prometheus service.

```shell
sudo systemctl restart prometheus 
sudo systemctl status prometheus
```

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/6.png">

### Example 2

```shell
groups:
  - name: custom_rules
    rules:
      - record: node_memory_MemFree_percent
        expr: 100 - (100 * node_memory_MemFree_bytes / node_memory_MemTotal_bytes)

      - record: node_filesystem_free_percent
        expr: 100 * node_filesystem_free_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}

```

<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/7.png">


And then follow the same steps as above.

## Alert Manager

Download the latest Prometheus Alert Manager binary from [alertmanager](https://prometheus.io/download/#alertmanager) inside ``/etc/`` directory and extract it and rename it to just ``alertmanager``

Copy the binary of alertmanager and amtool in : ``cp alertmanager /usr/local/bin/`` and ``cp amtool /usr/local/bin/``


Now, let's create our 1st alert, go to ``/etc/prometheus/prometheus_rules.yml``

```shell
  - name: alert.rules
    rules:
      - alert: HostOutOfMemory
        expr: node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes * 100 < 65
        for: 1m
        labels:
          severity: warning
        annotations:
          summary: "Host out of memory {{ $labels.instance }}"
          description: "Node memory is filling up (< 65% left)\n  VALUE = {{ $value }}%\n  LABELS: {{ $labels }}"
```

To run your alertmanager, we need to make two more changes :

* Update your ``/etc/prometheus/prometheus.yml`` to make it aware of the alertmanager API
* Update ``/etc/alertmanager/alertmanager.yml`` integrating with your alert service where we want to trigger our alert.

```shell

# Alertmanager configuration
alerting:
  alertmanagers:
  - static_configs:
    - targets:
       - localhost:9093

```

```shell
global:

templates:
- '/etc/alertmanager/*.tmpl'
# The root route on which each incoming alert enters.
route:
  # default route if none match
  receiver: alert-emailer

  # The labels by which incoming alerts are grouped together. For example,
  # multiple alerts coming in for cluster=A and alertname=LatencyHigh would
  # be batched into a single group.
  # TODO:
  group_by: ['alertname', 'priority']

  # All the above attributes are inherited by all child routes and can
  # overwritten on each.

receivers:
- name: alert-emailer
  email_configs:
  - to: 'receiver@example.com'
    send_resolved: false
    from: 'sender@example.com'
    smarthost: 'smtp.example.com:587'
    auth_username: 'sender@example.com'
    auth_password: 'IamPassword'
    auth_secret: 'sender@example.com'
    auth_identity: 'sender@example.com'
```

In this configuration file, you need to update the sender and receiver mail details and the authorization password of the sender. Once the configuration part is done we just have to create a storage directory where AlertManger will store its data.

```shell
mkdir /var/lib/alertmanager
```

Now, start the service as system file : ``vi /etc/systemd/system/alertmanager.service``

```shell
[Unit]
Description=Prometheus Alert Manager Service
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/alertmanager \
        --config.file=/etc/alertmanager/alertmanager.yml \
        --storage.path=/var/lib/alertmanager

[Install]
WantedBy=multi-user.target
```

Now, start and check the service at 9093 port and prometheus service as well

```shell
systemctl daemon-reload
systemctl start alertmanager
systemctl enable alertmanager
systemctl status alertmanager
```
```shell
systemctl restart prometheus
```
And alert will get triggered. Want to check more and try your own [alerts](https://awesome-prometheus-alerts.grep.to/rules.html)


<img src="https://github.com/OT-TRAINING/Prometheus/blob/main/8.png">
