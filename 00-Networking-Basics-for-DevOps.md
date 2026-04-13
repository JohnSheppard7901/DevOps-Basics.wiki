## Why Networking Matters in DevOps
 
Every time your app talks to a database, a user opens your website,
or your pipeline deploys a container – a network is involved.
 
In DevOps you will constantly deal with:
- Why can my container not reach the database?
- Why is port 8080 not accessible from outside?
- Why does `https://my-app.com` work but `http://` does not?
- How does a domain name end up at the right server?
 
Understanding networking basics means you can **diagnose and fix these problems**
instead of guessing.
 
---
 
## IP Address
 
Every device on a network has an **IP address** – a unique numeric label that identifies it,
like a postal address for computers.
 
```
192.168.1.10        ← typical local (private) IP address
142.250.185.46      ← public IP address (e.g. a Google server)
```
 
### Private vs. Public IP
 
| Type | Range | Reachable from internet? | Used for |
|---|---|---|---|
| **Private** | `192.168.x.x`, `10.x.x.x`, `172.16-31.x.x` | ❌ No | Devices on your home/office network |
| **Public** | Everything else | ✅ Yes | Servers, websites, cloud resources |
 
When you run something on `localhost`, you are using the special address `127.0.0.1` –
which means "this machine itself". It never leaves your computer.
 
**In DevOps context:**
- Your cloud server has a **public IP** – that is how the internet reaches it
- Containers inside a Docker network use **private IPs** to talk to each other
- When you saw `localhost:5432` for your database, Docker was forwarding that to a private IP inside the container network
 
---
 
## Ports
 
An IP address identifies a **machine**. A port identifies a specific **service or process** on that machine.
 
Think of it like an apartment building:
- The IP address is the building address
- The port is the apartment number
 
```
192.168.1.10 : 8080
      │              │
   Machine        Service (your app)
```
 
One server can run many services at the same time – each on a different port.
 
### Well-Known Ports
 
| Port | Protocol | Used for |
|---|---|---|
| `80` | HTTP | Unencrypted web traffic |
| `443` | HTTPS | Encrypted web traffic |
| `22` | SSH | Secure remote access to a server |
| `5432` | PostgreSQL | Database connections |
| `3306` | MySQL | Database connections |
| `6379` | Redis | Cache connections |
| `8080` | HTTP (alt) | Common for local development servers |
 
### Port Mapping in Docker – Now it Makes Sense
 
```yaml
ports:
  - "8080:80"
```
 
This says: when someone connects to **port 8080 on your machine**,
forward that traffic to **port 80 inside the container**.
 
```
Browser → localhost:8080 → Docker → container:80 → your app
```
 
Without this mapping, the container's port 80 would be unreachable from outside.
 
---
 
## DNS – Domain Name System
 
Computers communicate using IP addresses, but humans use domain names like `google.com`.
 
**DNS is the phone book of the internet** – it translates domain names into IP addresses.
 
```
You type: www.my-app.com
              ↓
          DNS Lookup
              ↓
    Returns: 142.250.185.46
              ↓
    Browser connects to that IP
```
 
### How DNS Resolution Works Step by Step
 
```
1. You type https://www.my-app.com in your browser
2. Your computer checks its local cache – is the IP already known?
3. If not → asks your DNS resolver (usually your router or ISP)
4. DNS resolver asks the root DNS servers
5. Root servers point to the authoritative DNS for .com
6. That server returns the IP address for my-app.com
7. Your browser connects to that IP on port 443 (HTTPS)
 
All of this happens in milliseconds.
```
 
### DNS Records
 
When you set up a domain for your app (see [From Local to Production](./from_local_to_production.md)),
you configure DNS records to point your domain to your server:
 
| Record Type | Purpose | Example |
|---|---|---|
| **A** | Maps a domain to an IPv4 address | `my-app.com → 142.250.185.46` |
| **CNAME** | Maps a domain to another domain | `www.my-app.com → my-app.com` |
| **MX** | Mail server for the domain | Used for email |
| **TXT** | Arbitrary text (used for verification) | SSL certificate verification |
 
**In DevOps:** when you deploy your app to a cloud server,
you create an **A record** pointing your domain to the server's public IP.
 
---
 
## HTTP vs. HTTPS
 
**HTTP** (HyperText Transfer Protocol) is the protocol used for communication between
browsers and web servers – it defines how requests and responses are structured.
 
```
Browser                          Server
   │                                │
   │  GET /api/users HTTP/1.1       │
   │ ──────────────────────────────►│
   │                                │
   │  200 OK { "users": [...] }     │
   │ ◄──────────────────────────────│
```
 
### HTTP vs. HTTPS
 
| | HTTP | HTTPS |
|---|---|---|
| Port | 80 | 443 |
| Encrypted | ❌ No | ✅ Yes (TLS/SSL) |
| Data visible to others | ✅ Yes | ❌ No |
| Required for production | ❌ | ✅ Always |
 
