# SESSION 18 

# Auto Scaling Groups (ASG)

## 📌 What is an Auto Scaling Group?

An **Auto Scaling Group (ASG)** is a feature in cloud platforms (like AWS) that automatically manages a group of compute instances (virtual machines) to ensure:

- The desired number of instances are running
- High availability is maintained
- Applications scale based on demand

It can **launch, terminate, and replace instances automatically** based on defined policies.

---

## 🎯 Why is Auto Scaling Used?

Auto Scaling is used to handle **dynamic workloads** efficiently.

### Key reasons:
- 🔄 Automatically adjust capacity based on traffic
- 💰 Optimize cost by running only required resources
- ⚡ Improve performance during peak demand
- 🛡️ Maintain system reliability and availability

---

## ⏰ When Should You Use Auto Scaling?

Use Auto Scaling in scenarios like:

- 📈 Applications with **variable traffic** (e.g., e-commerce sites)
- 🌍 Web applications needing **high availability**
- 🚀 Systems expecting **sudden traffic spikes**
- 🧪 Testing environments where load changes frequently
- 🛠️ Microservices architecture requiring scaling per service

---

## ⚙️ How Auto Scaling Works

1. Define a **Launch Template / Configuration**
   - Specifies instance type, AMI, security groups, etc.

2. Create an **Auto Scaling Group**
   - Set minimum, maximum, and desired number of instances

3. Attach **Scaling Policies**
   - Scale out (add instances) when demand increases
   - Scale in (remove instances) when demand decreases

4. Use **Health Checks**
   - Replace unhealthy instances automatically

---

## 📊 Types of Scaling

### 1. Dynamic Scaling
- Adjusts capacity based on real-time metrics (CPU, memory, etc.)

### 2. Scheduled Scaling
- Scales resources based on time (e.g., office hours)

### 3. Predictive Scaling
- Uses historical data to forecast and scale in advance

---

## ✅ Benefits of Auto Scaling

- 🔁 **High Availability**  
  Automatically replaces failed instances

- 📉 **Cost Efficiency**  
  Avoids over-provisioning resources

- ⚡ **Performance Optimization**  
  Maintains consistent performance during load changes

- 🤖 **Automation**  
  Reduces manual intervention

- 📦 **Scalability**  
  Easily handle growth in users or data

---

## 🧠 Important Concepts

### 🔹 Desired Capacity
Number of instances ASG tries to maintain

### 🔹 Minimum Capacity
Minimum number of instances always running

### 🔹 Maximum Capacity
Upper limit of instances allowed

### 🔹 Scaling Policies
Rules that trigger scaling actions

### 🔹 Load Balancer Integration
Distributes traffic evenly across instances

---

## 🔍 Example Use Case

An online shopping website experiences:
- Low traffic at night → fewer instances
- High traffic during sales → more instances

Auto Scaling:
- Automatically adds instances during sales
- Removes extra instances after traffic decreases

---

## ⚠️ Best Practices

- ✔️ Set proper min/max limits
- ✔️ Use load balancers with ASG
- ✔️ Monitor metrics (CPU, network)
- ✔️ Use health checks effectively
- ✔️ Avoid frequent scaling (use cooldown periods)

---
