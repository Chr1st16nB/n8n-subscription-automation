# n8n Subscription Automation  
Automated lead intake and email notifications using **Google Forms → Google Sheets → n8n**.

## 🚀 Overview
This workflow captures new customer subscription submissions using Google Forms, stores them in Google Sheets, and triggers n8n to:

1. Validate required fields  
2. Add a timestamp  
3. Notify the sales team via email  
4. Send a confirmation email to the customer  
5. Handle invalid submissions gracefully  

---

## 📂 Workflow Diagram
![Workflow Diagram](workflow-diagram.png)

---

## 🛠️ Tech Stack

- **Google Forms** – Customer-facing form  
- **Google Sheets** – Stores submission data  
- **n8n** – Automation engine  
- **Gmail API / Email Node** – Sends notifications  

---

## 📦 Folder Structure

