# Cloud Computing — Module 2 Notes: Virtualization, PaaS, Google and Azure

Nov 23, 2026 · @Radha Rani Basak

## 0. How to Use These Notes

**These notes cover Unit 2 of MAKAUT's Cloud Computing paper (PEC-CS701B) in syllabus order: virtualization, load balancing, hypervisors, machine imaging and porting, PaaS, Google's services and the Windows Azure platform. Every previous-year question on these topics sits under its topic, with its year.**

The backbone is Barrie Sosinsky's *Cloud Computing Bible*: Chapter 5 (abstraction and virtualization), Chapter 7 (PaaS), Chapter 8 (Google web services) and Chapter 10 (Microsoft cloud services) follow this syllabus almost line by line. Buyya, Vecchiola and Selvi's *Mastering Cloud Computing* adds the virtualization taxonomy (Chapter 3) and the App Engine and Azure architectures (Chapter 9). Velte, Miller, Moyer and Kumar Saurabh fill in Microsoft's “software plus services” approach, Google's productivity apps, application development and the everyday types of virtualization. Tags such as **\[Sosinsky\]** or **\[Buyya\]** show where a point comes from.

### 0.1 How much this unit carries

Unit 2 appears in every paper from 2014 to 2018, usually as one Group B question, part of a Group C question and two or three short notes or MCQs.

| Topic | Asked in (WBUT/MAKAUT) | Usual marks |
| --- | --- | --- |
| Hypervisors and their types | 2014, 2017, 2018; VMM short note 2015 | 5 to 15 |
| Virtualization: meaning, benefits, components | 2015, 2017, 2018, plus an MCQ almost every year | 1 to 15 |
| Full vs para-virtualization; process vs system level | 2015 | 5 to 15 |
| VMware vSphere (vMotion, DRS, distributed switch) | 2014, 2018 | 5 to 15 |
| Load balancing | 2018 | 1 to 5 |
| Mobility patterns (P2V, D2C) | 2018 | Short note |
| Google APIs and Google Web Toolkit | 2015, 2016, 2017 | 1 to 5 |
| Google App Engine | 2015 | 1 to 5 |
| AdWords and Google Analytics | 2015, 2016 | 5 to 8 |
| Dark web, deep web, disintermediation | 2016 | 5 to 8 |
| Google Cloud | 2014 | Short note |
| Windows Azure and SQL Azure | 2014, 2015, 2017, 2018 | Short note |
| PaaS examples (Force.com, Azure, Cloud Foundry) | 2014, 2017 | 1 |

The exam pattern is the same as for Unit 1: 70 marks in 3 hours, with Group A (10 MCQs × 1), Group B (any 3 of 5 × 5) and Group C (any 3 of 5 × 15).

### 0.2 Study tips for this unit

- **Learn three diagrams cold:** Type 1 vs Type 2 hypervisors, a load balancer in front of a server pool, and the Windows Azure platform. Together they cover most long questions.
- **Short notes** (Google Cloud, Windows Azure, SQL Azure, GWT, VMM, P2V/D2C): learn a one-line definition, four or five features and one example for each.
- **Old names:** the books were written around 2009–2013, and several products have been renamed since (Windows Azure is now Microsoft Azure; AdWords is now Google Ads). Write the book's name in the exam and add today's name in brackets.
- **Where a book is out of date,** write its version and add one line on today's view. The main case is Sosinsky's list of Type 2 hypervisors, which includes Hyper-V and Xen; both are treated as Type 1 today.

PYQ tags read “PYQ 2015 · 5 marks”. “DSZ” marks a question from the Debkanta Study Zone suggestions, and “bank model question” marks a likely question that the Popular Publications bank lists without a year.

## 1. Abstraction and Virtualization: Core Concepts

**Cloud computing rests on two ideas. Abstraction hides where and how the work is done; virtualization pools physical resources and hands them out as logical ones \[Sosinsky\].** Abstraction is what the user sees; virtualization is the machinery that makes it possible.

### 1.1 Abstraction \[Sosinsky\]

Cloud computing abstracts the details of the system from users and developers:

- applications run on physical machines that are never named;
- data sits in locations the user does not know;
- administration of the systems is handed to someone else (the provider);
- users reach the service from anywhere (ubiquitous access).

A Gmail user, for example, never knows which server holds the mailbox, and does not need to.

### 1.2 Virtualization

**Virtualization is the creation of a virtual (software) version of a resource, such as a server, an operating system, a storage device or a network, so that one physical resource can act as many logical ones, or many physical resources as one.** A thin software layer, the hypervisor, sits between the hardware and the operating systems and shares the hardware out among virtual machines.

**Sosinsky's version (write this in the exam):** what sets a cloud apart is that its resources are *grouped into a pool*, and users reach the pool through virtualization. Virtualization gives a physical resource a logical name and, when a request arrives, supplies a pointer to the physical resource. The mapping between virtual and physical is **dynamic** (it can follow rapidly changing conditions) and **facile** (it can be changed almost instantly).

Sosinsky's view of virtualization in the cloud: resources are **pooled and shared**; systems and storage are provisioned from a central pool as needed; use is metered; many tenants share the same machines; and capacity scales up and down quickly.

*Example:* one physical server with 64 cores runs a hypervisor that hosts ten virtual machines, a Linux web server, a Windows database server and eight test machines, each believing it has a computer of its own.

### 1.3 Why virtualization became so important \[Buyya\]

Buyya, Vecchiola and Selvi give five reasons:

1. **More computing power than needed:** an ordinary PC or server is powerful enough to run several virtual machines.
2. **Under-used hardware and software:** most machines sit idle much of the day, and virtualization puts that spare capacity to work.
3. **Lack of space:** data centres keep growing; consolidating servers into VMs saves floor space.
4. **Greening initiatives:** fewer physical servers mean less power and cooling.
5. **Rising administrative cost:** fewer machines to install, patch and repair means less staff time.

On top of these, virtualization made cloud computing itself possible: a provider can carve VMs out of a shared pool for each customer within minutes.

### 1.4 Components of a virtualized environment \[Buyya\]

| Component | Role | Example (hardware virtualization) |
| --- | --- | --- |
| Guest | The system that runs inside the virtual environment and talks to the virtualization layer instead of the real host | A virtual machine with its own OS and applications |
| Host | The original, physical environment that the guest would normally run on | The physical server with its CPUs, memory, disks and network cards |
| Virtualization layer | Software that recreates the same or a different environment for the guest | The hypervisor (VMware ESXi, Xen, KVM, Hyper-V) |

The same three parts appear in other kinds of virtualization. In storage virtualization the guest is an application, the host is the physical disk arrays and the layer is the storage-virtualization software. In network virtualization the guest is a workload, the host is the physical network and the layer creates virtual networks.

### 1.5 Characteristics of a virtualized environment \[Buyya\]

1. **Increased security:** the guest runs in a controlled, isolated environment, so a fault or attack inside one VM does not reach the host or other VMs.
2. **Managed execution,** which covers four abilities:
   - *sharing:* several guests share one host, raising utilization;
   - *aggregation:* several hosts are pooled and appear to the guest as one resource (for example, a cluster managed as one);
   - *emulation:* the guest can be given hardware or an environment that the host does not have (for example, an old OS or a different CPU);
   - *isolation:* each guest gets a completely separate environment.
3. **Performance tuning:** the layer can cap or reserve CPU, memory and bandwidth for each guest, which is how SLAs are honoured.
4. **Portability and migration:** a guest's whole state can be saved to a file, copied and resumed elsewhere, even while running (live migration).

Many answers also quote the properties that make a VM suit the cloud: **partitioning** (many OSes share one machine), **isolation** (a crash in one VM does not touch the others), **encapsulation** (a whole VM is stored as a set of files) and **hardware independence** (a VM runs on any host with the same hypervisor).

### 1.6 Virtualization as the key enabler of cloud attributes

Sosinsky lists five key attributes of cloud computing and says virtualization is the key enabler of the **first four**:

| Key attribute \[Sosinsky\] | What it means | Enabled by virtualization? |
| --- | --- | --- |
| Service-based | Clients reach providers only through service interfaces | Yes: VMs and virtual resources are offered as services |
| Scalable and elastic | Capacity and performance change on demand | Yes: VMs are added or removed in minutes |
| Shared services | Resources are pooled for efficiency | Yes: many tenants' VMs share the same hosts |
| Metered usage | Services are billed by use | Yes: the hypervisor measures each VM's use |
| Internet delivery | Services use Internet protocols and formats | No: this comes from Internet technologies, not virtualization |

In NIST terms, the same machinery delivers resource pooling, rapid elasticity, on-demand self-service and measured service, and live migration adds high availability.

### 1.7 Advantages and drawbacks of virtualization

**Advantages**

1. **Server consolidation:** many lightly loaded servers become VMs on a few hosts, raising utilization.
2. **Lower cost:** less hardware, power, cooling and floor space; fewer machines to administer.
3. **Fast provisioning:** a new server is a VM created from a template in minutes, not hardware bought in weeks.
4. **Isolation and security:** a crash or infection stays inside its own VM; VMs are natural sandboxes for testing.
5. **Easier backup and disaster recovery:** a whole VM is a set of files that can be snapshotted, copied and restored.
6. **High availability and maintenance without downtime:** running VMs can be moved off a host before it is repaired.
7. **Legacy support:** old operating systems and applications keep running inside VMs on new hardware.
8. **Greener IT,** and the foundation for cloud services.

**Drawbacks**

1. **Performance overhead:** resources are reached indirectly through the hypervisor, which costs some speed \[Sosinsky\].
2. **Single point of failure:** if one host fails, every VM on it goes down unless failover is set up.
3. **VM sprawl:** VMs are so easy to create that unused ones pile up and waste resources.
4. **New security risks:** an attack on the hypervisor (VM escape) would affect every VM on the host.
5. **Licensing and management complexity:** software licences and monitoring must account for many VMs.

### 1.8 Virtualization in the context of IaaS

IaaS is built directly on hardware virtualization. The provider runs a hypervisor on every physical server and treats the servers as one pool. A customer asks for an *instance* of a given size, and the cloud's management software creates a VM from a machine image on a host with spare capacity. The customer controls the VM's OS and software but never the physical host. Elasticity means creating or deleting VMs; metering means counting VM-hours; isolation keeps tenants apart. *Examples:* Amazon EC2, Google Compute Engine and Azure Virtual Machines each give customers virtual machines carved out of shared physical servers.

> **Exam tip:** for “What is virtualization?” (5 marks), write the bold definition, the three components (guest, host, virtualization layer) with a small sketch of a hypervisor under several VMs, and four advantages.

**PYQs on this topic**

- PYQ 2015 · 5 marks: What is virtualization? *(with a second part on process-level vs system-level virtualization; see Section 2)*
- PYQ 2015 · 15 marks: Explain (a) virtualization in the context of IaaS, (b) benefits of virtualization, (c) differences between full virtualization and para-virtualization, with examples and schematic diagrams. *(Part (c): Section 6)*
- PYQ 2017 · 15 marks: What is virtualization and why has it gained prominence in the context of cloud computing? What are the major components and the characteristics of a virtualized environment? Explain with suitable examples.
- PYQ 2018 · 5 marks: What is virtualization? Write about load balancing. *(Load balancing: Section 4)*
- PYQ 2018 · 15 marks (part): What are the advantages of virtualization?
- Bank model question: What are the key attributes of cloud computing for which virtualization acts as a key enabler?
- MCQs: *Which technique is vital for creating cloud computing environments?* Virtualization (2015, 2017). *Which cloud concept is related to pooling and sharing of resources?* Virtualization (2018). *Which is a central concept related to cloud?* Abstraction (2018).

## 2. Types of Virtualization

**Sosinsky names four types of virtualization that are characteristic of clouds: access, application, CPU and storage.** Other books add the everyday categories (server, network, desktop, containers), and Buyya sorts the techniques by where they work: at the process level or at the system level.

### 2.1 Sosinsky's four types \[Sosinsky\]

| Type | Meaning | Example |
| --- | --- | --- |
| Access | A client can request a cloud service from any location | A student opens Gmail from a phone in Siliguri or a laptop in Delhi and reaches the same mailbox |
| Application | The cloud runs several instances of an application and sends each request to an instance chosen by current conditions | A shopping site runs 20 copies of its web app; each customer is sent to the least busy copy |
| CPU | A computer is partitioned into virtual machines, each given a workload; or many systems are virtualized as one through load balancing | One server split into eight VMs by a hypervisor |
| Storage | Data is spread across many storage devices and often replicated for redundancy | Amazon S3 keeps copies of each object on several devices, yet the user sees one bucket |

### 2.2 The everyday categories \[Kumar Saurabh, Velte\]

| Type | What is virtualized | Example |
| --- | --- | --- |
| Server (hardware) virtualization | A physical server is split into many VMs by a hypervisor | VMware ESXi, Microsoft Hyper-V, KVM |
| Storage virtualization | Disks from many devices are pooled to look like one storage resource (block level or file level) | SAN virtualization, logical units (LUNs), NAS |
| Network virtualization | Physical network resources are split or combined into virtual networks independent of the hardware | VLANs, virtual switches, VPNs, software-defined networking |
| Desktop virtualization | A user's desktop runs on a server and is delivered over the network | Virtual desktop infrastructure (VDI) such as Citrix or VMware Horizon |
| Application virtualization | An application runs in an isolated container instead of being installed into the local OS | Microsoft App-V, VMware ThinApp, AppZero VAA (Section 9) |
| Operating-system-level virtualization | One OS kernel hosts many isolated user spaces (containers) | Docker, LXC, Solaris Zones, FreeBSD jails |

### 2.3 Buyya's taxonomy: process level vs system level

Buyya divides *execution virtualization* (virtualizing the environment in which programs run) into two families:

