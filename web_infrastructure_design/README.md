# Web Infrastructure Design

This project introduces the fundamentals of **Web Infrastructure Design**, including the components required to host a web application and how to improve availability, scalability, and reliability.

## Concepts Covered

* Network Basics
* Server
* Web Server
* DNS
* Load Balancer
* Monitoring
* Database
* Single Point of Failure (SPOF)
* High Availability (HA)
* HTTPS
* Firewall

---

# Task 0: Simple Web Stack

Design a simple web infrastructure for **[www.foobar.com](http://www.foobar.com)**.

## Infrastructure Components

* **Domain Name:** `foobar.com`
* **DNS Record:** `www.foobar.com` → `8.8.8.8`
* **1 Server**
* **Nginx Web Server**
* **Application Server**
* **Application Code Base**
* **MySQL Database**

## Architecture

```
Client
   │
   ▼
DNS (www.foobar.com)
   │
   ▼
Server
├── Nginx
├── Application Server
└── MySQL Database
```

## Main Issues

* Single Point of Failure (SPOF)
* Downtime during maintenance or deployments
* Limited scalability under high traffic

---

# Task 1: Distributed Web Infrastructure

Design a distributed web infrastructure for **[www.foobar.com](http://www.foobar.com)**.

## Infrastructure Components

* **1 Load Balancer:** HAProxy
* **2 Web/Application Servers**
* **2 Nginx Web Servers**
* **2 Application Servers**
* **2 Application Code Bases**
* **2 MySQL Databases (Primary–Replica Replication)**

## Load Balancing

* **Algorithm:** Round Robin
* **Architecture:** Active–Active
* Both servers are active and receive client requests.

## Database Replication

* **Primary Database**

  * Handles all write operations.
* **Replica Database**

  * Replicates data from the Primary.
  * Can be used for read operations and backup purposes.

## Architecture

```
                Client
                   │
                   ▼
           HAProxy Load Balancer
             ┌──────────────┐
             │              │
             ▼              ▼
         Server 1       Server 2
      ┌───────────┐   ┌───────────┐
      │  Nginx    │   │  Nginx    │
      │ App Server│   │ App Server│
      │ MySQL     │◄──┤ MySQL     │
      └───────────┘   └───────────┘
         Primary         Replica
```

## Main Issues

* The load balancer is still a **Single Point of Failure (SPOF)**.
* The Primary database is a **Single Point of Failure** for write operations.
* No firewall protection.
* No HTTPS encryption.
* No monitoring or alerting system.
