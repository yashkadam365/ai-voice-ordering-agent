****🎙️ AI Voice Ordering Agent (VAPI + n8n)****        

A production-ready AI voice agent built to handle restaurant orders in real time — including order creation, modification, and backend synchronization.

This project focuses on real-world reliability, not demo-level conversations.

**🚀 Features**

✅ Voice-based food ordering        
✅ Real-time menu validation        
✅ Customizations (portion, spice level, add-ons)        
✅ Order creation & modification        
✅ Stateful conversations        
✅ Backend order synchronization        
✅ Production-friendly workflow orchestration        

**🧠 Why This Project Exists**

I initially explored implementing this system using an MCP server, but during development I realized:

**MCP introduces unnecessary latency for real-time voice flows**        
Higher infrastructure and debugging overhead        
Not ideal for production-grade conversational systems

👉 I **switched to n8n-based orchestration**, which resulted in:

-Faster execution        
-Cleaner and more maintainable architecture        
-Lower operational cost        
-Easier debugging        
-Better scalability

**This decision made the system production viable.**

**🧩 Architecture Overview**

VAPI (Voice AI)        
      ↓        
Webhook (n8n)        
      ↓        
Business Logic (JavaScript)        
      ↓        
Airtable (Menu + Orders)        
      ↓        
Order Confirmation / Updates

**🖼️ Screenshots**

**1️⃣ Order Creation via Voice**

User places an order → system validates → order is created

**2️⃣ Order Modification (Stateful Update)**

User modifies an existing order → backend updates in real time

**3️⃣ Backend Workflow (n8n)**

Orchestration of validation, pricing, and persistence

**⚙️ Tech Stack**

**VAPI** – Voice AI        
**n8n** – Workflow orchestration        
**Airtable** – Menu & order database        
**JavaScript** – Business logic        
**Webhooks** – System communication

**🧠 Key Learnings**

-Designing for real users ≠ demo bots

-State management is critical in voice agents

-Workflow orchestration > monolithic logic

-MCP is powerful, but not ideal for low-latency voice systems

-n8n works extremely well for AI + backend automation

**📌 Future Improvements**

->Payment integration

->SMS / WhatsApp confirmation

->Analytics dashboard

->Outbound calling agent

->Multi-restaurant support

**🔐 Security Note**

All API keys and credentials are handled via environment variables and are intentionally excluded from this repository.

**🤝 Connect**        
**If you're working on AI agents, voice systems, or automation tools — happy to connect and collaborate!**
