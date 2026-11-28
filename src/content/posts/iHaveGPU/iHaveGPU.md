---
title: iHaveGPU – E-Commerce Store for PC Hardware
published: 2025-10-15
description: "A full-featured Laravel e-commerce store for GPUs and PC parts, with search & filtering, transactional orders and role-based access."
image: ""
tags: ["Full Stack", "Laravel", "PHP", "MySQL", "Docker", "E-Commerce"]
category: Projects
draft: false
---

## 🎯 Project Overview

**iHaveGPU** is an e-commerce web application for selling GPUs and PC hardware. It covers the full shopping flow — browsing a product catalog, adding items to a cart and placing orders — plus back-office tools for staff and admins.

::github{repo="SCKagura/SCKagura-Laravel-app"}

---

## 🔧 Tech Stack

| **Component**      | **Technologies**                    |
|--------------------|-------------------------------------|
| Backend            | Laravel (PHP), MVC architecture     |
| Frontend           | Blade templates, Tailwind CSS, Vite |
| Database & ORM     | MySQL, Eloquent ORM                 |
| Infrastructure     | Docker Compose                      |

---

## ✨ Key Features

### 🛒 Catalog, Cart & Orders
Complete product catalog, shopping cart and order management workflows built on Laravel's MVC structure.

### 🔍 Search & Filtering
A RESTful product search supporting multiple parameters at once:
- name / SKU
- category slug
- price range

Results are **paginated**, and related data is loaded with **Eloquent eager loading** to avoid N+1 queries.

### 🧾 Atomic Order Processing
Orders are created inside a **database transaction**, so an `Order` and all of its `OrderItem` records are saved together — or not at all. This keeps the data consistent even if something fails halfway.

### 👥 Role-Based Access Control
Separate permissions for **customers**, **staff** and **admins**.

---

## 🐳 Docker

The project is containerized with **Docker Compose**, with separate services for the Laravel app and the database, giving the same environment in development and deployment.

---

## 📚 What I Learned

- Structuring a larger app with Laravel MVC and Eloquent relationships
- Using transactions to protect data integrity in multi-table writes
- Writing efficient queries with eager loading and pagination