- **Process-level virtualization** runs on top of an existing operating system and gives one process or application its own environment.
- **System-level virtualization** runs directly on the hardware (or with minimal host support) and gives a guest operating system a complete virtual machine.

&#91;embedded content: Buyya's taxonomy · process level vs system level\]

Process-level techniques give one program its own environment; system-level techniques give a whole operating system a virtual machine.

| Basis | Process-level virtualization | System-level virtualization |
| --- | --- | --- |
| Where it runs | On top of a host operating system | Directly on the hardware, under the guest OS |
| What the guest gets | An environment for one program or process | A whole virtual computer: CPU, memory, disks, network |
| Techniques | Emulation; high-level virtual machine; multiprogramming | Full virtualization; para-virtualization; partial virtualization; hardware-assisted virtualization |
| Virtualization model | Application (emulation), programming language (high-level VM), operating system (multiprogramming) | Hardware |
| Examples | Java Virtual Machine, .NET CLR, an OS running processes side by side | VMware ESXi, Xen, KVM, Hyper-V |
| Isolation | Between programs only | Between whole operating systems |
| Overhead | Low, but the guest is tied to the host OS | Some, but any OS that fits the hardware can run |

> **Exam tip:** for the 2015 question “Compare process-level and system-level virtualization with respect to technique and virtualization model”, the two rows that earn the marks are *Techniques* and *Virtualization model*; draw the taxonomy as a small tree.

**PYQs on this topic**

- PYQ 2015 · 5 marks (part b): Compare process-level and system-level virtualization with respect to technique and virtualization model.
- Bank model question: What are the different types of virtualization in cloud computing?
- DSZ: Explain the concept of virtualization and describe its types (server, storage, network).
- MCQ 2018: *What is server virtualization?* Partitioning a normal server so that it behaves as if it were multiple servers.

## 3. Mobility Patterns

**Mobility patterns name the eight directions in which a workload can be moved: between physical and virtual machines, and between an organisation's own data centre and the cloud.** A workload here means a server, a virtual machine, or an application together with its data. Virtualization makes most of these moves easy, because a VM or an application container is just a set of files that can be copied.

&#91;embedded content: Mobility patterns · 4 between machines, 4 between locations\]

Each arrow is one pattern; a loop means moving to another machine or site of the same kind.

| Pattern | Full form | What moves | Typical reason, with an example |
| --- | --- | --- | --- |
| P2V | Physical to Virtual | A physical server's OS, applications and data become a virtual machine | Server consolidation: ten old physical servers become ten VMs on two new hosts |
| V2V | Virtual to Virtual | A VM moves to another host, or is converted to another hypervisor's format | Moving from VMware to Hyper-V, or live-migrating a VM off a host before maintenance |
| V2P | Virtual to Physical | A VM's OS and applications are put back onto a physical machine | An application needs full hardware performance, or its vendor supports only physical installs |
| P2P | Physical to Physical | A workload moves from one physical server to another | Hardware refresh: moving an application from an old server to a new one |
| D2C | Data centre to Cloud | Workloads leave the on-premises data centre for a cloud | A company rehosts its web servers on Amazon EC2 instead of buying new hardware |
| C2C | Cloud to Cloud | Workloads move between cloud providers (or between regions of one provider) | Moving from one provider to another for price, features or to avoid lock-in |
| C2D | Cloud to Data centre | Workloads come back from the cloud to the organisation's own data centre | Bringing data home for regulatory reasons, or because steady workloads cost less in-house |
| D2D | Data centre to Data centre | Workloads move between two data centres | Consolidating data centres after a merger, or failing over to a disaster-recovery site |

### 3.1 How workloads are moved

- **Whole machine:** converter tools copy a physical disk into a VM image (P2V); hypervisors move running VMs between hosts with live migration (V2V, for example VMware vMotion in Section 7).
- **Machine image:** a VM is exported as a portable image, such as an OVF package (Section 8), and imported elsewhere (V2V, D2C, C2C).
- **Application only:** the application and its dependencies are packaged without the OS, as in AppZero's Virtual Application Appliance (Section 9), which can then run on any compatible server: physical, virtual, in the data centre or in the cloud.
- **Cloud migration services:** providers offer tools that replicate on-premises servers into their cloud (D2C).

### 3.2 Short note: P2V and D2C (PYQ 2018)

**P2V (Physical to Virtual)** converts a running physical server into a virtual machine. A converter reads the server's disks and configuration, swaps hardware-specific drivers for virtual ones and creates an equivalent VM on a hypervisor. It can be done *hot* (while the server runs) or *cold* (after booting the server from a converter disk). Uses: server consolidation, retiring old hardware, and preparing a workload for the cloud. Risks: driver problems and downtime during cut-over.

**D2C (Data centre to Cloud)** moves workloads from an organisation's own data centre to a public or private cloud. The simplest approach is *rehosting* (lift and shift: the same VM runs in the cloud); others change the application to use cloud services (*replatforming* or *refactoring*). Steps: assess the applications, choose the target cloud and instance sizes, replicate data, test, cut over. Benefits: no hardware to buy, elastic capacity, pay per use. Challenges: bandwidth for large data, latency, security and compliance, and dependencies on other systems.

**PYQs on this topic**

- PYQ 2018 · short note: P2V, D2C.
- Bank model question: Discuss the mobility patterns of cloud computing.
- DSZ: A company needs to move its legacy applications to the cloud. Describe porting of applications in the cloud, the different mobility patterns, and a tool such as the AppZero Virtual Application Appliance. *(See also Section 9.)*

## 4. Load Balancing and Virtualization

**Load balancing is the technology that distributes service requests across a pool of resources, so that a user is always sent to an available resource wherever the request comes from \[Sosinsky\].** It virtualizes the service: the user sees one logical address, and the load balancer maps it to whichever physical server should answer.

### 4.1 Basic concepts \[Sosinsky\]

