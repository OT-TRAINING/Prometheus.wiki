# Lab_03 | Service Discovery on AWS EC2

<p> Cool, now you have Prometheus and Node Exporter up and running. What if you want to add a new node? A trivial task, you only need to go back to Prometheus, update its static configuration and restart the service, manually. So, every time some change is needed, you might need to do it yourself or hire someone to work on that on the weekends. 

I think I have made my point, we need to automate this process. Don’t worry, Prometheus got our backs, now meet Prometheus Service Discovery feature. </p>

Well, in fact, there are many service discovery options out there. Check out the [list](https://github.com/prometheus/prometheus/tree/main/discovery). In our case we are going to use EC2 Service Discovery.


## Let's Begin

### Create an IAM User

* Set user details. Pick a name of your preference for the new user and fill the blank space. Also, give the user just Programmatic access, our user will not login to AWS Console which is the user interface we are currently using.

* Set permissions for the new user. At this point, the new user is not capable to do nothing. Attach an existing policy using the filter and looking for AmazonEC2ReadOnlyAccess.

* Add tags. This step is optional but it is a good idea to add tags for future reference. The number of IAM users often grows without any control and without a reference is really hard to tell which user you actually need. Remember that every user means a potential target for attackers and it could be an open door to your AWS account.

* Review the details of the new user. Save the credentials in a safe place. It is really important to keep these values in a safe place. With these credentials anyone could use your AWS account and generate bills.

## NOW, Configure Prometheus Service Discovery

* Edit ``/etc/prometheus/prometheus.yml`` file. Notice the region property, this could be different in your setup.

```shell
scrape_configs:
  - job_name: 'node'
    ec2_sd_configs:
      - region: ap-south-1
        access_key: PUT_THE_ACCESS_KEY_HERE
        secret_key: PUT_THE_SECRET_KEY_HERE
        port: 9100
```

* Restart Prometheus service.

```shell
sudo systemctl restart prometheus
```

Check your target will get updated.
