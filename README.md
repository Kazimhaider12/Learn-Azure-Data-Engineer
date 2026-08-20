# Learning-Azure-Data-Engineer

# ☁️ Cloud Computing Fundamentals

This repository documents my learning journey toward becoming an **Azure Data Engineer**.

Today, I covered the fundamental concepts of Cloud Computing, Cloud Services, Service Models, Data Centers, and Azure Storage Redundancy.

---

## 📚 Topics Learned

### 1. What is Cloud?

Cloud refers to computing resources that are provided over the internet instead of being physically owned and maintained by the user or organization.

Cloud resources can include:

- Compute
- Storage
- Networking
- Databases
- Applications
- Servers

---

### 2. Cloud Computing

Cloud Computing is the delivery of computing resources and services over the internet.

Instead of purchasing and maintaining physical infrastructure, organizations can use resources provided by cloud providers such as:

- Microsoft Azure
- Amazon Web Services (AWS)
- Google Cloud Platform (GCP)

### Key Benefits

- Scalability
- Flexibility
- High availability
- Pay-as-you-go pricing
- Reduced infrastructure management
- Global accessibility

---

## 🏢 3. Data Centers

A **Data Center** is a physical facility that contains computing infrastructure used to provide digital services.

A data center can contain:

- Physical Servers
- Storage Systems
- Networking Equipment
- Power Systems
- Cooling Systems
- Security Infrastructure

Cloud providers operate large-scale data centers around the world to provide cloud services.

---

# ☁️ 4. Cloud Service Models

Cloud services are commonly divided into different service models based on how much infrastructure and management responsibility belongs to the **Cloud Provider** and how much remains with the **Customer**.

The main models are:

- On-Premises
- IaaS
- PaaS
- SaaS

---

## 🏢 On-Premises

In an On-Premises environment, the organization owns and manages almost everything.

### Customer manages:

- Physical Hardware
- Networking
- Storage
- Operating System
- Runtime
- Applications
- Data
- Maintenance
- Security

There is no cloud provider managing the organization's physical infrastructure.

---

# 🖥️ 5. IaaS — Infrastructure as a Service

IaaS provides infrastructure through the cloud.

### Cloud Provider manages:

- Physical Hardware
- Physical Networking
- Physical Storage
- Virtualization

### Customer manages:

- Operating System
- Runtime
- Applications
- Data
- Configuration

### Example

**Azure Virtual Machines**

The cloud provider gives you the virtual infrastructure, while you are responsible for managing the operating system and what runs on it.

---

# ⚙️ 6. PaaS — Platform as a Service

PaaS provides a managed platform for developing and deploying applications.

### Cloud Provider manages:

- Physical Infrastructure
- Networking
- Storage
- Operating System
- Runtime
- Platform

### Customer manages:

- Application
- Data
- Configuration
- Access

### Example

**Azure App Service**

Developers can focus on their applications instead of managing servers and operating systems.

---

# 💻 7. SaaS — Software as a Service

SaaS provides a complete software application through the internet.

The cloud provider manages almost the entire application stack.

### Cloud Provider manages:

- Infrastructure
- Operating System
- Runtime
- Application
- Updates
- Maintenance

### Customer mainly manages:

- Data
- Users
- Permissions
- Configuration
- Usage

### Examples

- Microsoft 365
- Gmail
- Salesforce

---

## 🔑 Easy Way to Remember

```text
IaaS → Infrastructure
PaaS → Platform
SaaS → Software

As we move from:

On-Premises
     ↓
   IaaS
     ↓
   PaaS
     ↓
   SaaS

more operational responsibility shifts from the customer to the cloud provider.

Note: IaaS, PaaS, and SaaS should not be thought of as fixed percentages of responsibility. The exact responsibility varies depending on the specific service.

💾 8. Azure Storage Redundancy

Azure Storage provides different redundancy options to protect data from failures.

The four storage redundancy options studied today are:

LRS
ZRS
GRS
GZRS
🔹 LRS — Locally Redundant Storage

LRS keeps multiple copies of data within a single physical location.

Provides protection against:
Hardware failures
Storage component failures
Concept
Single Location


Copy 1
Copy 2
Copy 3

Memory Trick:

LRS = Local

🔹 ZRS — Zone-Redundant Storage

ZRS replicates data across multiple Availability Zones within the same Azure region.

Provides protection against:
Availability Zone failure
Concept
Azure Region


Zone 1 → Copy
Zone 2 → Copy
Zone 3 → Copy

Memory Trick:

ZRS = Zones

🔹 GRS — Geo-Redundant Storage

GRS replicates data from the primary Azure region to a secondary geographic region.

Provides protection against:
Regional failure
Major disaster affecting the primary region
Concept
Primary Region
      │
      │ Geo Replication
      ↓
Secondary Region

Memory Trick:

GRS = Geographic

🔹 GZRS — Geo-Zone-Redundant Storage

GZRS combines zone redundancy with geographic redundancy.

Data is replicated across Availability Zones in the primary region and also replicated to a secondary region.

Provides protection against:
Hardware failure
Availability Zone failure
Regional failure
Concept
             Primary Region


        Zone 1   Zone 2   Zone 3
          ↓        ↓        ↓
        Copy     Copy     Copy
                  │
                  │
                  ↓
          Secondary Region
                  ↓
                Copy

Memory Trick:

GZRS = Geographic + Zones

📊 Storage Redundancy Comparison
Type	Replication Location	Main Protection
LRS	Single location	Hardware failure
ZRS	Multiple zones in same region	Zone failure
GRS	Primary + secondary region	Regional failure
GZRS	Multiple zones + secondary region	Zone + regional failure
