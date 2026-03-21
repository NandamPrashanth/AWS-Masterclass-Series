# SESSION 17

# ☁️ AWS CloudFormation

## 📌 Definition

AWS CloudFormation is an **Infrastructure as Code (IaC)** service that allows you to define, provision, and manage AWS resources using **template files (YAML or JSON)**. Instead of manually creating resources, you describe your infrastructure in code, and CloudFormation automatically creates and configures it.

---

## 🎯 Why is CloudFormation Used?

* **Automation**
  Eliminates manual setup by automatically creating and managing resources.

* **Consistency & Repeatability**
  Ensures the same infrastructure setup across environments like development, testing, and production.

* **Error Reduction**
  Minimizes human errors that occur during manual configuration.

* **Version Control**
  Templates can be stored in Git, making it easy to track and manage changes.

* **Dependency Management**
  Automatically handles dependencies between resources.

* **Easy Updates & Rollbacks**
  Update infrastructure safely and roll back if something fails.

---

## ⏱️ When is CloudFormation Used?

* **Infrastructure Setup**
  When creating AWS resources like EC2, S3, RDS, VPC, etc.

* **Application Deployment**
  When deploying the same application setup multiple times.

* **Multi-Environment Management**
  For maintaining consistent environments (Dev, Test, Prod).

* **CI/CD Pipelines**
  For automating infrastructure deployment during application builds.

* **Large-Scale Systems**
  When managing complex systems with multiple interconnected resources.

* **Disaster Recovery**
  To quickly recreate infrastructure using templates.

---

## 🧠 Additional Notes

* Uses **YAML or JSON** templates
* Follows a **declarative approach** (define *what*, not *how*)
* Creates resources as a **Stack**
* Supports **change sets** to preview updates
* Provides **automatic rollback** on failure
* No additional cost (you pay only for AWS resources used)

---

## 📌 Summary

CloudFormation helps you **automate, standardize, and manage AWS infrastructure efficiently using code**, making deployments faster, reliable, and scalable.


## 💬 Interview Questions

### 1. What is CloudFormation?

AWS CloudFormation is an **Infrastructure as Code (IaC)** service that allows you to define and provision AWS resources using **templates (YAML or JSON)**. It automates the creation, update, and management of infrastructure in a consistent and repeatable way.

---

### 2. What is a Stack?

A **Stack** is a collection of AWS resources that are created, managed, and deleted together using a CloudFormation template.
All resources in a stack are treated as a single unit.

---

### 3. Difference between JSON and YAML templates?

| Feature     | JSON             | YAML             |
| ----------- | ---------------- | ---------------- |
| Readability | Less readable    | More readable    |
| Syntax      | Verbose          | Clean and simple |
| Comments    | Not supported    | Supported        |
| Usage       | Machine-friendly | Human-friendly   |

👉 YAML is generally preferred because it is easier to read and write.

---

### 4. What are Change Sets?

**Change Sets** allow you to preview the changes CloudFormation will make to your stack before actually applying them.
This helps you understand the impact of updates and avoid unexpected modifications or errors.

---

## 📌 Quick Summary

* CloudFormation = Automates AWS infrastructure using code
* Stack = Group of resources managed together
* YAML vs JSON = YAML is easier to read
* Change Sets = Preview changes before applying

