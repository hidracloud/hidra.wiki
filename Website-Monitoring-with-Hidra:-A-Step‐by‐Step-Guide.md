## Installing Hidra

Follow these steps depending on your operating system:

### Debian/Ubuntu:

```bash
curl https://repo.hidra.cloud/apt/gpg.key | sudo apt-key add -
echo "deb [trusted=yes] https://repo.hidra.cloud/apt /" | sudo tee /etc/apt/sources.list.d/hidra.list
sudo apt update
sudo apt install -y hidra
```

### RedHat/CentOS:

```bash
curl https://repo.hidra.cloud/rpm/gpg.key | sudo rpm --import -
echo "[hidra]" | sudo tee /etc/yum.repos.d/hidra.repo
echo "name=Hidra" | sudo tee -a /etc/yum.repos.d/hidra.repo
echo "baseurl=https://repo.hidra.cloud/rpm/" | sudo tee -a /etc/yum.repos.d/hidra.repo
echo "enabled=1" | sudo tee -a /etc/yum.repos.d/hidra.repo
echo "gpgcheck=1" | sudo tee -a /etc/yum.repos.d/hidra.repo
sudo yum install -y hidra
```

Ensure you have the required permissions on your system before running the commands.


## Configuring and Using Hidra's Exporter

Once you've installed Hidra, you can begin configuring and utilizing its exporter feature.

### Configuration:

1. **Main Configuration File:**  
The primary configuration for Hidra's exporter can be found at:
```bash
/etc/hidra_exporter/config.yml
```

2. **Sample Scenario:**  
For those looking for a starting point or a hands-on example, there's a sample scenario available at:
```bash
/etc/hidra_exporter/samples/http_demo_sample.yml.disabled
```
To enable it, simply rename the file by removing the `.disabled` extension.

### Starting the Exporter:

To activate Hidra's exporter mode:

1. **Start the Service:**  
Use the systemd service manager to start Hidra's exporter:
```bash
sudo systemctl enable hidra_exporter --now
```

2. **Reload Scenarios:**  
Whenever you make changes to scenarios or configurations, it's essential to reload the service for the changes to take effect:
```bash
sudo systemctl reload hidra_exporter
```

With these steps, you should be all set to monitor your websites using Hidra efficiently and effectively.

## Integrating Hidra with Prometheus

To monitor your websites using Hidra in conjunction with Prometheus, follow the steps below:

### Pointing Prometheus to Hidra:

1. **Edit Prometheus Configuration:**  
Open your Prometheus configuration file, typically named `prometheus.yml`.

2. **Add Hidra as a Target:**  
Under the `scrape_configs` section, add a new job to point to Hidra:

```yaml
scrape_configs:
  - job_name: 'hidra'
    static_configs:
      - targets: ['YOUR_HIDRA_MACHINE_IP:19090']
```

Replace `YOUR_HIDRA_MACHINE_IP` with the IP address of the machine where Hidra is deployed.

### Implementing Basic Authentication:

Hidra offers a basic auth feature for added security. We highly recommend utilizing this feature when integrating with Prometheus.

1. **Configure Basic Auth in Hidra:**  
Ensure that basic authentication is set up in Hidra. You'll typically have a username and password defined in Hidra's configuration.

2. **Update Prometheus Configuration:**  
In the same `prometheus.yml` file, add the `basic_auth` configuration under the Hidra job:

```yaml
scrape_configs:
  - job_name: 'hidra'
    static_configs:
      - targets: ['YOUR_HIDRA_MACHINE_IP:19090']
    basic_auth:
      username: 'YOUR_BASIC_AUTH_USERNAME'
      password: 'YOUR_BASIC_AUTH_PASSWORD'
```

Replace `YOUR_BASIC_AUTH_USERNAME` and `YOUR_BASIC_AUTH_PASSWORD` with your Hidra basic authentication credentials.

3. **Reload Prometheus:**  
After making these changes, reload or restart your Prometheus service to apply the new configuration:

```bash
sudo systemctl reload prometheus
```

With these steps in place, Prometheus will scrape metrics from Hidra securely using basic authentication.


## Grafana Dashboard for Hidra

To further enhance your monitoring experience with Hidra, there's an example Grafana dashboard available which you can easily integrate.

1. **Dashboard Example:**  
You can find the Grafana dashboard example for Hidra on GitHub at the following URL:
[https://github.com/hidracloud/hidra/tree/main/configs/grafana](https://github.com/hidracloud/hidra/tree/main/configs/grafana)

2. **Integration:**  
To integrate the dashboard into your Grafana instance:
   - Download the JSON configuration from the provided link.
   - In Grafana, navigate to **Dashboards** > **Import**.
   - Upload or paste the JSON content to add the Hidra dashboard to your Grafana.

With the Hidra dashboard in Grafana, you can visualize the metrics captured by Hidra in a more comprehensive and user-friendly manner.

