---
title: CMU Attendance System (Senior Project)
published: 2026-03-01
description: "A production-ready campus attendance platform with CMU Mobile login, secure QR check-in and automated roster synchronization."
image: ""
tags: ["Full Stack", "Next.js", "Prisma", "PostgreSQL", "Authentication", "Senior Project"]
category: Projects
draft: false
---

## 🎯 Project Overview

**CMU Attendance System** is my senior project at Chiang Mai University — a campus attendance platform built for real classroom use. Students sign in with their **CMU Mobile** account and check in by scanning a QR code, while instructors manage course rosters and attendance records from one place.

The system was used with **100+ concurrent students**.

---

## 🔧 Tech Stack

| **Layer**          | **Technologies**                         |
|--------------------|------------------------------------------|
| Framework          | Next.js 15 (App Router), TypeScript      |
| Database & ORM     | PostgreSQL, Prisma                       |
| Authentication     | CMU Mobile (OAuth-based university SSO)  |
| Security           | Hashed QR tokens, device-restricted check-in |

---

## ✨ Key Features

### 🔐 CMU Mobile Authentication
Integrated the university's CMU Mobile login so students and staff use their existing university accounts — no separate passwords to manage.

### 📱 Secure QR Check-in
- QR codes carry a **hash-validated token**, so a code can't simply be forged or reused.
- **Device-restricted verification** ties a check-in to the student's device, reducing proxy attendance (checking in for a friend).

### 👥 Multi-Role Access Control
Separate roles (e.g. student, instructor, admin) with role-based authorization on every protected route and action.

### 🔄 Automated Roster Synchronization
Course rosters are synchronized automatically, so instructors don't have to maintain student lists by hand.

---

## 🏗️ Architecture

- **Modular backend logic** — session handling, authorization and attendance rules are kept in separate modules so features can change without touching everything else.
- **Prisma + PostgreSQL** for a typed, maintainable data layer.
- **Secure session handling** with role checks enforced on the server, not only in the UI.

---

## 📚 What I Learned

- Integrating a real university identity provider into a production app
- Designing anti-cheating mechanisms that are still quick for students to use
- Building and shipping a system that real users depend on every class
