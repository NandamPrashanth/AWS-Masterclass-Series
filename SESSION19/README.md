# SESSION 19

# Backup and Disaster Recovery (BDR)

## 📌 What is Backup?

A **Backup** is the process of creating copies of data and storing them in a separate location so that it can be restored in case of data loss.

### Examples:
- Saving files to cloud storage
- Taking database snapshots
- Copying data to external drives

---

## 📌 What is Disaster Recovery?

**Disaster Recovery (DR)** is a strategy and process to **restore systems, applications, and data** after a major failure or disaster.

### Examples of Disasters:
- 💻 Server crashes
- 🔥 Fire or physical damage
- 🌐 Cyber attacks (ransomware)
- ⚡ Power failures
- 🌪️ Natural disasters

---

## 🎯 Why are Backup and Disaster Recovery Important?

- 🛡️ Protect data from loss or corruption  
- 🔄 Ensure business continuity  
- ⏱️ Minimize downtime  
- 💰 Avoid financial losses  
- ⚖️ Meet compliance and legal requirements  

---

## ⏰ When Should You Use BDR?

Use Backup and DR in scenarios like:

- 📊 Critical business applications (banking, e-commerce)
- 🧾 Systems storing sensitive data
- 🌍 Applications requiring high availability
- 🛠️ IT infrastructure prone to failures
- 🔐 Systems exposed to cyber threats

---

## ⚙️ How Backup Works

1. Identify important data
2. Choose backup type
3. Store data in a safe location
4. Schedule regular backups
5. Test backup restoration

---

## 📊 Types of Backup

### 1. Full Backup
- Copies all data
- 🟢 Easy to restore
- 🔴 Takes more time and storage

### 2. Incremental Backup
- Copies only changes since last backup
- 🟢 Fast and efficient
- 🔴 Slightly complex restore process

### 3. Differential Backup
- Copies changes since last full backup
- 🟢 Faster restore than incremental
- 🔴 Uses more storage than incremental

---

## ⚙️ How Disaster Recovery Works

1. Detect failure or disaster
2. Activate recovery plan
3. Restore systems and data
4. Resume operations

---

## ✅ Benefits of Backup and DR

- 🔐 Data Protection  
- 🔄 Fast Recovery  
- 📉 Reduced Downtime  
- 🧩 Business Continuity  
- ⚡ Improved Reliability  

---

## 🧠 Important Concepts

### 🔹 Redundancy
Having duplicate systems or data

### 🔹 Offsite Storage
Keeping backups in a different location

### 🔹 Automation
Scheduling backups without manual effort

### 🔹 Testing
Regularly verifying recovery processes

---

## 🔍 Example Use Case

A company database crashes due to a cyber attack:

- Backup restores lost data  
- Disaster recovery plan brings systems back online quickly  

Without BDR:
- Data loss  
- Long downtime  
- Financial damage  

---

## ⚠️ Best Practices

- ✔️ Follow **3-2-1 Rule**
  - 3 copies of data
  - 2 different storage types
  - 1 offsite copy  

- ✔️ Automate backups  
- ✔️ Encrypt backup data  
- ✔️ Regularly test recovery  
- ✔️ Define RPO and RTO clearly  

---
