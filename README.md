# 🚀 DevCollab - Developer Collaboration Marketplace

**DevCollab** is a full-stack platform that connects junior developers with open-source projects and paid bounties. Project owners can post tasks, and developers can bid on them to gain real-world experience while earning rewards.

**Live Demo:** [https://devcollab.example.com](https://devcollab.example.com)  
**API Documentation:** [Postman Collection](./docs/API_DOCS.md)

---
## ✨ Key Features

- **🔐 Authentication & Authorization:** Secure login using JWT stored in HTTP-only cookies with refresh token rotation.
- **👥 Role-Based Access:** Three distinct roles (Admin, Project Owner, Developer) with granular permissions.
- **💸 Payment Processing:** Seamless wallet funding and bounty payouts using Stripe Connect.
- **💬 Real-Time Updates:** Live activity feed and instant notifications via Socket.IO.
- **🔍 Advanced Search:** Full-text search to filter projects by tech stack, budget, or experience level.
- **📁 Media Management:** Cloudinary integration for profile pictures and project attachments.
- **📊 Background Jobs:** Automated email notifications using BullMQ and Redis.

---

## 🛠️ Tech Stack

### Frontend
- **Framework:** [Next.js 14](https://nextjs.org/) (App Router)
- **Language:** TypeScript
- **Styling:** Tailwind CSS + [shadcn/ui](https://ui.shadcn.com/)
- **State Management:** Zustand
- **Forms:** React Hook Form + Zod Validation
- **Real-Time:** Socket.IO Client

### Backend
- **Runtime:** Node.js (Express.js)
- **Language:** TypeScript
- **Authentication:** JWT, bcrypt, HTTP-only Cookies
- **Database ORM:** Prisma
- **Database:** PostgreSQL (Neon.tech)
- **Caching & Queues:** Redis (BullMQ)
- **File Storage:** Cloudinary
- **Payments:** Stripe Connect

### DevOps & Tools
- **Containerization:** Docker & Docker Compose
- **Deployment:** Frontend (Vercel) / Backend (AWS EC2)
- **Version Control:** Git & GitHub

---


