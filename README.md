****🎙️ AI Voice Ordering Agent (VAPI + n8n)****

A production-ready AI voice agent built to handle restaurant orders in real time — including order creation, modification, and backend synchronization.

This project focuses on real-world reliability, not just demo conversations.

**🚀 Features**

✅ Voice-based food ordering        
✅ Real-time menu validation  
✅ Customizations (portion, spice level, add-ons)  
✅ Order creation & modification  
✅ Stateful conversations  
✅ Backend order sync  
✅ Production-friendly orchestration

**🧠 Why This Project Exists**

I initially explored implementing this using an MCP server, but during development I realized:

**MCP adds unnecessary latency for real-time voice use cases**

Debugging and infra overhead is high

Not ideal for production-grade conversational flows

👉 I switched to **n8n-based orchestration**, which resulted in:

**Faster execution**  
**Cleaner architecture**  
**Lower operational cost**  
**Easier debugging**  
**Better scalability**  

This decision made the system production viable.

**🧩 Architecture Overview**
VAPI (Voice AI)  
        ↓  
Webhook (n8n)  
       ↓  
Business Logic (JS)  
       ↓  
Airtable (Menu + Orders)  
       ↓  
Order Confirmation / Updates  

**🖼️ Screenshots**

1️⃣ Order Creation via Voice  
2️⃣ Order Modification (Stateful Update)   
3️⃣ Backend Workflow (n8n)  

**⚙️ Tech Stack**
VAPI – Voice AI

n8n – Workflow orchestration

Airtable – Menu & order database

JavaScript – Business logic

Webhooks – System communication

**🧠 Key Learnings**

Designing for real users ≠ demo bots  

State management is critical in voice agents  

Workflow orchestration > monolithic logic  

MCP is powerful, but not yet ideal for low-latency voice use cases  

n8n works extremely well for AI + backend workflows  

**📌 Future Improvements**

Payment integration  

SMS confirmation  

Analytics dashboard  

Outbound agent  

Multi-restaurant support  

**🤝 Connect**

If you're building AI agents, voice systems, or automation tools — happy to connect!