**HTTPS** is HTTP with an added encryption layer called **TLS** (Transport Layer Security).
Without it, anyone between the user and your server (e.g. on a public WiFi) can read the data.
 
All production websites must use HTTPS.
Cloud providers like Azure and AWS can automatically generate and renew SSL certificates for you.
 
### HTTP Status Codes
 
When your browser or app makes a request, the server responds with a status code.
You will see these constantly in logs and debugging:
 
| Code | Meaning | Common cause |
|---|---|---|
| `200` | OK – request succeeded | Everything fine |
| `201` | Created – resource was created | Successful POST request |
| `301/302` | Redirect | HTTP → HTTPS redirect, moved page |
| `400` | Bad Request | Client sent invalid data |
| `401` | Unauthorized | Not logged in |
| `403` | Forbidden | Logged in but no permission |
| `404` | Not Found | Wrong URL |
| `500` | Internal Server Error | Something crashed on the server |
| `503` | Service Unavailable | Server overloaded or down |
 
---
 
## What is a Server?
 
A **server** is just a computer that is always on, connected to the internet,
and waiting to respond to requests.
 
The word "server" refers to the **role**, not a special type of hardware.
Your laptop could technically be a server – it just would not be a reliable one.
 
```
Client (browser/app)          Server
        │                        │
        │  sends request  ──────►│
        │                        │  processes request
        │◄────────── sends response
```
 
In cloud environments, servers are **virtual machines (VMs)** –
software-simulated computers running on physical hardware in a data center.
You never see the physical machine – you just get access to a virtual one.
 
### Types of Servers You Will Encounter
 
| Type | Purpose |
|---|---|
| **Web Server** | Serves HTTP responses (e.g. nginx, Apache) |
| **Application Server** | Runs your backend code (e.g. your Spring Boot or .NET app) |
| **Database Server** | Runs your database (e.g. PostgreSQL, MySQL) |
| **Build Server** | Runs your CI/CD pipeline (e.g. GitHub Actions runner) |
 
In a containerized setup, all of these can run as separate containers on the same physical machine.
 
---
 
## DHCP – How Devices Get Their IP Address
 
When you connect your laptop to WiFi, it automatically gets an IP address.
You did not configure it manually – **DHCP** did that for you.
 
**DHCP** (Dynamic Host Configuration Protocol) is a service that automatically assigns
IP addresses to devices when they join a network.
 
```
Your laptop joins WiFi
        ↓
DHCP server (usually your router): "Here, use IP 192.168.1.42"
        ↓
Your laptop now has an IP and can communicate on the network
```
 
**In DevOps context:**
- Cloud servers and containers often get IPs assigned automatically via DHCP-like mechanisms
- In Kubernetes, Pods get IP addresses assigned automatically when they start
- This is why you do not hardcode IPs – they can change. You use **DNS names** instead
 
---
 
## VPN – Secure Access from Outside
 
A **VPN** (Virtual Private Network) creates an encrypted tunnel between your device
and a private network, making it appear as if you are physically inside that network.
 
```
Your laptop (home)                Company Network
        │                                │
        │   encrypted VPN tunnel         │
        │ ──────────────────────────────►│
        │                                │
        │  now acts as if you are        │
        │  sitting in the office         │
```
 
### Why VPN Matters in DevOps
 
Production servers are often **not publicly accessible** for security reasons.
They only accept connections from within a private network.
 
To deploy or SSH into a server, you first connect via VPN:
 
```
Developer → VPN → Private Cloud Network → Production Server
```
 
Without the VPN, the server is invisible to the outside world.
This is an important security practice – not everything should be reachable from the internet.
 
---
 
## Putting it All Together
 
Here is what actually happens when a user opens your app:
 
```
User types: https://www.my-app.com
        ↓
DNS resolves my-app.com → 142.250.185.46  (your server's public IP)
        ↓
Browser connects to 142.250.185.46 on port 443 (HTTPS)
        ↓
TLS handshake – connection is encrypted
        ↓
HTTP GET request arrives at your server
        ↓
Web server (nginx) receives it on port 80/443
        ↓
Forwards to your app container on port 8080
        ↓
Your app processes the request and returns a response
        ↓
Response travels back – user sees the page
```
 
Every concept on this page plays a role in that flow.
 
---
 
## Quick Reference
 
| Concept | One-line Summary |
|---|---|
| **IP Address** | Unique address of a machine on a network |
| **Port** | Identifies a specific service on a machine |
| **DNS** | Translates domain names to IP addresses |
| **HTTP** | Protocol for web communication (unencrypted) |
| **HTTPS** | HTTP with encryption (TLS) – always use in production |
| **Server** | A computer that listens for and responds to requests |
| **DHCP** | Automatically assigns IP addresses to devices |
| **VPN** | Encrypted tunnel into a private network |
 