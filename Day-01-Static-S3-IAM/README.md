# AWS Cloud Journey – Day 1

## Topics Covered
- Static vs Dynamic Websites
- Amazon S3
- Cloud Basics
- AWS IAM

---

# 1️⃣ Static Website vs Dynamic Website

## Static Website
A static website consists of fixed files:
- HTML
- CSS
- JavaScript
- Images

It does NOT use:
- Backend logic
- Server-side processing
- Database

### Examples
- Portfolio website
- Resume website

### Hosting Static Website using AWS
1. Create an S3 bucket
2. Enable Static Website Hosting
3. Upload HTML/CSS/JS files
4. Make bucket public (if required)
5. Access using public URL

### Benefits
- Extremely fast
- Very secure
- Cheap or free
- Easy to deploy
- Automatically scalable

---

## Dynamic Website

Dynamic websites generate content on request.

They use:
- Backend server
- Database
- Authentication systems

### Examples
- Amazon
- Facebook
- Banking apps

### Comparison

| Feature | Static | Dynamic |
|----------|--------|----------|
| Backend | ❌ No | ✅ Yes |
| Database | ❌ No | ✅ Yes |
| Cost | Low | Higher |
| Speed | Very Fast | Depends on backend |

---

# 2️⃣ Amazon S3 (Simple Storage Service)

Amazon S3 is an object storage service.

Used to store:
- Files
- Images
- Videos
- Backups
- Logs
- Big data

---

## Key Concepts

### Bucket
- Container for objects
- Must be globally unique
- Everything must be inside a bucket

### Object
- File
- Metadata
- Unique Key

---

## How S3 Stores Data Internally

When we upload a file:

1. Data is split internally
2. Distributed across multiple storage systems
3. Redundant copies are created
4. Stored across multiple Availability Zones

---

## Why Splitting Data?

- Reliability (hardware can fail)
- High durability
- Better performance
- Single copy storage is unsafe

---

## Erasure Coding vs Full Replication

### Full Replication
- Stores full copies
- Uses more storage (3x)
- Simple but expensive

### Erasure Coding
- File split into 6 chunks
- AWS adds 3 parity chunks
- Total 9 fragments distributed
- Only 1.5x storage used
- Cost efficient and highly durable

---

# 3️⃣ Cloud Basics

Cloud = Interconnected data centers worldwide.

Managed by system administrators.

---

## Virtualization
Creating virtual servers on physical machines.

---

## Types of Cloud

### Public Cloud
- Available to anyone
- Example: AWS

### Private Cloud
- Used within organization

### Cloud Repatriation
Moving from public cloud back to private cloud.

---

# 4️⃣ AWS IAM (Identity & Access Management)

IAM controls:
- Who can access AWS
- What actions they can perform

---

## Core Components

| Component | Purpose |
|------------|------------|
| Users | Individual AWS accounts |
| Groups | Collection of users |
| Policies | JSON permission rules |
| Roles | Temporary permissions |

---

## Authentication vs Authorization

Authentication → Who are you?  
Authorization → What can you do?

---

## IAM Users
- Have username & password
- Can have access keys
- Need policies to perform actions

If no policy is attached:
User can login but cannot perform actions.

---

## IAM Policies

Written in JSON.

Types:
- Managed Policies (AWS pre-built)
- Customer Managed Policies
- Inline Policies (attached to one user only)

---

## IAM Groups

Instead of assigning permissions individually:

- Create groups like Developers, QA, DB Admin
- Assign policies to group
- Add users to group

More efficient and scalable.

---

## IAM Roles

- Provide temporary permissions
- Used for services
- Used between AWS accounts
- No permanent password
- Used for secure access

---

## Real-World Analogy

Bank example:

Authentication → Security verifies identity  
Authorization → Determines which area you can access  

IAM works the same way in AWS.

---

# Summary – Day 1

Today I learned:
- Difference between Static and Dynamic websites
- How S3 stores data internally
- Erasure coding vs replication
- Basic Cloud types
- IAM fundamentals
