
# CIS 106 Final Project
## Deliverable 1: Project Requirements

---

## 1. What is a web server?

A web server is software that receives HTTP or HTTPS requests from clients, such as web browsers, and responds by delivering web pages, images, and other resources. Apache is an example of a web server.

## 2. What are some different web server applications?

### Apache HTTP Server

Apache is a free and open-source web server used to host websites and web applications.

- Website: https://httpd.apache.org/
- Download: https://httpd.apache.org/download.cgi
- Operating systems: Linux, Windows, macOS, and Unix
- Latest version: 2.4.72

### NGINX

NGINX is an open-source web server that can also function as a reverse proxy and load balancer.

- Website: https://nginx.org/
- Download: https://nginx.org/en/download.html
- Operating systems: Linux, Windows, macOS, and FreeBSD
- Latest mainline version: 1.31.11
- Latest stable version: 1.30.9

### Caddy

Caddy is an open-source web server that provides automatic HTTPS and simplifies web server configuration.

- Website: https://caddyserver.com/
- Download: https://caddyserver.com/download
- Operating systems: Linux, Windows, macOS, and FreeBSD
- Latest version: 2.11.9

Versions researched on December 16, 2026.

## 3. What is virtualization?

Virtualization is a technology that allows multiple virtual computers or operating systems to run on a single physical computer by sharing its hardware resources.

## 4. What is VirtualBox?

VirtualBox is virtualization software developed by Oracle that allows users to create and manage virtual machines on a physical computer.

Website: https://www.virtualbox.org/

## 5. What is a virtual machine?

A virtual machine (VM) is a software-based computer that uses virtual hardware, including a processor, memory, storage, and network adapters, to run its own operating system.

## 6. What are host and guest machines?

- **Host machine:** The physical computer that runs the virtualization software.
- **Guest machine:** The virtual computer running inside the virtualization software.

For example, a Windows computer running a Debian virtual machine is the host, while Debian is the guest.

## 7. What is Debian?

Debian is a free and open-source Linux distribution known for its stability and package management system. It can be used for desktop computers and servers.

Website: https://www.debian.org/

## 8. What is a firewall?

A firewall is a security system that controls incoming and outgoing network traffic according to configured rules.

Debian can use UFW (Uncomplicated Firewall) to simplify firewall management.

## 9. What is SSH?

SSH stands for Secure Shell. It is a network protocol used to securely connect to and manage remote computers through an encrypted connection.

SSH uses port 22 by default.

Example:

`ssh username@192.168.1.10`

## 10. What is an IP address?

An Internet Protocol address is a numerical address assigned to a network interface. It allows devices to communicate over a network.

Examples:

- IPv4: `192.168.1.10`
- IPv6: `2001:db8::1`

## 11. What is a network mask?

A network mask identifies which portion of an IPv4 address represents the network and which portion represents the host.

Example:

| Property | Value |
| --- | --- |
| IP address | 192.168.1.10 |
| Subnet mask | 255.255.255.0 |
| Network address | 192.168.1.0 |
| CIDR notation | /24 |

## 12. What is a port?

A port is a logical communication endpoint used to direct network traffic to a particular application or service.

| Service | Default Port |
| --- | --- |
| SSH | 22 |
| HTTP | 80 |
| HTTPS | 443 |
| DNS | 53 |

## 13. What is port forwarding?

Port forwarding redirects network traffic from one address or port to another address or port.

For example, VirtualBox can forward port 8080 on the host computer to port 80 on a Debian virtual machine, allowing the host to access the Apache web server.

## 14. What is localhost?

Localhost is a hostname that refers to the computer currently being used. It allows applications to communicate with services running on the same computer.

Example:

`http://localhost`

## 15. What does 127.0.0.1 represent?

The IP address `127.0.0.1` is the IPv4 loopback address. It allows a computer to communicate with itself without sending traffic through an external network.

It is commonly associated with localhost.

## 16. What is Git?

Git is a distributed version control system that tracks changes to files and allows users to manage different versions of a project.

Common Git commands include:

| Command | Description |
| --- | --- |
| `git clone` | Copies a repository |
| `git add` | Stages changes |
| `git commit` | Records changes |
| `git push` | Uploads commits |
| `git pull` | Retrieves and integrates updates |
| `git status` | Displays repository status |

Website: https://git-scm.com/

## 17. What is GitHub?

GitHub is an online platform used to host Git repositories. It allows developers to store projects, collaborate, share code, and manage project changes.

Website: https://github.com/

---

## Additional Concepts from the Web Server Tutorial

### Hypervisor

A hypervisor is software that creates and manages virtual machines. VirtualBox is an example of a hosted hypervisor.

### ISO Image

An ISO image is a disk image file that contains installation files for an operating system.

### NAT

Network Address Translation allows a virtual machine to access external networks through its host computer. Port forwarding can provide incoming access to services.

### Bridged Networking

Bridged networking allows a virtual machine to connect to the physical network and obtain its own network address.

### TTY

A TTY is a terminal interface that allows users to interact with an operating system through text commands without a graphical desktop environment.

### UFW

Uncomplicated Firewall is a tool used to configure firewall rules in Linux.

### Systemctl

The systemctl command is used to manage systemd services, including starting, stopping, restarting, and checking their status.

Example:

`systemctl status apache2`

### SCP

Secure Copy Protocol is used to securely transfer files between computers over SSH.

### Document Root

The document root is the directory where a web server stores the files that it makes available to website visitors.

The default Apache document root on Debian is:

`/var/www/html/`

### File Permissions

Linux file permissions determine which users can read, write, or execute files. Commands such as `chmod` and `chown` manage permissions and ownership.

---

## References

- [CIS 106 Final Project](https://cis106.com/project/Final_Project_description/)
- [Apache Web Server Tutorial](https://cis106.com/guides/ApacheWebserver/)
- [Apache HTTP Server](https://httpd.apache.org/)
- [NGINX](https://nginx.org/)
- [Caddy Web Server](https://caddyserver.com/)
- [VirtualBox](https://www.virtualbox.org/)
- [Debian](https://www.debian.org/)
- [Git](https://git-scm.com/)
- [GitHub](https://github.com/)
- [OpenSSH](https://www.openssh.com/)
