---
title: SCK Organization App – Business Management Platform
published: 2025-12-01
description: "A full-stack organization management platform for an Amway business team: case tracking, finance analytics and contact follow-ups."
image: ""
tags: ["Full Stack", "Next.js", "TypeScript", "Prisma", "NextAuth.js", "Vercel"]
category: Projects
draft: false
---

## 🎯 Project Overview

**SCK Organization App** is a full-stack management platform built for real **Amway business operations**. It gives a business team one place to track cases, money and contacts — with each member seeing what's relevant to their position in the organization.

---

## 🔧 Tech Stack

| **Component**      | **Technologies**                   |
|--------------------|------------------------------------|
| Framework          | Next.js 14, TypeScript             |
| Styling            | Tailwind CSS                       |
| Database & ORM     | SQLite, Prisma ORM                 |
| Authentication     | NextAuth.js (multi-role)           |
| Deployment         | Vercel                             |

---

## ✨ Key Features

### 📅 Case Management
- **Calendar view** for tracking cases over time.
- **Hierarchical visibility** — leaders can view their subordinates' cases, enabling cross-team collaboration and follow-up.

### 💰 Finance Tracking
- Record income and expenses by category.
- **Monthly and yearly analytics** give business owners a clear view of their finances.

### 📇 Contact Management
- Store contacts and track **follow-ups**.
- **Export to Excel** for reporting and sharing.

### 🔐 Multi-Role Authentication
Role-based access with NextAuth.js and Prisma, so each user only sees and edits what their role allows.

---

## 🚀 Deployment

Deployed on **Vercel**, using **SQLite** as a lightweight database that fits the size of the team.

---

## 📚 What I Learned

- Modelling a real organization's hierarchy in a database and permission system
- Building features from the requirements of actual business users
- Shipping and maintaining a small production app end to end