- **Virtualized network access:** one characteristic of cloud computing is that the user reaches a *service*, not a particular machine; load balancing makes that possible by mapping a logical address to a physical one.
- **Hardware or software:** load balancing can be done by dedicated appliances (for example F5's BIG-IP) or by software such as the Apache `mod_proxy_balancer` extension, the Pound load balancer and reverse proxy, or the Squid proxy and cache.
- **An optimization technique:** it raises utilization and throughput, lowers latency, cuts response time and prevents any one system from being overloaded.
- **Reliability:** it gives the redundancy that makes an intrinsically unreliable system reliable through managed redirection, and, combined with a failover mechanism, it provides fault tolerance.
- It is nearly always found in server farms, computer clusters and high-availability applications. Without it, a cloud would be very hard to manage.

&#91;embedded content: Load balancer with a server pool\]

The load balancer sends each request to a healthy server chosen by its algorithm, and keeps each session on the same server.

### 4.2 How a load balancer works \[Sosinsky\]

1. The load balancer listens on a network port (behind a virtual IP address) for service requests.
2. When a request arrives, it uses a **scheduling algorithm** to decide which resource gets it.
3. It creates a **session ticket** so that later traffic belonging to the same session goes to the same resource. Without this *persistence*, it could not correctly fail a request over from one resource to another.
4. Persistence can be kept in three ways: session data stored in a database and replicated across load balancers; a **cookie** stored in the client's browser; or a rewrite engine that modifies the URL. The client-side cookie has the least overhead, because it leaves the load balancer free to choose resources independently.
5. The balancer keeps checking the health of each resource and stops sending work to one that fails.

The simplest scheme is **round-robin DNS**: a domain name maps to a pool of IP addresses, and each new request gets the next address in the list. Google uses it, as Section 5.3 shows.

### 4.3 Scheduling algorithms

| Algorithm | How it chooses a server | Best when | Kind |
| --- | --- | --- | --- |
| Round robin | Each server in turn, in a fixed cycle | Servers are identical and requests are similar | Static |
| Weighted round robin | In turn, but a server with weight 3 gets three requests for every one a weight-1 server gets | Servers differ in capacity | Static |
| Least connections | The server with the fewest open connections | Requests take very different times | Dynamic |
| Weighted least connections | Fewest connections relative to each server's capacity | Mixed server sizes and uneven requests | Dynamic |
| Fastest response time | The server that has been answering fastest | Response time matters most | Dynamic |
| Custom assignment | Rules based on other factors, such as the client's location or the content asked for | Special needs, for example keeping a region's users in that region | Either |

Static algorithms follow a fixed rule; dynamic algorithms watch the current state of the servers before choosing.

### 4.4 Network resources that can be load balanced \[Sosinsky\]

1. Network interfaces and services such as DNS, FTP and HTTP
2. Connections, through intelligent switches
3. Processing, by assigning work to computer systems
4. Storage resources
5. Access to application instances

### 4.5 Load balancing in today's clouds

Every major cloud sells load balancing as a service, for example AWS Elastic Load Balancing, Azure Load Balancer and Google Cloud Load Balancing. Two levels are common:

- **Layer 4 (transport) balancing** routes by IP address and TCP/UDP port; it is fast and does not look inside the traffic.
- **Layer 7 (application) balancing** reads the HTTP request itself and can route by URL, header or cookie (for example, `/images` to one pool and `/checkout` to another).

**Load balancing and cloud bursting:** an organisation runs its normal load in its own (private) servers; when demand passes their capacity, the load balancer starts sending the extra requests to servers in a public cloud, and stops when demand falls. A video-streaming service can survive a traffic spike this way without buying hardware for the peak.

> **Exam tip:** “Write about load balancing” (5 marks): the bold definition, hardware vs software examples, three or four algorithms, session persistence, and the list of five resources that can be load balanced, with the diagram above.

**PYQs on this topic**

- PYQ 2018 · 5 marks: What is virtualization? Write about load balancing.
- MCQ 2018: *The technology used to distribute service requests to resources is referred to as:* load balancing.
- Bank model questions: What is the process of load balancing? Mention several network resources that can be load balanced.
- DSZ: Describe the importance of load balancing in a cloud environment. *Scenario:* a video-streaming service with traffic spikes; explain load balancing and cloud bursting and how they work together.

## 5. Advanced Load Balancing: ADC, ADN and Google's Cloud

**Advanced load balancers are workload managers: before assigning a task, they check each resource's current utilization, response time, work-queue length, connection latency and capacity \[Sosinsky\].** A load balancer combined with an application server becomes an Application Delivery Controller (ADC); a layer of ADCs forms an Application Delivery Network (ADN). Google's cloud is the textbook example of load balancing at scale.

### 5.1 Features of advanced load balancers \[Sosinsky\]

- **Health polling:** resources are checked regularly, and failed ones are skipped.
- **Priority activation:** standby servers are brought online when load rises.
- **Asymmetric loading:** work is weighted by each resource's capacity.
- **HTTP compression** of traffic.
- **TCP offload and buffering,** which take connection handling off the servers.
- **Security and authentication.**
- **Packet shaping,** using content filtering and priority queuing.

### 5.2 Application Delivery Controller (ADC) \[Sosinsky\]

**An ADC is a combined load balancer and application server, placed between a firewall or router and a server farm that provides web services.** It is given a virtual IP address (VIP), which it maps to a pool of servers using application-specific criteria. Because it works at both the network and the application layer, it is also called a **content switch, multilayer switch or web switch**.

&#91;embedded content: Where an ADC sits\]

Every request passes through the ADC, which balances load and also compresses, caches and decrypts traffic for the servers behind it.

An ADC counts as an *advanced* load balancer because, besides balancing, it conditions the content to lighten the web servers' work:

- data compression and content caching;
- server health monitoring;
- security, including **SSL offload** (the ADC encrypts and decrypts so the servers need not);
- advanced routing based on current conditions.

It is also an **application accelerator**, usually focused on network optimization and on optimizing a particular application or framework (some ADCs are tuned for ASP.NET or AJAX applications). Vendors Sosinsky names include A10 Networks, Barracuda Networks, Brocade, Cisco, Citrix, Crescendo Networks, F5 Networks, Nortel, Coyote Point and Radware.

### 5.3 Application Delivery Network (ADN) \[Sosinsky\]

**An ADN is an architectural layer made of ADCs that provides WAN optimization**, often as a pair of redundant ADCs. Its purpose is to distribute content to resources based on application-specific criteria. It reduces traffic by caching, and it prioritizes and optimizes traffic. ADN techniques were first added to Content Delivery Networks (CDNs) in the late 1990s, giving them *application fluency*. Most ADC vendors also sell ADN solutions; further ADN vendors include Akamai, Blue Coat, CDNetworks, Expand Networks and Juniper Networks.

| Basis | Load balancer | ADC | ADN |
| --- | --- | --- | --- |
| What it is | A device or program that spreads requests over servers | A load balancer combined with an application server | A layer of ADCs across the network |
| Works at | Mainly the network (transport) layer | Network and application layers | The wide-area network between sites |
| Main job | Choose a server for each request | Balance, plus compression, caching, SSL offload, security | WAN optimization: caching, traffic prioritization, content distribution |
| Example | Round-robin DNS; Apache `mod_proxy_balancer` | F5 BIG-IP, Citrix NetScaler | Akamai's network; paired ADCs at each site |

### 5.4 Google's cloud as an example of load balancing \[Sosinsky\]

When Sosinsky wrote, Google was the most visited site on the Internet. He estimated it ran over a million servers, handled a billion search requests and generated twenty petabytes of data a day. Google keeps a pool of hundreds of IP addresses and spreads its traffic through several layers of load balancing:

&#91;embedded content: Google’s levels of load balancing\]

Each level spreads the load; only a cache miss reaches the Google Web Servers.

1. **DNS, by geography (first level).** A search query goes to a DNS server, which asks Google's DNS servers. They pick, from the address pool, the addresses geographically closest to where the query came from, and use **round robin** to hand one out. The request goes to the nearest data centre, to an IP address that belongs to a *cluster* of Google servers. This is the first level of IP virtualization.
2. **Cluster load balancer to Squid caches (second level).** In the cluster, a load balancer forwards the request to a Squid proxy server and web cache, chosen by the current load on the proxies. If the cache already holds a match, it is returned at once.
3. **Google Web Server (third level).** On a cache miss, the query goes to an individual Google Web Server (GWS), chosen by current web-server utilization.
4. **Index and document servers (two more levels).** The GWS runs the query against Google's index and document servers, again chosen by utilization, then formats the results as an HTML page and sends it back.

In this description Google relies on server load balancing, not hardware virtualization, to spread the work and keep utilization high. Workload-management software moves work from a failed server to a redundant one and takes the failed server offline; many instances of each application run on different hosts, and data is stored redundantly.

**Google Cloud Load Balancing today.** Google now sells the same machinery as a service. According to [Google's Cloud Load Balancing overview](https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview), it is built on Maglev (a distributed system for network load balancing), Andromeda (Google Cloud's software-defined network virtualization stack), Google Front Ends and Envoy. Its global load balancers use a fleet of Google Front Ends in over 80 locations behind a **single anycast IP address**, so users anywhere enter Google's network at the nearest point. Application Load Balancers work at layer 7 (HTTP/HTTPS, routing by path or header); Network Load Balancers work at layer 4 (TCP/UDP).

> **Exam tip:** for the short note “Google Cloud”, give the scale figures, the four levels of load balancing in order, and the point that redundancy and failover make the system reliable; draw the flow.

**PYQs on this topic**

- PYQ 2014 · short note: Google Cloud.
- Bank model questions: What is advanced load balancing? What is an ADC? What is an ADN?

## 6. Hypervisors and Virtual Machine Technology

**A hypervisor, or Virtual Machine Monitor (VMM), is the low-level program that gives virtual machines access to the system's resources \[Sosinsky\].** Type 1 hypervisors run directly on the hardware; Type 2 hypervisors run on top of a host operating system.

### 6.1 Virtual machine technology \[Sosinsky\]

Given a computer with a certain set of resources, portions of them can be set aside to create a **virtual machine (VM)**. To applications and users, a VM has all the attributes of a physical system, but it is purely software that emulates a physical machine.

- A **system (hardware) virtual machine** has its own address space in memory, its own share of the processor and its own device I/O through its own virtual device drivers. It runs a complete OS, called the **guest OS**.
- A **process (application) virtual machine** runs only a single application or process, for example the Java Virtual Machine or the .NET Common Language Runtime. Such programs run more slowly, but they are popular because they are portable, offer rich languages and features, and are platform-independent.

A VM is walled off from the physical computer it runs on. That makes VMs useful for running old operating systems, testing software in a sandbox, and, in cloud computing, creating machine instances that can each be given a workload. Hypervisors let a cloud provision applications, clone and replicate machine instances and fail over gracefully. The cost is **overhead**, because resources are reached indirectly.

### 6.2 Type 1 and Type 2 hypervisors

&#91;embedded content: Type 1 vs Type 2 hypervisors\]

The only structural difference is the host operating system that a Type 2 hypervisor needs underneath it.

**Type 1 (native, bare-metal):** the hypervisor is installed directly on the hardware; there is no host OS. Each VM runs its own guest OS, and the same guest can run in several VMs. Sosinsky calls an OS running on a Type 1 VM *full virtualization*, because the hardware is completely simulated. His examples: LynxSecure, RTS Hypervisor, Oracle VM, Sun xVM Server, VirtualLogix VLX, VMware ESX and ESXi, and Wind River VxWorks.

**Type 2 (hosted):** the hypervisor is installed on top of a host operating system and uses it for device access. Sosinsky's examples: containers, KVM, Microsoft Hyper-V, Parallels Desktop for Mac, Wind River Simics, VMware Fusion, Virtual Server 2005 R2, Xen, Windows Virtual PC, and VMware Workstation and Server. (For Hyper-V, he says, the host OS is Windows Server.)

> **Today's view:** Hyper-V and Xen are now classed as **Type 1**: each runs directly on the hardware, with Windows or Linux in a special management VM (the parent partition or Dom0). KVM turns the Linux kernel itself into a hypervisor and is usually counted as Type 1 too. Clear Type 2 examples are Oracle VirtualBox, VMware Workstation, VMware Fusion and Parallels Desktop. In the exam, give the book's lists and add this line.

| Basis | Type 1 (bare-metal) | Type 2 (hosted) |
| --- | --- | --- |
| Runs on | Directly on the hardware | On a host operating system |
| Layers | Hardware, hypervisor, guest OSes | Hardware, host OS, hypervisor, guest OSes |
| Performance | Higher: no host OS in the way | Lower: every I/O passes through the host OS |
| Security and isolation | Stronger: small attack surface | Weaker: a host-OS fault affects every VM |
| Typical use | Servers, data centres, clouds | Desktops and laptops: testing, development, training |
| Setup | Needs a dedicated machine | Installed like an ordinary application |
| Examples | VMware ESXi, Xen, Hyper-V, KVM (today) | Oracle VirtualBox, VMware Workstation, Parallels Desktop |

### 6.3 Emulation, para-virtualization and full virtualization \[Sosinsky\]

&#91;embedded content: Emulation, para-virtualization and full virtualization\]

Only para-virtualization needs a modified guest; emulation pays for its independence with speed.

- **Emulation:** the VM simulates the hardware, so it can be independent of the real hardware underneath; the guest OS needs no change (for example, QEMU emulating a different CPU).
- **Para-virtualization:** the host provides a VM interface (a *para-API*) to the guest, and the guest reaches the hardware through that host interface. The guest OS must be **modified (ported)** to work with the interface. Sosinsky notes that on a Type 2 VM a software interface emulating the devices puts much of the I/O outside the virtual environment, which is simpler and more efficient; Hyper-V and Xen work this way, with the host OS doing the I/O.
- **Full virtualization:** the VM is a Type 1 hypervisor installed directly on the hardware. Guest OSes talk directly to the hypervisor, need **no modification**, and are generally faster than in the other schemes.

Buyya adds two more: **hardware-assisted virtualization**, in which the CPU itself helps (Intel VT-x, AMD-V), and **partial virtualization**, in which only part of the hardware is simulated, so some programs must be changed.

| Basis | Full virtualization | Para-virtualization |
| --- | --- | --- |
| Guest OS | Unmodified; any OS that suits the hardware | Modified to call the hypervisor (hypercalls, a para-API) |
| Guest knows it is virtualized? | No | Yes |
| How privileged instructions are handled | Trapped and emulated by the hypervisor (binary translation, or hardware assist) | Replaced in the guest by direct calls to the hypervisor |
| Performance | Some overhead from emulation (much reduced by hardware assist) | Close to native, especially for I/O |
| Portability | Very high: the guest runs anywhere | Lower: needs a guest OS ported to that hypervisor |
| Can run Windows? | Yes | Only with special drivers; not as a fully para-virtualized guest |
| Examples | VMware ESXi, Hyper-V with unmodified guests, KVM | Xen with modified Linux guests |

**PV vs HVM on Amazon EC2 (PYQ 2015, part d).** Amazon machine images use either *paravirtual* (PV) or *hardware virtual machine* (HVM) virtualization. PV needs a guest kernel that knows it runs on a hypervisor, so it suits Linux, not Windows; HVM uses the CPU's hardware assist and runs unmodified guests, Windows included. PV used to be faster, but AWS's [AMI virtualization types page](https://docs.amazonaws.cn/en_us/AWSEC2/latest/UserGuide/virtualization_types.html) says this is no longer true, thanks to better HVM and PV drivers inside HVM guests. AWS's [instance types page](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/instance-types.html) states that current-generation instance types support HVM only, and recommends HVM AMIs for best performance.

### 6.4 Baseline functions of a hypervisor (PYQ 2017)

1. **Partitioning and resource allocation:** divides CPU time, memory, storage and network bandwidth among VMs, and can reserve or cap each VM's share.
2. **Isolation:** a guest cannot affect the host or any other guest, even if it crashes. The bank's answer calls this the key function.
3. **Hardware emulation:** presents each guest with virtual CPUs, memory, disks and network cards, and prevents direct access to the real hardware except under careful control. How well it does this largely decides VM performance.
4. **Device I/O:** offers *para-virtualized (PV) drivers*, so virtual disks and network cards appear to the guest through an interface optimized for the hypervisor. The bank says PV drivers can speed up I/O by an order of magnitude.
5. **VM life cycle:** creates, starts, pauses, snapshots, clones and deletes VMs.
6. **Migration and availability:** moves running VMs between hosts and restarts them after a host failure.
7. **Monitoring and security:** meters each VM's use and enforces access policies.

### 6.5 Short notes

**Virtual Machine Monitor (VMM) (PYQ 2015).** The VMM, or hypervisor, is the software layer between the hardware and the VMs. It schedules the VMs on the CPUs, maps their memory, presents virtual devices, keeps them isolated, and manages their life cycle. Type 1 VMMs run on bare metal (VMware ESXi); Type 2 VMMs run on a host OS (VirtualBox). VMMs are what let a cloud provision, clone, replicate and fail over machine instances.

**Virtual Machine (PYQ 2018).** A VM is a software computer with its own virtual CPU, memory, disk and network card, running its own guest OS on top of a hypervisor. System VMs run a whole OS (a Linux VM on VMware ESXi); process VMs run one program (the JVM). VMs are isolated, are stored as files (so they can be copied, snapshotted and moved), and let one physical server run many workloads. Their drawback is some overhead.

> **Exam tip:** “Compare Type 1 and Type 2 hypervisors with diagram” (2014) needs the two stacks drawn side by side, the comparison table and two examples of each.

**PYQs on this topic**

- PYQ 2014 · 15 marks (part): Compare, with a diagram, Type I and Type II hypervisors.
- PYQ 2015 · 15 marks (parts c, d): Differences between full virtualization and para-virtualization; the PV and HVM virtualization types of Amazon machine images, and when each is used.
- PYQ 2015 · short note: Virtual Machine Monitor (VMM).
- PYQ 2017 · 5 marks: Define hypervisor in cloud computing and its types. Discuss hypervisor baseline functions.
- PYQ 2018 · 5 marks: What is a hypervisor? What are the types of hypervisor? *(The second half, Identity as a Service, is Unit 1.)*
- PYQ 2018 · short note: Virtual Machine.
- Bank model question: What is para-virtualization?
- DSZ: What is a hypervisor, and what is its role in virtualization? What is a hypervisor? Explain its types.
- MCQ 2018: *A virtual machine technology now owned by Oracle that can run various operating systems:* VirtualBox.

## 7. VMware vSphere

**VMware vSphere is a management infrastructure framework that virtualizes servers, storage and networking hardware to create cloud computing infrastructures \[Sosinsky\].** The name covers the set of management tools and products that VMware previously sold as *VMware Infrastructure*. It is the usual foundation for an organisation's private IaaS cloud.

### 7.1 The vSphere model: services it provides \[Sosinsky\]

&#91;embedded content: VMware vSphere’s layers\]

vCenter Server manages the whole stack; the services below it pool the hosts’ CPU, storage and network.

| Service | What it does | Components behind it |
| --- | --- | --- |
| VMware vCompute | Aggregates servers into one assignable pool of CPU and memory | ESX/ESXi hypervisor on each host; DRS and DPM across a cluster |
| VMware vStorage | Aggregates storage resources into an assignable pool | VMFS (a cluster file system shared by hosts), thin provisioning |
| VMware vNetwork | Creates and manages virtual network interfaces and switches | Standard and distributed virtual switches |
| Application services | Keep applications available, secure and scalable | vMotion, Storage vMotion, High Availability (HA), Fault Tolerance (FT) |
| vCenter Server | Provisioning, management and monitoring console for the whole VMware infrastructure | vCenter Server with the vSphere Client |

### 7.2 Main building blocks

- **ESXi:** VMware's Type 1 (bare-metal) hypervisor, installed on every physical host.
- **vCenter Server:** manages many ESXi hosts as one pool, creates clusters and resource pools, and runs the cluster-wide features below.
- **VMFS:** a cluster file system that lets several hosts share the same storage, which vMotion and HA depend on.
- **vMotion and Storage vMotion:** move a running VM to another host, or move its disk files to other storage, without downtime.
- **DRS and DPM:** Distributed Resource Scheduler balances load across a cluster; Distributed Power Management packs VMs onto fewer hosts at quiet times and powers the idle hosts off.
- **HA and FT:** High Availability restarts VMs on surviving hosts after a host fails; Fault Tolerance runs a live shadow copy of a VM on another host, so a host failure causes no interruption at all.
- **vSphere Distributed Switch (VDS):** one virtual switch spanning all hosts.

### 7.3 vMotion, DRS and the Distributed Switch (PYQ 2014)

**vMotion** moves a *running* virtual machine from one physical server to another with no downtime, continuous service availability and complete transaction integrity. The VM's memory is copied to the target host while the VM keeps running; the last changed pages are copied during a pause too short for users to notice; then the VM resumes on the new host. Its disks stay on shared storage. vMotion lets administrators repair or replace hardware without scheduled downtime, and it is the enabling technology for an automated, self-optimizing data centre.

**Distributed Resource Scheduler (DRS)** aggregates the hardware of a cluster into logical resource pools and balances computing capacity across them. It monitors utilization continuously and allocates resources among VMs according to rules that reflect business needs. When a VM's load rises, DRS gives it more resources by moving VMs among the physical servers with vMotion. DRS lets an organisation:

- give priority to its highest-value applications;
- optimize hardware utilization automatically as conditions change;
- give business units dedicated resources while still sharing the hardware pool;
- carry out server maintenance with zero downtime.

**vNetwork Distributed Switch (DVS), now the vSphere Distributed Switch (VDS),** gives one central interface from which administrators configure, monitor and administer VM network switching for the entire data centre, instead of configuring a separate switch on every host. It offers simpler VM network configuration, better monitoring and troubleshooting, and support for advanced vSphere networking features. A VM's network settings follow it when vMotion moves it.

### 7.4 vSphere today

vSphere remains a common base for private clouds, and VMware is now part of Broadcom. VMware announced [vSphere Foundation 9.0](https://blogs.vmware.com/cloud-foundation/2025/06/17/now-available-vmware-vsphere-foundation-9-0/) as generally available on 17 June 2025, bundling vSphere with vSAN storage and operations tools; the larger bundle is VMware Cloud Foundation 9.0.

> **Exam tip:** for “Write about VMware's vSphere cloud computing infrastructure model” (2018), list the five services in the table, draw the layered diagram, and explain vMotion and DRS in two lines each.

**PYQs on this topic**

- PYQ 2014 · 15 marks (part): Describe vMotion, Distributed Resource Scheduler (DRS) and the vNetwork Distributed Switch (DVS).
- PYQ 2018 · 15 marks (part): Write about VMware's vSphere cloud computing infrastructure model. *(The other part, advantages of virtualization, is in Section 1.7.)*
- DSZ: VMware vSphere cloud model and the advantages of virtualization.

## 8. Machine Imaging and the Open Virtualization Format (OVF)

**Machine imaging saves a whole computer system as a single file (an image) that can later be restored, copied or launched as a new machine; it is how clouds make systems portable and provision them quickly \[Sosinsky\].** The one open standard for packaging such images is the Open Virtualization Format (OVF).

### 8.1 Machine imaging \[Sosinsky\]

- A **system image** is a copy, or clone, of an entire computer system held in a single container such as a file.
- A **system-imaging program** makes the image and can later restore it. Some can take **snapshots** of a running system, and most let users browse the files in an image and restore only part of it.
- In clouds, imaging is the mechanism for **portability, provisioning and deployment**: a provider keeps a library of images and starts new VMs (instances) from them in minutes.
- Because many users share a cloud, the cloud also tracks each image's owner and history, and lets the owner keep an image private or share it (Sosinsky's example is IBM's SmartCloud Enterprise).

**Amazon Machine Image (AMI)** is the best-known example. An AMI is a file-system image that holds an operating system, the device drivers, the applications and any state information the working VM would have. A running copy of an AMI is called an **instance**, and one AMI can launch any number of instances. When Sosinsky wrote, AMIs were compressed, encrypted and stored in Amazon S3 in 10 MB chunks; today most AMIs are backed by EBS snapshots, and AWS calls S3-backed AMIs end of life.

A ready-made image that contains an OS and an application already configured is called a **virtual appliance** (Unit 1, Section 9).

### 8.2 Open Virtualization Format (OVF)

**OVF is an open standard from the DMTF (Distributed Management Task Force) for packaging and distributing virtual appliances, or more generally any software that runs in virtual machines.** Its aim is that an appliance built on one hypervisor can be installed on another.

- **History:** in September 2007 VMware, Dell, HP, IBM, Microsoft and XenSource proposed it to the DMTF as the *Open Virtual Machine Format*. Version 1.0 followed in September 2008, 1.1 in January 2010, 2.0 in January 2013 and the latest, 2.1.1, in August 2015 ([Wikipedia summary](https://en.wikipedia.org/wiki/Open_Virtualization_Format); [DMTF DSP0243 2.1.1](https://dmtf.org/sites/default/files/standards/documents/DSP0243_2.1.1.pdf)).
- **ISO standard:** published as ISO/IEC 17203; the current edition, [ISO/IEC 17203:2017](https://www.iso.org/contents/data/standard/07/20/72081.html), covers OVF 2.1.

&#91;embedded content: Inside an OVF package\]

The descriptor lists everything; the manifest and certificate let the receiver check the files before importing them.

**What an OVF package contains**

| File | Required? | Contents |
| --- | --- | --- |
| Descriptor (`.ovf`) | Exactly one | An XML file describing the package: the virtual hardware each VM needs (CPUs, memory, disks, network cards), the disks and networks, product and licence information, and deployment options |
| Manifest (`.mf`) | Optional | A digest (hash) of every file, so tampering or corruption can be detected |
| Certificate (`.cert`) | Optional | A signature over the manifest, so the package's author can be verified |
| Disk images | Zero or more | The virtual disks, for example `.vmdk` or `.vhd` files |
| Resource files | Zero or more | Extras such as ISO images |

A package can be distributed as a set of files or as **one OVA file** (`.ova`), which is simply the same files bundled in a TAR archive.

**Why OVF matters**

1. **Portability:** a VM or a multi-VM appliance can move between hypervisors and clouds (V2V and C2C mobility, Section 3).
2. **Security:** the manifest and certificate let the receiver check integrity and authorship.
3. **Efficiency:** disks can be compressed for distribution.
4. **Extensibility and validation:** the XML can carry vendor sections, and tools can check the package against the schema before installing.
5. **Vendor neutrality:** VMware vSphere and Workstation, Oracle VirtualBox, Citrix XenServer and many other platforms can import and export OVF.

**PYQs on this topic**

- Bank model question: What is machine imaging? *(The bank's answer ends: “The one open standard for storing a system image is the Open Virtualization Format or OVF.”)*
- PYQ 2015 · 15 marks (part d): Amazon machine images and their PV and HVM virtualization types (Section 6.3).

## 9. Porting Applications to the Cloud: the Simple Cloud API and AppZero

**Porting means moving an application from one platform or cloud to another; it is hard because each cloud has its own APIs and because applications are tied to the operating systems they were installed on \[Sosinsky\].** Two remedies in the syllabus attack the two problems: the Simple Cloud API gives code one interface to many clouds, and AppZero's Virtual Application Appliance packages an application so it can move without reinstallation.

### 9.1 Why porting is difficult \[Sosinsky\]

- Applications in the cloud can run on virtual systems, and those systems can be moved as demand changes. Developers naturally want to move their applications between cloud vendors too, but that is much harder.
- The major vendors' platforms do not interoperate: an application built on Microsoft Azure is difficult, if not impossible, to port to Amazon Web Services or Google's platform (vendor lock-in).
- Applications are tightly coupled to their OS. A Windows application loads shared Dynamic Link Libraries (DLLs) and writes to the registry when installed, so it cannot simply be copied to another server.

### 9.2 The Simple Cloud API

**The Simple API for Cloud Application Services (Simple Cloud API) is an open-source initiative, started by Zend Technologies, to give applications one common programming interface to the services of many clouds, so that they can be ported between them.**

- **Who:** announced by Zend on 22 September 2009, with IBM, Microsoft, Nirvanix, Rackspace and GoGrid as co-founding contributors; Amazon and Google did not join ([The Register](https://www.theregister.com/2009/09/22/zend_cloud_api/); [Computerworld](https://www.computerworld.com/article/1472610/simple-cloud-api-project-offers-portability-hopes.html)).
- **Language:** PHP. It was added to the Zend Framework as the **Zend Cloud** component, and Microsoft contributed its Windows Azure SDK for PHP to it.
- **How:** it uses the factory and adapter design patterns. The application calls generic functions such as “list the items in a folder”, and an *adapter* chosen in a configuration file translates the call for a particular provider. Switching clouds means changing the adapter in the configuration, not rewriting the code.

| Service interface | Providers supported at launch |
| --- | --- |
| File storage | Amazon S3, Windows Azure Blob Storage, Nirvanix, local storage; Rackspace Cloud Files and GoGrid Cloud Storage planned |
| Document storage | Amazon SimpleDB, Windows Azure Table Storage; local document storage planned |
| Simple queues | Amazon SQS, Windows Azure Queue Storage, local queues |

The project is no longer active, but the idea lives on in multi-cloud libraries such as Apache Libcloud for Python.

### 9.3 AppZero Virtual Application Appliance (VAA)

**A Virtual Application Appliance (VAA) is a set of files that contains an application, pre-installed and pre-configured, together with everything it depends on (binaries, libraries, services and configuration), but no operating system** ([AppZero](https://fr.slideshare.net/appzero/to-the-cloud)). AppZero (formerly Trigence) described it as *zero OS, zero install*: the VAA is copied to a server and runs there without being installed.

&#91;embedded content: Installed app vs VM vs VAA\]

The VAA moves like a VM image but carries no guest OS, so it is smaller and leaves the host OS untouched.

**How a VAA works** \[Sosinsky\]

1. AppZero places an **architectural layer between the operating system (Windows or Unix) and the application**.
2. This virtualization layer mediates the application's file I/O, memory I/O and calls to DLLs, which **sandboxes** the application.
3. The running application changes none of the registry entries or files of the host Windows Server.
4. The VAA is a container holding the application and all its dependencies in a set of files: in effect an *application image* for a particular OS. It forms an installable server-side application stack with no impact on the underlying OS.
5. Tools: **AppZero Creator** (a wizard) builds the VAA; **AppZero Admin** manages VAAs; **AppZero Director** installs a VAA and creates its runtime on the target server. If wanted, **AppZero Dissolve** removes the virtualization layer and installs the application directly into the OS.

**VAA compared with a VM and a virtual appliance**

| Basis | Traditional install | Virtual machine or virtual appliance | AppZero VAA |
| --- | --- | --- | --- |
| What is packaged | Nothing: the application is installed into the OS | Application plus a whole guest OS | Application plus its dependencies, no OS |
| Changes to the host OS | Registry, DLLs and files are modified | None (separate guest OS) | None (changes stay inside the VAA) |
| Size and start-up | Small, but slow to install | Large; boots a whole OS | Small; runs at once |
| OS licences and patching | One OS | One more OS per VM | Shares the host's OS |
| Moving it | Reinstall and reconfigure | Copy the VM image (P2V, V2V) | Copy the VAA files to any compatible server, physical, virtual or cloud |

**Uses:** moving Windows server applications from the data centre to clouds such as GoGrid or Amazon EC2 (D2C); moving applications from an old Windows Server version to a newer one; and quick provisioning of test and production copies.

> **Exam tip:** in “How does a VAA work?” the marks are for the layer between OS and application, the sandboxing of file, memory and DLL access, the unchanged registry, and the four tools (Creator, Admin, Director, Dissolve).

**PYQs on this topic**

- Bank model questions: Explain the concept of the Simple Cloud API. What is the AppZero Virtual Application Appliance? How does a VAA work?
- DSZ: A company needs to move its legacy applications to the cloud. Describe porting of applications in the cloud, the mobility patterns, and a tool such as the AppZero Virtual Application Appliance.

## 10. Concepts of Platform as a Service

**Platform as a Service gives developers a complete environment to build, test, deploy and run their applications on the provider's infrastructure: they bring the code (or a visual design), and the provider supplies the runtime, tools, database and scaling.** Sosinsky calls PaaS the most interesting of all the hosted services. In NIST's words, the consumer controls the deployed applications and the hosting settings, but not the network, servers, OS or storage underneath.

### 10.1 Defining a PaaS service \[Sosinsky\]

PaaS models span a broad range of services:

| Service | What the platform provides | Example |
| --- | --- | --- |
| Application development | A supported language for programs the user writes, or a visual environment that writes the code for the user | Apex on Force.com; Python or Java on Google App Engine |
| Collaboration | Several people can work on the same project | A team sharing one Force.com development org |
| Data management | Tools to access and use data in a data store | App Engine Datastore; SQL Azure |
| Instrumentation, performance and testing | Tools to measure applications and optimize their performance | Built-in logs, dashboards and test runners |
| Storage | Data kept in the vendor's storage or reached from a third-party storage service | Azure Blob storage; Amazon S3 used from Heroku |
| Transaction management | Transaction managers or brokerage services that keep transactions intact | Database transactions with commit and rollback |

In the CSA reference model (Unit 1), PaaS sits on IaaS and adds integration features, middleware and other orchestration services.

### 10.2 SaaS vs PaaS: Salesforce.com and Force.com

The clearest way to see the difference is one company that sells both.

- **Salesforce.com (SaaS)** is a finished customer relationship management (CRM) application. A sales team signs in through the browser and uses it to track leads, accounts, opportunities and forecasts; it can configure fields and layouts but writes no code.
- **Force.com (PaaS),** launched in 2007 and now called the **Salesforce Platform** ([TechTarget](https://www.techtarget.com/enterprise-software/definition/What-is-Salesforce-Platform-formerly-Forcecom)), is the platform on which Salesforce's own CRM is built and on which customers build their own applications. Its parts:
  - a **multitenant, metadata-driven architecture**: one shared database stores every tenant's data and metadata, and a multitenant kernel reads that metadata to produce each tenant's application at run time ([Salesforce Architects](https://architect.salesforce.com/fundamentals/platform-multitenant-architecture));
  - **Apex**, a strongly typed, object-oriented language with Java-like syntax that runs on Salesforce's servers and adds business logic to events such as button clicks and record updates;
  - **Visualforce** (and today Lightning components) for building user interfaces;
  - workflows, approvals and validation rules built by point and click;
  - web-service APIs for integration, and the **AppExchange** directory, where apps built on the platform are shared and sold.

&#91;embedded content: Salesforce.com on Force.com\]

Salesforce’s own CRM and every customer’s custom app run on the same platform and the same shared database.

| Basis | SaaS: Salesforce.com CRM | PaaS: Force.com |
| --- | --- | --- |
| What the customer gets | A ready application to use | A platform and tools to build applications |
| Main users | Sales and service staff | Developers and administrators |
| What the customer controls | Data, users and settings | Its own application's code, data model and UI, plus data and users |
| Customization | Configuration only | Full: new objects, logic (Apex), pages (Visualforce) |
| Output | Business results (more sales) | New applications, used internally or sold on AppExchange |
| Billing | Per user per month | Per user or per app licence, with platform limits on use |

### 10.3 Application development on a PaaS \[Sosinsky\]

A PaaS supplies the tools to build different kinds of applications that work together in the same environment. Common types are:

- **composite business applications,** built by combining existing services;
- **data portals,** which bring data from many sources into one place;
- **mashups:** web pages that display data from two or more sources, such as the landmarks and overlays in Google Earth or an annotated map.

These applications must share data and run in a multi-tenant environment. To make that easier, the platform usually offers a common language such as Java or Python, and application frameworks such as Ruby on Rails. Most PaaS building tools create their own frameworks; many are visual tools, and the applications are usually built on a service-oriented architecture using SOAP or REST with XML data.

**Common characteristics of web applications created on a PaaS** \[Sosinsky\]

1. They separate data handling from the presentation (user interface).
2. They offer tools for defining business objects (entities) and the relationships between them.
3. They support business rules, logic and actions.
4. They provide tools for creating data-entry controls (forms), views and reports.
5. They provide instrumentation: tools for measuring application performance.
6. They support packaging and deployment of applications.

**The PaaS development cycle** usually runs: write code with the platform's SDK and test it on a local emulator; push it to the platform with one command; let the platform build, host and scale it; watch the logs and dashboards; push updates.

| Benefits of developing on PaaS | Limitations |
| --- | --- |
| No servers, OS or middleware to manage | Lock-in: code depends on the platform's own APIs and services |
| Built-in scaling, load balancing and failover | Only the supported languages, versions and libraries |
| Faster development with ready services (database, authentication, queues) | Less control over performance tuning and the environment |
| Easy team collaboration and quick deployment | Platform limits on request time, storage or calls |

**PYQs on this topic**

- Bank model questions: Define a PaaS service. Write about application development on PaaS. What are the common characteristics of web-based applications created on a PaaS?
- DSZ: Differentiate between PaaS and SaaS using specific examples. *Scenario:* a new e-commerce startup wants to develop and deploy its application in the cloud; compare PaaS and IaaS and recommend one.
- MCQ 2014, 2017: *Which of these is not a Platform as a Service?* Force.com, Microsoft Azure, **Amazon EC2** (an IaaS), Joyent.
- MCQ 2014: *What is Cloud Foundry?* A VMware-led open-source PaaS.
- MCQ 2016: *Which service model is closest to traditional hosting?* The bank's key gives PaaS: like a web-hosting company, the platform runs the customer's code on servers the customer never manages.

## 11. PaaS Application Frameworks

**Application frameworks give a unified development environment, or an integrated development environment (IDE), for creating hosted (SaaS) applications on a PaaS \[Sosinsky\].** Some require programming; others offer point-and-click graphical tools that let knowledgeable non-programmers build applications.

### 11.1 Why frameworks and CMSs \[Sosinsky\]

- A framework supplies ready parts (data model, forms, workflow, user management, templates), so a developer writes only what is specific to the application.
- Many websites are built around managing and organizing information; such systems are called **content management systems (CMS)**. A database is a CMS in a narrow sense, but a website CMS adds rich user interaction, multiple data sources and extensive customization and extensibility.
- A point of concern is **portability**: applications built with one vendor's framework may be hard to move to another.

### 11.2 The frameworks Sosinsky describes

| Framework | What it is | Typical use |
| --- | --- | --- |
| Drupal | An open-source CMS written in PHP, extended with add-on modules and themes | Blogs, community portals, organisation and government websites; hosted on platforms such as Acquia Cloud |
| Eccentex AppBase 3.0 | A cloud platform for building business applications with visual designers for data, forms, rules and processes; today sold as a low-code platform for case management and customer service ([SourceForge listing](https://sourceforge.net/software/product/Eccentex-AppBase/)) | Case management, help desks, back-office workflows |
| LongJump | A business-application PaaS for database-driven web apps, which could also be licensed to run privately as a “PaaS in a box” ([RedMonk, 2009](https://redmonk.com/cote/?p=2871)) | Independent software vendors building and selling narrow SaaS products |
| Squarespace | A point-and-click CMS for individuals, small businesses and other small organisations; it handles photos, imports from social tools and lets ordinary users build attractive sites | Personal sites, blogs, small-business sites |
| WaveMaker | A WYSIWYG, drag-and-drop tool (WaveMaker Studio) for building Java web applications, deployable as a standard Java `.war` file; now a low-code platform ([Wikipedia](https://en.wikipedia.org/wiki/WaveMaker)) | Rapid development of enterprise web and mobile apps |
| Wolf Frameworks | A browser-based PaaS for designing database-driven business applications without writing code | Small and medium businesses building their own business apps |

### 11.3 Frameworks on today's PaaS

General-purpose platforms run the standard open-source web frameworks: Ruby on Rails (the framework Heroku was built for), Django and Flask for Python, Spring Boot for Java, Express for Node.js and ASP.NET for .NET. Low-code platforms such as the Salesforce Platform and Microsoft Power Apps continue the point-and-click tradition of Squarespace, WaveMaker and Wolf.

> **Exam tip:** for “What do application frameworks provide?”, define a framework, mention IDE versus point-and-click tools, and name three of Sosinsky's six with one line each.

**PYQs on this topic**

- Bank model questions: What do application frameworks provide? What is a CMS? Name some PaaS application frameworks.

## 12. The Google Applications Portfolio

**Google's mission is to organize the world's information and make it universally accessible and useful, and nearly all its applications follow from that: search first, then services that aggregate information, then productivity applications delivered over the web \[Sosinsky\].** Almost all of them are free to users and paid for by advertising (Section 13).

Google's cloud offerings fall into two kinds (a 2016 question, answered in Unit 1): **applications** used directly, such as Search, Gmail and Docs (SaaS), and **platforms** for developers, such as App Engine (PaaS) and today's Compute Engine (IaaS).

### 12.1 Indexed search \[Sosinsky\]

Google Search works in three stages:

1. **Crawling:** automated programs (crawlers, Google's is called Googlebot) visit public web pages and follow their links, much as a person browsing would, and revisit pages according to how often they change.
2. **Indexing:** each page found is rendered and analysed, and its words and signals (such as freshness) are recorded in the index, which works like the index at the back of a book, with an entry for every word on every page indexed.
3. **Serving and ranking:** when someone searches, Google looks up the matching pages in the index and orders them by relevance and quality. Its original ranking idea, **PageRank**, treats a link from one page to another as a vote, with votes from important pages counting more.

According to [Google's own description](https://www.google.com/search/howsearchworks/how-search-works/organizing-information/), the Search index covers hundreds of billions of web pages and is well over 100,000,000 gigabytes in size.

### 12.2 The dark web and the deep web

Sosinsky uses the term **Dark Web** for the part of the web that search engines do not index. It is far larger than the indexed (surface) web and includes:

- **dynamic pages** generated from databases only when someone fills in a form or runs a query;
- **pages behind logins or paywalls,** such as e-mail, banking and subscription sites;
- **unlinked pages** that no other page points to;
- pages that ask crawlers to stay away (through `robots.txt`) or that only scripts can reach;
- content in formats crawlers cannot read.

Today that whole hidden part is usually called the **deep web**, and **dark web** means something narrower: a small part of the deep web that is deliberately hidden and can be reached only with special software such as Tor (“.onion” sites), which hides the identity and location of both users and servers.

| Basis | Surface web | Deep web | Dark web |
| --- | --- | --- | --- |
| Meaning | Pages indexed by search engines | All content that search engines do not index | A deliberately hidden part of the deep web |
| How it is reached | Any browser, through search | A normal browser, with a login, a query or the exact address | Special software such as the Tor Browser |
| Size | The smallest part | Most of the web | A small fraction of the deep web |
| Examples | News sites, Wikipedia, company home pages | Your Gmail inbox, online banking, library databases, results of a form search | .onion sites, anonymous forums, hidden marketplaces |
| Legality | Legal | Mostly legal and ordinary | Used both for privacy (journalists, dissidents) and for illegal trade |

### 12.3 Aggregation and disintermediation

- **Aggregation** means collecting information from many sources and presenting it in one place. Google is a master aggregator: Search gathers the web, Google News gathers news from thousands of publishers, Google Shopping compares products and prices from many sellers, Google Maps combines maps, businesses and reviews, and Google Flights compares airlines.
- **Disintermediation** means removing the intermediary (the “middleman”) between the producer and the consumer. When an aggregator lets buyers find and compare suppliers directly, the agents, brokers and distributors who used to stand between them lose their role.

*Examples:* travellers who compare fares on Google Flights and book on the airline's own site no longer need a travel agent; readers who get headlines from Google News bypass a newspaper's front page and much of its advertising. Google itself becomes the new intermediary, because whoever controls access to information can earn from advertising alongside it.

### 12.4 Productivity applications and services

Google offers office applications that run entirely in the browser, sold to organisations first as **Google Apps**, then **G Suite**, and now **Google Workspace**:

| Category | Applications |
| --- | --- |
| Communication | Gmail, Google Chat, Google Meet (video meetings), Google Groups |
| Documents and storage | Google Docs (word processing), Sheets (spreadsheets), Slides (presentations), Forms, Google Drive (storage and sharing) |
| Organisation | Google Calendar, Google Keep (notes), Google Sites (team websites) |
| Administration | An admin console for users, security and devices; the organisation's own domain name |

Miller's *Cloud Computing* stresses what such web-based productivity tools change:

- **Advantages:** nothing to install; files reachable from any computer or phone; several people can edit the same document at the same time; automatic saving and version history; no compatibility problems because everyone uses the same version.
- **Disadvantages:** they need an Internet connection; they offer fewer advanced features than desktop suites (at least when the books were written); and the data lives on Google's servers, which raises privacy and control questions.

**PYQs on this topic**

- PYQ 2016 · 15 marks (part): What is the dark web? Write down the difference between the deep web and the dark web. *(The same part asks for the concept of Google AdWords: Section 13.)*
- PYQ 2016 · 5 marks: What are the two kinds of cloud service offerings by Google? What is disintermediation?
- MCQ 2017: *Which of these widely used services is built on cloud-computing technology?* All of these (Twitter, Skype, Gmail, YouTube).

## 13. AdWords, Google Analytics and Google Translate

**AdWords sells advertising matched to what people search for, Google Analytics measures who visits a website and what they do there, and Google Translate translates text between languages; all three are cloud services that run entirely on Google's servers.** AdWords is now called Google Ads, and Google Analytics has moved to a new version (GA4).

### 13.1 Google AdWords (now Google Ads) \[Sosinsky\]

**AdWords is a targeted advertising service that matches advertisers and their keywords to users and their search profiles.** It turned Google from a good search engine into an industry giant and brings in most of its revenue. When Sosinsky wrote, its main competitors were Microsoft adCenter and Yahoo! Search Marketing.

- Ads can be text, banners or media, and can be targeted by geographic location, frequency, IP address and other factors.
- They appear on Google Search and on partner sites. Websites that join Google's display network show ads through **AdSense** and earn a share of the revenue; AdWords decides which ads match each search or page.

**How the system works**

1. Advertisers **bid on keywords** that match users to their products or services.
2. A user searches, for example for “develop abdominal muscles”, and Google shows ads whose keywords match (up to 12 ads per search in Sosinsky's day).
3. Google is paid only when a user **clicks** an ad: this is **pay-per-click (PPC)** advertising.
4. An ad's success is measured by its **click-through rate (CTR)**: clicks divided by the number of times the ad was shown.
5. Google gives each ad a **Quality Score** based on its CTR, how closely the ad matches the keywords, and the advertiser's history with Google. The score is a trade secret and sets the minimum bid for a keyword.

**CPC (cost per click)** is the amount the advertiser pays each time someone clicks the ad. The advertiser sets a *maximum* CPC bid, but usually pays less: in Google's auction, an ad's position (its **Ad Rank**) classically depends on bid × Quality Score, and the advertiser pays only what is needed to beat the next advertiser. The commonly quoted rule is actual CPC = (Ad Rank of the advertiser below ÷ your Quality Score) + one cent, so a more relevant ad can win a higher place for less money.

**Benefits to advertisers**

1. **Pay only for results:** charges arise when someone clicks, not when an ad is merely shown.
2. **Precise targeting:** by keyword, location, language, time of day and device, reaching people at the moment they search.
3. **Full budget control:** daily budgets and maximum bids, with no minimum spend, so small businesses can take part.
4. **Measurable returns:** clicks, CTR, cost and conversions are reported, especially when linked with Google Analytics.
5. **Speed and flexibility:** campaigns start within hours and can be paused or changed at any time.
6. **Reward for relevance:** a high Quality Score lowers the cost per click.

**Today:** on 24 July 2018 AdWords was renamed **Google Ads**; the new brand covers search, display and video campaigns ([Google Ads Help](https://support.google.com/google-ads/answer/9028765?hl=en)).

### 13.2 Google Analytics \[Sosinsky\]

**Google Analytics (GA) is a free statistical tool that measures the number and types of visitors to a website and how the site is used.** It is used by a very large share of websites.

**Functions**

1. **Visitor statistics:** how many visitors, new or returning, from which countries, on which devices and browsers.
2. **Traffic sources:** whether visitors came from search engines, direct visits, e-mail, documents, other web pages, display ads, pay-per-click networks or other sources.
3. **Content and behaviour:** which pages are viewed most, how long people stay, where they enter and leave, and how many leave after one page (bounce rate).
4. **Goals and conversions:** how many visitors complete a sign-up, a download or a purchase, and where in the funnel the rest drop out; e-commerce revenue tracking.
5. **Advertising performance:** GA is linked to AdWords, so the performance of particular ads in different contexts can be tracked.
6. **Reports:** real-time views, dashboards, custom reports and visual charts.

**How it works for the user**

1. The site owner signs up and gets a tracking ID for the website.
2. A JavaScript snippet, the **Google Analytics Tracking Code (GATC)** in Sosinsky's time and the Google tag today, is pasted into every page.
3. When a visitor opens a page, the script runs in the browser, uses a first-party cookie to recognise the visitor, and sends the page address, referrer, device and other details to Google's servers.
4. Google aggregates the data and presents it to the owner in visual reports.
5. The owner uses the reports to improve the site's content and design and to judge which advertising pays.

**Today:** Google Analytics 4 has replaced the earlier *Universal Analytics*; standard Universal Analytics properties stopped processing data on 1 July 2023 ([Analytics Help](https://support.google.com/analytics/answer/10759417?hl=en)). GA4 measures every interaction as an *event* and follows users across websites and apps.

### 13.3 Google Translate

**Google Translate is a free machine-translation service that translates text, documents and whole web pages between languages, through the website, mobile apps and an API for developers.**

- **How it learned:** instead of hand-written grammar rules, it originally used *statistical machine translation*, learning from huge collections of documents already translated by people (such as UN and EU documents). Since 2016 it has used **neural machine translation**, which translates whole sentences at a time ([The Register](https://www.theregister.com/2024/07/02/google_translate_expansion/)).
- **Languages:** in June 2024 Google added 110 languages using its PaLM 2 language model, its largest expansion ever ([Google blog](https://blog.google/products/translate/google-translate-new-languages-2024/)), bringing the total to 243, including Indian languages such as Awadhi, Bodo, Khasi, Kokborok, Marwadi, Santali and Tulu.
- **Features:** language detection; translation of typed text, documents and websites; camera translation of signs and menus; two-way conversation mode; offline language packs on phones.
- **For developers:** the Cloud Translation API lets applications translate text programmatically, priced by the number of characters.
- **Limits:** idioms, context and rare languages can still produce mistakes, so important translations need human checking.

> **Exam tip:** “What are the benefits of AdWords to advertisers? What is CPC?” (2015, 5 marks): define AdWords in one line, list four benefits, then define CPC with the bid, Quality Score and Ad Rank idea.

**PYQs on this topic**

- PYQ 2015 · 5 marks: (a) What are the benefits of Google AdWords to advertisers? What is CPC in the context of AdWords? (b) What are the functions of Google Analytics? How does it work for the user?
- PYQ 2016 · 15 marks (part): Explain the concept of Google AdWords. *(With the dark web and deep web: Section 12.2.)*
- DSZ: Benefits of Google AdWords, and what CPC is.

## 14. The Google Toolkit: Google APIs and the Google Web Toolkit

**Google opens its services to developers through application programming interfaces (APIs), and supplies development tools such as the Google Web Toolkit (GWT), which compiles Java code into browser JavaScript \[Sosinsky\].** With them, a developer can put Google search, maps, calendars, translation or advertising inside an application.

### 14.1 Google APIs

**A Google API is a published interface through which a program can use a Google service: it sends a request (usually over HTTP) and gets data back, without seeing how Google implements the service.** Access is usually controlled by an API key or by the user's permission through OAuth, and use is metered against quotas.

When Sosinsky wrote, the APIs worked in three ways: **AJAX APIs** (JavaScript libraries added to a web page), **Google Data APIs (GData)** (a REST protocol based on Atom and RSS feeds for reading and writing data in Google services), and client libraries for server-side languages.

**Broad categories of Google APIs \[Sosinsky\]**

| Category | Examples | What a developer can do |
| --- | --- | --- |
| Ads and AdSense | AdWords API, AdSense API | Manage ad campaigns, or show ads and track earnings, from your own software |
| AJAX | AJAX Search API, AJAX Feed API, AJAX Language API | Add search boxes, news feeds or translation to a web page with a few lines of JavaScript |
| Browser | Gears (offline web apps), Safe Browsing | Make web apps work offline; warn users about dangerous sites |
| Data (Google Data APIs) | Calendar, Docs, Spreadsheets, Picasa Web Albums, YouTube, Contacts, Blogger, Book Search, Code Search | Read and write a user's data in Google services |
| Developer tools | Google Web Toolkit, the V8 JavaScript engine, App Engine | Build and run web applications |
| Geo | Maps JavaScript API, Maps API for Flash, Static Maps, Directions, Google Earth API | Embed maps, directions and location information |
| Search | AJAX Search, Book Search, Code Search, Custom Search, Webmaster Tools data | Put Google search inside your own site or application |
| Social | OpenSocial, Blogger Data, Calendar, Contacts, Picasa, YouTube | Share information and communicate through Google's social services |

**Programming language environments compatible with Google APIs:** the bank's answer names **Java and .NET**; the GData client libraries were also available for Python, PHP and JavaScript. Any language that can send HTTP requests can call the REST APIs.

**Google APIs today:** most GData and AJAX APIs have been retired, and Gears has been discontinued. Today's APIs return JSON over REST (or use gRPC); they are switched on and given keys in the Google Cloud console and authorized with OAuth 2.0. The main families are the Google Workspace APIs (Gmail, Drive, Calendar, Sheets, Docs), Google Maps Platform, the YouTube Data API, the Google Ads API, the Analytics APIs and the Google Cloud APIs (for example Translation, Vision and Speech-to-Text). Google publishes client libraries for Java, Python, Go, Node.js, .NET, PHP and Ruby.

### 14.2 Google Web Toolkit (GWT)

**GWT is an open-source set of tools for building complex browser-based (AJAX) applications in Java: the developer writes Java, and the GWT compiler translates it into optimized JavaScript that runs in all major browsers.**

**Main parts**

1. **Java-to-JavaScript compiler:** produces separate, optimized JavaScript for each browser, so the developer does not handle browser differences.
2. **Development mode:** the application can be run and debugged in a browser with ordinary Java tools (breakpoints, step-through).
3. **Widget library:** ready user-interface parts (panels, buttons, trees, tables) plus UiBinder for laying out screens declaratively.
4. **GWT RPC:** lets the browser code call Java code on the server, passing Java objects over HTTP.
5. **Browser-history support,** so the Back button works inside an AJAX application; **internationalization**; and **JavaScript interoperability** for calling existing JavaScript libraries.

**Advantages:** Java's tools (IDEs, debugging, refactoring, type checking) for front-end work; the same code shared between client and server; no browser-specific coding; compact, fast output. **Drawbacks:** long compile times, a learning curve, and less use today than JavaScript frameworks such as React or Angular.

**History and status:** Google announced GWT at the JavaOne conference in 2006 and used it in its own products. It is licensed under Apache 2.0, and by July 2013 it had become a community-run open-source project ([Wikipedia](https://en.wikipedia.org/wiki/Google_Web_Toolkit)). GWT 2.12 was released on 29 October 2024, adding support for newer Java language features such as records and switch expressions ([announcement](https://groups.google.com/g/google-web-toolkit/c/tXhDuGqL8SY)).

> **Exam tip:** for the short note “Google API”, define an API, list five categories with one example each, and name two language environments (Java and .NET). For “Google GWT”, say “write in Java, compiled to JavaScript”, then list the compiler, widgets and GWT RPC.

**PYQs on this topic**

- PYQ 2015 · 15 marks (part c): What are Google APIs? Mention the broad categories of Google APIs with suitable examples. Name any two programming language environments that are compatible with Google APIs.
- PYQ 2015 · short note: Google GWT.
- PYQ 2017 · short note: Google API.
- MCQ 2016: *Which one is not a valid category of Google API?* (a) Ads and AdSense (b) AJAX (c) Google Gears (d) Geo. The bank's key says (d), but Geo was a real category (Maps and Earth APIs); Gears was an API *inside* the Browser category, so **(c) Google Gears** is the better answer.
- MCQ 2015, 2017: *Correct pairing of provider and service* includes “Microsoft and GWT” as a wrong option: GWT is Google's.

## 15. Google App Engine: Major Features

**Google App Engine (GAE) is Google's Platform as a Service: developers build and deploy web applications, and Google runs them on its own infrastructure, handling monitoring, failover, clustering, machine-instance management and scaling \[Sosinsky\].** It launched in 2008 with Python, and Java followed in 2009.

### 15.1 What App Engine does \[Sosinsky\]

- **Managed hosting:** the developer uploads the application; Google decides how many instances to run and where, and matches capacity to the current traffic.
- **Sandbox:** applications are isolated from the underlying operating system. This lets Google optimize the system and keeps applications secure, but an application must follow Google's platform rules, which narrows what can run and limits portability.
- **Restricted network access:** an application can reach other computers only through the **URL Fetch** and **Mail** services, over HTTP or HTTPS on the standard ports. URL Fetch uses the same infrastructure that fetches web pages for Google; Mail uses Gmail's messaging system.
- **No writing to the file system:** applications can read files but not write them. Data goes into **Memcache** (a fast, in-memory key-value cache shared by an application's instances) or the **Datastore** (persistent storage).
- **The Datastore** is a distributed, non-relational (*schema-less*) store of entities with properties; it supports queries and transactions.
- **Request-driven execution:** an application runs only in response to an HTTP request (or a queued or scheduled task), and a request that takes longer than 30 seconds to answer is ended.

### 15.2 Major features

When Google announced App Engine, it listed five headline features, to which later releases added more:

| Feature | What it gives the developer |
| --- | --- |
| Dynamic web serving | Full support for common web technologies (HTTP requests, templates, sessions) |
| Persistent storage | The Datastore, with queries, sorting and transactions |
| Automatic scaling and load balancing | More instances start as traffic grows and stop when it falls, with no configuration |
| User authentication and e-mail APIs | Sign-in with Google Accounts; sending e-mail from the application |
| Local development environment | An SDK that simulates App Engine on the developer's computer |
| Task queues and scheduled tasks (cron) | Background work and jobs that run at set times |
| Memcache, URL Fetch, image manipulation, XMPP messaging | Ready services that applications call through APIs |
| Free quota, then pay per use | Small applications run free; bigger ones pay for the resources they use |

&#91;embedded content: Google App Engine’s architecture\]

Applications run only inside the sandbox and reach storage and other services through Google’s APIs.

Buyya describes the platform in five parts: the **infrastructure** (Google's servers serving the requests); the **runtime environment** (a sandbox for each supported language); **storage** (static file servers, Memcache and the Datastore); **application services** (URL Fetch, Mail and XMPP, account management, image manipulation); and **compute services** (task queues and cron jobs).

### 15.3 App Engine today

App Engine now has two environments ([Google Cloud docs](https://docs.cloud.google.com/appengine/docs/the-appengine-environments)):

| Basis | Standard environment | Flexible environment |
| --- | --- | --- |
| How it runs | Sandboxed container instances with a preconfigured runtime | Docker containers on Compute Engine virtual machines |
| Languages | Go, Java, Node.js, PHP, Python, Ruby | Those, plus custom runtimes such as .NET |
| Start-up time | Seconds; can scale down to zero | Minutes |
| Pricing | Instance hours | vCPU, memory and persistent disk used |

The original Datastore lives on as Firestore in Datastore mode, and Google points users whose language is not supported to Cloud Run, its newer serverless container service.

*Example:* a student writes a Python web app, describes it in a short `app.yaml` file and runs `gcloud app deploy`. App Engine builds it, starts instances, balances requests among them and scales them with traffic; the student never configures a server.

> **Exam tip:** “What does Google App Engine do? Mention any two services provided by it” (2015): one line on PaaS and managed hosting, the sandbox, then two services explained, for example the Datastore and Memcache, or URL Fetch and Mail.

**PYQs on this topic**

- PYQ 2015 · 15 marks (part d): What does Google App Engine do? Mention any two services provided by it.
- DSZ: *Scenario:* a developer wants a mobile app with cloud back-end services. Describe how a platform such as Google App Engine or Windows Azure helps, its major features, and how it shows the PaaS model.
- MCQ 2015: *Which programming language did Google add for development on App Engine?* **Java** (the bank's key says SQL, which is wrong).

## 16. The Windows Azure Platform

**Microsoft calls its cloud operating system the Windows Azure Platform: a fabric of virtual machines hosted in Microsoft's data centres, on which applications can run in the cloud, locally, or in a combination of both \[Sosinsky\].** Azure was introduced at Microsoft's Professional Developers Conference in October 2008 (codename “Project Red Dog”), launched as Windows Azure in February 2010, and renamed **Microsoft Azure** from 3 April 2014 ([Microsoft Azure blog](https://azure.microsoft.com/en-us/blog/upcoming-name-change-for-windows-azure/)).

### 16.1 Microsoft's approach: software plus services \[Sosinsky, Velte\]

- **Software plus services (S+S):** Microsoft did not give up its desktop and server software for the cloud. Its approach combines locally installed software (Windows, Office, Windows Server, SQL Server) with services delivered from the cloud, so that each customer chooses what runs where.
- **One programming model:** developers use the same .NET languages and Visual Studio tools whether the application runs on premises or on Azure, so existing skills carry over.
- **Hybrid by design:** an application can run locally, in the cloud, or partly in each, with the two parts connected through services such as AppFabric (Section 17).
- **Three families of cloud services** in the book era: the **Windows Azure Platform** for developers (PaaS); **Microsoft Online Services** for businesses (hosted Exchange, SharePoint and Office Communications, later Office 365); and **Windows Live** for consumers (Section 17).
- Microsoft summed up the vision as **“three screens and a cloud”**: the PC, the phone and the TV, all connected to services in the cloud.

### 16.2 Architecture and main elements

&#91;embedded content: The Windows Azure platform\]

Applications run in Windows Azure’s roles and storage, managed by the Fabric Controller, with SQL Azure, AppFabric and the CDN alongside.

| Element | What it provides |
| --- | --- |
| **Windows Azure** (the cloud OS) | Compute, storage and management for applications in Microsoft's data centres |
| **SQL Azure** | A relational database service built on SQL Server (Section 17) |
| **Windows Azure AppFabric** | Middleware for connecting applications: Service Bus, Access Control, caching (Section 17) |
| **Content Delivery Network** | Copies of popular content cached on servers near users (Section 17) |
| **Windows Azure Marketplace** | DataMarket for buying and selling data sets, and an app market |

**Inside Windows Azure** \[Buyya, Sosinsky\]

1. **Compute:** an application is a *service* made of *roles*, each running as one or more instances (VMs):
   - **Web role:** a front end running in IIS that answers HTTP requests; a load balancer spreads requests over its instances;
   - **Worker role:** background processing, such as resizing images or running reports, usually fed by queues;
   - **VM role:** a customer-supplied Windows Server image, for software that needs more control.
2. **Storage** (reached through REST interfaces):
   - **Blobs** for large files such as images, video and backups;
   - **Tables** for structured, non-relational entities with properties (not SQL tables);
   - **Queues** for messages between roles, for example from a web role to a worker role;
   - **Drives:** an NTFS volume stored in a blob and mounted by an instance.
3. **Fabric Controller:** the “brain” that manages the pool of servers and network (the *fabric*). It reads the service's definition and configuration, places role instances on machines, spreads them across fault and upgrade domains, watches their health, restarts or moves failed instances, and applies updates.

**Developing for Azure** \[Sosinsky\]

- Applications use the industry-standard REST, HTTP and XML protocols, as in any service-oriented cloud.
- Azure hosts .NET Framework applications written in any language compiled for the Common Language Runtime (C#, Visual Basic, C++) and web applications built with ASP.NET, Windows Communication Foundation (WCF) and PHP; Java support came through SDKs.
- Developers build and test with Visual Studio, the Azure SDK and a local emulator of compute and storage, then deploy through Microsoft's automated deployment tools.
- Billing follows use: compute hours by instance size, storage per GB per month, storage transactions and data transfer.

### 16.3 Short note: Windows Azure service (PYQ 2014, 2018)

Windows Azure is Microsoft's cloud platform and “cloud operating system”, running a fabric of virtual machines in Microsoft's data centres. Applications run in **web roles** (front ends), **worker roles** (background processes) or **VM roles**; they store data in **blobs, tables and queues** or in **SQL Azure**; and the **Fabric Controller** deploys, monitors and heals them automatically. Applications can run locally, in the cloud, or both, and talk to Azure through REST, HTTP and XML. Developers use .NET languages, ASP.NET, WCF and PHP with Visual Studio, and pay only for what they use. Sosinsky calls Azure Microsoft's IaaS web-hosting service; Buyya, and most other books, classify the original Azure as **PaaS**. Today Microsoft Azure offers IaaS, PaaS and SaaS, and the original web and worker roles have given way to services such as App Service, Virtual Machines, Functions and Azure Kubernetes Service.

> **Exam tip:** draw the platform diagram, then explain the three parts of Windows Azure (compute roles, storage types, Fabric Controller) and name the other four elements. Mention the 2014 rename to Microsoft Azure in one line.

**PYQs on this topic**

- PYQ 2014 and 2018 · short note: Windows Azure service.
- MCQ 2014, 2015, 2017: *Which is not a major cloud computing platform/service?* (a) Google 101 or Google GWT (b) **IBM Deep Blue** (c) Microsoft Azure (d) Amazon EC2. Deep Blue was IBM's chess computer, not a cloud service.
- DSZ: *Scenario:* a developer wants a mobile app with cloud back-end services. Describe how Google App Engine or Windows Azure helps, and the major features of one of them.

## 17. Windows Azure AppFabric, the Content Delivery Network, SQL Azure and Windows Live

**Around the core of Windows Azure, Microsoft offered AppFabric to connect applications, a Content Delivery Network to serve content quickly, SQL Azure as a relational database in the cloud, and Windows Live services for consumers.** Each has since been renamed, absorbed or retired, as the last table shows.

### 17.1 Windows Azure AppFabric

**Windows Azure AppFabric (earlier called .NET Services) is a set of middleware services that connect applications and services, whether they run in the cloud or on premises.**

- **Service Bus:** lets applications exchange messages even when they sit behind firewalls or network address translation. Its *relay* service gives an on-premises service a public endpoint in the cloud, so a cloud application can call a service inside a company's network without opening the firewall. It also offers message queues and publish/subscribe topics.
- **Access Control Service (ACS):** claims-based authorization. It accepts identities from providers such as Active Directory (through AD FS), Windows Live ID, Google, Yahoo! and Facebook, applies rules to turn their claims into the claims an application expects, and issues a signed token. The application only checks the token, so it needs no code for each identity provider (federated identity, as in Unit 1's IDaaS).
- **Caching:** a distributed in-memory cache shared by an application's instances, which speeds up access to frequently used data.
- Microsoft also sold **Windows Server AppFabric** for on-premises servers, with hosting for WCF and workflow services plus the same caching.

Today Service Bus continues as **Azure Service Bus**; ACS was retired on 7 November 2018 ([Azure blog](https://azure.microsoft.com/en-us/blog/time-to-migrate-off-access-control-service/)), its role taken by Microsoft's identity services; and caching moved to Azure Cache for Redis.

### 17.2 Content Delivery Network (CDN)

**A Content Delivery Network is a set of servers spread around the world that keep copies (caches) of content close to users, so that each user is served from a nearby location instead of the distant origin server.** The Windows Azure CDN cached content held in Azure blob storage (and later in hosted services) at edge locations worldwide.

**How it works**

1. The developer enables the CDN on a storage account; the content gets a CDN address.
2. The first user in a region to request a file reaches the nearest edge server, which does not yet have it, fetches it from the origin blob, sends it to the user and keeps a copy.
3. Later users in that region are served straight from the edge copy.
4. The copy expires after a time-to-live set by the file's cache headers, after which the edge fetches a fresh copy.

**Purpose and benefits** (DSZ question): lower latency and faster pages; less load and bandwidth on the origin servers; capacity for sudden traffic spikes; higher availability, because many edges can serve the same content; some protection against attacks; efficient delivery of rich media such as video. Today Microsoft delivers this mainly through **Azure Front Door**.

### 17.3 SQL Azure

**SQL Azure is Microsoft's relational database as a service, built on SQL Server technology: customers create databases in the cloud and use them with ordinary SQL, while Microsoft runs the hardware, software, replication and patching.**

- **Familiar access:** supports Transact-SQL and the same connection protocol (TDS) as SQL Server, so existing tools and libraries such as SQL Server Management Studio, ADO.NET and ODBC work with little change.
- **High availability:** each database is kept as three replicas, one primary and two secondaries, with automatic failover.
- **No administration of servers:** no hardware, installation, patching or physical tuning by the customer.
- **Scale-out:** large data sets are split (sharded) across several databases.
- **Extra services:** SQL Azure Data Sync (synchronising cloud and on-premises databases) and SQL Azure Reporting.
- **Limits in the book era:** each database had a size cap (Web and Business editions of a few GB to some tens of GB), and some SQL Server features were not supported.

**SQL Azure architecture: four layers**

| Layer | Role |
| --- | --- |
| Client | Applications and tools that connect through TDS, using ADO.NET, ODBC or SQL Server Management Studio |
| Services | The gateway between client and platform: provisioning, billing and metering, and routing each connection to the right database |
| Platform | The many SQL Server instances that hold the database replicas, managed by the SQL Azure fabric (replication, failover, load balancing) |
| Infrastructure | The physical hardware and operating systems in Microsoft's data centres |

SQL Azure is now **Azure SQL Database**.

### 17.4 Windows Live services

**Windows Live was Microsoft's brand, launched in November 2005, for consumer web services and downloadable software that worked together with Windows** ([Wikipedia](https://en.wikipedia.org/wiki/Windows_Live)).

| Service | What it did | What it became |
| --- | --- | --- |
| Windows Live ID | One sign-in for all Microsoft services | Microsoft account |
| Hotmail | Web-based e-mail | Outlook.com |
| SkyDrive | Online file storage and sharing, integrated with Office Web Apps | OneDrive |
| Messenger | Instant messaging | Replaced by Skype |
| Calendar, People (Contacts) | Online calendar and address book | Part of Outlook.com |
| Windows Live Essentials | Free desktop programs: Mail, Photo Gallery, Movie Maker, Writer, Messenger, Family Safety | Discontinued |

For developers, Live Services exposed users' identity, contacts and data through APIs, and in 2008 they were one of the building blocks of the Azure Services Platform. Microsoft dropped the Windows Live brand in 2012, when Windows 8 shipped, and renamed the services that survived ([ITPro Today](https://itprotoday.com/microsoft-windows/microsoft-is-killing-the-windows-live-brand)).

### 17.5 Old names and new

| In the books | Today |
| --- | --- |
| Windows Azure | Microsoft Azure (since April 2014) |
| SQL Azure | Azure SQL Database |
| AppFabric Service Bus | Azure Service Bus |
| AppFabric Access Control Service | Retired in 2018; replaced by Microsoft's identity services |
| Windows Azure CDN | Azure Front Door and Azure CDN |
| Windows Live ID, Hotmail, SkyDrive | Microsoft account, Outlook.com, OneDrive |

> **Exam tip:** for the short note “Microsoft SQL Azure” (2015, 2017), give the bold definition, five features (T-SQL compatibility, three replicas, no server administration, scale-out, Data Sync) and the four-layer architecture table.

**PYQs on this topic**

- PYQ 2015 and 2017 · short note: Microsoft SQL Azure.
- DSZ: What is the purpose of a Content Delivery Network in cloud computing?

## 18. Quick Revision Sheet

**The whole unit on one page: read this the night before the exam.**

| Topic | Remember |
| --- | --- |
| Abstraction | Hides where work runs and where data lives; administration outsourced; access from anywhere |
| Virtualization | Logical name + pointer to a physical resource; mapping is *dynamic* and *facile* (Sosinsky) |
| Components (Buyya) | Guest, host, virtualization layer |
| Characteristics (Buyya) | Security; managed execution (sharing, aggregation, emulation, isolation); performance tuning; portability |
| Key enabler of | Service-based, scalable and elastic, shared services, metered usage (not Internet delivery) |
| Sosinsky's four types | Access, application, CPU, storage |
| Process vs system level | Emulation, high-level VM, multiprogramming vs full, para, partial, hardware-assisted |
| Mobility patterns | P2V, V2V, V2P, P2P, D2C, C2C, C2D, D2D |
| Load balancing | Distributes requests to resources; hardware (F5 BIG-IP) or software (mod\_proxy\_balancer, Pound, Squid) |
| Algorithms | Round robin, weighted RR, least connections, weighted LC, fastest response, custom |
| Persistence | Session ticket: database, client cookie (least overhead), URL rewrite |
| Resources balanced | Network services (DNS, FTP, HTTP); connections; processing; storage; application instances |
| ADC | Load balancer + application server between firewall and server farm; VIP; compression, caching, SSL offload |
| ADN | Layer of ADCs; WAN optimization; born on CDNs |
| Google's levels | DNS round robin by geography; cluster LB to Squid cache; GWS; index and document servers |
| Hypervisor (VMM) | Type 1 bare metal (ESXi); Type 2 hosted (VirtualBox); book lists Hyper-V and Xen as Type 2 |
| Para vs full | Para: modified guest, para-API, faster I/O; full: unmodified guest on Type 1 |
| vSphere services | vCompute, vStorage, vNetwork, application services (HA, FT), vCenter Server |
| vMotion, DRS, DVS | Live migration; balancing across resource pools; one switch for the data centre |
| Machine image | Whole system in one file; AMI; OVF = DMTF standard (.ovf, .mf, .cert, disks; .ova = TAR) |
| Simple Cloud API | Zend, 2009, PHP; file storage, document storage, simple queues; adapters |
| AppZero VAA | App + dependencies, no OS; layer between OS and app; Creator, Admin, Director, Dissolve |
| PaaS services | Development, collaboration, data management, instrumentation, storage, transactions |
| SaaS vs PaaS | Salesforce.com CRM (use it) vs Force.com: Apex, Visualforce, metadata, AppExchange (build on it) |
| PaaS app types | Composite business apps, data portals, mashups |
| Frameworks | Drupal, Eccentex AppBase, LongJump, Squarespace, WaveMaker, Wolf |
| Google search | Crawl, index, serve; PageRank |
| Dark web | Book: unindexed web; today: Tor-only part of the deep web |
| Disintermediation | Removing the middleman; aggregators such as Google News and Flights |
| AdWords | Keyword bids, PPC, CTR, Quality Score, CPC; now Google Ads (2018) |
| Analytics | Tracking code on pages; visitors, sources, behaviour, conversions; now GA4 |
| Translate | Statistical, then neural (2016); 243 languages (2024) |
| Google APIs | Ads, AJAX, Browser, Data, Developer tools, Geo, Search, Social; Java and .NET |
| GWT | Write Java, compiled to JavaScript; widgets, GWT RPC |
| App Engine | PaaS; sandbox; Datastore, Memcache, URL Fetch, Mail; auto-scaling; 30-second limit (book) |
| Windows Azure | Cloud OS; roles (web, worker, VM); blobs, tables, queues; Fabric Controller |
| Azure platform | Windows Azure, SQL Azure, AppFabric, CDN, Marketplace; software plus services |
| AppFabric | Service Bus, Access Control (retired 2018), caching |
| SQL Azure | SQL Server as a service; three replicas; four layers: client, services, platform, infrastructure |
| Windows Live | Live ID, Hotmail, SkyDrive, Messenger, Essentials; brand dropped 2012 |

## 19. Previous-Year Questions: Unit 2 (WBUT/MAKAUT 2014–2018)

**Every Unit 2 question from the 2014–2018 papers in the Popular Publications bank, by year, with the section that answers it.** The same papers also ask about Amazon Web Services (EC2, S3, EBS) and Eucalyptus; those topics are not in this unit's syllabus and are left out.

**Model answers to all of these, each written to the length its marks deserve, are in the PYQ Answers tab.**

### 19.1 Multiple-choice questions (1 mark each)

| Year | Question | Answer | Section |
| --- | --- | --- | --- |
| 2014, 2017 | Which of these is not Platform as a Service? (Force.com, Microsoft Azure, Amazon EC2, Joyent) | Amazon EC2 | 10 |
| 2014 | What is Cloud Foundry? | A VMware-led open-source PaaS | 10 |
| 2014, 2015, 2017 | Which is not a major cloud computing platform or service? (Google 101 or GWT, IBM Deep Blue, Microsoft Azure, Amazon EC2) | IBM Deep Blue | 16 |
| 2015, 2017 | Which technique is vital for creating cloud computing environments? | Virtualization | 1 |
| 2015 | Which language did Google include for development on App Engine? | Java (the bank's key, SQL, is wrong) | 15 |
| 2015, 2017 | Correct pairing of provider and cloud service (options include “Microsoft and GWT”) | Not Microsoft and GWT: GWT is Google's. The Unit 1 notes discuss the full answer | 14 |
| 2016 | Which is not a valid category of Google API? (Ads and AdSense, AJAX, Google Gears, Geo) | Google Gears (the bank's key says Geo) | 14 |
| 2016 | Which service model is closest to traditional hosting? | PaaS, per the bank's key | 10 |
| 2017 | Which widely used services are built on cloud technology? (Twitter, Skype, Gmail, YouTube) | All of these | 12 |
| 2018 | What is server virtualization? | Partitioning a normal server so that it behaves as if it were multiple servers | 2 |
| 2018 | Which is a central concept related to cloud? | Abstraction | 1 |
| 2018 | Which cloud concept is related to pooling and sharing of resources? | Virtualization | 1 |
| 2018 | A virtual machine technology now owned by Oracle that can run various operating systems | VirtualBox | 6 |
| 2018 | The technology used to distribute service requests to resources | Load balancing | 4 |

### 19.2 Short-answer questions (Group B, 5 marks)

| Year | Question | Section |
| --- | --- | --- |
| 2015 | (a) What is virtualization? (b) Compare process-level and system-level virtualization with respect to technique and virtualization model. | 1.2, 2.3 |
| 2015 | (a) What are the benefits of Google AdWords to advertisers? What is CPC in the context of AdWords? (b) What are the functions of Google Analytics? How does it work for the user? | 13 |
| 2016 | What are the two kinds of cloud service offerings by Google? What is disintermediation? | 12 (first part: Unit 1) |
| 2017 | Define hypervisor in cloud computing and its types. Discuss hypervisor baseline functions. | 6.2, 6.4 |
| 2018 | What is a hypervisor? What are the types of hypervisor? *(+ IDaaS, Unit 1)* | 6.2 |
| 2018 | What is virtualization? Write about load balancing. | 1.2, 4 |

### 19.3 Long-answer questions (Group C, 15 marks)

| Year | Question (Unit 2 parts) | Section |
| --- | --- | --- |
| 2014 | (b) Compare, with a diagram, Type I and Type II hypervisors. (c) Describe vMotion, Distributed Resource Scheduler (DRS) and the vNetwork Distributed Switch (DVS). | 6.2, 7.3 |
| 2015 | (a) Virtualization in the context of IaaS. (b) Benefits of virtualization. (c) Differences between full virtualization and para-virtualization. (d) Amazon machine images' PV and HVM virtualization types, and when each is used. Use examples and schematic diagrams. | 1.7, 1.8, 6.3 |
| 2015 | (c) What are Google APIs? Mention the broad categories with examples, and two compatible programming language environments. (d) What does Google App Engine do? Mention any two services it provides. | 14.1, 15 |
| 2016 | (b) What is the dark web? Write down the difference between the deep web and the dark web. Explain the concept of Google AdWords. | 12.2, 13.1 |
| 2017 | What is virtualization, and why has it gained prominence in cloud computing? What are the major components and characteristics of a virtualized environment? Explain with examples. | 1 |
| 2018 | (a) Write about VMware's vSphere cloud computing infrastructure model. (b) What are the advantages of virtualization? | 7, 1.7 |

### 19.4 Short notes

| Year | Topic | Section |
| --- | --- | --- |
| 2014 | Google Cloud | 5.4 |
| 2014, 2018 | Windows Azure service | 16.3 |
| 2015 | Google GWT | 14.2 |
| 2015, 2017 | Microsoft SQL Azure | 17.3 |
| 2015 | Virtual Machine Monitor (VMM) | 6.5 |
| 2017 | Google API | 14.1 |
| 2018 | P2V, D2C | 3.2 |
| 2018 | Virtual Machine | 6.5 |

### 19.5 Model questions in the bank (no year)

Types of virtualization in cloud computing (2.1) · mobility patterns (3) · key attributes for which virtualization is the key enabler (1.6) · the process of load balancing (4.2) · network resources that can be load balanced (4.4) · advanced load balancing (5.1) · what is an ADC (5.2) · what is an ADN (5.3) · para-virtualization (6.3) · machine imaging (8.1) · the Simple Cloud API (9.2) · the AppZero VAA and how it works (9.3) · define a PaaS service (10.1) · application development on PaaS (10.3) · characteristics of web applications built on PaaS (10.3) · what application frameworks provide; what is a CMS (11).

### 19.6 Debkanta Study Zone suggestions on Unit 2

The role of a hypervisor in virtualization (6) · the purpose of a Content Delivery Network (17.2) · PaaS vs SaaS with examples (10.2) · the concept of virtualization and its types (1, 2) · the importance of load balancing (4) · a startup choosing between PaaS and IaaS (10) · porting legacy applications: mobility patterns and the AppZero VAA (3, 9) · load balancing with cloud bursting for a video-streaming service (4.5) · Google App Engine or Windows Azure for a mobile back end (15, 16) · hypervisor types (6.2) · AdWords and CPC (13.1) · dark web vs deep web (12.2) · virtualization and load balancing (1, 4) · the vSphere model and advantages of virtualization (7, 1.7).

## 20. Practice Questions with Answer Pointers

**Likely questions that have not appeared in exactly this form, with where to find the answer.**

### 20.1 Long and short questions

| # | Question | Marks | Where |
| --- | --- | --- | --- |
| 1 | What is a hypervisor? Compare Type 1 and Type 2 hypervisors with diagrams and examples. | 5–15 | 6.2 |
| 2 | Differentiate full virtualization, para-virtualization and emulation, with a diagram. | 5–15 | 6.3 |
| 3 | Explain Buyya's taxonomy of virtualization techniques. | 5 | 2.3 |
| 4 | What is load balancing? Explain the scheduling algorithms and session persistence. | 5–15 | 4 |
| 5 | Distinguish a load balancer, an ADC and an ADN. | 5 | 5.2, 5.3 |
| 6 | Explain how Google uses load balancing to serve search queries. | 5 | 5.4 |
| 7 | Describe VMware vSphere's architecture; explain vMotion, DRS, HA and FT. | 15 | 7 |
| 8 | What is machine imaging? Describe the structure of an OVF package. | 5 | 8 |
| 9 | How do the Simple Cloud API and the AppZero VAA help in porting applications? | 15 | 9 |
| 10 | Explain the mobility patterns with examples. | 5 | 3 |
| 11 | Distinguish SaaS and PaaS with the example of Salesforce.com and Force.com. | 5–15 | 10.2 |
| 12 | What is a PaaS application framework? Describe any three. | 5 | 11 |
| 13 | Explain aggregation and disintermediation with examples. | 5 | 12.3 |
| 14 | Explain how AdWords works and the role of Quality Score and CPC. | 5 | 13.1 |
| 15 | What is Google Translate? How has its technology changed? | 5 | 13.3 |
| 16 | Explain the architecture and main features of Google App Engine. | 15 | 15 |
| 17 | Describe Microsoft's approach to the cloud and the architecture of the Windows Azure platform. | 15 | 16 |
| 18 | Write notes on Windows Azure AppFabric, the CDN and Windows Live services. | 15 | 17 |
| 19 | What are the baseline functions of a hypervisor? | 5 | 6.4 |
| 20 | Why is virtualization called the key enabler of cloud computing? | 5 | 1.6 |

### 20.2 Quick MCQs

| # | Question | Answer |
| --- | --- | --- |
| 1 | A hypervisor installed directly on the hardware is | Type 1 (bare-metal) |
| 2 | P2V stands for | Physical to Virtual |
| 3 | The algorithm that picks the server with the fewest open connections is | Least connections |
| 4 | An ADC maps a pool of servers to one | Virtual IP address (VIP) |
| 5 | The OVF standard comes from | DMTF |
| 6 | The Simple Cloud API was started by | Zend Technologies |
| 7 | Which is a PaaS: Force.com, Amazon EC2, Gmail, Rackspace Cloud Servers? | Force.com |
| 8 | GWT lets developers write AJAX applications in | Java |
| 9 | In Windows Azure, background processing runs in a | Worker role |
| 10 | SQL Azure keeps each database as | Three replicas |
| 11 | The VMware feature that moves a running VM to another host is | vMotion |
| 12 | In AdWords, CPC means | Cost per click |

## Sources

**Books followed**

- Barrie Sosinsky, *Cloud Computing Bible* (Wiley): Chapters 5, 7, 8 and 10.
- Rajkumar Buyya, Christian Vecchiola and S. Thamarai Selvi, *Mastering Cloud Computing* (McGraw Hill, 2013): Chapters 3 and 9.
- Anthony T. Velte, Toby J. Velte and Robert Elsenpeter, *Cloud Computing: A Practical Approach* (Tata McGraw-Hill).
- Michael Miller, *Cloud Computing* (Pearson).
- Christopher Moyer, *Building Applications in the Cloud: Concepts, Patterns and Projects* (Pearson).
- Kumar Saurabh, *Cloud Computing*, 2nd edition (Wiley India).

**Previous-year questions:** Popular Publications question bank (Module 2 and the WBUT 2014–2018 papers) and the Debkanta Study Zone suggestions, both supplied by you.

**Web pages used for current facts**

- Virtualization and hypervisors: [AWS, AMI virtualization types](https://docs.amazonaws.cn/en_us/AWSEC2/latest/UserGuide/virtualization_types.html) · [AWS, instance types](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/instance-types.html) · [VMware vSphere Foundation 9.0](https://blogs.vmware.com/cloud-foundation/2025/06/17/now-available-vmware-vsphere-foundation-9-0/)
- Load balancing: [Google Cloud Load Balancing overview](https://docs.cloud.google.com/load-balancing/docs/load-balancing-overview)
- Imaging and porting: [DMTF OVF 2.1.1](https://dmtf.org/sites/default/files/standards/documents/DSP0243_2.1.1.pdf) · [ISO/IEC 17203:2017](https://www.iso.org/contents/data/standard/07/20/72081.html) · [Open Virtualization Format (Wikipedia)](https://en.wikipedia.org/wiki/Open_Virtualization_Format) · [The Register on the Simple Cloud API](https://www.theregister.com/2009/09/22/zend_cloud_api/) · [Computerworld on the Simple Cloud API](https://www.computerworld.com/article/1472610/simple-cloud-api-project-offers-portability-hopes.html) · [AppZero slides](https://fr.slideshare.net/appzero/to-the-cloud)
- PaaS: [Salesforce Platform (TechTarget)](https://www.techtarget.com/enterprise-software/definition/What-is-Salesforce-Platform-formerly-Forcecom) · [Salesforce multitenant architecture](https://architect.salesforce.com/fundamentals/platform-multitenant-architecture) · [Eccentex AppBase (SourceForge)](https://sourceforge.net/software/product/Eccentex-AppBase/) · [LongJump (RedMonk)](https://redmonk.com/cote/?p=2871) · [WaveMaker (Wikipedia)](https://en.wikipedia.org/wiki/WaveMaker)
- Google: [How Search organizes information](https://www.google.com/search/howsearchworks/how-search-works/organizing-information/) · [AdWords is now Google Ads](https://support.google.com/google-ads/answer/9028765?hl=en) · [GA4 has replaced Universal Analytics](https://support.google.com/analytics/answer/10759417?hl=en) · [110 new languages in Google Translate](https://blog.google/products/translate/google-translate-new-languages-2024/) · [The Register on Translate](https://www.theregister.com/2024/07/02/google_translate_expansion/) · [Google Web Toolkit (Wikipedia)](https://en.wikipedia.org/wiki/Google_Web_Toolkit) · [GWT 2.12 announcement](https://groups.google.com/g/google-web-toolkit/c/tXhDuGqL8SY) · [App Engine environments](https://docs.cloud.google.com/appengine/docs/the-appengine-environments)
- Microsoft: [Windows Azure renamed Microsoft Azure](https://azure.microsoft.com/en-us/blog/upcoming-name-change-for-windows-azure/) · [Access Control Service retirement](https://azure.microsoft.com/en-us/blog/time-to-migrate-off-access-control-service/) · [Windows Live (Wikipedia)](https://en.wikipedia.org/wiki/Windows_Live) · [Windows Live brand dropped (ITPro Today)](https://itprotoday.com/microsoft-windows/microsoft-is-killing-the-windows-live-brand)

Book content is summarised in original wording and aligned from knowledge of these texts; check page-level details against your own copies.
