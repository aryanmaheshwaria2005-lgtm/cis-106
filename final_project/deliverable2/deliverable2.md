# CIS 106 Final Project
## Deliverable 2: Setting Up the Web Server

**Aryan Maheshwaria**  
December 16, 2026

## 1. Server hardware specifications

<img src="images/hardware.jpg" alt="Debian Server VirtualBox hardware settings" width="570">

<img src="images/storage.jpg" alt="Virtual disk and Debian ARM64 installation media" width="570">

<img src="images/disk-capacity.jpg" alt="Virtual disk capacity shown by Debian installer" width="570">

## 2. Debian login screen

<img src="images/login.jpg" alt="Debian GNU/Linux 13 server login prompt" width="650">

## 3. What is the IP address of my Debian server?

```bash
ip -br a
```

This command displays network interfaces and their IP addresses in a brief format. My server's interface `enp0s8` is up and has the IPv4 address `10.0.2.15/24`. The loopback interface uses `127.0.0.1/8`.

<img src="images/ip-address.jpg" alt="IP address command and output" width="680">

## 4. Working with the firewall in Debian

I installed UFW, which provides a simple interface for managing firewall rules:

```bash
sudo apt install ufw -y
```

### 4.1. How do you check if the firewall is running?

```bash
sudo ufw status
```

This shows whether the firewall is active and lists its rules. My firewall was initially inactive, and I enabled it after adding the SSH and Apache rules.

### 4.2. How do you disable the firewall?

```bash
sudo ufw disable
```

This turns off UFW and disables it at system startup. This is the command to use if disabling the firewall is required. I kept the firewall enabled for normal operation.

### 4.3. How do you add Apache to the firewall?

```bash
sudo ufw allow Apache
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status
```

The Apache application profile allows HTTP traffic on TCP port 80. The OpenSSH profile allows SSH traffic on TCP port 22. The enable command activates the firewall. The final status output shows both services allowed for IPv4 and IPv6.

<img src="images/firewall.jpg" alt="UFW rules and active firewall status" width="650">

## 5. Working with Apache

Apache was not initially installed on my server, so I installed and enabled it manually:

```bash
sudo apt update
sudo apt install apache2 -y
sudo systemctl enable --now apache2
```

### 5.1. How do you check if Apache is running?

```bash
sudo systemctl status apache2
```

This displays Apache's service status, process information and recent messages. The output showed `active (running)` and `enabled`, meaning Apache was running and configured to start automatically.

<img src="images/apache-status.jpg" alt="Apache service active and enabled" width="650">

### 5.2. How do you stop Apache?

```bash
sudo systemctl stop apache2
sudo systemctl status apache2 --no-pager
```

The stop command shuts down the web server. The status command verifies that it is `inactive (dead)`. The `--no-pager` option prints the output directly in the terminal.

### 5.3. How do you restart Apache?

```bash
sudo systemctl restart apache2
sudo systemctl status apache2 --no-pager
```

Restarting starts Apache again if stopped, or stops and starts it if already running. My status output confirmed that it returned to `active (running)`.

<img src="images/apache-stop-restart.jpg" alt="Apache stopped and restarted successfully" width="650">

### 5.4. How do you test Apache's configuration?

```bash
sudo apache2ctl configtest
```

This checks Apache configuration syntax before applying changes. My result was `Syntax OK`. Apache also displayed an AH00558 warning about the fully qualified domain name, but the syntax test passed.

### 5.5. How do you check the installed Apache version?

```bash
sudo apache2 -v
```

This prints the installed server version and build date. My installed version is Apache/2.4.72 (Debian).

<img src="images/apache-version-config.jpg" alt="Apache version and successful syntax test" width="650">

### 5.6. What are some common configuration files for Apache?

```bash
ls -l /etc/apache2/
```

| File or directory | Purpose |
|---|---|
| `/etc/apache2/apache2.conf` | Main Apache configuration file. |
| `/etc/apache2/ports.conf` | Defines the ports Apache listens on. |
| `/etc/apache2/sites-available/` | Available virtual host configurations. |
| `/etc/apache2/sites-enabled/` | Enabled virtual host configurations. |
| `/etc/apache2/mods-enabled/` | Enabled Apache modules. |
| `/etc/apache2/conf-enabled/` | Enabled additional configuration files. |

### 5.7. Where does Apache store logs?

```bash
sudo ls -lh /var/log/apache2/
```

Apache stores its default logs in `/var/log/apache2/`. The `access.log` file records HTTP requests, `error.log` records errors and service messages, and `other_vhosts_access.log` can record requests for other virtual hosts. The `-lh` flags show details with human-readable file sizes.

### 5.8. What commands can we use to review logs?

```bash
sudo tail -n 10 /var/log/apache2/error.log
```

This displays the last ten lines of the error log (or fewer if the file contains fewer lines). My output showed Apache startup and shutdown messages.

Other useful commands include:

```bash
sudo cat /var/log/apache2/access.log
sudo less /var/log/apache2/error.log
sudo tail -f /var/log/apache2/access.log
```

`cat` displays a whole file, `less` allows scrolling and searching, and `tail -f` follows new log entries in real time. Press `q` to exit `less` or Ctrl+C to stop `tail -f`.

<img src="images/apache-files-logs.jpg" alt="Configuration file listing and Apache log output" width="650">

## 6. Networking and web server verification

### SSH service

```bash
sudo systemctl status ssh
```

SSH was active and listening on port 22.

<img src="images/ssh-status.jpg" alt="SSH service running" width="650">

### Port forwarding

The server uses NAT. VirtualBox forwards host TCP port 8080 to guest port 80 for HTTP, and host port 2222 to guest port 22 for SSH. Binding the host ports to `127.0.0.1` limits forwarded access to the Mac itself.

<img src="images/port-forwarding.jpg" alt="VirtualBox HTTP and SSH port forwarding rules" width="570">

### Listening ports and HTTP test

```bash
sudo ss -ltn
```

<img src="images/listening-ports.jpg" alt="Server listening on TCP ports 22 and 80" width="680">

From my Mac terminal I tested the forwarded HTTP connection:

```bash
curl -v --noproxy '*' http://127.0.0.1:8080/
```

The actual response included:

```text
HTTP/1.1 200 OK
Server: Apache/2.4.72 (Debian)
Content-Type: text/html
```

The response body contained the Apache2 Debian Default Page and the message “It works!”, confirming that the web server successfully served an HTTP request from my host computer.

## References

- [CIS 106 Apache Web Server Guide](https://cis106.com/guides/ApacheWebserver/)
- [CIS 106 Final Project Description](https://cis106.com/project/Final_Project_description/)
- [Apache HTTP Server Documentation](https://httpd.apache.org/docs/2.4/)
